# FINNIE AI — Multi-Agent Personal Finance Assistant

FINNIE AI is a conversational finance assistant built with Python, LangChain, OpenAI, and Streamlit. It uses a keyword-based router to direct finance-related questions to one of six specialized agents and stores conversation history in PostgreSQL.

## ☁️ AWS EC2 Deployment

FINNIE AI has been deployed and tested on an Ubuntu-based AWS EC2 instance with PostgreSQL and Streamlit. The current EC2 environment is **private / IP-restricted** and is not published as a public live demo. Public access is intentionally disabled until authentication, chat-history isolation, HTTPS, and usage safeguards are in place.

Deployment setup and instructions are documented below. A public demo URL will be added here after the application is secured for external visitors.

## Features

- **Finance Q&A:** Answers general personal-finance and financial-literacy questions. The finance agent can use earlier messages from the current conversation as context.
- **Portfolio analysis:** Generates an LLM-based analysis from portfolio details supplied in the user's question.
- **Market queries:** Uses yfinance for supported stock-price lookups and an LLM for general market questions.
- **Financial goal planning:** Generates savings and financial-goal guidance from a user's prompt.
- **Tax explanations:** Explains tax-related questions in beginner-friendly language.
- **Financial news queries:** Provides LLM-generated responses to financial-news prompts. The current news agent does not independently fetch or verify live news articles.
- **Conversation history:** Saves chats, messages, and query logs in PostgreSQL.
- **Risk-profile form:** Collects age, monthly income, and risk appetite in the Streamlit sidebar and submits the resulting prompt through the existing router.
- **Response evaluation:** Includes BLEU, ROUGE-L, and LLM-judge evaluation utilities.

## Architecture

The current interactive chat flow is:

```text
User
  |
  v
Streamlit UI (ui/app.py)
  |
  +--> PostgreSQL (chat history, messages, query logs)
  |
  v
Keyword-based finance query router (workflow/router.py)
  |
  +--> Finance agent
  +--> Portfolio agent
  +--> Market agent ----> yfinance (stock-price lookup)
  +--> Goal agent
  +--> Tax agent
  +--> News agent
  |
  v
OpenAI GPT-4o-mini (agent responses)
  |
  v
Streamlit response + evaluation metrics
```

The router first checks for finance-related keywords and then selects an agent using keyword rules. This is a rule-based routing implementation, rather than an autonomous LangGraph workflow.

### Separate RAG component

A ChromaDB-based retrieval-augmented generation utility is available at `rag/rag_pipeline.py`. It loads `data/finance.txt`, splits the text into chunks, creates OpenAI embeddings, retrieves similar chunks, and asks an LLM to answer using the retrieved context.

**Current integration status:** This RAG utility is separate from the main Streamlit chat route; `workflow/router.py` does not currently call it. The main chatbot should therefore not be described as using RAG for every conversation.

## Technology stack

| Area | Tools |
|---|---|
| Language | Python |
| LLM integration | OpenAI GPT-4o-mini, LangChain, langchain-openai |
| User interface | Streamlit |
| Database | PostgreSQL, psycopg2 |
| Vector store / RAG utility | ChromaDB, OpenAI embeddings |
| Market data | yfinance |
| Evaluation | NLTK BLEU, ROUGE-L, LLM-based judge |
| Deployment | Ubuntu on AWS EC2 |

## Project structure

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
├── utils/            # Shared utilities
├── workflow/         # Finance query validation and agent routing
├── database.py       # PostgreSQL connection and persistence functions
├── main.py           # Project entry point / supporting script
└── requirements.txt  # Python dependencies
```

## Run locally

### 1. Clone the repository

```bash
git clone --branch render-deploy --single-branch https://github.com/Shehnaaz218/ai-finance-assistant.git
cd ai-finance-assistant
```

### 2. Create and activate a virtual environment

Python 3.12 is used in the current AWS deployment.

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

Create a file named `.env` in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=postgresql://finnie_user:your_database_password@localhost:5432/finnie_ai
```

Replace the placeholders with your own credentials. Do not commit `.env` or expose API keys and database passwords. The repository's `.gitignore` excludes environment files.

If your database password contains reserved URL characters (for example, `@`, `/`, or `#`), URL-encode those characters in the connection string.

### 5. Create the PostgreSQL database

Create a PostgreSQL role and database. For example, from the PostgreSQL prompt:

```sql
CREATE USER finnie_user WITH PASSWORD 'replace_with_a_strong_password';
CREATE DATABASE finnie_ai OWNER finnie_user;
```

Ensure the `DATABASE_URL` in `.env` matches the database credentials and connection details.

### 6. Initialize the tables

```bash
python -c "from dotenv import load_dotenv; load_dotenv(); from database import initialize_database; initialize_database(); print('Database initialized')"
```

The application creates the `chats`, `messages`, and `query_logs` tables if they do not already exist.

### 7. Start Streamlit

```bash
streamlit run ui/app.py
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`).

## AWS EC2 deployment

The application has been deployed on an Ubuntu-based AWS EC2 instance. The server setup used Python, a virtual environment, PostgreSQL, and Streamlit.

For a basic EC2 launch:

1. Install Git, Python, Python virtual-environment support, build tools, and PostgreSQL on the instance.
2. Clone the `render-deploy` branch and install the requirements.
3. Configure the server-side `.env` file with an active OpenAI API key and the PostgreSQL connection string.
4. Initialize the database tables.
5. Start Streamlit so it listens on the EC2 network interface:

   ```bash
   streamlit run ui/app.py --server.address 0.0.0.0 --server.port 8501
   ```

6. Allow inbound TCP port `8501` only from the IP addresses that need access. Keep PostgreSQL port `5432` private; it does not need to be open to the public internet.

For a production deployment, add HTTPS through a reverse proxy, manage secrets securely, configure a supervised service such as systemd, and arrange database backups and monitoring. The basic EC2 setup described here is a deployment demonstration, not a hardened production architecture.

## Notes and current limitations

- An active OpenAI API key and a project with API access are required for LLM-powered agents and the RAG utility.
- Portfolio analysis is based on information supplied in the user's prompt; there is no brokerage-account integration in the current code.
- The news agent does not currently connect to a live news provider.
- The market agent uses yfinance for stock-price lookups; third-party data availability and timing may vary.
- The RAG utility is separate from the main chatbot route, as described above.
- Evaluation scores are experimental indicators. BLEU and ROUGE-L currently compare the generated response with the original query text, so they should not be treated as validated measures of financial-answer correctness.
- FINNIE AI provides informational assistance, not personalized investment, tax, or legal advice. Users should verify important financial decisions with qualified professionals.

## Security

- Keep `.env`, API keys, database passwords, and personal financial information out of Git.
- Use a restricted inbound rule for the Streamlit port.
- Do not expose PostgreSQL directly to the public internet.
