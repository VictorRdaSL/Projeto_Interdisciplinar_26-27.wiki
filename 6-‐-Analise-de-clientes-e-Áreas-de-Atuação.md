## 1. Cliente Interno (quem usa e decide dentro da editora)

São as pessoas da editora que lidam diretamente com o nosso software e com a nossa equipe.

| | Usuário comum | Gerente | Admin |
| --- | --- | --- | --- |
| **O que gostam no nosso software** | Ver de imediato o que está na sua mesa; ações simples (avançar, repetir, passar de mesa) | Painel de gargalos, livros parados e relatórios de tempo por etapa | Configurar etapas, papéis e prazos sem chamar programador; log de auditoria |
| **Onde gastam (tempo e dinheiro conosco)** | Tempo de adaptação e treinamento | Tempo avaliando se o sistema entrega resultado; é quem influencia a renovação | Tempo configurando o sistema; contato direto com nosso suporte |
| **O que não gostam** | Telas confusas, formulários longos, sistema mais lento que a planilha | Dados pouco confiáveis; relatórios que ainda exigem planilha manual | Depender de nós para qualquer mudança de regra; falta de rastreabilidade |
| **Onde frequentam** | Navegador no posto de trabalho, e-mail e WhatsApp | Reuniões internas, e-mail e WhatsApp | Módulo de Configurações; servidor local (XAMPP) |

**Perfil resumido:** equipe pequena, sem perfil técnico. O principal concorrente do WareSys é o método atual (caderno, planilha e WhatsApp), não outro software.

---

## 2. Cliente Externo (quem está fora do contrato, mas influencia o negócio)

| | Outras editoras (mercado e indicações) | Autores e organizadores da editora | Gráfica e Biblioteca Nacional |
| --- | --- | --- | --- |
| **Relação com nossa empresa** | Clientes em potencial, que podem chegar por indicação | Usuários indiretos: percebem o sistema pela rapidez e clareza das respostas da editora | Parceiros do fluxo da editora; dependem dos dados corretos |
| **O que gostam** | Solução simples, de implantação rápida e sem estoque | Saber a etapa do livro sem precisar insistir | Arquivos e dados corretos, sem retrabalho |
| **O que não gostam** | Sistemas caros, complexos ou genéricos de mais | Livro "sumido" e demora sem explicação | Erro de ISBN, ficha catalográfica ou arquivo |
| **Onde frequentam** | Feiras de livro, eventos do mercado editorial, redes sociais, indicações | E-mail, WhatsApp, redes sociais | E-mail, telefone, canais institucionais |

**Por que importa:** o cliente externo não paga o WareSys, mas é quem prova seu valor. Autor bem informado melhora a imagem da editora, e editora satisfeita nos indica a outras.

---

## 3. Cliente Ativo

Editora que usa o WareSys de forma regular.

| Critério (a validar com o cliente) | Evidência no sistema |
| --- | --- |
| Movimentações registradas com frequência | Livros avançando de etapa toda semana |
| Todos os usuários acessam | Logins dos 5 usuários |
| Livros novos cadastrados | Cadastros acompanham a produção real |
| Sem planilhas paralelas | Poucos livros parados além do prazo (padrão de 15 dias) |

**Tratamento:** acompanhamento mensal, evolução contínua (etapas em paralelo, prazo por etapa) e oferta de módulos adicionais.

---

## 4. Cliente Inativo

Editora que contratou, mas voltou ao método antigo (caderno, planilha e WhatsApp).

### 4.1 Sinais de abandono (o que medir)

| Sinal | Como aparece nos dados |
| --- | --- |
| Queda nas movimentações | Menos registros por semana na tabela `movimentacoes` |
| Usuários sem login | Último acesso antigo (log de auditoria) |
| Livros sem atualização | Movimentações abertas muito acima do prazo |
| Cadastro incompleto | Menos livros cadastrados do que a produção real |

### 4.2 Como verificar com o sistema local (sem acesso remoto)

Como o WareSys roda no computador da editora, só vemos o que o cliente nos mostra. A verificação precisa ser **combinada em contrato** e feita de forma ativa:

| Método | Frequência | Como funciona | Cuidados |
| --- | --- | --- | --- |
| **Relatório "Saúde de uso"** (recomendado) | Mensal | Tela no WareSys (Admin/Gerente) com total de movimentações, último login de cada usuário, livros cadastrados e livros parados. A editora exporta em CSV/PDF e envia por e-mail ou WhatsApp | Contém apenas contagens, sem títulos nem dados de autores |
| **Backup como ponto de verificação** | Trimestral | A editora envia o backup do banco (ou recolhemos em visita) e consultamos `movimentacoes` e o log de auditoria | Contém dados reais; exige cláusula de confidencialidade e LGPD |
| **Envio automático (opcional)** | Semanal | O PHP envia um resumo agregado por e-mail, se houver internet | Só com autorização por escrito, desligável pelo Admin, apenas contagens |
| **Contato humano** | Mensal | Ligação curta com o gerente: "todos estão usando? algum livro está fora do sistema?" | Costuma detectar abandono antes de qualquer métrica |
| **Verificação no suporte** | A cada chamado | Conferir a última movimentação e o último login durante qualquer atendimento | Aproveita um contato já existente |

**Combinação sugerida:** relatório mensal + conversa com o gerente + backup trimestral.

**No contrato:** incluir um item dizendo que a editora concorda em enviar o relatório de uso periodicamente. Sem isso, não temos como saber se o cliente está inativo antes de ele cancelar.

---

## 5. Cliente Satisfeito

**Como reconhecer:**
- Todos os livros estão no sistema, atualizados na hora.
- A editora abandonou as planilhas paralelas.
- Pede novos recursos, o que mostra que vê futuro no WareSys.
- O gerente usa os relatórios para cobrar prazos.
- Raramente precisa de resgate de livro perdido.

**Como aproveitar:** pedir depoimento, estudo de caso e indicação a outras editoras; apresentar novos módulos (como controle de estoque).

---

## 6. Cliente Insatisfeito

| Causa | Resposta da nossa empresa |
| --- | --- |
| Sistema lento ou trabalhoso | Reduzir cliques e simplificar telas |
| Perda de dado ou de livro | Histórico imutável, backups e fluxo de resgate |
| Mudança de regra exige programador | Etapas, papéis e prazos configuráveis pelo Admin |
| Falta de treinamento | Treino por perfil e guia rápido |
| Bug ou suporte lento | Canal único de suporte, com prazo de resposta combinado |
| Relatórios insuficientes | Priorizar novos relatórios a partir do feedback |

---

# Retenção e Recuperação de Clientes

## Retenção (manter a editora conosco)

| Estratégia | Ação |
| --- | --- |
| **Onboarding** | Treinar os 5 usuários por perfil e migrar os livros em andamento |
| **Simplicidade** | Priorizar "Minha mesa" e ações em poucos cliques |
| **Valor para o gerente** | Painel, alerta de livro parado e relatório de gargalos |
| **Autonomia** | Admin configura etapas e papéis sem programador |
| **Confiança** | Backups periódicos, histórico imutável e log de auditoria |
| **Suporte** | Canal único com prazo de resposta combinado |
| **Evolução** | Melhorias pequenas e frequentes |
| **Acompanhamento** | Relatório mensal de "Saúde de uso" e conversa com o gerente |

## Recuperação (editora inativa)

1. **Detectar cedo:** analisar o relatório mensal de uso e o contato com o gerente (seção 4.2).
2. **Contato rápido:** conversar com o gerente da editora.
3. **Diagnóstico:** descobrir a causa (usabilidade, bug, falta de treino ou processo que não cabe).
4. **Correção:** priorizar o ajuste que quebrou a confiança.
5. **Reentrada facilitada:** ajudar a atualizar os livros que ficaram fora do sistema.
6. **Acompanhamento:** revisar o uso após 2 semanas e depois mensalmente.

## Feedback

| Canal | Frequência | Uso |
| --- | --- | --- |
| Conversa com o gerente | Mensal | Verificar se o sistema atende ao fluxo real |
| Formulário curto | A cada nova versão | Medir facilidade de uso |
| Pedidos de melhoria | Contínuo | Registrar como requisitos e priorizar |

Toda sugestão recebe resposta (aceita, adiada ou recusada, com o motivo).

## Sugestões e promoções (a validar com o cliente)

- Treinamento e suporte ampliado no período inicial.
- Condição especial em novos módulos para quem já é cliente.
- Pacote de manutenção com valor fixo mensal.
- Desconto ou benefício por indicação de outra editora.

---

## Resumo

| Cliente | O que espera de nós | Nossa resposta |
| --- | --- | --- |
| Interno | Rapidez e rastreabilidade | Interface simples e relatórios |
| Externo | Transparência e boa indicação | Status claro e casos de sucesso |
| Ativo | Continuar vendo valor | Evolução e acompanhamento |
| Inativo | Motivo para voltar | Relatório de uso, contato mensal e plano de recuperação |
| Satisfeito | Reconhecimento | Indicação e novos módulos |
| Insatisfeito | Problema resolvido | Suporte rápido e correção prioritária |
---

# Área de Atuação

## Microrregião
| Área de Atuação | Definição | Público | Objetivo/ações|
|---|---|---|---|
| **Implementação do PI** | Gestão de processos em etapas com rastreabilidade de responsável.| Editora cliente com cerca de 5 usuários. | Flexibilidade: etapas, papéis e dias limite editáveis pelo Admin. Histórico imutável, resgate e relatório de tempo por etapa servem a qualquer domínio.

## Macrorregião

| Área de Atuação | Público | Objetivo/ações|
|---|---|---|
| **Mais editoras** | Editoras pequenas e independentes da região.| Replicar o modelo atual, realizando as adaptações para cada cliente. |
| **Negócios vizinhos** | Gráficas e estúdios de diagramação.| Utilizar o trabalho em etapas e manter a aprovação do cliente. |
| **Outros setores com processo em etapas** | Agências de design e publicidade, produtoras audiovisuais, assistências técnicas, escritórios com processos e prazos. | Implantação com etapas pré-configuradas por segmento. |


