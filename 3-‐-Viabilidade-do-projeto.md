# Estudo de Viabilidade — Sistema de Estoque

## 1. Viabilidade Técnica

O que o projeto exige para existir e rodar, e quais competências são necessárias para construí-lo e mantê-lo.

### 1.1 Ambiente de desenvolvimento e hospedagem

Servidor Apache + PHP + MySQL/MariaDB. O XAMPP fornece essa pilha localmente e é indicado para desenvolvimento e testes. Em produção, recomenda-se uma hospedagem LAMP ou um servidor configurado com senha no banco, acesso restrito ao phpMyAdmin e rotina de backup.

### 1.2 Linguagem e runtime

PHP 8.x, sem framework, com a extensão mysqli nativa para acesso ao banco. A escolha reduz dependências e mantém o projeto simples de instalar e entender.

### 1.3 Banco de dados

MySQL/MariaDB com 5 tabelas relacionadas (produtos, usuários, entradas de estoque, saídas de estoque e log de alterações), usando chaves estrangeiras e transações para garantir a integridade dos dados.

### 1.4 Front-end

HTML5 e CSS3, com CSS próprio, variáveis (custom properties) e suporte a tema claro/escuro.

### 1.5 Cliente

Navegador atualizado, com suporte a details, CSS custom properties e ao atributo data-theme. Não exige instalação nas estações de trabalho.

### 1.6 Controle de versão

Git e GitHub para versionamento, histórico do código e sincronização entre ambientes.

### 1.7 Dependências externas

Nenhuma API paga ou serviço de terceiros. O projeto é autocontido, o que reduz custos e barreiras técnicas.

### 1.8 Competências necessárias

- Lógica de programação e PHP: estruturas de controle, funções, sessões ($_SESSION) e manipulação de formulários via $_POST e $_GET.
- SQL relacional: JOIN, subconsultas, agregações (GROUP BY e SUM), transações (BEGIN, COMMIT e ROLLBACK) e chaves estrangeiras, com atenção a armadilhas como produto cartesiano em somas agregadas.
- Segurança básica de aplicações web: prepared statements (contra SQL Injection), hash de senha, proteção CSRF e sanitização de saída (contra XSS).
- HTML e CSS: estruturação e estilização de interfaces, incluindo responsividade e temas.
- Modelagem de permissões (RBAC): definição de papéis, regras de acesso por papel e aplicação consistente em todas as telas.
- Datas e fuso horário: tratamento de data/hora em PHP e MySQL, necessário inclusive para corrigir problemas reais de fuso identificados durante o desenvolvimento.

## 2. Viabilidade Operacional

Se o sistema será adotado e sustentado na rotina real da organização.

### 2.1 Usuários e perfis

O sistema atende diferentes perfis (por exemplo, administrador, gerente e operador de estoque), cada um com permissões próprias. A interface é simples, voltada a usuários com familiaridade básica de computador, sem exigir conhecimento técnico.

### 2.2 Aderência ao processo

O sistema foi desenhado para refletir o fluxo real do estoque: cadastro de produtos, registro de entradas e saídas, consulta de saldo e rastreabilidade por log de alterações. Antes da implantação, o fluxo atual da empresa deve ser levantado e validado com quem opera o estoque, para ajustar o sistema ao processo, e não o contrário.

### 2.3 Treinamento e adoção

Se a empresa hoje usa planilhas ou registros manuais, há risco de resistência à mudança. Como mitigação, prevê-se treinamento curto por perfil de usuário, material de apoio (manual ou guia rápido) e um período de uso acompanhado.

### 2.4 Infraestrutura no local

O sistema exige um computador ou servidor que fique ligado durante o expediente, conectado à rede local, com Apache e MySQL configurados. Os demais usuários acessam apenas pelo navegador. Se houver necessidade de acesso remoto, é preciso avaliar hospedagem externa.

### 2.5 Backup e continuidade

Backup periódico do banco de dados (exportação automática ou agendada), armazenado fora da máquina do servidor, com procedimento de restauração documentado. Devem estar definidos o responsável e a frequência do backup.

### 2.6 Suporte e manutenção

Deve estar definido quem corrige falhas, aplica atualizações e faz ajustes após a entrega, e por qual canal a empresa solicita suporte. Como o código é em PHP puro e versionado no GitHub, a manutenção é simples e não depende de licenças.

### 2.7 Implantação e migração de dados

A implantação deve ocorrer sem interromper o estoque: importação dos produtos e saldos atuais (por exemplo, a partir de planilha), fase de testes com dados reais, período curto de uso paralelo ao método antigo e, por fim, a virada definitiva para o sistema.


---

## 3. Viabilidade de Cronograma

### 3.1. Visão Geral

O projeto consiste no desenvolvimento de um sistema de gerenciamento de estoque utilizando as tecnologias mencionadas e será dividido em dois grandes entregáveis:

| Entregável | Data prevista | Objetivo |
|---|---|---|
| **MVP** | 15/11/2026 | Disponibilizar uma versão funcional com as principais operações de estoque |
| **Produto Final** | 31/05/2027 | Disponibilizar o sistema completo, testado, documentado e pronto para utilização |

---
### 3.2. Cronograma Geral

| Período | Atividades / Entregáveis | Marco / Prazo |
| :--- | :--- | :--- |
| **SET/2026** | • Levantamento de requisitos<br>• Definição do escopo<br>• Modelagem inicial | **Feito:** `13/09/2026` |
| **OUT/2026** | • Banco de dados<br>• Interface<br>• Autenticação<br>• Cadastro de produtos<br>• Movimentação de estoque | **Feito:** `19/09/2026` |
| **NOV/2026** | • Ajuste de UI<br>• Finalização do MVP<br>• Testes<br>• Correções | 🚩 **MVP:** `15/11/2026` |
| **DEZ/2026** | • Avaliação do MVP<br>• Correções<br>• Melhorias de interface<br>• Planejamento da versão final | — |
| **JAN/2027** | • Novos módulos<br>• Relatórios<br>• Controle de usuários<br>• Melhorias no banco de dados | — |
| **FEV/2027** | • Regras de negócio<br>• Fluxos de entrada e saída<br>• Alertas<br>• Histórico de movimentações | — |
| **MAR/2027** | • Relatórios avançados<br>• Dashboard<br>• Filtros e pesquisas<br>• Melhorias de segurança | — |
| **ABR/2027** | • Integração dos módulos<br>• Testes completos<br>• Testes de segurança<br>• Correções | — |
| **MAI/2027** | • Testes finais<br>• Homologação<br>• Documentação<br>• Deploy | 🚀 **PRODUTO FINAL:** `31/05/2027` |
---
## 4. Viabilidade Econômica (qual o custo para ser desenvolvido)

## Estimativa de Custos - Escritório de Desenvolvimento

**Endereço:** Avenida Paulista, 2073 — São Paulo/SP

---

## 4.1. Custos do Escritório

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

## 4.2. Investimento Inicial — Hardware e Mobiliário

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

## 4.3. Salários dos Programadores

Os valores abaixo são **por funcionário** e já incluem refeição e transporte.

| Cargo | Salário Mensal | Salário Anual |
|---|---:|---:|
| Programador Júnior | R$ 5.000 | R$ 60.000 |
| Programador Pleno | R$ 7.000 | R$ 84.000 |
| Programador Sênior | R$ 10.000 | R$ 120.000 |

---

## 4.4. Exemplo de Equipe — 5 Desenvolvedores

Considerando:
- 3 Programadores Júnior
- 1 Programador Pleno
- 1 Programador Sênior

**Custo com Salários**

| Cargo | Quantidade | Mensal | Anual |
|---|---:|---:|---:|
| Júnior | 3 | R$ 15.000 | R$ 180.000 |
| Pleno | 1 | R$ 7.000 | R$ 84.000 |
| Sênior | 1 | R$ 10.000 | R$ 120.000 |
| **Total** | **5** | **R$ 32.000** | **R$ 384.000** |

---

## 4.5. Impostos — Estado de SP

Empresas de desenvolvimento de software prestam **serviço**, não vendem mercadoria — por isso não incide ICMS (imposto estadual), e sim ISS (municipal), unificado dentro do Simples Nacional. Assumindo enquadramento no **Simples Nacional – Anexo III** (típico para empresas de TI, já que a folha de pagamento é ≥28% da receita bruta), e considerando um faturamento anual hipotético próximo ao custo operacional (~R$ 700.000, para cobrir os custos e permitir uma margem mínima):

- Faixa: R$ 360.000,01 a R$ 720.000,00 → alíquota 13,5%, parcela a deduzir R$ 17.640
- Cálculo: `(700.000 × 13,5%) − 17.640` = **R$ 76.860,00/ano** (≈ R$ 6.405/mês)

---

## 4.6. Encargos Trabalhistas

Calculado sobre a folha salarial de R$ 384.000/ano.

| Encargo | % | Valor Anual |
|---|---:|---:|
| INSS Patronal | 20% | R$ 76.800,00 |
| FGTS | 8% | R$ 30.720,00 |
| 13º salário | 8,33% | R$ 31.987,20 |
| Férias + 1/3 | 11,11% | R$ 42.662,40 |
| RAT (risco leve — TI) | 1% | R$ 3.840,00 |
| Sistema S (SESI/SENAI/SEBRAE/INCRA) | 5,8% | R$ 22.272,00 |
| **Total** | **~54,24%** | **R$ 208.281,60** |

---

## 4.7. Benefícios Adicionais

Vale-refeição e transporte já inclusos nos salários. Aqui: plano de saúde, odontológico e seguro de vida.

| Item | Mensal/func. | Total (5 func.) Mensal | Anual |
|---|---:|---:|---:|
| Plano de saúde | R$ 350 | R$ 1.750 | R$ 21.000,00 |
| Plano odontológico | R$ 40 | R$ 200 | R$ 2.400,00 |
| Seguro de vida em grupo | R$ 25 | R$ 125 | R$ 1.500,00 |
| **Total** | | **R$ 2.075** | **R$ 24.900,00** |

---

## 4.8. Manutenção de Equipamentos

| Item | Base | % | Anual |
|---|---:|---:|---:|
| PCs, roteadores, cabos | R$ 24.450 | 10% | R$ 2.445,00 |
| Eletrodomésticos (geladeira, micro-ondas, cafeteira, TV) | R$ 16.150 | 5% | R$ 807,50 |
| **Total** | | | **R$ 3.252,50** |

---

## 4.9. Softwares e Licenças

| Item | Mensal | Anual |
|---|---:|---:|
| Microsoft 365 Business (6 licenças) | R$ 300 | R$ 3.600,00 |
| GitHub Team (5 licenças) | R$ 80 | R$ 960,00 |
| Antivírus corporativo | R$ 50 | R$ 600,00 |
| Servidor/Cloud para testes (AWS/Azure) | R$ 300 | R$ 3.600,00 |
| Ferramenta de gestão de projetos (Jira/Trello) | R$ 250 | R$ 3.000,00 |
| **Total** | **R$ 980** | **R$ 11.760,00** |

---

## 4.10. Serviços de Contabilidade

R$ 600/mês → **R$ 7.200,00/ano**

---

## 4.11. Seguros

Seguro empresarial (incêndio, roubo, responsabilidade civil): R$ 200/mês → **R$ 2.400,00/ano**

---

## 4.12. Materiais de Escritório

Papel, canetas, cartuchos, etc.: R$ 150/mês → **R$ 1.800,00/ano**

---

## 4.13. Outros Custos Administrativos

Correios, taxas bancárias, despesas diversas: R$ 200/mês → **R$ 2.400,00/ano**

---

## 4.14. Custo Operacional Total

| Categoria | Mensal | Anual |
|---|---:|---:|
| Escritório e despesas | R$ 19.300,00 | R$ 231.600,00 |
| Salários | R$ 32.000,00 | R$ 384.000,00 |
| Impostos (SP) | R$ 6.405,00 | R$ 76.860,00 |
| Encargos trabalhistas | R$ 17.356,80 | R$ 208.281,60 |
| Benefícios adicionais | R$ 2.075,00 | R$ 24.900,00 |
| Manutenção de equipamentos | R$ 271,04 | R$ 3.252,50 |
| Softwares e licenças | R$ 980,00 | R$ 11.760,00 |
| Serviços de contabilidade | R$ 600,00 | R$ 7.200,00 |
| Seguros | R$ 200,00 | R$ 2.400,00 |
| Materiais de escritório | R$ 150,00 | R$ 1.800,00 |
| Outros custos administrativos | R$ 200,00 | R$ 2.400,00 |
| **Custo operacional total** | **R$ 79.537,84** | **R$ 954.454,10** |

---

## 4.15. Custo Total do Primeiro Ano

Além dos custos operacionais, existe o investimento inicial em hardware e mobiliário.

| Categoria | Valor |
|---|---:|
| Custo operacional anual | R$ 954.454,10 |
| Investimento inicial | R$ 43.100,00 |
| **Custo total no primeiro ano** | **R$ 997.554,10** |

---

## 4.16. Resumo

| Descrição | Valor |
|---|---:|
| Investimento inicial | **R$ 43.100,00** |
| Custo operacional mensal | **R$ 79.537,84** |
| Custo operacional anual | **R$ 954.454,10** |
| **Custo total do primeiro ano** | **R$ 997.554,10** |

> **Observação:** os valores dos itens 4.5 a 4.13 são estimativas/suposições elaboradas para fins deste projeto acadêmico, com base em parâmetros usuais de mercado e legislação trabalhista/tributária brasileira.

