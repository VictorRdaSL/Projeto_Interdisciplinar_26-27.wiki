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
HTML5 e CSS3 (CSS próprio, com variáveis e suporte a tema claro/escuro) e JavaScript vanilla, sem bibliotecas externas de peso.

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

## 4. Viabilidade Econômica (qual o custo para ser desenvolvido)

## Estimativa de Custos - Escritório de Desenvolvimento

**Endereço:** Avenida Paulista, 2073 — São Paulo/SP

---

### 4.1. Custos do Escritório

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

### 4.2. Investimento Inicial — Hardware e Mobiliário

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

### 4.3. Salários dos Programadores

Os valores abaixo são **por funcionário** e já incluem refeição e transporte.

| Cargo | Salário Mensal | Salário Anual |
|---|---:|---:|
| Programador Júnior | R$ 5.000 | R$ 60.000 |
| Programador Pleno | R$ 7.000 | R$ 84.000 |
| Programador Sênior | R$ 10.000 | R$ 120.000 |

---

### 4.4. Exemplo de Equipe — 5 Desenvolvedores

Considerando:
- 3 Programadores Júnior
- 1 Programador Pleno
- 1 Programador Sênior

#### Custo com Salários

| Cargo | Quantidade | Mensal | Anual |
|---|---:|---:|---:|
| Júnior | 3 | R$ 15.000 | R$ 180.000 |
| Pleno | 1 | R$ 7.000 | R$ 84.000 |
| Sênior | 1 | R$ 10.000 | R$ 120.000 |
| **Total** | **5** | **R$ 32.000** | **R$ 384.000** |

---

### 4.5. Custo Operacional Total

| Categoria | Mensal | Anual |
|---|---:|---:|
| Escritório e despesas | R$ 19.300 | R$ 231.600 |
| Salários | R$ 32.000 | R$ 384.000 |
| **Custo operacional total** | **R$ 51.300** | **R$ 615.600** |

---

### 4.6. Custo do Primeiro Ano

Além dos custos operacionais, existe o investimento inicial em hardware e mobiliário.

| Categoria | Valor |
|---|---:|
| Custo operacional anual | R$ 615.600 |
| Investimento inicial | R$ 43.100 |
| **Custo total no primeiro ano** | **R$ 658.700** |

---

### 4.7. Resumo

| Descrição | Valor |
|---|---:|
| Investimento inicial | **R$ 43.100** |
| Custo mensal do escritório | **R$ 19.300** |
| Custo mensal com salários | **R$ 32.000** |
| **Custo operacional mensal** | **R$ 51.300** |
| **Custo operacional anual** | **R$ 615.600** |
| **Custo total do primeiro ano** | **R$ 658.700** |

---

### 4.8. Observações

> **Importante:** este cálculo considera apenas os valores informados inicialmente.

Não estão incluídos:
- Encargos trabalhistas;
- Impostos;
- Benefícios adicionais;
- Manutenção de equipamentos;
- Softwares e licenças;
- Serviços de contabilidade;
- Telefonia;
- Seguros;
- Materiais de escritório;
- Outros custos administrativos.

### Premissa da equipe

O exemplo considera uma equipe composta por:

- 3 × Programador Júnior  
- 1 × Programador Pleno  
- 1 × Programador Sênior  
-------------------------  
- 5 × Desenvolvedores