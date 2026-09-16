# Estudo de Viabilidade — Sistema de Estoque

## 1. Viabilidade Técnica

O que o projeto exige para existir e rodar, em termos de infraestrutura e tecnologia.

### 1.1 Ambiente de desenvolvimento e hospedagem
Servidor Apache + PHP + MySQL/MariaDB. O XAMPP cobre isso localmente; qualquer hospedagem LAMP/WAMP serve para produção.

### 1.2 Linguagem e runtime
PHP 8.x, usado sem framework, com a extensão `mysqli` nativa para acesso ao banco.

### 1.3 Banco de dados
MySQL/MariaDB, com 6 tabelas relacionadas (produtos, usuários, entradas de estoque, saídas de estoque, log de alterações), usando chaves estrangeiras e transações.

### 1.4 Front-end
HTML5 e CSS3 (CSS próprio, com variáveis e suporte a tema claro/escuro)

### 1.5 Cliente
Navegador atualizado, capaz de suportar `<details>`, CSS custom properties e o atributo `data-theme`.

### 1.6 Controle de versão
Git e GitHub para versionamento e histórico do código.

### 1.7 Dependências externas
Nenhuma API paga ou serviço de terceiros — o projeto é autocontido, o que reduz a barreira de viabilidade técnica.

## 2. Viabilidade Operacional

O conhecimento necessário para desenvolver ou manter este projeto.

### 2.1 Lógica de programação e PHP
Estruturas de controle, funções, sessões (`$_SESSION`), manipulação de formulários via `$_POST`/`$_GET`.

### 2.2 SQL relacional
`JOIN`, subconsultas, agregações (`GROUP BY`/`SUM`), transações (`BEGIN`/`COMMIT`/`ROLLBACK`) e chaves estrangeiras — incluindo cuidado com armadilhas como produto cartesiano em somas agregadas.

### 2.3 Segurança básica de aplicações web
Prepared statements (contra SQL Injection), hash de senha, proteção CSRF e sanitização de saída (contra XSS).

### 2.4 HTML e CSS
Estruturação e estilização de interfaces, incluindo responsividade e suporte a temas.

### 2.5 Modelagem de permissões (RBAC)
Definição de papéis de usuário, regras de acesso por papel e aplicação consistente dessas regras em várias telas do sistema.

### 2.6 Versionamento com Git
Commits organizados, uso de branches e sincronização via push/pull.

### 2.7 Datas e fuso horário
Entendimento de como PHP e MySQL tratam data/hora — necessário inclusive para corrigir problemas reais de fuso horário identificados durante o desenvolvimento.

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
| **SET/2026** | • Levantamento de requisitos<br>• Definição do escopo<br>• Modelagem inicial | — |
| **OUT/2026** | • Banco de dados<br>• Interface<br>• Autenticação<br>• Cadastro de produtos<br>• Movimentação de estoque | — |
| **NOV/2026** | • Finalização do MVP<br>• Testes<br>• Correções | 🚩 **MVP:** `15/11/2026` |
| **DEZ/2026** | • Avaliação do MVP<br>• Correções<br>• Melhorias de interface<br>• Planejamento da versão final | — |
| **JAN/2027** | • Novos módulos<br>• Relatórios<br>• Controle de usuários<br>• Melhorias no banco de dados | — |
| **FEV/2027** | • Regras de negócio<br>• Fluxos de entrada e saída<br>• Alertas<br>• Histórico de movimentações | — |
| **MAR/2027** | • Relatórios avançados<br>• Dashboard<br>• Filtros e pesquisas<br>• Melhorias de segurança | — |
| **ABR/2027** | • Integração dos módulos<br>• Testes completos<br>• Testes de segurança<br>• Correções | — |
| **MAI/2027** | • Testes finais<br>• Homologação<br>• Documentação<br>• Deploy | 🚀 **PRODUTO FINAL:** `31/05/2027` |
---

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>4. Viabilidade Econômica (qual o custo para ser desenvolvido)</h1>
<h2>Estimativa de Custos - Escritório de Desenvolvimento</h2>
<p><strong>Endereço:</strong> Avenida Paulista, 2073 — São Paulo/SP</p>
<h2>Sumário</h2>
<ul>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#41-custos-do-escrit%C3%B3rio">4.1. Custos do Escritório</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#42-investimento-inicial--hardware-e-mobili%C3%A1rio">4.2. Investimento Inicial — Hardware e Mobiliário</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#43-sal%C3%A1rios-dos-programadores">4.3. Salários dos Programadores</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#44-exemplo-de-equipe--5-desenvolvedores">4.4. Exemplo de Equipe — 5 Desenvolvedores</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#45-custo-operacional-total-base">4.5. Custo Operacional Total (base)</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#46-custo-do-primeiro-ano-base">4.6. Custo do Primeiro Ano (base)</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#47-resumo-base">4.7. Resumo (base)</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#48-impostos--estado-de-sp">4.8. Impostos — Estado de SP</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#49-encargos-trabalhistas">4.9. Encargos Trabalhistas</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#410-benef%C3%ADcios-adicionais">4.10. Benefícios Adicionais</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#411-manuten%C3%A7%C3%A3o-de-equipamentos">4.11. Manutenção de Equipamentos</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#412-softwares-e-licen%C3%A7as">4.12. Softwares e Licenças</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#413-servi%C3%A7os-de-contabilidade">4.13. Serviços de Contabilidade</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#414-seguros">4.14. Seguros</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#415-materiais-de-escrit%C3%B3rio">4.15. Materiais de Escritório</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#416-outros-custos-administrativos">4.16. Outros Custos Administrativos</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#417-resumo--novos-custos-anuais">4.17. Resumo — Novos Custos Anuais</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#418-custo-operacional-total-atualizado">4.18. Custo Operacional Total (Atualizado)</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#419-custo-total-do-primeiro-ano-atualizado">4.19. Custo Total do Primeiro Ano (Atualizado)</a></li>
<li><a href="https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#420-resumo-final-atualizado">4.20. Resumo Final (Atualizado)</a></li>
</ul>
<hr>
<h2>4.1. Custos do Escritório</h2>

Item | Custo Mensal | Custo Anual
-- | -- | --
Aluguel + água e luz | R$ 17.700 | R$ 212.400
Internet 1 Gb | R$ 300 | R$ 3.600
Limpeza | R$ 1.000 | R$ 12.000
Higiene pessoal e produtos de limpeza | R$ 100 | R$ 1.200
Café — pó e água | R$ 200 | R$ 2.400
Total | R$ 19.300 | R$ 231.600


<blockquote>
<p><strong>Observação:</strong> os valores dos itens 4.8 a 4.20 são estimativas/suposições elaboradas para fins deste projeto acadêmico, com base em parâmetros usuais de mercado e legislação trabalhista/tributária brasileira.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 4. Viabilidade Econômica (qual o custo para ser desenvolvido)

## Estimativa de Custos - Escritório de Desenvolvimento

**Endereço:** Avenida Paulista, 2073 — São Paulo/SP

## Sumário

- [[4.1. Custos do Escritório](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#41-custos-do-escrit%C3%B3rio)](#41-custos-do-escritório)
- [[4.2. Investimento Inicial — Hardware e Mobiliário](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#42-investimento-inicial--hardware-e-mobili%C3%A1rio)](#42-investimento-inicial--hardware-e-mobiliário)
- [[4.3. Salários dos Programadores](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#43-sal%C3%A1rios-dos-programadores)](#43-salários-dos-programadores)
- [[4.4. Exemplo de Equipe — 5 Desenvolvedores](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#44-exemplo-de-equipe--5-desenvolvedores)](#44-exemplo-de-equipe--5-desenvolvedores)
- [[4.5. Custo Operacional Total (base)](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#45-custo-operacional-total-base)](#45-custo-operacional-total-base)
- [[4.6. Custo do Primeiro Ano (base)](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#46-custo-do-primeiro-ano-base)](#46-custo-do-primeiro-ano-base)
- [[4.7. Resumo (base)](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#47-resumo-base)](#47-resumo-base)
- [[4.8. Impostos — Estado de SP](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#48-impostos--estado-de-sp)](#48-impostos--estado-de-sp)
- [[4.9. Encargos Trabalhistas](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#49-encargos-trabalhistas)](#49-encargos-trabalhistas)
- [[4.10. Benefícios Adicionais](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#410-benef%C3%ADcios-adicionais)](#410-benefícios-adicionais)
- [[4.11. Manutenção de Equipamentos](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#411-manuten%C3%A7%C3%A3o-de-equipamentos)](#411-manutenção-de-equipamentos)
- [[4.12. Softwares e Licenças](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#412-softwares-e-licen%C3%A7as)](#412-softwares-e-licenças)
- [[4.13. Serviços de Contabilidade](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#413-servi%C3%A7os-de-contabilidade)](#413-serviços-de-contabilidade)
- [[4.14. Seguros](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#414-seguros)](#414-seguros)
- [[4.15. Materiais de Escritório](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#415-materiais-de-escrit%C3%B3rio)](#415-materiais-de-escritório)
- [[4.16. Outros Custos Administrativos](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#416-outros-custos-administrativos)](#416-outros-custos-administrativos)
- [[4.17. Resumo — Novos Custos Anuais](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#417-resumo--novos-custos-anuais)](#417-resumo--novos-custos-anuais)
- [[4.18. Custo Operacional Total (Atualizado)](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#418-custo-operacional-total-atualizado)](#418-custo-operacional-total-atualizado)
- [[4.19. Custo Total do Primeiro Ano (Atualizado)](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#419-custo-total-do-primeiro-ano-atualizado)](#419-custo-total-do-primeiro-ano-atualizado)
- [[4.20. Resumo Final (Atualizado)](https://claude.ai/chat/d0d32ecd-cac2-405b-b984-53d995f47d81#420-resumo-final-atualizado)](#420-resumo-final-atualizado)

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

## 4.5. Custo Operacional Total (base)

| Categoria | Mensal | Anual |
|---|---:|---:|
| Escritório e despesas | R$ 19.300 | R$ 231.600 |
| Salários | R$ 32.000 | R$ 384.000 |
| **Custo operacional total** | **R$ 51.300** | **R$ 615.600** |

---

## 4.6. Custo do Primeiro Ano (base)

Além dos custos operacionais, existe o investimento inicial em hardware e mobiliário.

| Categoria | Valor |
|---|---:|
| Custo operacional anual | R$ 615.600 |
| Investimento inicial | R$ 43.100 |
| **Custo total no primeiro ano** | **R$ 658.700** |

---

## 4.7. Resumo (base)

| Descrição | Valor |
|---|---:|
| Investimento inicial | **R$ 43.100** |
| Custo mensal do escritório | **R$ 19.300** |
| Custo mensal com salários | **R$ 32.000** |
| **Custo operacional mensal** | **R$ 51.300** |
| **Custo operacional anual** | **R$ 615.600** |
| **Custo total do primeiro ano** | **R$ 658.700** |

---

## 4.8. Impostos — Estado de SP

Empresas de desenvolvimento de software prestam **serviço**, não vendem mercadoria — por isso não incide ICMS (imposto estadual), e sim ISS (municipal), unificado dentro do Simples Nacional. Assumindo enquadramento no **Simples Nacional – Anexo III** (típico para empresas de TI, já que a folha de pagamento é ≥28% da receita bruta), e considerando um faturamento anual hipotético próximo ao custo operacional (~R$ 700.000, para cobrir os custos e permitir uma margem mínima):

- Faixa: R$ 360.000,01 a R$ 720.000,00 → alíquota 13,5%, parcela a deduzir R$ 17.640
- Cálculo: `(700.000 × 13,5%) − 17.640` = **R$ 76.860,00/ano** (≈ R$ 6.405/mês)

---

## 4.9. Encargos Trabalhistas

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

## 4.10. Benefícios Adicionais

Vale-refeição e transporte já inclusos nos salários. Aqui: plano de saúde, odontológico e seguro de vida.

| Item | Mensal/func. | Total (5 func.) Mensal | Anual |
|---|---:|---:|---:|
| Plano de saúde | R$ 350 | R$ 1.750 | R$ 21.000,00 |
| Plano odontológico | R$ 40 | R$ 200 | R$ 2.400,00 |
| Seguro de vida em grupo | R$ 25 | R$ 125 | R$ 1.500,00 |
| **Total** | | **R$ 2.075** | **R$ 24.900,00** |

---

## 4.11. Manutenção de Equipamentos

| Item | Base | % | Anual |
|---|---:|---:|---:|
| PCs, roteadores, cabos | R$ 24.450 | 10% | R$ 2.445,00 |
| Eletrodomésticos (geladeira, micro-ondas, cafeteira, TV) | R$ 16.150 | 5% | R$ 807,50 |
| **Total** | | | **R$ 3.252,50** |

---

## 4.12. Softwares e Licenças

| Item | Mensal | Anual |
|---|---:|---:|
| Microsoft 365 Business (6 licenças) | R$ 300 | R$ 3.600,00 |
| GitHub Team (5 licenças) | R$ 80 | R$ 960,00 |
| Antivírus corporativo | R$ 50 | R$ 600,00 |
| Servidor/Cloud para testes (AWS/Azure) | R$ 300 | R$ 3.600,00 |
| Ferramenta de gestão de projetos (Jira/Trello) | R$ 250 | R$ 3.000,00 |
| **Total** | **R$ 980** | **R$ 11.760,00** |

---

## 4.13. Serviços de Contabilidade

R$ 600/mês → **R$ 7.200,00/ano**

---

## 4.14. Seguros

Seguro empresarial (incêndio, roubo, responsabilidade civil): R$ 200/mês → **R$ 2.400,00/ano**

---

## 4.15. Materiais de Escritório

Papel, canetas, cartuchos, etc.: R$ 150/mês → **R$ 1.800,00/ano**

---

## 4.16. Outros Custos Administrativos

Correios, taxas bancárias, despesas diversas: R$ 200/mês → **R$ 2.400,00/ano**

---

## 4.17. Resumo — Novos Custos Anuais

| Categoria | Valor Anual |
|---|---:|
| Impostos (SP) | R$ 76.860,00 |
| Encargos trabalhistas | R$ 208.281,60 |
| Benefícios adicionais | R$ 24.900,00 |
| Manutenção de equipamentos | R$ 3.252,50 |
| Softwares e licenças | R$ 11.760,00 |
| Serviços de contabilidade | R$ 7.200,00 |
| Seguros | R$ 2.400,00 |
| Materiais de escritório | R$ 1.800,00 |
| Outros custos administrativos | R$ 2.400,00 |
| **Subtotal novos custos** | **R$ 338.854,10** |

---

## 4.18. Custo Operacional Total (Atualizado)

| Categoria | Anual |
|---|---:|
| Escritório e despesas (item 4.1) | R$ 231.600,00 |
| Salários (item 4.4) | R$ 384.000,00 |
| Novos custos (impostos, encargos etc. — item 4.17) | R$ 338.854,10 |
| **Custo operacional total** | **R$ 954.454,10** |

---

## 4.19. Custo Total do Primeiro Ano (Atualizado)

| Categoria | Valor |
|---|---:|
| Custo operacional anual | R$ 954.454,10 |
| Investimento inicial | R$ 43.100,00 |
| **Custo total no primeiro ano** | **R$ 997.554,10** |

---

## 4.20. Resumo Final (Atualizado)

| Descrição | Valor |
|---|---:|
| Investimento inicial | **R$ 43.100,00** |
| Custo operacional mensal (base) | **R$ 51.300,00** |
| Novos custos mensais (impostos, encargos etc.) | **R$ 28.237,84** |
| **Custo operacional mensal total** | **R$ 79.537,84** |
| **Custo operacional anual total** | **R$ 954.454,10** |
| **Custo total do primeiro ano** | **R$ 997.554,10** |

> **Observação:** os valores dos itens 4.8 a 4.20 são estimativas/suposições elaboradas para fins deste projeto acadêmico, com base em parâmetros usuais de mercado e legislação trabalhista/tributária brasileira.
O exemplo considera uma equipe composta por:

- 3 × Programador Júnior  
- 1 × Programador Pleno  
- 1 × Programador Sênior  
-------------------------  
- 5 × Desenvolvedores