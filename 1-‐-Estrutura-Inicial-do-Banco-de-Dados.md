<hr><h2>🗃️ Estrutura Inicial do Banco de Dados</h2><p>O modelo inicial do banco de dados é composto por três entidades principais:</p><pre><code class="language-text">CATEGORIA
    │
   1:N
    │
 PRODUTO
    │
   1:N
    │
MOVIMENTAÇÃO
</code></pre><h3>Categoria</h3><ul><li><p><code inline="">id_categoria</code></p></li><li><p><code inline="">nome_categoria</code></p></li></ul><h3>Produto</h3><ul><li><p><code inline="">id_produto</code></p></li><li><p><code inline="">codigo</code></p></li><li><p><code inline="">nome_produto</code></p></li><li><p><code inline="">quantidade</code></p></li><li><p><code inline="">estoque_minimo</code></p></li><li><p><code inline="">localizacao</code></p></li></ul><h3>Movimentação</h3><ul><li><p><code inline="">id_movimentacao</code></p></li><li><p><code inline="">tipo_movimentacao</code></p></li><li><p><code inline="">quantidade</code></p></li><li><p><code inline="">data_movimentacao</code></p></li><li><p><code inline="">observacao</code></p></li></ul><hr>