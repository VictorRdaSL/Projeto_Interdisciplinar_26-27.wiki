---

## 🗃️ Estrutura Inicial do Banco de Dados

O modelo inicial do banco de dados é composto por três entidades principais:

```text
CATEGORIA
    │
   1:N
    │
 PRODUTO
    │
   1:N
    │
MOVIMENTAÇÃO
```

### Categoria

* `id_categoria`
* `nome_categoria`

### Produto

* `id_produto`
* `codigo`
* `nome_produto`
* `quantidade`
* `estoque_minimo`
* `localizacao`

### Movimentação

* `id_movimentacao`
* `tipo_movimentacao`
* `quantidade`
* `data_movimentacao`
* `observacao`

### 📊 Diagrama Entidade-Relacionamento (DER)

O diagrama abaixo apresenta as entidades, seus atributos, relacionamentos e cardinalidades definidos para a estrutura inicial do banco de dados.

![DER do Sistema de Controle de Estoque](https://raw.githubusercontent.com/VictorRdaSL/Projeto_Interdisciplinar_26-27/main/img/estoque-home.png)

---
