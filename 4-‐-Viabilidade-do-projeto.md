# Estudo de Viabilidade — Sistema de Estoque

---
## 1. Viabilidade Operacional (qual o conhecimento necessário para desenvolver seu PI)
1. Organização e Gerenciamento do Ciclo de Vida
Conhecimentos necessários para garantir que a construção da aplicação ocorra de forma ordenada e auditável.

Metodologia Ágil Básica (Kanban / Scrum): Organização do desenvolvimento em etapas claras (A Fazer, Em Progresso, Teste, Concluído) usando ferramentas como Trello ou Jira.

Controle de Versão (Git e GitHub): Versionamento do código-fonte PHP, HTML e CSS, garantindo histórico de alterações, backup em nuvem e organização de branchs de desenvolvimento.

2. Design de Interface (UI) e Experiência do Usuário (UX)
Conhecimentos focados na usabilidade prática para quem vai operar o sistema em ambiente de trabalho dinâmico.
Arquitetura de Informação e Wireframing: Esboço prévio das telas (prototipagem de baixa/alta fidelidade no Figma ou papel) para validar o fluxo de navegação antes de codificar.

Design de Interfaces Funcionais (UI/UX Operacional):Hierarquia Visual, Tipografia, Design System

3. Banco de Dados e SQL (Modelagem e Manipulação)
O banco de dados é o coração de qualquer controle de estoque, pois lida com dados transacionais que não podem apresentar divergências de saldo.

-Modelagem Relacional (DER)
-Queries SQL Essenciais:
--Consultas e Filtros: SELECT com WHERE, ORDER BY, LIKE (para busca de produtos).

4. PHP (Lógica de Negócio e Backend)
O PHP atua processando as requisições do usuário, aplicando as regras de negócio e comunicando-se com o banco de dados.
Conexão Segura com Banco de Dados

5. Frontend (HTML5 e CSS3)
A interface deve ser focada em usabilidade e agilidade operacional para quem trabalha no dia a dia do estoque

6.Segurança da Aplicação Web
Em sistemas de controle de dados financeiros e de estoque, a proteção contra manipulações externas é obrigatória.
SQL Injection
Acesso Não Autorizado
Vazamento de Senhas
Cross-Site Scripting (XSS)


## 2. Viabilidade Técnica (o que é necessário para o PI ser realizado)

Para a realização deste Projeto Integrador (PI) e desenvolvimento do Sistema de Gerenciamento de Estoque, serão utilizadas as seguintes tecnologias e recursos técnicos:

- **HTML5** — estrutura das páginas;
- **CSS3** — estilização e responsividade;
- **PHP** — lógica de negócio e processamento no servidor;
- **Banco de dados relacional** — armazenamento das informações;

---

## 3. Viabilidade de Cronograma (qual o tempo entre as atividades para ser realizado)

### 3.1. Visão Geral

O projeto consiste no desenvolvimento de um sistema de gerenciamento de estoque utilizando as tecnologias mencionadas e será dividido em dois grandes entregáveis:

| Entregável | Data prevista | Objetivo |
|---|---|---|
| **MVP** | 15/11/2026 | Disponibilizar uma versão funcional com as principais operações de estoque |
| **Produto Final** | 31/05/2027 | Disponibilizar o sistema completo, testado, documentado e pronto para utilização |

---

```mermaid
graph TD
    subgraph SET2026["SET/2026"]
        A1["Levantamento de requisitos"]
        A2["Definição do escopo"]
        A3["Modelagem inicial"]
    end

    subgraph OUT2026["OUT/2026"]
        B1["Banco de dados"]
        B2["Interface"]
        B3["Autenticação"]
        B4["Cadastro de produtos"]
        B5["Movimentação de estoque"]
    end

    subgraph NOV2026["NOV/2026"]
        C1["Finalização do MVP"]
        C2["Testes"]
        C3["Correções"]
        C4["🚩 MVP (15/11/2026)"]
    end

    subgraph DEZ2026["DEZ/2026"]
        D1["Avaliação do MVP"]
        D2["Correções"]
        D3["Melhorias de interface"]
        D4["Planejamento da versão final"]
    end

    subgraph JAN2027["JAN/2027"]
        E1["Novos módulos"]
        E2["Relatórios"]
        E3["Controle de usuários"]
        E4["Melhorias no banco de dados"]
    end

    subgraph FEV2027["FEV/2027"]
        F1["Regras de negócio"]
        F2["Fluxos de entrada e saída"]
        F3["Alertas"]
        F4["Histórico de movimentações"]
    end

    subgraph MAR2027["MAR/2027"]
        G1["Relatórios avançados"]
        G2["Dashboard"]
        G3["Filtros e pesquisas"]
        G4["Melhorias de segurança"]
    end

    subgraph ABR2027["ABR/2027"]
        H1["Integração dos módulos"]
        H2["Testes completos"]
        H3["Testes de segurança"]
        H4["Correções"]
    end

    subgraph MAI2027["MAI/2027"]
        I1["Testes finais"]
        I2["Homologação"]
        I3["Documentação"]
        I4["Deploy"]
        I5["🚀 PRODUTO FINAL (31/05/2027)"]
    end

    SET2026 --> OUT2026
    OUT2026 --> NOV2026
    NOV2026 --> DEZ2026
    DEZ2026 --> JAN2027
    JAN2027 --> FEV2027
    FEV2027 --> MAR2027
    MAR2027 --> ABR2027
    ABR2027 --> MAI2027
---

## 4. Viabilidade Econômica (qual o custo para ser desenvolvido)

# Estimativa de Custos — Escritório de Desenvolvimento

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

#### Premissa da equipe

O exemplo considera uma equipe composta por:

3 × Programador Júnior  
1 × Programador Pleno  
1 × Programador Sênior  
-------------------------  
5 × Desenvolvedores