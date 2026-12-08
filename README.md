# 💰 FINNIE AI — AI-Powered Personal Finance Assistant

FINNIE AI is a conversational personal-finance assistant built with Python, LangChain, OpenAI, and Streamlit. A keyword-based finance query router directs user questions to six specialized agents, and PostgreSQL stores conversation history.

## 🚀 Live Demo — AWS EC2

**Open the deployed application:** [http://16.178.155.114:8501](http://16.178.155.114:8501)

The application is hosted on an Ubuntu AWS EC2 instance and served by Streamlit on port `8501`. A `systemd` service named `finnie-ai` manages the process, starts it when the EC2 instance boots, and restarts it if the process exits unexpectedly.

**Availability:** The EC2 instance and the `finnie-ai` service must remain running for the demo link to work. The URL uses the instance's current public IPv4 address; it may change after the instance is stopped and started unless an Elastic IP is assigned.

**Security note:** This demo currently uses HTTP (not HTTPS) and its Streamlit port is publicly reachable. Do not enter real bank credentials, account numbers, or sensitive personal financial information. The deployment is intended for demonstration and evaluation, not as a hardened production financial service.

## ✨ Features

- **Finance Q&A Agent:** Answers general finance-related questions using OpenAI GPT-4o-mini and can use earlier messages from the current conversation.
- **Portfolio Analysis Agent:** Handles portfolio and investment-related questions using information supplied in the prompt.
- **Market Analysis Agent:** Provides market insights and can retrieve stock prices through yFinance.
- **Financial Goal Agent:** Helps users explore savings goals and financial planning.
- **Tax Agent:** Explains tax-related topics in beginner-friendly language.
- **Financial News Agent:** Responds to financial-news prompts; it does not currently fetch or verify live news articles.
- **Finance Query Guardrail:** Restricts the main chat to finance-related queries.
- **Chat History:** Persists conversations, messages, and query logs in PostgreSQL.
- **Risk Profile Form:** Collects age, monthly income, and risk appetite through the Streamlit interface and submits the resulting prompt through the existing router.
- **Response Evaluation:** Displays BLEU, ROUGE-L, and LLM-judge results.
- **Separate RAG Utility:** Includes a ChromaDB-based document retrieval pipeline. This utility is separate from the main Streamlit chat route.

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
| Deployment | Ubuntu, AWS EC2, systemd |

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

The deployment branch used for the EC2 setup is `render-deploy`.

### 1. Clone the repository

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
.\\venv\\Scripts\\Activate.ps1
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

## ☁️ AWS EC2 Deployment

The live application runs on an Ubuntu EC2 instance. The deployment uses Python, a virtual environment, PostgreSQL, Streamlit, and a `systemd` service.

### Start Streamlit manually

From the project directory, activate the virtual environment and run:

```bash
source venv/bin/activate
streamlit run ui/app.py --server.address 0.0.0.0 --server.port 8501
```

### Run Streamlit as a persistent systemd service

The deployed service is named `finnie-ai`. The service runs independently of the browser-based SSH session, restarts the application if it exits, and starts automatically when the EC2 instance boots.

Useful service-management commands:

```bash
# Check service status
sudo systemctl status finnie-ai --no-pager

# Start the service
sudo systemctl start finnie-ai

# Stop the service
sudo systemctl stop finnie-ai

# Restart the service
sudo systemctl restart finnie-ai

# Enable automatic startup at boot
sudo systemctl enable finnie-ai

# View recent application logs
sudo journalctl -u finnie-ai -n 100 --no-pager
```

### Network and security configuration

- Allow inbound TCP port `8501` in the EC2 security group for the visitors who need to access the Streamlit demo. The current demo port is publicly reachable over IPv4.
- Restrict SSH (TCP port `22`) to trusted source IP addresses and the required AWS EC2 Instance Connect prefix list; do not expose SSH to the entire internet.
- Keep PostgreSQL port `5432` private. It does not need to be open to the public internet.
- The current demo uses HTTP. For a production-facing deployment, add HTTPS through a reverse proxy, authentication, rate limiting, secure secret management, monitoring, and database backups.
- Keep the EC2 instance running while the demo link is needed. If the instance is stopped and later started, its public IPv4 address may change unless an Elastic IP is attached.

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
- The AWS demo is an evaluation deployment, not a hardened production financial service. Do not enter sensitive personal or financial information.

## 🔐 Disclaimer and Security

FINNIE AI provides educational information, not personalized investment, tax, or legal advice. Verify important decisions with qualified professionals.

- Keep `.env`, API keys, database passwords, and personal financial information out of Git.
- Avoid entering real financial information into the public demo.
- Do not expose PostgreSQL directly to the public internet.
- Use HTTPS and authentication before using the application with real users or sensitive data.

## 👩‍💻 Author

**Shahanaz Begum**

- GitHub: [Shehnaaz218](https://github.com/Shehnaaz218)
- Repository: [FINNIE AI](https://github.com/Shehnaaz218/ai-finance-assistant)
