# Estudo de Viabilidade — Controle Editorial

## 1. Viabilidade Técnica

O que o projeto exige para existir e rodar, e quais competências são necessárias para construí-lo e mantê-lo.

### 1.1 Ambiente de desenvolvimento e hospedagem

Servidor **Apache + PHP + MySQL/MariaDB**. Localmente, o XAMPP fornece essa pilha para desenvolvimento e testes. Em produção, o sistema vai para uma hospedagem compartilhada (Hostinger), seguindo um roteiro próprio de publicação (`DEPLOY.md`). Esse roteiro prevê:

- HTTPS obrigatório;
- banco com usuário e senha próprios;
- arquivo de configuração com as credenciais fora da pasta pública;
- rotina de backup.

O arquivo `.htaccess` do sistema redireciona HTTP para HTTPS, envia cabeçalhos de segurança (HSTS, CSP, X-Frame-Options e outros) e bloqueia o acesso pelo navegador às pastas e arquivos sensíveis.

### 1.2 Linguagem e runtime

**PHP 8** (exige 8.0 ou superior; testado em 8.0 e 8.3), sem framework, com a extensão nativa `mysqli` e prepared statements para acesso ao banco. A escolha reduz dependências e mantém o projeto simples de instalar e entender.

### 1.3 Banco de dados

**MySQL/MariaDB** (InnoDB, utf8mb4) com 11 tabelas relacionadas:

- livros;
- etapas;
- movimentações;
- pessoas;
- papéis de autoria;
- contribuições (vínculo livro–pessoa–papel);
- resgates;
- usuários;
- configurações;
- log de alterações;
- tentativas de login.

O banco usa chaves estrangeiras e transações com travamento de linha (`SELECT ... FOR UPDATE`) para garantir a integridade dos dados, inclusive quando duas pessoas agem ao mesmo tempo. Também tem 3 views só de leitura e 1 stored procedure (troca de responsável pelo livro).

### 1.4 Front-end

**HTML5, CSS3 e JavaScript puro**, sem framework. O design system é próprio, com classes padronizadas, variáveis CSS (custom properties), tema claro/escuro por usuário e layout responsivo, testado de 320 a 1920 px. A fonte (Inter) e os ícones (Lucide) ficam no próprio projeto, sem CDN.

O JavaScript só melhora a interface: modais de confirmação, avisos temporários, menu no celular, filtro de listas durante a digitação e bloqueio de envio duplicado de formulários. Todas as regras e validações continuam no servidor, e o sistema funciona mesmo com o JavaScript desligado.

### 1.5 Cliente

Navegador atualizado, com suporte a CSS custom properties, ao elemento `<dialog>` e ao atributo `data-theme`. Não exige instalação nas estações de trabalho.

### 1.6 Controle de versão

**Git e GitHub** para versionamento, histórico do código e sincronização entre ambientes. As credenciais e os logs ficam fora do repositório.

### 1.7 Dependências externas

Nenhuma API paga ou serviço de terceiros. O projeto é autocontido: o único custo externo é a hospedagem. A tabela oficial de faixas de ISBN (International ISBN Agency), usada para exibir o ISBN com traços, também é guardada no próprio projeto.

### 1.8 Competências necessárias

- **Lógica de programação e PHP:** estruturas de controle, funções, sessões (`$_SESSION`, com expiração por inatividade) e manipulação de formulários via `$_POST` e `$_GET`, com validação de todos os campos no servidor.
- **SQL relacional:** `JOIN`, subconsultas, agregações (`GROUP BY` e `SUM`), views, stored procedures, transações (`BEGIN`, `COMMIT` e `ROLLBACK`), travamento de linha e chaves estrangeiras. É preciso atenção a armadilhas como o produto cartesiano em somas agregadas.
- **Segurança de aplicações web:**
  - prepared statements, contra SQL Injection;
  - hash de senha com tamanho mínimo;
  - limite de tentativas de login;
  - proteção CSRF;
  - escape de saída, contra XSS;
  - cookies de sessão seguros;
  - cabeçalhos HTTP de segurança e HTTPS.
- **HTML, CSS e JavaScript:** estruturação e estilização de interfaces com design system próprio, responsividade, temas, acessibilidade (foco e leitores de tela) e manipulação segura do DOM.
- **Modelagem de permissões (RBAC):** papéis (Administrador, Gerente e Usuário), regras de acesso por papel aplicadas no servidor em todas as telas e regras de responsabilidade: cada usuário só movimenta os livros da própria mesa.
- **Modelagem de processo:** fluxo de etapas configurável, com etapas opcionais, idas e voltas, contagem de rodadas e histórico de movimentações que nunca é apagado.
- **Datas e fuso horário:** todas as datas são geradas em PHP com fuso fixo (`America/Sao_Paulo`) e as diferenças de dias são calculadas em PHP, não no MySQL. Isso foi necessário para corrigir um problema real de fuso encontrado durante o desenvolvimento.
- **Publicação e operação:** configuração de hospedagem compartilhada (banco, PHP, HTTPS) e separação entre os ambientes de desenvolvimento e produção.

## 2. Viabilidade Operacional

Se o sistema será adotado e sustentado na rotina real da editora.

### 2.1 Usuários e perfis

O sistema atende cerca de 5 usuários da editora, todos envolvidos na movimentação dos livros. Há três perfis (Administrador, Gerente e Usuário), cada um com permissões próprias, e cada usuário só movimenta os livros da própria mesa. A interface é simples, voltada a pessoas com familiaridade básica com computador, sem exigir conhecimento técnico.

### 2.2 Aderência ao processo

O sistema foi desenhado para refletir o fluxo real da editora: cadastro dos livros e das pessoas envolvidas, passagem pelas etapas de produção, consulta da situação e do responsável por cada livro e rastreabilidade pelo histórico de movimentações.

O fluxo é configurável, com etapas opcionais, como a ilustração, e idas e voltas entre etapas. A diagramação pode ir e voltar até 3 vezes e a revisão até 2 vezes; o que passar disso é cobrado. O limite de rodadas fica na configuração das etapas, para que possa ser ajustado sem reescrever o sistema.

### 2.3 Treinamento e adoção

Hoje a editora controla os livros com papéis, caderno, planilhas, WhatsApp e de cabeça, o que traz risco de resistência à mudança. Como mitigação, prevê-se treinamento curto por perfil de usuário, material de apoio (manual ou guia rápido) e um período de uso acompanhado.

### 2.4 Infraestrutura no local

O sistema fica em uma hospedagem externa (Hostinger), então a editora não precisa manter um servidor próprio nem instalar nada nas estações de trabalho. Basta um computador ou celular com navegador atualizado e acesso à internet, o que também permite o acesso fora da editora. Em contrapartida, o uso depende da conexão com a internet e da disponibilidade da hospedagem.

### 2.5 Backup e continuidade

Backup periódico do banco de dados, armazenado fora do servidor de hospedagem, com procedimento de restauração documentado. Devem estar definidos o responsável e a frequência do backup. O histórico de movimentações nunca é apagado, o que preserva a rastreabilidade dos livros ao longo do tempo.

### 2.6 Suporte e manutenção

Deve estar definido quem corrige falhas, aplica atualizações e faz ajustes após a entrega, e por qual canal a editora solicita suporte. Após a apresentação, o sistema será ajustado e receberá novas funcionalidades conforme o feedback da editora. Como o código é em PHP puro e versionado no GitHub, a manutenção é simples e não depende de licenças.

### 2.7 Implantação e migração de dados

A implantação deve ocorrer sem interromper a produção dos livros:

1. Cadastro dos livros em andamento, com a etapa atual e o responsável de cada um, a partir dos registros usados hoje.
2. Fase de testes com dados reais.
3. Período curto de uso paralelo ao método antigo.
4. Virada definitiva para o sistema.

---

## 3. Viabilidade de Cronograma

### 3.1 Visão Geral

O projeto consiste no desenvolvimento de um sistema de gerenciamento de estoque utilizando as tecnologias mencionadas e será dividido em dois grandes entregáveis:

| Entregável | Data prevista | Objetivo |
|---|---|---|
| **MVP** | 15/11/2026 | Disponibilizar uma versão funcional com as principais operações editoriais |
| **Produto Final** | 31/05/2027 | Disponibilizar o sistema completo, testado, documentado e pronto para utilização |

---
### 3.2 Cronograma Geral

| Período | Atividades / Entregáveis | Marco / Prazo |
| :--- | :--- | :--- |
| **SET/2026** | • Levantamento de requisitos<br>• Definição do escopo<br>• Modelagem inicial | **Feito:** `13/09/2026` |
| **OUT/2026** | • Banco de dados<br>• Interface<br>• Histórico de movimentações<br>• Cadastro de livros<br>• Fluxos de movimentações | Até `30/10/2026` |
| **NOV/2026** | • Ajuste de UI<br>• Finalização do MVP<br>• Testes<br>• Correções | 🚩 **MVP:** `15/11/2026` |
| **DEZ/2026** | • Avaliação do MVP<br>• Correções<br>• Melhorias de interface<br>• Planejamento da versão final | — |
| **JAN/2027** | • Novos módulos<br>• Relatórios<br>• Controle de usuários<br>• Melhorias no banco de dados | — |
| **FEV/2027** | • Regras de negócio<br>• Alertas<br>• Ajustes | — |
| **MAR/2027** | • Relatórios avançados<br>• Dashboard<br>• Filtros e pesquisas<br>• Melhorias de segurança | — |
| **ABR/2027** | • Integração dos módulos<br>• Testes completos<br>• Testes de segurança<br>• Correções | — |
| **MAI/2027** | • Testes finais<br>• Homologação<br>• Documentação<br>• Deploy | 🚀 **PRODUTO FINAL:** `31/05/2027` |
---
## 4. Viabilidade Econômica (qual o custo para ser desenvolvido)

## Estimativa de Custos - Escritório de Desenvolvimento

**Endereço:** Avenida Paulista, 2073 — São Paulo/SP

---

## 4.1 Custos do Escritório

| Item | Custo Mensal | Custo Anual |
|---|---:|---:|
| Aluguel + água e luz | R$ 17.700 | R$ 212.400 |
| Internet 1 Gb | R$ 300 | R$ 3.600 |
| Limpeza | R$ 1.000 | R$ 12.000 |
| Higiene pessoal e produtos de limpeza | R$ 100 | R$ 1.200 |
| Café — pó e água | R$ 200 | R$ 2.400 |
| **Total** | **R$ 19.300** | **R$ 231.600** |

> **Observação:** o valor informado de R$ 17.700/mês corresponde a R$ 212.400/ano.

---

## 4.2 Investimento Inicial — Hardware e Mobiliário

| Item | Quantidade | Custo |
|---|---:|---:|
| PC + periféricos para desenvolvimento | 6 | R$ 24.000 |
| Roteadores | 2 | R$ 300 |
| Cabos de rede | - | R$ 150 |
| Geladeira | 1 | R$ 1.500 |
| Micro-ondas | 1 | R$ 500 |
| Cafeteira | 1 | R$ 150 |
| TV | 1 | R$ 14.000 |
| Sofá para sala de descanso | 1 | R$ 1.300 |
| Kit com 6 cadeiras de escritório | 1 | R$ 1.200 |
| **Total do investimento inicial** | | **R$ 43.100** |

---

## 4.3 Remuneração dos Sócios (Pró-labore)

A equipe é formada pelos **4 integrantes do projeto**, que atuam como **sócios** da empresa. Em vez de salário CLT, cada sócio recebe **pró-labore**.

| Item | Valor Mensal | Valor Anual |
|---|---:|---:|
| Pró-labore por sócio | R$ 2.500 | R$ 30.000 |

> Os 6 PCs, as 6 cadeiras e as 6 licenças do Microsoft 365 da seção 4.2/4.9 cobrem os 4 sócios e deixam equipamentos de **reserva** (substituição ou eventual contratação).

---

## 4.4 Equipe — 4 Sócios

**Custo com Pró-labore**

| Função | Quantidade | Mensal | Anual |
|---|---:|---:|---:|
| Sócio (pró-labore) | 4 | R$ 10.000 | R$ 120.000 |
| **Total** | **4** | **R$ 10.000** | **R$ 120.000** |

---

## 4.5 Impostos — Estado de SP

Empresas de desenvolvimento de software prestam **serviço**, não vendem mercadoria — por isso não incide ICMS (imposto estadual), e sim ISS (municipal), unificado dentro do Simples Nacional.

Considerando um faturamento anual hipotético próximo ao custo operacional (**~R$ 550.000**, para cobrir os custos e permitir uma margem mínima), a empresa fica no **Simples Nacional – Anexo V**. O Anexo III só se aplica quando a folha de pagamento (incluindo pró-labore) é ≥ 28% da receita bruta (Fator R); aqui a folha é de R$ 120.000 ÷ R$ 550.000 ≈ **21,8%**, abaixo do limite.

- Faixa: R$ 360.000,01 a R$ 720.000,00 → alíquota 19,5%, parcela a deduzir R$ 9.900
- Cálculo: `(550.000 × 19,5%) − 9.900` = **R$ 97.350,00/ano** (≈ R$ 8.112,50/mês)

---

## 4.6 Encargos Trabalhistas

Como a remuneração é feita por **pró-labore** (sócios, não funcionários CLT), não há FGTS, 13º salário, férias + 1/3, RAT nem Sistema S. No Simples Nacional (Anexo V), a contribuição patronal ao INSS (CPP) já está incluída na guia única do Simples (DAS), calculada na seção 4.5.

| Encargo | Valor Anual |
|---|---:|
| Encargos pagos pela empresa sobre o pró-labore | R$ 0,00 |

> O INSS de 11% sobre o pró-labore (R$ 275/mês por sócio) é **descontado do próprio sócio**, e não é um custo adicional da empresa.

---

## 4.7 Benefícios Adicionais

Plano de saúde, odontológico e seguro de vida para os 4 sócios.

| Item | Mensal/sócio | Total (4 sócios) Mensal | Anual |
|---|---:|---:|---:|
| Plano de saúde | R$ 350 | R$ 1.400 | R$ 16.800,00 |
| Plano odontológico | R$ 40 | R$ 160 | R$ 1.920,00 |
| Seguro de vida em grupo | R$ 25 | R$ 100 | R$ 1.200,00 |
| **Total** | | **R$ 1.660** | **R$ 19.920,00** |

---

## 4.8 Manutenção de Equipamentos

| Item | Base | % | Anual |
|---|---:|---:|---:|
| PCs, roteadores, cabos | R$ 24.450 | 10% | R$ 2.445,00 |
| Eletrodomésticos (geladeira, micro-ondas, cafeteira, TV) | R$ 16.150 | 5% | R$ 807,50 |
| **Total** | | | **R$ 3.252,50** |

---

## 4.9 Softwares e Licenças

| Item | Mensal | Anual |
|---|---:|---:|
| Microsoft 365 Business (6 licenças) | R$ 300 | R$ 3.600,00 |
| GitHub Team (5 licenças) | R$ 80 | R$ 960,00 |
| Antivírus corporativo | R$ 50 | R$ 600,00 |
| Servidor/Cloud para testes (AWS/Azure) | R$ 300 | R$ 3.600,00 |
| Ferramenta de gestão de projetos (Jira/Trello) | R$ 250 | R$ 3.000,00 |
| **Total** | **R$ 980** | **R$ 11.760,00** |

---

## 4.10 Serviços de Contabilidade

R$ 600/mês → **R$ 7.200,00/ano**

---

## 4.11 Seguros

Seguro empresarial (incêndio, roubo, responsabilidade civil): R$ 200/mês → **R$ 2.400,00/ano**

---

## 4.12 Materiais de Escritório

Papel, canetas, cartuchos, etc.: R$ 150/mês → **R$ 1.800,00/ano**

---

## 4.13 Outros Custos Administrativos

Correios, taxas bancárias, despesas diversas: R$ 200/mês → **R$ 2.400,00/ano**

---

## 4.14 Custo Operacional Total

| Categoria | Mensal | Anual |
|---|---:|---:|
| Escritório e despesas | R$ 19.300,00 | R$ 231.600,00 |
| Pró-labore dos sócios | R$ 10.000,00 | R$ 120.000,00 |
| Impostos (SP) | R$ 8.112,50 | R$ 97.350,00 |
| Encargos trabalhistas | R$ 0,00 | R$ 0,00 |
| Benefícios adicionais | R$ 1.660,00 | R$ 19.920,00 |
| Manutenção de equipamentos | R$ 271,04 | R$ 3.252,50 |
| Softwares e licenças | R$ 980,00 | R$ 11.760,00 |
| Serviços de contabilidade | R$ 600,00 | R$ 7.200,00 |
| Seguros | R$ 200,00 | R$ 2.400,00 |
| Materiais de escritório | R$ 150,00 | R$ 1.800,00 |
| Outros custos administrativos | R$ 200,00 | R$ 2.400,00 |
| **Custo operacional total** | **R$ 41.473,54** | **R$ 497.682,50** |

---

## 4.15 Custo Total do Primeiro Ano

Além dos custos operacionais, existe o investimento inicial em hardware e mobiliário.

| Categoria | Valor |
|---|---:|
| Custo operacional anual | R$ 497.682,50 |
| Investimento inicial | R$ 43.100,00 |
| **Custo total no primeiro ano** | **R$ 540.782,50** |

---

## 4.16 Resumo

| Descrição | Valor |
|---|---:|
| Investimento inicial | **R$ 43.100,00** |
| Custo operacional mensal | **R$ 41.473,54** |
| Custo operacional anual | **R$ 497.682,50** |
| **Custo total do primeiro ano** | **R$ 540.782,50** |

> **Observação:** os valores dos itens 4.5 a 4.13 são estimativas/suposições elaboradas para fins deste projeto acadêmico, com base em parâmetros usuais de mercado e legislação trabalhista/tributária brasileira.

