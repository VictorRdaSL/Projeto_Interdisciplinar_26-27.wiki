<html><body>
<!--StartFragment--><html><head></head><body><h1>Estrutura do banco de dados</h1>
<p>O WareSys usa um banco <strong>MySQL/MariaDB</strong> chamado <code>waresys</code>, rodando localmente no XAMPP. A estrutura foi pensada para acompanhar o <strong>fluxo editorial</strong> da editora: cada livro passa por uma sequência de etapas (como diagramação, revisão, capa e ilustração), e o sistema registra em qual etapa ele está, com quem está (a "mesa") e todo o histórico de idas e vindas.</p>
<p>O banco tem <strong>10 tabelas</strong>, organizadas em três grupos:</p>
<ul>
<li><strong>Cadastros base:</strong> <code>usuarios</code>, <code>papeis</code>, <code>pessoas</code>, <code>etapas</code> e <code>configuracoes</code>.</li>
<li><strong>Entidade central:</strong> <code>livros</code>, ligada às pessoas que participam dele por meio de <code>contribuicoes</code>.</li>
<li><strong>Histórico e controle:</strong> <code>movimentacoes</code> (cada passagem do livro por uma etapa), <code>resgates</code> (localização de livros perdidos) e <code>log_alteracoes</code> (auditoria).</li>
</ul>
<p>Além das tabelas, o banco tem <strong>3 views</strong> de leitura (<code>vw_*</code>) e <strong>1 stored procedure</strong> (<code>sp_*</code>), descritas nas seções <a href="#views">Views</a> e <a href="#stored-procedures">Stored procedures</a>.</p>
<p>Os scripts ficam na pasta <code>database/</code> e devem ser importados <strong>nesta ordem</strong>:</p>
<ol>
<li><code>schema.sql</code>: cria o banco <code>waresys</code> e as tabelas;</li>
<li><code>seed.sql</code>: dados iniciais (etapas, papéis, configuração e usuário admin);</li>
<li><code>views.sql</code>: views de leitura;</li>
<li><code>procedures.sql</code>: stored procedures.</li>
</ol>
<p>Sem <code>views.sql</code> ou <code>procedures.sql</code>, as telas dão erro de view ou procedure inexistente. Esses dois arquivos podem ser rodados de novo a qualquer momento: as views usam <code>CREATE OR REPLACE VIEW</code>, e as procedures são recriadas com <code>DROP PROCEDURE IF EXISTS</code>.</p>
<h3>Convenções adotadas</h3>
<ul>
<li>Nomes de tabelas no plural, em <code>snake_case</code> e sem acento.</li>
<li>Datas em <code>DATETIME</code>, sempre preenchidas pelo PHP no fuso <code>America/Sao_Paulo</code>.</li>
<li>Todas as chaves estrangeiras usam <code>ON UPDATE CASCADE ON DELETE RESTRICT</code>: nenhum registro referenciado pode ser apagado.</li>
<li>O histórico de movimentações nunca é apagado nem sobrescrito.</li>
</ul>
<hr>
<h2>Tabelas</h2>
<h3><code>usuarios</code></h3>
<p>Pessoas que acessam o sistema. O <code>perfil</code> define o nível de acesso.</p>

Coluna | Tipo | Nulo | Chave | Descrição
-- | -- | -- | -- | --
id | INT | Não | PK | Identificador (auto incremento)
nome | VARCHAR(120) | Não |   | Nome do usuário
email | VARCHAR(150) | Não | UK | E-mail de login (único)
senha_hash | VARCHAR(255) | Não |   | Senha criptografada
perfil | VARCHAR(20) | Não |   | admin, gerente ou usuario (padrão: usuario)
tema | VARCHAR(10) | Não |   | Tema da interface (padrão: claro)
criado_em | DATETIME | Não |   | Data de cadastro


<blockquote>
<p><code>configuracoes</code> não se relaciona com nenhuma tabela, e <code>log_alteracoes.entidade_id</code> não aparece ligado no diagrama porque é uma relação polimórfica (aponta para tabelas diferentes conforme <code>entidade_tipo</code>).</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Estrutura do banco de dados

O WareSys usa um banco **MySQL/MariaDB** chamado `waresys`, rodando localmente no XAMPP. A estrutura foi pensada para acompanhar o **fluxo editorial** da editora: cada livro passa por uma sequência de etapas (como diagramação, revisão, capa e ilustração), e o sistema registra em qual etapa ele está, com quem está (a "mesa") e todo o histórico de idas e vindas.

O banco tem **10 tabelas**, organizadas em três grupos:

- **Cadastros base:** `usuarios`, `papeis`, `pessoas`, `etapas` e `configuracoes`.
- **Entidade central:** `livros`, ligada às pessoas que participam dele por meio de `contribuicoes`.
- **Histórico e controle:** `movimentacoes` (cada passagem do livro por uma etapa), `resgates` (localização de livros perdidos) e `log_alteracoes` (auditoria).

Além das tabelas, o banco tem **3 views** de leitura (`vw_*`) e **1 stored procedure** (`sp_*`), descritas nas seções [[Views](https://github.com/VictorRdaSL/Projeto_Interdisciplinar_26-27/wiki/4-%E2%80%90-Estrutura-do-Banco-de-Dados/_edit#views)](#views) e [[Stored procedures](https://github.com/VictorRdaSL/Projeto_Interdisciplinar_26-27/wiki/4-%E2%80%90-Estrutura-do-Banco-de-Dados/_edit#stored-procedures)](#stored-procedures).

Os scripts ficam na pasta `database/` e devem ser importados **nesta ordem**:

1. `schema.sql`: cria o banco `waresys` e as tabelas;
2. `seed.sql`: dados iniciais (etapas, papéis, configuração e usuário admin);
3. `views.sql`: views de leitura;
4. `procedures.sql`: stored procedures.

Sem `views.sql` ou `procedures.sql`, as telas dão erro de view ou procedure inexistente. Esses dois arquivos podem ser rodados de novo a qualquer momento: as views usam `CREATE OR REPLACE VIEW`, e as procedures são recriadas com `DROP PROCEDURE IF EXISTS`.

### Convenções adotadas

- Nomes de tabelas no plural, em `snake_case` e sem acento.
- Datas em `DATETIME`, sempre preenchidas pelo PHP no fuso `America/Sao_Paulo`.
- Todas as chaves estrangeiras usam `ON UPDATE CASCADE ON DELETE RESTRICT`: nenhum registro referenciado pode ser apagado.
- O histórico de movimentações nunca é apagado nem sobrescrito.

---

## Tabelas

### `usuarios`
Pessoas que acessam o sistema. O `perfil` define o nível de acesso.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador (auto incremento) |
| nome | VARCHAR(120) | Não | | Nome do usuário |
| email | VARCHAR(150) | Não | UK | E-mail de login (único) |
| senha_hash | VARCHAR(255) | Não | | Senha criptografada |
| perfil | VARCHAR(20) | Não | | `admin`, `gerente` ou `usuario` (padrão: `usuario`) |
| tema | VARCHAR(10) | Não | | Tema da interface (padrão: `claro`) |
| criado_em | DATETIME | Não | | Data de cadastro |

### `papeis`
Papel de uma pessoa num livro (Autor, Organizador, Ilustrador...). Não confundir com o `perfil` do usuário.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| nome | VARCHAR(80) | Não | | Nome do papel |
| ativo | TINYINT(1) | Não | | 1 = ativo, 0 = inativo (padrão: 1) |

### `pessoas`
Autores, organizadores, ilustradores e outros participantes. **Não são usuários do sistema.**

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| nome | VARCHAR(120) | Não | | Nome da pessoa |
| email | VARCHAR(150) | Sim | | E-mail de contato |
| telefone | VARCHAR(30) | Sim | | Telefone de contato |
| criado_em | DATETIME | Não | | Data de cadastro |

### `etapas`
Etapas do fluxo editorial, na ordem em que o livro passa por elas.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| nome | VARCHAR(120) | Não | | Nome da etapa |
| ordem | INT | Não | | Posição no fluxo (sem UNIQUE, para permitir reordenar) |
| opcional | TINYINT(1) | Não | | Se a etapa pode ser pulada (padrão: 0) |
| repetivel | TINYINT(1) | Não | | Se a etapa pode ter mais de uma rodada (padrão: 0) |
| rodadas_incluidas | INT | Sim | | Rodadas sem cobrança extra; NULL = sem limite |
| dias_limite | INT | Sim | | Prazo da etapa; NULL = usa o padrão global |
| ativa | TINYINT(1) | Não | | 1 = ativa (padrão: 1) |
| finaliza_livro | TINYINT(1) | Não | | Se concluir esta etapa encerra o livro (padrão: 0) |

### `configuracoes`
Configurações globais no formato chave/valor.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| chave | VARCHAR(80) | Não | PK | Nome da configuração |
| valor | VARCHAR(255) | Não | | Valor da configuração |

### `livros`
Entidade central do sistema.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| titulo | VARCHAR(255) | Não | | Título do livro |
| isbn | VARCHAR(20) | Sim | | ISBN |
| tem_copia | TINYINT(1) | Não | | Se existe cópia do material (padrão: 0) |
| observacoes | TEXT | Sim | | Observações gerais do livro |
| etapa_atual_id | INT | Não | FK → etapas | Etapa em que o livro está |
| responsavel_atual_id | INT | Sim | FK → usuarios | Com quem o livro está (a "mesa") |
| status | VARCHAR(20) | Não | | `em_andamento`, `concluido`, `extraviado` ou `cancelado` |
| criado_em | DATETIME | Não | | Data de cadastro |
| atualizado_em | DATETIME | Não | | Data da última alteração |

### `contribuicoes`
Liga livro, pessoa e papel. A combinação dos três é única.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| livro_id | INT | Não | FK → livros | Livro |
| pessoa_id | INT | Não | FK → pessoas | Pessoa que contribuiu |
| papel_id | INT | Não | FK → papeis | Papel da pessoa no livro |

### `movimentacoes`
Histórico de etapas e mesas de cada livro. Uma movimentação com `data_saida` vazia é a atual (no máximo uma aberta por livro).

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| livro_id | INT | Não | FK → livros | Livro movimentado |
| etapa_id | INT | Não | FK → etapas | Etapa da movimentação |
| responsavel_id | INT | Não | FK → usuarios | Mesa (com quem o livro ficou) |
| registrado_por_id | INT | Não | FK → usuarios | Quem registrou a ação |
| tipo | VARCHAR(30) | Não | | `avanco`, `repeticao`, `retrocesso`, `pulo_opcional`, `troca_responsavel` ou `resgate` |
| rodada | INT | Não | | Número da rodada na etapa (padrão: 1) |
| excedente | TINYINT(1) | Não | | Se passou do limite de rodadas incluídas (padrão: 0) |
| data_entrada | DATETIME | Não | | Quando entrou na etapa |
| data_saida | DATETIME | Sim | | Quando saiu; NULL = movimentação aberta |

### `resgates`
Procedimento para localizar um livro perdido, a partir da última movimentação conhecida.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| livro_id | INT | Não | FK → livros | Livro procurado |
| movimentacao_referencia_id | INT | Não | FK → movimentacoes | Última movimentação conhecida |
| data_abertura | DATETIME | Não | | Início do resgate |
| data_conclusao | DATETIME | Sim | | Fim do resgate |
| local_encontrado | VARCHAR(255) | Sim | | Onde o livro foi encontrado |
| registrado_por_id | INT | Não | FK → usuarios | Quem abriu o resgate |

### `log_alteracoes`
Auditoria das alterações feitas no sistema.

| Coluna | Tipo | Nulo | Chave | Descrição |
|---|---|---|---|---|
| id | INT | Não | PK | Identificador |
| usuario_id | INT | Não | FK → usuarios | Quem fez a alteração |
| acao | VARCHAR(60) | Não | | Ação realizada |
| entidade_tipo | VARCHAR(30) | Não | | `livro`, `pessoa`, `usuario`, `etapa`, `papel` ou `configuracao` |
| entidade_id | INT | Não | | ID do registro alterado (polimórfico, sem FK) |
| valor_anterior | VARCHAR(255) | Sim | | Valor antes da alteração |
| valor_novo | VARCHAR(255) | Sim | | Valor depois da alteração |
| criado_em | DATETIME | Não | | Data da alteração |

---

## Views

As views ficam em `database/views.sql` e são **somente leitura**: nenhuma tela grava dados através delas. Elas existem para que as consultas repetidas em várias telas sejam escritas uma vez só no banco, e para que a senha dos usuários não apareça nas listagens.

### Regras adotadas

- Prefixo `vw_`, nomes em `snake_case`.
- Sem `ORDER BY` dentro da view: quem ordena é a consulta da tela.
- Nenhuma view calcula dias ou prazos. Diferenças de datas são calculadas no PHP (`DateTime::diff`), porque `NOW()`/`DATEDIFF()` do MySQL já causaram divergência de fuso no projeto.
- As views usam `SQL SECURITY DEFINER` (padrão do MySQL). Isso permite, no futuro, criar um usuário de banco com permissão de `SELECT` só nas views, sem acesso direto às tabelas.

### Views simples e complexas

| View | Tipo | Tabelas | Por quê |
|---|---|---|---|
| `vw_usuarios_publico` | Simples | `usuarios` | Uma única tabela, só seleciona colunas, sem junção nem agrupamento |
| `vw_livros_situacao_atual` | Complexa | `livros`, `etapas`, `usuarios`, `movimentacoes` | Junta quatro tabelas com `JOIN` e `LEFT JOIN` e filtra a movimentação aberta |
| `vw_livros_contribuidores` | Complexa | `contribuicoes`, `pessoas`, `papeis` | Junta três tabelas e agrupa (`GROUP BY` + `GROUP_CONCAT`) |

### `vw_usuarios_publico` (simples)
Todos os usuários, **sem a coluna `senha_hash`**. É a forma padrão de ler usuários no sistema.

```sql
CREATE OR REPLACE VIEW vw_usuarios_publico AS
SELECT u.id, u.nome, u.email, u.perfil, u.tema, u.criado_em
FROM usuarios u;
```

**Onde é usada:**

| Arquivo | Para quê |
|---|---|
| `auth_check.php` | Carregar nome, perfil e tema do usuário logado a cada página |
| `configuracoes.php` | Listar usuários, conferir se o e-mail já existe e impedir que o último admin perca o perfil |
| `includes/mesa.php` | Montar a lista de usuários que podem ser mesa e conferir o perfil do escolhido |
| `includes/movimentacoes.php` | Buscar o nome do responsável |
| `sp_trocar_mesa` | Buscar o nome do responsável antigo e do novo para o log |

A tabela `usuarios` só é acessada diretamente no **login** (que precisa conferir `senha_hash`) e nas **gravações** (criar usuário, trocar perfil ou tema).

### `vw_livros_situacao_atual` (complexa)
Uma linha por livro, com a etapa atual, a mesa (responsável) e os dados da movimentação aberta.

```sql
CREATE OR REPLACE VIEW vw_livros_situacao_atual AS
SELECT
    l.id AS livro_id, l.titulo, l.isbn, l.tem_copia, l.status, l.observacoes,
    e.id AS etapa_id, e.nome AS etapa_nome, e.ordem AS etapa_ordem,
    e.rodadas_incluidas, e.dias_limite AS etapa_dias_limite,
    l.responsavel_atual_id AS mesa_id, u.nome AS mesa_nome,
    m.id AS movimentacao_id, m.rodada, m.excedente, m.data_entrada AS etapa_desde
FROM livros l
JOIN etapas e ON e.id = l.etapa_atual_id
LEFT JOIN usuarios u ON u.id = l.responsavel_atual_id
LEFT JOIN movimentacoes m ON m.livro_id = l.id AND m.data_saida IS NULL;
```

| Coluna | Origem | Descrição |
|---|---|---|
| livro_id, titulo, isbn, tem_copia, status, observacoes | `livros` | Dados do livro |
| etapa_id, etapa_nome, etapa_ordem, rodadas_incluidas, etapa_dias_limite | `etapas` | Etapa atual e suas regras |
| mesa_id, mesa_nome | `livros` + `usuarios` | Com quem o livro está |
| movimentacao_id, rodada, excedente, etapa_desde | `movimentacoes` | Movimentação aberta (`data_saida IS NULL`) |

**Observações:**

- O `LEFT JOIN` com `movimentacoes` mantém na view os livros **concluídos ou cancelados**, que não têm movimentação aberta. Para eles, `movimentacao_id`, `rodada`, `excedente` e `etapa_desde` vêm `NULL`. Cada tela filtra o `status` que precisa.
- `etapa_desde` é a data de entrada da movimentação **aberta**. Como uma troca de mesa fecha a movimentação e abre outra, essa data indica desde quando o livro está **com a mesa atual**, e não necessariamente desde quando está na etapa.

**Onde é usada:**

| Arquivo | Para quê |
|---|---|
| `index.php` (painel) | Lista de livros com rodada excedente em aberto |
| `minha_mesa.php` | Livros que estão com o usuário logado |
| `livros.php` | Listagem geral de livros (junto com `vw_livros_contribuidores`) |
| `relatorio_livros.php` | Relatório de livros (junto com `vw_livros_contribuidores`) |
| `includes/alertas.php` | Alertas de livros parados além do prazo da etapa (os dias são calculados no PHP) |

### `vw_livros_contribuidores` (complexa)
Uma linha por livro que tem contribuições, com os nomes das pessoas vinculadas já agrupados em texto.

```sql
CREATE OR REPLACE VIEW vw_livros_contribuidores AS
SELECT
    c.livro_id,
    GROUP_CONCAT(DISTINCT pe.nome ORDER BY pe.nome SEPARATOR ', ') AS pessoas_nomes,
    GROUP_CONCAT(CONCAT(pe.nome, ' (', pa.nome, ')') ORDER BY pe.nome SEPARATOR ', ') AS pessoas_papeis
FROM contribuicoes c
JOIN pessoas pe ON pe.id = c.pessoa_id
JOIN papeis pa ON pa.id = c.papel_id
GROUP BY c.livro_id;
```

| Coluna | Exemplo | Descrição |
|---|---|---|
| livro_id | `12` | Livro |
| pessoas_nomes | `Ana, Beto` | Nomes distintos, em ordem alfabética |
| pessoas_papeis | `Ana (Autor), Beto (Organizador)` | Uma entrada por contribuição, com o papel |

**Observações:**

- Livros **sem contribuições não aparecem** na view. Por isso as telas usam `LEFT JOIN vw_livros_contribuidores`, e nesses casos as colunas vêm `NULL`.
- `GROUP_CONCAT` é uma função exclusiva do MySQL/MariaDB.

**Onde é usada:** `livros.php`, `relatorio_livros.php` e `relatorio_excedentes.php`, sempre com `LEFT JOIN`.

---

## Stored procedures

As procedures ficam em `database/procedures.sql`. Hoje existe uma: `sp_trocar_mesa`.

### Regras adotadas

- Prefixo `sp_`; parâmetros com prefixo `p_`; variáveis internas com prefixo `v_`; tudo em `snake_case`.
- Toda procedure de operação roda numa **transação** (`START TRANSACTION` / `COMMIT`). Em qualquer erro, um `EXIT HANDLER` faz `ROLLBACK` e repassa o erro (`RESIGNAL`), de modo que nada fica gravado pela metade.
- Validações usam `SIGNAL SQLSTATE '45000'` com mensagem em português.
- A data/hora vem do PHP pelo parâmetro `p_agora` (fuso `America/Sao_Paulo`), nunca de `NOW()` do MySQL.
- **Controle de acesso não fica na procedure:** login e perfil continuam sendo checados no PHP.
- Quem chama a procedure **não pode estar dentro de uma transação aberta**, porque o `START TRANSACTION` dela faria `COMMIT` implícito da transação anterior.

### `sp_trocar_mesa`
Passa um livro para outra mesa (outro responsável) **sem mudar de etapa nem de rodada**.

| Parâmetro | Tipo | Descrição |
|---|---|---|
| p_livro_id | INT | Livro que muda de mesa |
| p_novo_responsavel_id | INT | Usuário que passa a ser a mesa |
| p_registrado_por_id | INT | Usuário que fez a ação (vai para `movimentacoes` e `log_alteracoes`) |
| p_agora | DATETIME | Data/hora da ação, calculada no PHP |

**O que ela faz, numa única transação:**

1. Trava a linha do livro com `SELECT ... FOR UPDATE`. Assim, duas trocas simultâneas do mesmo livro são executadas uma depois da outra, e nunca sobram duas movimentações abertas. É isso que garante, na prática, a regra "no máximo uma movimentação aberta por livro".
2. Valida os dados (veja as mensagens abaixo).
3. Fecha a movimentação aberta (`data_saida = p_agora`).
4. Abre uma nova movimentação do tipo `troca_responsavel` **na mesma etapa**, copiando `rodada` e `excedente`. Trocar de mesa nunca abre rodada nova.
5. Atualiza `livros.responsavel_atual_id` e `livros.atualizado_em`.
6. Grava em `log_alteracoes` a ação `movimentacao.trocar_responsavel`, com o nome da mesa antiga em `valor_anterior` e o da nova em `valor_novo`.

**Retorno:** uma linha com `movimentacao_id`, `etapa_id`, `etapa_nome`, `rodada` e `excedente`.

**Tabelas:** grava em `livros`, `movimentacoes` e `log_alteracoes`; lê `etapas` e `vw_usuarios_publico`.

**Mensagens de validação:**

| Situação | Mensagem |
|---|---|
| Livro não existe | `Livro não encontrado.` |
| Livro concluído, cancelado ou extraviado | `Este livro não está em andamento — não é possível movimentá-lo.` |
| Novo responsável não existe | `Usuário responsável inválido.` |
| Livro sem movimentação aberta | `Não há movimentação aberta para este livro.` |

### Como o PHP chama as procedures

Toda chamada passa pela função `chamarProcedure()`, em `includes/procedures.php`:

- Executa `CALL sp_nome(?, ?, ...)` com **prepared statement**.
- Devolve as linhas do primeiro conjunto de resultados e descarta os demais, para evitar o erro *"Commands out of sync"* na consulta seguinte.
- Um erro gerado por `SIGNAL` (código MySQL **1644**) vira `InvalidArgumentException` com a mensagem em português da procedure, e as telas já exibem esse tipo de erro para o usuário. Qualquer outro erro do banco (chave estrangeira, conexão...) continua como `mysqli_sql_exception`.

A `sp_trocar_mesa` é chamada pela função `passarParaOutraMesa()`, em `includes/movimentacoes.php`, que é usada na tela `livro_detalhes.php`:

```php
validarResponsavelMesa($conn, $novoResponsavelId); // regra "Admin não pode ser mesa", feita no PHP
$agora = date('Y-m-d H:i:s');
$linhas = chamarProcedure($conn, 'CALL sp_trocar_mesa(?, ?, ?, ?)', 'iiis',
    [$livroId, $novoResponsavelId, $registradoPorId, $agora]);
```

A procedure só confere se o usuário existe. A regra de que **um admin não pode ser mesa** continua no PHP, antes da chamada. O fluxo é coberto pelo teste `tests/fluxo_completo.php`, inclusive os casos de erro (livro inexistente, responsável inexistente, admin como mesa).

---

## Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    usuarios {
        int id PK
        varchar nome
        varchar email UK
        varchar senha_hash
        varchar perfil
        varchar tema
        datetime criado_em
    }

    papeis {
        int id PK
        varchar nome
        tinyint ativo
    }

    pessoas {
        int id PK
        varchar nome
        varchar email
        varchar telefone
        datetime criado_em
    }

    etapas {
        int id PK
        varchar nome
        int ordem
        tinyint opcional
        tinyint repetivel
        int rodadas_incluidas
        int dias_limite
        tinyint ativa
        tinyint finaliza_livro
    }

    configuracoes {
        varchar chave PK
        varchar valor
    }

    livros {
        int id PK
        varchar titulo
        varchar isbn
        tinyint tem_copia
        text observacoes
        int etapa_atual_id FK
        int responsavel_atual_id FK
        varchar status
        datetime criado_em
        datetime atualizado_em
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

    resgates {
        int id PK
        int livro_id FK
        int movimentacao_referencia_id FK
        datetime data_abertura
        datetime data_conclusao
        varchar local_encontrado
        int registrado_por_id FK
    }

    log_alteracoes {
        int id PK
        int usuario_id FK
        varchar acao
        varchar entidade_tipo
        int entidade_id
        varchar valor_anterior
        varchar valor_novo
        datetime criado_em
    }

    etapas         ||--o{ livros          : "etapa atual"
    usuarios       |o--o{ livros          : "responsável atual"

    livros         ||--o{ contribuicoes   : "tem"
    pessoas        ||--o{ contribuicoes   : "participa"
    papeis         ||--o{ contribuicoes   : "define papel"

    livros         ||--o{ movimentacoes   : "histórico"
    etapas         ||--o{ movimentacoes   : "em"
    usuarios       ||--o{ movimentacoes   : "é responsável"
    usuarios       ||--o{ movimentacoes   : "registrou"

    livros         ||--o{ resgates        : "resgatado em"
    movimentacoes  ||--o{ resgates        : "referência"
    usuarios       ||--o{ resgates        : "registrou"

    usuarios       ||--o{ log_alteracoes  : "fez"
```

### Legenda do diagrama

| Símbolo | Significado |
|---|---|
| PK | Chave primária |
| FK | Chave estrangeira |
| UK | Valor único |
| `\|\|--o{` | Um para muitos (obrigatório) |
| `\|o--o{` | Zero ou um para muitos (opcional) |

> `configuracoes` não se relaciona com nenhuma tabela, e `log_alteracoes.entidade_id` não aparece ligado no diagrama porque é uma relação polimórfica (aponta para tabelas diferentes conforme `entidade_tipo`).