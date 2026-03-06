# 🛠️ ManexTech Service Desk: IA & Agentic Workflow

## Table of Contents

<details>

   <summary>Contents</summary>

1. [🚀 O Projeto](#-o-projeto)
   1. [🧠 Funcionalidades Atuais (MVP)](#-funcionalidades-atuais-mvp)
1. [🏗️ Evolução Arquitetural: Rumo às Camadas](#-evoluo-arquitetural-rumo-s-camadas)
1. [🛠️ Tecnologias Utilizadas](#-tecnologias-utilizadas)
1. [🛣️ Roadmap de Desenvolvimento](#-roadmap-de-desenvolvimento)
1. [👨‍💻 Autor](#-autor)
1. [🛠️ Como Executar o Projeto](#-como-executar-o-projeto)
   1. [1. Pré-requisitos](#1-pr-requisitos)
   1. [2. Configuração do Ambiente](#2-configurao-do-ambiente)
   1. [3. Instalação de Dependências](#3-instalao-de-dependncias)
   1. [4. Variáveis de Ambiente](#4-variveis-de-ambiente)
   1. [5. Execução](#5-execuo)
1. [📁 Estrutura de Arquivos](#-estrutura-de-arquivos)

</details>

Bem-vindo ao projeto **ManexTech Service Desk**. Este sistema nasceu da necessidade de modernizar o atendimento interno, utilizando o estado da arte em Inteligência Artificial para triagem, resolução automática de dúvidas (RAG) e gestão de chamados.

O projeto está em fase de transição de um script funcional (monolítico) para uma **Arquitetura em Camadas** robusta e escalável, integrando protocolos modernos como o **MCP (Model Context Protocol)**.

---

## 🚀 O Projeto

O objetivo principal é criar um agente inteligente que atua como a primeira linha de suporte da empresa. Ele não apenas responde perguntas, mas toma decisões baseadas em regras de negócio, classifica urgências e interage com ferramentas externas.

### 🧠 Funcionalidades Atuais (MVP)

* **Triagem Inteligente:** Classificação de intenções do usuário (Auto-resolver, Pedir Info ou Abrir Chamado).
* **RAG (Retrieval-Augmented Generation):** Consulta em base de conhecimentos (PDFs) para respostas precisas sobre políticas internas.
* **Workflow de Agentes:** Fluxo de decisão orquestrado via **LangGraph**, garantindo que o agente siga um caminho lógico e previsível.

---

## 🏗️ Evolução Arquitetural: Rumo às Camadas

Atualmente, o projeto reside em um ambiente de experimentação (Notebook). O próximo grande marco é a migração para uma **Arquitetura em Camadas**, separando responsabilidades e facilitando a manutenção:

1. **Camada de Domínio (Domain):** Definição das regras de negócio e entidades (Ex: O que define um "Chamado" ou uma "Urgência").
2. **Camada de Aplicação (Application):** Onde residem os nossos agentes, cadeias do LangChain e a lógica do Grafo.
3. **Camada de Infraestrutura (Infrastructure):** Integração com APIs externas (OpenAI/Google), Banco de Dados Relacional (SQL) e o **MCP Server** para conexão com ferramentas de terceiros.
4. **Camada de Interface (API):** Exposição das funcionalidades via **FastAPI** para consumo por frontends ou outros sistemas.

> **Nota de Evolução:** Estamos implementando o **MCP (Model Context Protocol)** para permitir que a IA "enxergue" e interaja com nosso banco de dados e sistemas de arquivos de forma padronizada e segura.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.10+
* **Orquestração de IA:** LangChain & LangGraph
* **LLMs:** GPT-4o-mini / Gemini 1.5 Flash
* **Banco de Vetores:** FAISS (Evoluindo para ChromaDB)
* **Modelagem de Dados:** Pydantic
* **Ambiente:** Google Colab / VS Code

---

## 🛣️ Roadmap de Desenvolvimento

* [x] Criação do Protótipo de Triagem (JSON Output).
* [x] Implementação de RAG básico com PDFs.
* [x] Orquestração inicial com LangGraph.
* [ ] **(Próximo Passo)** Refatoração para Arquitetura em Camadas.
* [ ] Implementação de Persistência em Banco SQL (PostgreSQL/SQLite).
* [ ] Integração com MCP para ferramentas externas.
* [ ] Criação de API com FastAPI.

---

## 👨‍💻 Autor

**Aldomar Assolin (Manex)**

* Analista e Desenvolvedor de Sistemas em formação.
* Ex-Soldador Técnico, agora soldando linhas de código e arquiteturas de IA.
* 🎸 Rock'n Roll & 🏍️ Viagens de Moto.

## 🛠️ Como Executar o Projeto

Siga os passos abaixo para configurar o ambiente e rodar o agente em sua máquina local.

### 1. Pré-requisitos

* **Python 3.10 ou superior** instalado.
* Uma chave de API da OpenAI (`OPENAI_API_KEY`) ou Google (`GOOGLE_API_KEY`).

### 2. Configuração do Ambiente

No seu terminal (Linux), clone o repositório e acesse a pasta:

```bash
mkdir agentes_ia
cd agentes_ia
git clone https://github.com/usuario/projeto-agentes-ia.git 

```

Crie e ative o ambiente virtual para isolar as dependências:

```bash
python -m venv .venv # ou python3 -m venv .venv
source .venv/bin/activate

```

### 3. Instalação de Dependências

Com o ambiente ativo, instale as bibliotecas necessárias:

```bash
pip install -r requirements.txt

```

### 4. Variáveis de Ambiente

Crie um arquivo chamado `.env` na raiz do projeto e adicione suas credenciais (não envie este arquivo para o GitHub!):

```env
GPT_API_KEY=sua_chave_aqui
# Se usar Gemini:
# GEMINI_API_KEY=sua_chave_aqui

```

### 5. Execução

Para iniciar o sistema de triagem e consulta às políticas:

```bash
python app.py

```

---

## 📁 Estrutura de Arquivos

A organização atual do projeto segue este padrão:

```text
.
├── app.py              # Script principal com a lógica do agente e grafo
├── pdf/                # Base de conhecimento (Políticas internas)
├── requirements.txt    # Bibliotecas necessárias
├── README.md           # Documentação
└── grafo.png           # Visualização do fluxo de decisão (LangGraph)

```
