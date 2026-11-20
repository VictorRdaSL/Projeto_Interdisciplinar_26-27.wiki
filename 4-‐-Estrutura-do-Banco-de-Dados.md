# Estrutura do Banco de Dados

O WareSys usa um banco **MySQL/MariaDB**. Cada livro da editora passa por uma sequência de etapas, e o banco guarda **em que etapa o livro está**, **com quem ele está** (a "mesa") e **todo o histórico** de idas e vindas.

O banco tem **11 tabelas**, **3 views**, **1 stored procedure**, **1 function** e **2 triggers**. Os scripts ficam na pasta `database/` e são importados nesta ordem:

1. `schema.sql`: cria as tabelas
2. `seed.sql`: dados iniciais (etapas e papéis)
3. `views.sql`: as views
4. `procedures.sql`: a stored procedure
5. `functions_triggers.sql`: a function, os triggers e a tabela `registro_rodadas_excedentes` (tem um arquivo de desfazer ao lado, `functions_triggers_rollback.sql`)

---

## 1. Tabelas do banco de dados

```mermaid
erDiagram
    usuarios {
        int id PK
        varchar nome
        varchar email UK
        varchar perfil
        tinyint ativo
    }
    papeis {
        int id PK
        varchar nome
    }
    pessoas {
        int id PK
        varchar nome
    }
    etapas {
        int id PK
        varchar nome
        int ordem
        int rodadas_incluidas
        int dias_limite
    }
    livros {
        int id PK
        varchar titulo
        varchar isbn
        int etapa_atual_id FK
        int responsavel_atual_id FK
        varchar status
    }
    contribuicoes {
        int id PK
        int livro_id FK
        int pessoa_id FK
        int papel_id FK
    }
    movimentacoes {
        int id PK
        int livro_id FK
        int etapa_id FK
        int responsavel_id FK
        int registrado_por_id FK
        varchar tipo
        int rodada
        tinyint excedente
        datetime data_entrada
        datetime data_saida
    }
    log_alteracoes {
        int id PK
        int usuario_id FK
        varchar acao
        varchar entidade_tipo
        int entidade_id
    }
    configuracoes {
        varchar chave PK
        varchar valor
    }
    login_tentativas {
        int id PK
        varchar email
        varchar ip
        varchar resultado
    }
    registro_rodadas_excedentes {
        int id PK
        int movimentacao_id
        int livro_id
        int rodada
        int limite_na_epoca
    }

    etapas   ||--o{ livros         : "etapa atual"
    usuarios |o--o{ livros         : "mesa atual"
    livros   ||--o{ contribuicoes  : "tem"
    pessoas  ||--o{ contribuicoes  : "participa"
    papeis   ||--o{ contribuicoes  : "papel"
    livros   ||--o{ movimentacoes  : "histórico"
    etapas   ||--o{ movimentacoes  : "etapa"
    usuarios ||--o{ movimentacoes  : "mesa"
    usuarios ||--o{ movimentacoes  : "registrou"
    usuarios ||--o{ log_alteracoes : "fez"
```

| Tabela | O que guarda |
|---|---|
| `usuarios` | Quem usa o sistema: nome, e-mail, senha e perfil de acesso (admin, gerente ou usuário). |
| `papeis` | O papel de uma pessoa num livro: Autor, Organizador, Ilustrador. |
| `pessoas` | Autores, organizadores e ilustradores. Não são usuários do sistema. |
| `etapas` | As etapas do fluxo editorial, a ordem delas e o limite de rodadas e de dias. |
| `livros` | Cada livro, com a etapa atual, a mesa (responsável) e o status: em andamento, concluído ou cancelado. |
| `contribuicoes` | Liga um livro a uma pessoa e ao papel dela naquele livro. |
| `movimentacoes` | O histórico: cada passagem do livro por uma etapa e por uma mesa. Nunca é apagado. |
| `log_alteracoes` | A auditoria: quem fez qual alteração e quando. |
| `configuracoes` | Configurações gerais em pares nome/valor, como o número de dias para um livro ser considerado parado. |
| `login_tentativas` | As tentativas de login, usadas para bloquear depois de 5 falhas seguidas. |
| `registro_rodadas_excedentes` | Cada rodada cobrável e o limite de rodadas que a etapa tinha na época. Preenchida por um trigger (seção 5). |

> `configuracoes` e `login_tentativas` não se ligam a nenhuma tabela. `log_alteracoes.entidade_id` e as colunas de `registro_rodadas_excedentes` guardam números de outras tabelas sem chave estrangeira, de propósito.

---

## 2. Views simples

**View** é como uma consulta salva que funciona como uma tabela pronta. Quem usa escreve `SELECT * FROM nome_da_view` e não precisa repetir a consulta.

### `vw_usuarios_publico`

Lista os usuários **sem a senha**. É por ela que as telas leem os usuários.

```sql
CREATE OR REPLACE SQL SECURITY INVOKER VIEW vw_usuarios_publico AS
SELECT u.id, u.nome, u.email, u.perfil, u.tema, u.ativo, u.criado_em
FROM usuarios u;
```

```mermaid
flowchart LR
    A[("usuarios<br>(tem senha_hash)")] --> B["vw_usuarios_publico<br>(sem senha_hash)"] --> C["Telas do sistema"]
```

---

## 3. Views complexas

Uma view complexa junta várias tabelas (`JOIN`) ou agrupa linhas (`GROUP BY`) e entrega tudo pronto.

### `vw_livros_situacao_atual`

Uma linha por livro, com a **etapa atual**, a **mesa** e os dados da movimentação aberta. Junta 4 tabelas.

```sql
CREATE OR REPLACE SQL SECURITY INVOKER VIEW vw_livros_situacao_atual AS
SELECT l.id AS livro_id, l.titulo, e.nome AS etapa_nome,
       u.nome AS mesa_nome, m.rodada, m.excedente, m.data_entrada AS etapa_desde
       -- ... (outras colunas)
FROM livros l
JOIN etapas e ON e.id = l.etapa_atual_id
LEFT JOIN usuarios u ON u.id = l.responsavel_atual_id
LEFT JOIN movimentacoes m ON m.livro_id = l.id AND m.data_saida IS NULL;
```

```mermaid
flowchart LR
    L[livros] --> V
    E[etapas] --> V
    U[usuarios] --> V
    M["movimentacoes<br>(só a aberta)"] --> V
    V["vw_livros_situacao_atual<br>1 linha por livro"] --> T["Painel, Minha mesa<br>e alerta de livro parado"]
```

### `vw_livros_contribuidores`

Uma linha por livro, com os **nomes das pessoas vinculadas juntos num texto só**, como `Ana (Autor), Beto (Organizador)`.

```sql
CREATE OR REPLACE SQL SECURITY INVOKER VIEW vw_livros_contribuidores AS
SELECT c.livro_id,
       GROUP_CONCAT(CONCAT(pe.nome, ' (', pa.nome, ')') ORDER BY pe.nome SEPARATOR ', ') AS pessoas_papeis
       -- ... (também pessoas_nomes)
FROM contribuicoes c
JOIN pessoas pe ON pe.id = c.pessoa_id
JOIN papeis pa ON pa.id = c.papel_id
GROUP BY c.livro_id;
```

```mermaid
flowchart LR
    A[contribuicoes] --> D
    B[pessoas] --> D
    C[papeis] --> D
    D["JOIN + GROUP BY + GROUP_CONCAT"] --> E["Ana (Autor), Beto (Organizador)"]
```

---

## 4. Stored procedures (com parâmetros)

**Stored procedure** é um pequeno programa guardado dentro do banco. Em vez de o sistema mandar vários comandos soltos, ele chama a procedure e o banco faz tudo de uma vez, **numa transação**: ou tudo dá certo, ou nada é gravado.

Ela recebe **parâmetros**: os valores que o sistema entrega na hora de chamar, como os argumentos de uma função. O projeto tem uma procedure, a `sp_trocar_mesa`.

### `sp_trocar_mesa`

Passa um livro para **outra mesa**, sem mudar de etapa nem de rodada. Recebe 5 parâmetros (o `IN` quer dizer "entrada"):

```sql
CREATE PROCEDURE sp_trocar_mesa(
    IN p_livro_id            INT,
    IN p_novo_responsavel_id INT,
    IN p_registrado_por_id   INT,
    IN p_agora               DATETIME,
    IN p_observacao          VARCHAR(1000)
)
```

| Parâmetro | Para que serve |
|---|---|
| `p_livro_id` | O livro que muda de mesa |
| `p_novo_responsavel_id` | O usuário que passa a ser a mesa |
| `p_registrado_por_id` | Quem fez a ação (vai para o histórico e para o log) |
| `p_agora` | A data e hora da ação, enviada pelo sistema |
| `p_observacao` | Um recado opcional para quem recebe o livro |

Dentro dela, tudo acontece numa transação. Se der qualquer erro, o `ROLLBACK` desfaz tudo:

```sql
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
    ROLLBACK;   -- se der erro, desfaz tudo
    RESIGNAL;
END;

START TRANSACTION;
-- ... trava o livro e confere os dados ...
UPDATE movimentacoes SET data_saida = p_agora WHERE id = v_mov_aberta_id;
INSERT INTO movimentacoes (...) VALUES (..., 'troca_responsavel', ...);
UPDATE livros SET responsavel_atual_id = p_novo_responsavel_id WHERE id = p_livro_id;
INSERT INTO log_alteracoes (...) VALUES (..., 'movimentacao.trocar_responsavel', ...);
COMMIT;
```

```mermaid
flowchart TD
    A["Sistema chama sp_trocar_mesa<br>(livro, nova mesa, quem fez, data, recado)"] --> B["Inicia a transação<br>e trava o livro"]
    B --> C{"Livro em andamento e<br>com movimentação aberta?"}
    C -- "Não" --> X["Erro em português<br>e ROLLBACK"]
    C -- "Sim" --> D["Fecha a movimentação aberta"]
    D --> E["Abre uma nova movimentação<br>(troca_responsavel, mesma etapa)"]
    E --> F["Atualiza a mesa do livro"]
    F --> G["Grava no log_alteracoes"]
    G --> H["COMMIT"]
```

Os parâmetros também servem para **validar**. Se o livro não está em andamento, a procedure para com uma mensagem clara:

```sql
IF v_status <> 'em_andamento' THEN
    SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Este livro não está em andamento — não é possível movimentá-lo.';
END IF;
```

O sistema chama a procedure pela função `chamarProcedure()`, que usa `CALL sp_trocar_mesa(?, ?, ?, ?, ?)` e trata o erro do `SIGNAL`.

---

## 5. Triggers

**Trigger** (gatilho) é uma ação automática do banco: quando algo acontece numa tabela, como um `INSERT`, o banco executa um código sozinho, sem ninguém chamar.

### `tg_movimentacoes_registra_excedente`

Dispara **depois** que uma movimentação é gravada. Quando é uma **rodada cobrável** (passou do limite incluído), guarda o limite da etapa **naquele dia** na tabela `registro_rodadas_excedentes`. Não bloqueia nada.

```sql
CREATE TRIGGER tg_movimentacoes_registra_excedente
AFTER INSERT ON movimentacoes
FOR EACH ROW
BEGIN
    IF NEW.excedente = 1 AND NEW.tipo IN ('avanco', 'repeticao', 'retrocesso') THEN
        INSERT INTO registro_rodadas_excedentes
            (movimentacao_id, livro_id, etapa_id, rodada, limite_na_epoca, registrado_em)
        VALUES
            (NEW.id, NEW.livro_id, NEW.etapa_id, NEW.rodada,
             (SELECT e.rodadas_incluidas FROM etapas e WHERE e.id = NEW.etapa_id),
             NEW.data_entrada);
    END IF;
END
```

```mermaid
flowchart LR
    A["Sistema grava uma<br>movimentação nova"] --> B{"Rodada cobrável?<br>(excedente = 1)"}
    B -- "Não" --> C["Nada acontece"]
    B -- "Sim" --> D["Trigger grava em<br>registro_rodadas_excedentes"]
```

---

## 6. Triggers avançadas

Um trigger avançado também **valida regras** e pode **bloquear** a operação com uma mensagem de erro. Por isso roda **antes** de gravar (`BEFORE`) e usa condições (`IF`) e `SIGNAL`.

### `tg_movimentacoes_valida_insercao`

Antes de gravar uma movimentação nova, confere duas regras:

1. a data de saída não pode ser anterior à data de entrada;
2. um livro não pode ter **duas movimentações abertas** ao mesmo tempo.

```sql
CREATE TRIGGER tg_movimentacoes_valida_insercao
BEFORE INSERT ON movimentacoes
FOR EACH ROW
BEGIN
    IF NEW.data_saida IS NOT NULL AND NEW.data_saida < NEW.data_entrada THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'A data de saída da movimentação não pode ser anterior à data de entrada.';
    ELSEIF NEW.data_saida IS NULL
       AND EXISTS (SELECT 1 FROM movimentacoes m
                   WHERE m.livro_id = NEW.livro_id AND m.data_saida IS NULL) THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Este livro já tem uma movimentação aberta. Feche a atual antes de abrir outra.';
    END IF;
END
```

```mermaid
flowchart TD
    A["INSERT em movimentacoes"] --> B["Trigger BEFORE confere a linha"]
    B --> C{"Saída antes da entrada?"}
    C -- "Sim" --> X1["Erro: data de saída inválida"]
    C -- "Não" --> D{"Abrindo uma nova e o livro<br>já tem outra aberta?"}
    D -- "Sim" --> X2["Erro: livro já tem<br>movimentação aberta"]
    D -- "Não" --> E["Movimentação gravada"]
```

---

## 7. Functions

**Function** é como uma fórmula guardada no banco: você entrega alguns valores, ela devolve um resultado, e dá para usá-la dentro de um `SELECT`.

### `fn_dias_na_etapa`

Diz **há quantos dias o livro está na etapa atual**. Só lê dados, não altera nada (`READS SQL DATA`). Se o livro não tem movimentação aberta, devolve `NULL`.

```sql
CREATE FUNCTION fn_dias_na_etapa(p_livro_id INT, p_agora DATETIME)
RETURNS INT
READS SQL DATA
BEGIN
    DECLARE v_entrada DATETIME;

    SET v_entrada = (SELECT data_entrada FROM movimentacoes
                      WHERE livro_id = p_livro_id AND data_saida IS NULL
                      ORDER BY data_entrada DESC, id DESC LIMIT 1);

    IF v_entrada IS NULL THEN
        RETURN NULL;
    END IF;

    RETURN TIMESTAMPDIFF(DAY, v_entrada, p_agora);
END
```

Exemplo de uso:

```sql
SELECT id, titulo, fn_dias_na_etapa(id, '2026-11-17 12:00:00') AS dias
FROM livros;
```

```mermaid
flowchart LR
    A["SELECT fn_dias_na_etapa<br>(livro, data)"] --> B["Busca a movimentação<br>aberta do livro"]
    B --> C{"Achou?"}
    C -- "Não" --> D["Devolve NULL"]
    C -- "Sim" --> E["Conta os dias até<br>a data informada"] --> F["Devolve o número de dias"]
```

---

## Resumo

| Objeto | Tipo | Arquivo |
|---|---|---|
| `vw_usuarios_publico` | View simples | `views.sql` |
| `vw_livros_situacao_atual`, `vw_livros_contribuidores` | Views complexas | `views.sql` |
| `sp_trocar_mesa` | Stored procedure com parâmetros | `procedures.sql` |
| `tg_movimentacoes_registra_excedente` | Trigger | `functions_triggers.sql` |
| `tg_movimentacoes_valida_insercao` | Trigger avançado | `functions_triggers.sql` |
| `fn_dias_na_etapa` | Function | `functions_triggers.sql` |
