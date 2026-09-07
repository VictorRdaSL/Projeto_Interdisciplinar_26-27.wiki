## 🗃️ Estrutura Atual do Banco de Dados

O banco `sistema_estoque` é composto por 5 tabelas:

```
PRODUTOS                    USUARIOS
    │                           │
   1:N                        1:N ──────────┐
    │                           │            │
ENTRADAS_ESTOQUE ──────────────┘            │
    │                                        │
PRODUTOS ──1:N── SAIDAS_ESTOQUE ────────────┤
                                              │
                              LOG_ALTERACOES ─┘
```

### Produtos
| Campo | Tipo | Chave |
|---|---|---|
| id | INT | PK |
| nome | VARCHAR(120) | |
| codigo | VARCHAR(40) | UNIQUE |
| categoria | VARCHAR(80) | |
| quantidade | INT | |
| estoque_minimo | INT | |
| localizacao | VARCHAR(120) | |
| observacao | TEXT | |
| criado_em | TIMESTAMP | |

### Usuários
| Campo | Tipo | Chave |
|---|---|---|
| id | INT | PK |
| nome | VARCHAR(120) | |
| email | VARCHAR(150) | UNIQUE |
| senha_hash | VARCHAR(255) | |
| role | ENUM('admin','gerente','usuario') | |
| tema | ENUM('claro','escuro') | |
| criado_em | TIMESTAMP | |

### Entradas de Estoque
| Campo | Tipo | Chave |
|---|---|---|
| id | INT | PK |
| produto_id | INT | FK → produtos(id) |
| usuario_id | INT | FK → usuarios(id) |
| quantidade | INT | |
| observacao | VARCHAR(255) | |
| criado_em | TIMESTAMP | |

### Saídas de Estoque
| Campo | Tipo | Chave |
|---|---|---|
| id | INT | PK |
| produto_id | INT | FK → produtos(id) |
| usuario_id | INT | FK → usuarios(id) |
| quantidade | INT | |
| observacao | VARCHAR(255) | |
| criado_em | TIMESTAMP | |

### Log de Alterações
| Campo | Tipo | Chave |
|---|---|---|
| id | INT | PK |
| usuario_id | INT | FK → usuarios(id) |
| acao | VARCHAR(60) | |
| entidade_tipo | VARCHAR(30) | |
| entidade_id | INT | * |
| valor_anterior | VARCHAR(255) | |
| valor_novo | VARCHAR(255) | |
| criado_em | TIMESTAMP | |

\* `entidade_id` referencia `produtos.id` ou `usuarios.id`, dependendo do valor de `entidade_tipo` — não é uma FK de banco (é uma referência polimórfica resolvida na aplicação), por isso a tabela não tem duas colunas de chave estrangeira separadas.

## 📊 Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    PRODUTOS {
        int id PK
        varchar nome
        varchar codigo UK
        varchar categoria
        int quantidade
        int estoque_minimo
        varchar localizacao
        text observacao
        timestamp criado_em
    }
    USUARIOS {
        int id PK
        varchar nome
        varchar email UK
        varchar senha_hash
        enum role
        enum tema
        timestamp criado_em
    }
    ENTRADAS_ESTOQUE {
        int id PK
        int produto_id FK
        int usuario_id FK
        int quantidade
        varchar observacao
        timestamp criado_em
    }
    SAIDAS_ESTOQUE {
        int id PK
        int produto_id FK
        int usuario_id FK
        int quantidade
        varchar observacao
        timestamp criado_em
    }
    LOG_ALTERACOES {
        int id PK
        int usuario_id FK
        varchar acao
        varchar entidade_tipo
        int entidade_id "referência polimórfica"
        varchar valor_anterior
        varchar valor_novo
        timestamp criado_em
    }

    PRODUTOS ||--o{ ENTRADAS_ESTOQUE : "gera"
    USUARIOS ||--o{ ENTRADAS_ESTOQUE : "registra"
    PRODUTOS ||--o{ SAIDAS_ESTOQUE : "gera"
    USUARIOS ||--o{ SAIDAS_ESTOQUE : "registra"
    USUARIOS ||--o{ LOG_ALTERACOES : "realiza"
```


### 📊 Diagrama Entidade-Relacionamento (DER)

O diagrama abaixo apresenta as entidades, seus atributos, relacionamentos e cardinalidades definidos para a estrutura inicial do banco de dados.

![DER do Sistema de Controle de Estoque](https://raw.githubusercontent.com/VictorRdaSL/Projeto_Interdisciplinar_26-27/main/img/der-estoque.png)

---
