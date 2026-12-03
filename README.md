# 💰 FINNIE AI — AI-Powered Personal Finance Assistant

FINNIE AI is a conversational personal-finance assistant built with Python, LangChain, OpenAI, and Streamlit. It uses a keyword-based router to direct finance-related questions to six specialized agents and stores conversations in PostgreSQL.

## 🚀 AWS EC2 Deployment

**AWS-hosted application:** [Open FINNIE AI on AWS EC2](http://ec2-16-178-155-114.ap-southeast-2.compute.amazonaws.com:8501)

> **Access note:** The EC2 security group is currently configured to allow Streamlit access only from approved IP addresses. The link may not open for other visitors until their IP is allowlisted. The application also requires the EC2 instance to be running and a valid OpenAI API key to be configured on the server. This is an EC2 deployment endpoint, not yet a public, unrestricted demo.

The application is deployed on an Ubuntu AWS EC2 instance with Python 3.12, a virtual environment, PostgreSQL 16, and Streamlit. The deployed source code is on the `render-deploy` branch.

## ✨ Features

- **Finance Q&A Agent:** Answers general finance-related questions using OpenAI GPT-4o-mini and can use earlier messages from the current conversation.
- **Portfolio Analysis Agent:** Handles portfolio and investment-related questions using information supplied in the prompt.
- **Market Analysis Agent:** Provides market insights and can retrieve stock prices through yFinance.
- **Financial Goal Agent:** Helps users explore savings goals and financial planning.
- **Tax Agent:** Explains tax-related topics in beginner-friendly language.
- **Financial News Agent:** Responds to financial-news prompts; it does not currently fetch or verify live news articles.
- **Finance Query Guardrail:** Restricts the main chat to finance-related queries.
- **Chat History:** Persists conversations, messages, and query logs in PostgreSQL.
- **Risk Profile Form:** Collects age, monthly income, and risk appetite through the Streamlit interface and sends a generated prompt through the existing router.
- **Response Evaluation:** Displays BLEU, ROUGE-L, and LLM-judge results.
- **Separate RAG Utility:** Includes a ChromaDB-based document retrieval pipeline.

## 🏗️ Architecture

The current main chat flow uses a finance-query guardrail followed by keyword-based routing to one of six agents.

```text
                    User Query
                        |
                        v
                Streamlit Interface
                        |
                        v
                Finance Guardrail
                        |
                        v
                   Query Router
                        |
       +----------------+----------------+
       |        |        |       |       |
       v        v        v       v       v
    Finance  Portfolio  Market  Goal    Tax    News
     Agent    Agent     Agent  Agent  Agent   Agent
       |        |        |       |      |      |
       +--------+--------+-------+------+------+
                        |
                        v
                 OpenAI GPT-4o-mini
                        |
                        v
                   AI Response

           PostgreSQL stores chats, messages,
                    and query logs
```

The router uses keyword rules. It is a rule-based routing implementation, not an autonomous LangGraph workflow.

### Separate RAG component

The repository contains a standalone RAG pipeline at `rag/rag_pipeline.py`. It loads `data/finance.txt`, splits the text into chunks, creates OpenAI embeddings, stores them in ChromaDB, retrieves similar chunks, and asks an LLM to answer using the retrieved context.

**Integration status:** The RAG utility is not currently called by the main Streamlit chat-routing flow. It should be considered a separate project component, not a retrieval service used by every chatbot query.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| LLM | OpenAI GPT-4o-mini |
| LLM framework | LangChain, langchain-openai |
| User interface | Streamlit |
| Database | PostgreSQL, psycopg2 |
| Vector store / RAG utility | ChromaDB, OpenAI embeddings |
| Market data | yFinance |
| Evaluation | NLTK BLEU, ROUGE-L, LLM-based judge |
| Deployment | Ubuntu, AWS EC2 |

## 📁 Project Structure

```text
ai-finance-assistant/
├── agents/          # Six specialized finance agents
├── api/             # External data helpers, including stock lookup
├── assets/          # Application assets
├── data/            # Finance text used by the RAG utility
├── evaluation/      # BLEU, ROUGE-L, and LLM-judge evaluation
├── memory/          # Memory-related components
├── rag/             # Standalone ChromaDB RAG pipeline
├── ui/              # Streamlit application
├── utils/           # Shared utilities
├── workflow/        # Finance query validation and routing
├── database.py      # PostgreSQL connection and persistence
├── main.py          # Project entry point / supporting script
└── requirements.txt # Python dependencies
```

## ⚙️ Run Locally

The deployed version is on the `render-deploy` branch. To work with the same source code:

### 1. Clone the deployment branch

```bash
git clone --branch render-deploy --single-branch https://github.com/Shehnaaz218/ai-finance-assistant.git
cd ai-finance-assistant
```

### 2. Create and activate a virtual environment

**Ubuntu / macOS**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows PowerShell**
```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=postgresql://finnie_user:your_database_password@localhost:5432/finnie_ai
```

Replace the placeholders with your own credentials. Do not commit `.env` or expose API keys and database passwords. The repository's `.gitignore` excludes environment files. If your database password contains reserved URL characters (such as `@`, `/`, or `#`), URL-encode them in the connection string.

### 5. Create the PostgreSQL database

Create a PostgreSQL role and database. For example, from the PostgreSQL prompt:

```sql
CREATE USER finnie_user WITH PASSWORD 'replace_with_a_strong_password';
CREATE DATABASE finnie_ai OWNER finnie_user;
```

Ensure the `DATABASE_URL` in `.env` matches the database credentials.

### 6. Initialize the database tables

```bash
python -c "from dotenv import load_dotenv; load_dotenv(); from database import initialize_database; initialize_database(); print('Database initialized')"
```

The application creates the `chats`, `messages`, and `query_logs` tables if they do not already exist.

### 7. Start Streamlit

```bash
streamlit run ui/app.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`.

## ☁️ AWS EC2 Deployment Guide

The current AWS deployment uses an Ubuntu EC2 instance. These are the main setup steps used for the deployment.

### 1. Prepare the EC2 instance

Launch an Ubuntu EC2 instance, configure SSH access, and connect to it using your downloaded key pair. Do not share or commit the private key file.

### 2. Install system dependencies

```bash
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv python3-dev build-essential libpq-dev postgresql postgresql-contrib
```

### 3. Clone the project and install Python dependencies

```bash
git clone --branch render-deploy --single-branch https://github.com/Shehnaaz218/ai-finance-assistant.git
cd ai-finance-assistant
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure PostgreSQL

Start and verify PostgreSQL:

```bash
sudo systemctl enable --now postgresql
sudo pg_lsclusters
pg_isready
```

Create the project database and role:

```bash
sudo -u postgres psql
```

Then run these SQL commands in the PostgreSQL console:

```sql
CREATE USER finnie_user;
\\password finnie_user
CREATE DATABASE finnie_ai OWNER finnie_user;
\\q
```

Set a strong password when prompted. Keep PostgreSQL bound to the server; do not expose port `5432` to the public internet.

### 5. Configure the application environment

Create `.env` in the project root and add your active OpenAI API key and PostgreSQL connection string:

```env
OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=postgresql://finnie_user:your_database_password@localhost:5432/finnie_ai
```

Protect the file and keep it out of Git:

```bash
chmod 600 .env
git check-ignore -v .env
```

Initialize the required tables:

```bash
python -c "from dotenv import load_dotenv; load_dotenv(); from database import initialize_database; initialize_database(); print('Database initialized')"
```

### 6. Start the Streamlit server

```bash
streamlit run ui/app.py --server.address 0.0.0.0 --server.port 8501
```

Open the EC2 public DNS or public IP with port `8501` in a browser.

### 7. Configure inbound access securely

Allow inbound TCP port `8501` only from the IP addresses that require access. The current deployment is IP-restricted. Do not open PostgreSQL port `5432` publicly.

For a public-facing production demo, configure HTTPS through a reverse proxy, add authentication and rate limiting, manage secrets securely, and configure a supervised service such as systemd. The current basic EC2 endpoint is not a hardened public production deployment.

## 🗄️ Database

The application uses PostgreSQL for conversation persistence.

| Table | Purpose |
|---|---|
| `chats` | Stores conversation IDs, titles, and timestamps |
| `messages` | Stores user and assistant messages |
| `query_logs` | Stores submitted user queries |

## 📊 Response Evaluation

The evaluation module reports:

- **BLEU:** Text similarity between the reference and generated response.
- **ROUGE-L:** Longest-common-subsequence overlap.
- **LLM Judge:** Uses GPT-4o-mini to classify a response as Correct, Partially Correct, or Incorrect.

The current implementation uses the user's query as the text reference for BLEU and ROUGE-L. These are basic text-overlap indicators, not validated measures of financial-answer correctness.

## ⚠️ Notes and Limitations

- An active OpenAI API key and API access are required for LLM-powered agents and the RAG utility.
- Portfolio analysis is based on details supplied by the user; there is no brokerage-account integration.
- The news agent does not currently connect to a live news provider.
- Stock-price results depend on yFinance and may be delayed or unavailable.
- A Risk Agent module exists in the repository, but the current query router connects six agents and does not route directly to the Risk Agent.
- The standalone RAG and memory components are not wired into the main chat-routing flow as separate retrieval/memory services.
- The AWS endpoint is currently restricted by the EC2 security group's allowed source IP addresses.

## 🔐 Disclaimer and Security

FINNIE AI provides educational information, not personalized investment, tax, or legal advice. Verify important decisions with qualified professionals.

- Keep `.env`, API keys, database passwords, and personal financial information out of Git.
- Restrict inbound access to the Streamlit port.
- Do not expose PostgreSQL directly to the public internet.

## 👩‍💻 Author

**Shahanaz Begum**

- GitHub: [Shehnaaz218](https://github.com/Shehnaaz218)
- Repository: [FINNIE AI](https://github.com/Shehnaaz218/ai-finance-assistant)
