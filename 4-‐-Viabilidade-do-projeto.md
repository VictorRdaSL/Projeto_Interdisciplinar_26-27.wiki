# Estudo de Viabilidade — Sistema de Estoque

---
## 1. Viabilidade Operacional
> **Conhecimento necessário para o desenvolvimento do Projeto Integrador**

---

### 📋 1. Organização e Gerenciamento do Ciclo de Vida
*Garante que a construção da aplicação ocorra de forma ordenada, rastreável e auditável.*

* **Metodologia Ágil (Kanban / Scrum):** Organização das tarefas em etapas claras (*A Fazer*, *Em Progresso*, *Teste*, *Concluído*) utilizando ferramentas como Trello ou Jira.
* **Controle de Versão (Git / GitHub):** Versionamento do código-fonte (PHP, HTML, CSS), mantendo o histórico de alterações, backup em nuvem e gestão de *branches* de desenvolvimento.

---

### 🎨 2. Design de Interface (UI) e Experiência do Usuário (UX)
*Foco na usabilidade prática para operadores do sistema em ambientes de trabalho dinâmicos.*

* **Arquitetura de Informação e Wireframing:** Esboço prévio das telas (prototipagem em papel ou Figma) para validar fluxos de navegação antes do desenvolvimento.
* **UI/UX Operacional:** Aplicação de hierarquia visual, tipografia adequada e padronização através de *Design Systems* funcionais.

---

### 🗄️ 3. Banco de Dados e SQL (Modelagem e Manipulação)
*O núcleo do sistema de estoque, responsável pela integridade das transações e saldo exato dos produtos.*

* **Modelagem Relacional:** Construção e interpretação do Diagrama Entidade-Relacionamento (DER).
* **Queries SQL Essenciais:** 
  * Consultas avançadas e filtros (`SELECT` com `WHERE`, `ORDER BY`, `LIKE` para busca de itens).
  * Operações estruturais de manipulação de dados (`INSERT`, `UPDATE`, `DELETE`).

---

### ⚙️ 4. PHP (Lógica de Negócio e Backend)
*Processamento das requisições do usuário, validação das regras de negócio e comunicação direta com a base de dados.*

* **Conexão Segura:** Implementação via PDO ou MySQLi com tratamento de exceções.
* **Regras de Negócio:** Manipulação de entradas, saídas, cálculo de saldo e validações de estoque mínimo.

---

### 💻 5. Frontend (HTML5 e CSS3)
*Construção de uma interface ágil, intuitiva e focada na eficiência operacional do dia a dia.*

* **Estruturação Semântica:** Uso correto das tags do HTML5.
* **Estilização e Responsividade:** Layouts adaptáveis e limpos para facilitar a navegação em diferentes telas.

---

### 🛡️ 6. Segurança da Aplicação Web
*Mecanismos indispensáveis para proteção contra manipulações indevidas e ataques externos.*

| Ameaça / Conceito | Abordagem de Proteção |
| :--- | :--- |
| **SQL Injection** | Utilização de *Prepared Statements* nas consultas ao banco. |
| **Acesso Não Autorizado** | Controle de sessão (`session_start`) e autenticação de usuários. |
| **Vazamento de Senhas** | Criptografia de senhas (*hashing* seguro com `password_hash`). |
| **Cross-Site Scripting (XSS)** | Sanitização e validação de dados de entrada (`htmlspecialchars`). |

***

## 2. Viabilidade Técnica
> **Tecnologias e recursos necessários para a execução do PI**

Para o desenvolvimento completo do **Sistema de Gerenciamento de Estoque**, serão aplicadas as seguintes ferramentas e linguagens:

- 🧱 **HTML5** — Estruturação semântica das páginas web.
- 🎨 **CSS3** — Estilização, hierarquia visual e design responsivo.
- 🐘 **PHP** — Lógica de negócio, processamento no servidor e integração.
- 🗃️ **Banco de Dados Relacional (MySQL)** — Armazenamento, persistência e integridade dos dados.

---

## 3. Viabilidade de Cronograma (qual o tempo entre as atividades para ser realizado)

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