markdown_content = """# Análise de Viabilidade do Projeto — Sistema de Estoque

Este documento apresenta o estudo de viabilidade para o desenvolvimento do Sistema de Gerenciamento de Estoque, cobrindo os aspectos operacionais, técnicos, de cronograma e econômicos.

## 1. Viabilidade Operacional
*(Qual o conhecimento necessário para desenvolver o projeto)*

Para que o projeto seja executado com sucesso pela equipe de 5 desenvolvedores, é necessário o domínio das seguintes competências e conhecimentos:

* **Desenvolvimento Front-end:** Conhecimento prático em **HTML5** (estruturação semântica das páginas) e **CSS3** (estilização, layouts e responsividade para diferentes tamanhos de tela).
* **Desenvolvimento Back-end:** Domínio de **PHP**, incluindo lógica de programação, manipulação de formulários, controle de sessões de usuário e boas práticas de segurança (como prevenção contra SQL Injection).
* **Banco de Dados Relacional:** Conhecimento em modelagem de dados, criação de tabelas, relacionamentos (chaves primárias e estrangeiras) e linguagem **SQL** para consultas, inserções, atualizações e exclusões de dados.
* **Regras de Negócio de Estoque:** Compreensão lógica dos fluxos de entrada e saída de produtos, cálculo de saldo, controle de inventário e regras para emissão de alertas.
* **Versionamento e Colaboração:** Proficiência no uso de **Git** e da plataforma **GitHub** para controle de versão do código, permitindo que os 5 desenvolvedores trabalhem simultaneamente no mesmo projeto sem conflitos.
* **Metodologias de Trabalho:** Conhecimento em gestão de tarefas e fluxo de trabalho (como Kanban) para organização das entregas entre os perfis (Júnior, Pleno e Sênior) e cumprimento dos prazos do cronograma.

---

## 2. Viabilidade Técnica
*(O que é necessário para o projeto ser realizado)*

A infraestrutura e as ferramentas tecnológicas necessárias para a construção, testes e implantação do sistema incluem:

* **Hardware e Ambiente Físico:** Computadores com configurações adequadas para desenvolvimento (conforme já garantido na viabilidade econômica: 6 PCs com periféricos) e infraestrutura de rede (roteadores e cabeamento) no escritório.
* **Softwares e Ferramentas de Desenvolvimento (Gratuitos/Open Source):**
  * **IDE/Editor de Código:** Visual Studio Code (VS Code), PHPStorm ou similar.
  * **Ambiente de Servidor Local:** Contêineres Docker, XAMPP ou Laragon para simular o servidor web (Apache/Nginx) e rodar o PHP na máquina de cada desenvolvedor.
  * **Gerenciador de Banco de Dados:** SGBD relacional (como MySQL ou PostgreSQL), gerenciado via ferramentas como DBeaver ou MySQL Workbench.
* **Infraestrutura de Hospedagem (Deploy):** 
  * Servidor em nuvem (como AWS, DigitalOcean, ou Hostinger) com suporte a PHP e banco de dados relacional para hospedar a aplicação nas fases de MVP e Produto Final.
  * Registro de um domínio web para acesso ao sistema.
* **Repositório e Integração:** Repositório estruturado no **GitHub** para hospedar o código-fonte, gerenciar *issues* (tarefas e bugs) e realizar a documentação (neste formato Markdown).

---

## 3. Viabilidade de Cronograma
*(Qual o tempo entre as atividades para ser realizado)*

### Cronograma do Projeto — Sistema de Estoque

#### Visão Geral

O projeto consiste no desenvolvimento de um sistema de gerenciamento de estoque utilizando:
- **HTML5** — estrutura das páginas;
- **CSS3** — estilização e responsividade;
- **PHP** — lógica de negócio e processamento no servidor;
- **Banco de dados relacional** — armazenamento das informações;

O projeto será dividido em dois grandes entregáveis:

| Entregável | Data prevista | Objetivo |
|---|---|---|
| **MVP** | 15/11/2026 | Disponibilizar uma versão funcional com as principais operações de estoque |
| **Produto Final** | 31/05/2027 | Disponibilizar o sistema completo, testado, documentado e pronto para utilização |

#### Cronograma Geral

```text
SET/2026
│
├── Levantamento de requisitos
├── Definição do escopo
└── Modelagem inicial
        │
        ▼
OUT/2026
│
├── Banco de dados
├── Interface
├── Autenticação
├── Cadastro de produtos
└── Movimentação de estoque
        │
        ▼
NOV/2026
│
├── Finalização do MVP
├── Testes
├── Correções
└── MVP ───────────────────────► 15/11/2026
        │
        ▼
DEZ/2026
│
├── Avaliação do MVP
├── Correções
├── Melhorias de interface
└── Planejamento da versão final
        │
        ▼
JAN/2027
│
├── Novos módulos
├── Relatórios
├── Controle de usuários
└── Melhorias no banco de dados
        │
        ▼
FEV/2027
│
├── Regras de negócio
├── Fluxos de entrada e saída
├── Alertas
└── Histórico de movimentações
        │
        ▼
MAR/2027
│
├── Relatórios avançados
├── Dashboard
├── Filtros e pesquisas
└── Melhorias de segurança
        │
        ▼
ABR/2027
│
├── Integração dos módulos
├── Testes completos
├── Testes de segurança
└── Correções
        │
        ▼
MAI/2027
│
├── Testes finais
├── Homologação
├── Documentação
├── Deploy
└── PRODUTO FINAL ──────────────► 31/05/2027