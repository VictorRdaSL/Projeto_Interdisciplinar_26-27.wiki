<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Estudo de Viabilidade — Controle Editorial</h1>
<h2>1. Viabilidade Técnica</h2>
<p>O que o projeto exige para existir e rodar, e quais competências são necessárias para construí-lo e mantê-lo.</p>
<h3>1.1 Ambiente de desenvolvimento e hospedagem</h3>
<p>Servidor <strong>Apache + PHP + MySQL/MariaDB</strong>. Localmente, o XAMPP fornece essa pilha para desenvolvimento e testes. Em produção, o sistema vai para uma hospedagem compartilhada (Hostinger), seguindo um roteiro próprio de publicação (<code>DEPLOY.md</code>). Esse roteiro prevê:</p>
<ul>
<li>HTTPS obrigatório;</li>
<li>banco com usuário e senha próprios;</li>
<li>arquivo de configuração com as credenciais fora da pasta pública;</li>
<li>rotina de backup.</li>
</ul>
<p>O arquivo <code>.htaccess</code> do sistema redireciona HTTP para HTTPS, envia cabeçalhos de segurança (HSTS, CSP, X-Frame-Options e outros) e bloqueia o acesso pelo navegador às pastas e arquivos sensíveis.</p>
<h3>1.2 Linguagem e runtime</h3>
<p><strong>PHP 8</strong> (exige 8.0 ou superior; testado em 8.0 e 8.3), sem framework, com a extensão nativa <code>mysqli</code> e prepared statements para acesso ao banco. A escolha reduz dependências e mantém o projeto simples de instalar e entender.</p>
<h3>1.3 Banco de dados</h3>
<p><strong>MySQL/MariaDB</strong> (InnoDB, utf8mb4) com 11 tabelas relacionadas:</p>
<ul>
<li>livros;</li>
<li>etapas;</li>
<li>movimentações;</li>
<li>pessoas;</li>
<li>papéis de autoria;</li>
<li>contribuições (vínculo livro–pessoa–papel);</li>
<li>resgates;</li>
<li>usuários;</li>
<li>configurações;</li>
<li>log de alterações;</li>
<li>tentativas de login.</li>
</ul>
<p>O banco usa chaves estrangeiras e transações com travamento de linha (<code>SELECT ... FOR UPDATE</code>) para garantir a integridade dos dados, inclusive quando duas pessoas agem ao mesmo tempo. Também tem 3 views só de leitura e 1 stored procedure (troca de responsável pelo livro).</p>
<h3>1.4 Front-end</h3>
<p><strong>HTML5, CSS3 e JavaScript puro</strong>, sem framework. O design system é próprio, com classes padronizadas, variáveis CSS (custom properties), tema claro/escuro por usuário e layout responsivo, testado de 320 a 1920 px. A fonte (Inter) e os ícones (Lucide) ficam no próprio projeto, sem CDN.</p>
<p>O JavaScript só melhora a interface: modais de confirmação, avisos temporários, menu no celular, filtro de listas durante a digitação e bloqueio de envio duplicado de formulários. Todas as regras e validações continuam no servidor, e o sistema funciona mesmo com o JavaScript desligado.</p>
<h3>1.5 Cliente</h3>
<p>Navegador atualizado, com suporte a CSS custom properties, ao elemento <code>&lt;dialog&gt;</code> e ao atributo <code>data-theme</code>. Não exige instalação nas estações de trabalho.</p>
<h3>1.6 Controle de versão</h3>
<p><strong>Git e GitHub</strong> para versionamento, histórico do código e sincronização entre ambientes. As credenciais e os logs ficam fora do repositório.</p>
<h3>1.7 Dependências externas</h3>
<p>Nenhuma API paga ou serviço de terceiros. O projeto é autocontido: o único custo externo é a hospedagem. A tabela oficial de faixas de ISBN (International ISBN Agency), usada para exibir o ISBN com traços, também é guardada no próprio projeto.</p>
<h3>1.8 Competências necessárias</h3>
<ul>
<li><strong>Lógica de programação e PHP:</strong> estruturas de controle, funções, sessões (<code>$_SESSION</code>, com expiração por inatividade) e manipulação de formulários via <code>$_POST</code> e <code>$_GET</code>, com validação de todos os campos no servidor.</li>
<li><strong>SQL relacional:</strong> <code>JOIN</code>, subconsultas, agregações (<code>GROUP BY</code> e <code>SUM</code>), views, stored procedures, transações (<code>BEGIN</code>, <code>COMMIT</code> e <code>ROLLBACK</code>), travamento de linha e chaves estrangeiras. É preciso atenção a armadilhas como o produto cartesiano em somas agregadas.</li>
<li><strong>Segurança de aplicações web:</strong>
<ul>
<li>prepared statements, contra SQL Injection;</li>
<li>hash de senha com tamanho mínimo;</li>
<li>limite de tentativas de login;</li>
<li>proteção CSRF;</li>
<li>escape de saída, contra XSS;</li>
<li>cookies de sessão seguros;</li>
<li>cabeçalhos HTTP de segurança e HTTPS.</li>
</ul>
</li>
<li><strong>HTML, CSS e JavaScript:</strong> estruturação e estilização de interfaces com design system próprio, responsividade, temas, acessibilidade (foco e leitores de tela) e manipulação segura do DOM.</li>
<li><strong>Modelagem de permissões (RBAC):</strong> papéis (Administrador, Gerente e Usuário), regras de acesso por papel aplicadas no servidor em todas as telas e regras de responsabilidade: cada usuário só movimenta os livros da própria mesa.</li>
<li><strong>Modelagem de processo:</strong> fluxo de etapas configurável, com etapas opcionais, idas e voltas, contagem de rodadas e histórico de movimentações que nunca é apagado.</li>
<li><strong>Datas e fuso horário:</strong> todas as datas são geradas em PHP com fuso fixo (<code>America/Sao_Paulo</code>) e as diferenças de dias são calculadas em PHP, não no MySQL. Isso foi necessário para corrigir um problema real de fuso encontrado durante o desenvolvimento.</li>
<li><strong>Publicação e operação:</strong> configuração de hospedagem compartilhada (banco, PHP, HTTPS) e separação entre os ambientes de desenvolvimento e produção.</li>
</ul>
<h2>2. Viabilidade Operacional</h2>
<p>Se o sistema será adotado e sustentado na rotina real da editora.</p>
<h3>2.1 Usuários e perfis</h3>
<p>O sistema atende cerca de 5 usuários da editora, todos envolvidos na movimentação dos livros. Há três perfis (Administrador, Gerente e Usuário), cada um com permissões próprias, e cada usuário só movimenta os livros da própria mesa. A interface é simples, voltada a pessoas com familiaridade básica com computador, sem exigir conhecimento técnico.</p>
<h3>2.2 Aderência ao processo</h3>
<p>O sistema foi desenhado para refletir o fluxo real da editora: cadastro dos livros e das pessoas envolvidas, passagem pelas etapas de produção, consulta da situação e do responsável por cada livro e rastreabilidade pelo histórico de movimentações.</p>
<p>O fluxo é configurável, com etapas opcionais, como a ilustração, e idas e voltas entre etapas. A diagramação pode ir e voltar até 3 vezes e a revisão até 2 vezes; o que passar disso é cobrado. O limite de rodadas fica na configuração das etapas, para que possa ser ajustado sem reescrever o sistema.</p>
<h3>2.3 Treinamento e adoção</h3>
<p>Hoje a editora controla os livros com papéis, caderno, planilhas, WhatsApp e de cabeça, o que traz risco de resistência à mudança. Como mitigação, prevê-se treinamento curto por perfil de usuário, material de apoio (manual ou guia rápido) e um período de uso acompanhado.</p>
<h3>2.4 Infraestrutura no local</h3>
<p>O sistema fica em uma hospedagem externa (Hostinger), então a editora não precisa manter um servidor próprio nem instalar nada nas estações de trabalho. Basta um computador ou celular com navegador atualizado e acesso à internet, o que também permite o acesso fora da editora. Em contrapartida, o uso depende da conexão com a internet e da disponibilidade da hospedagem.</p>
<h3>2.5 Backup e continuidade</h3>
<p>Backup periódico do banco de dados, armazenado fora do servidor de hospedagem, com procedimento de restauração documentado. Devem estar definidos o responsável e a frequência do backup. O histórico de movimentações nunca é apagado, o que preserva a rastreabilidade dos livros ao longo do tempo.</p>
<h3>2.6 Suporte e manutenção</h3>
<p>Deve estar definido quem corrige falhas, aplica atualizações e faz ajustes após a entrega, e por qual canal a editora solicita suporte. Após a apresentação, o sistema será ajustado e receberá novas funcionalidades conforme o feedback da editora. Como o código é em PHP puro e versionado no GitHub, a manutenção é simples e não depende de licenças.</p>
<h3>2.7 Implantação e migração de dados</h3>
<p>A implantação deve ocorrer sem interromper a produção dos livros:</p>
<ol>
<li>Cadastro dos livros em andamento, com a etapa atual e o responsável de cada um, a partir dos registros usados hoje.</li>
<li>Fase de testes com dados reais.</li>
<li>Período curto de uso paralelo ao método antigo.</li>
<li>Virada definitiva para o sistema.</li>
</ol>
<hr>
<h2>3. Viabilidade de Cronograma</h2>
<h3>3.1 Visão Geral</h3>
<p>O projeto consiste no desenvolvimento de um sistema de gerenciamento de estoque utilizando as tecnologias mencionadas e será dividido em dois grandes entregáveis:</p>

Entregável | Data prevista | Objetivo
-- | -- | --
MVP | 15/11/2026 | Disponibilizar uma versão funcional com as principais operações editoriais
Produto Final | 31/05/2027 | Disponibilizar o sistema completo, testado, documentado e pronto para utilização


<blockquote>
<p><strong>Observação:</strong> os valores dos itens 4.5 a 4.13 são estimativas/suposições elaboradas para fins deste projeto acadêmico, com base em parâmetros usuais de mercado e legislação trabalhista/tributária brasileira.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>