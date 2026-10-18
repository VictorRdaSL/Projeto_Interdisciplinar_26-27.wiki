# Estrutura inicial do banco de dados

O WareSys usa um banco **MySQL/MariaDB** chamado `waresys`, rodando localmente no XAMPP. A estrutura foi pensada para acompanhar o **fluxo editorial** da editora: cada livro passa por uma sequência de etapas (como diagramação, revisão, capa e ilustração), e o sistema registra em qual etapa ele está, com quem está (a "mesa") e todo o histórico de idas e vindas.

O banco tem **10 tabelas**, organizadas em três grupos:

- **Cadastros base:** `usuarios`, `papeis`, `pessoas`, `etapas` e `configuracoes`.
- **Entidade central:** `livros`, ligada às pessoas que participam dele por meio de `contribuicoes`.
- **Histórico e controle:** `movimentacoes` (cada passagem do livro por uma etapa), `resgates` (localização de livros perdidos) e `log_alteracoes` (auditoria).

### Convenções adotadas

- Nomes de tabelas no plural, em `snake_case` e sem acento.
- Motor **InnoDB** e codificação **utf8mb4** (`utf8mb4_unicode_ci`).
- Campos como `status`, `tipo`, `perfil` e `tema` são `VARCHAR` validados no PHP (sem `ENUM`, de propósito, para facilitar mudanças).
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