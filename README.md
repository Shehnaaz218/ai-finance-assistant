# 💰 FINNIE AI – AI-Powered Personal Finance Assistant

FINNIE AI is an AI-powered personal finance assistant built with Python, LangChain, OpenAI, and Streamlit. It helps users explore financial topics, understand investments, review portfolio-related questions, retrieve stock prices, plan financial goals, and understand tax concepts.

The application uses a keyword-based router to direct finance-related queries to specialized agents. It also provides a Streamlit chat interface, PostgreSQL-backed conversation history, and response evaluation metrics.

## 🚀 Live Demo

[Try FINNIE AI](https://ai-finance-assistant-yik5.onrender.com)

## ✨ Features

- **Finance Q&A Agent:** Answers general finance-related questions using OpenAI GPT-4o-mini and accepts conversation history.
- **Portfolio Analysis Agent:** Handles portfolio and investment-related questions.
- **Market Analysis Agent:** Provides market insights and can retrieve stock prices through yFinance.
- **Financial Goal Agent:** Helps users explore financial goals and planning.
- **Tax Agent:** Explains tax-related topics in simple language.
- **Financial News Agent:** Handles requests to summarize financial news.
- **Finance Query Guardrail:** Restricts queries to finance-related topics.
- **Chat History:** Saves conversations and messages in PostgreSQL.
- **Risk Profile Form:** Collects age, monthly income, and risk appetite in the Streamlit interface.
- **Response Evaluation:** Displays BLEU, ROUGE-L, and LLM-judge results.
- **RAG Module:** Includes a separate document-retrieval pipeline using ChromaDB and OpenAI embeddings.

## 🏗️ Architecture

The main chat flow uses a finance-query guardrail followed by keyword-based routing to one of six agents.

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
                        |
             +----------+----------+
             |                     |
             v                     v
         PostgreSQL             Evaluation
       Chat Persistence       BLEU / ROUGE-L /
                               LLM Judge
```

The repository also contains a separate RAG pipeline that loads financial text, splits it into chunks, creates embeddings, stores them in ChromaDB, and retrieves relevant chunks. **This RAG module is not currently called by the main Streamlit chat-routing flow.**

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| LLM | OpenAI GPT-4o-mini |
| LLM Framework | LangChain |
| User Interface | Streamlit |
| Vector Store | ChromaDB |
| Embeddings | OpenAI Embeddings |
| Stock Data | yFinance |
| Database | PostgreSQL |
| Database Driver | psycopg2 |
| Evaluation | NLTK, ROUGE Score |
| Configuration | python-dotenv |

## 📁 Project Structure

```text
ai-finance-assistant/
│
├── agents/
│   ├── finance_agent.py
│   ├── portfolio_agent.py
│   ├── market_agent.py
│   ├── goal_agent.py
│   ├── tax_agent.py
│   ├── news_agent.py
│   └── risk_agent.py
│
├── api/
│   └── stock_api.py
│
├── data/
│   └── finance.txt
│
├── evaluation/
│   └── evaluator.py
│
├── memory/
│   └── memory.py
│
├── rag/
│   └── rag_pipeline.py
│
├── ui/
│   └── app.py
│
├── utils/
│   ├── __init__.py
│   ├── guardrails.py
│   └── logger.py
│
├── workflow/
│   └── router.py
│
├── database.py
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Shehnaaz218/ai-finance-assistant.git
cd ai-finance-assistant
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

**Windows (PowerShell / Command Prompt):**
```bash
venv\\Scripts\\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=your_postgresql_connection_string
```

Add your own credentials. The Streamlit application requires a reachable PostgreSQL database because it initializes and uses the chat tables when it starts.

**Security:** Never commit your `.env` file, API keys, or database credentials to GitHub.

### 5. Run the Streamlit application

From the project root, run:

```bash
streamlit run ui/app.py
```

Streamlit usually opens the application at:

```text
http://localhost:8501
```

## 💬 Example Questions

- What is the difference between stocks and mutual funds?
- How can I plan my monthly savings?
- What should I consider when analysing my portfolio?
- Explain income tax in simple terms.
- What is the current price of AAPL?

## 🗄️ Database

The application uses PostgreSQL for conversation persistence. The database module initializes three tables:

| Table | Purpose |
|---|---|
| `chats` | Stores conversation IDs, titles, and timestamps |
| `messages` | Stores user and assistant messages |
| `query_logs` | Stores submitted user queries |

Set `DATABASE_URL` in your environment before starting the Streamlit application.

## 🔎 RAG Pipeline

A separate RAG module is included in the project:

1. Loads financial content from `data/finance.txt`.
2. Splits the document into chunks.
3. Generates embeddings using OpenAI Embeddings.
4. Creates a ChromaDB vector store.
5. Retrieves the two most relevant chunks for a query.
6. Passes the retrieved context to an OpenAI chat model to generate an answer.

The current Streamlit chat flow calls the query router directly; it does not invoke this RAG function.

## 📊 Response Evaluation

The evaluation module reports:

- **BLEU:** Text similarity between the reference and generated response.
- **ROUGE-L:** Longest-common-subsequence overlap between the reference and generated response.
- **LLM Judge:** Uses GPT-4o-mini to classify an answer as Correct, Partially Correct, or Incorrect.

The current implementation uses the user's query as the text reference for BLEU and ROUGE-L. These scores are basic text-overlap indicators and should not be treated as definitive measures of financial answer quality.

## ⚠️ Notes and Limitations

- The main router currently connects six agents: Finance, Portfolio, Market, Goal, Tax, and News.
- A Risk Agent module exists, but it is not directly connected by the current query router. The risk-profile form submits its constructed query through the regular router.
- The standalone RAG and memory modules are present in the repository but are not wired into the main chat-routing flow as separate retrieval/memory services.
- Stock prices depend on data returned by yFinance and may be unavailable or delayed.

## 🔐 Disclaimer

FINNIE AI is an educational finance assistant. AI-generated responses may be incomplete or inaccurate and should not be treated as professional financial, investment, or tax advice. Consult a qualified professional before making financial decisions.

## 👩‍💻 Author

**Shahanaz Begum**

- GitHub: [Shehnaaz218](https://github.com/Shehnaaz218)
- Repository: [AI Finance Assistant](https://github.com/Shehnaaz218/ai-finance-assistant)
