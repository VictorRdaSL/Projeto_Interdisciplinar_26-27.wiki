DER — WareSys (Controle Editorial)
Diagrama Entidade-Relacionamento.
```mermaid
erDiagram
    usuarios {
        int id PK
        varchar nome
        varchar email UK
        varchar senha\_hash
        varchar perfil "admin | gerente | usuario"
        varchar tema "claro | escuro"
        datetime criado\_em
    }

    papeis {
        int id PK
        varchar nome
        tinyint ativo
    }

    pessoas {
        int id PK
        varchar nome
        varchar email "NULL"
        varchar telefone "NULL"
        datetime criado\_em
    }

    etapas {
        int id PK
        varchar nome
        int ordem
        tinyint opcional
        tinyint repetivel
        int rodadas\_incluidas "NULL = sem limite"
        int dias\_limite "NULL = padrão global"
        tinyint ativa
        tinyint finaliza\_livro
    }

    configuracoes {
        varchar chave PK
        varchar valor
    }

    livros {
        int id PK
        varchar titulo
        varchar isbn "NULL"
        tinyint tem\_copia
        text observacoes "NULL"
        int etapa\_atual\_id FK
        int responsavel\_atual\_id FK "NULL = sem mesa"
        varchar status "em\_andamento | concluido | extraviado | cancelado"
        datetime criado\_em
        datetime atualizado\_em
    }

    contribuicoes {
        int id PK
        int livro\_id FK "UK (livro, pessoa, papel)"
        int pessoa\_id FK
        int papel\_id FK
    }

    movimentacoes {
        int id PK
        int livro\_id FK
        int etapa\_id FK
        int responsavel\_id FK "mesa"
        int registrado\_por\_id FK "quem fez a ação"
        varchar tipo "avanco | repeticao | retrocesso | pulo\_opcional | troca\_responsavel | resgate"
        int rodada
        tinyint excedente
        datetime data\_entrada
        datetime data\_saida "NULL = aberta"
    }

    resgates {
        int id PK
        int livro\_id FK
        int movimentacao\_referencia\_id FK
        datetime data\_abertura
        datetime data\_conclusao "NULL"
        varchar local\_encontrado "NULL"
        int registrado\_por\_id FK
    }

    log\_alteracoes {
        int id PK
        int usuario\_id FK
        varchar acao
        varchar entidade\_tipo "livro | pessoa | usuario | etapa | papel | configuracao"
        int entidade\_id "polimórfico, sem FK"
        varchar valor\_anterior "NULL"
        varchar valor\_novo "NULL"
        datetime criado\_em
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

    usuarios       ||--o{ log\_alteracoes  : "fez"
```
Observações
`configuracoes` não se relaciona com nenhuma tabela (pares chave/valor globais).
`log\_alteracoes.entidade\_id` é uma relação polimórfica: aponta para tabelas diferentes conforme `entidade\_tipo`, por isso não tem FK nem linha no diagrama.
Todas as FKs usam `ON UPDATE CASCADE ON DELETE RESTRICT`.