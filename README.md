# EduAI Connect

**Status:** Work in progress. The application code lives on the `eduai-latest` branch (and the older `eduai-original` branch). The `main` branch does not contain it yet and currently holds folders from other projects that are due to be removed.

Demo (Streamlit Cloud, demo mode): https://eduai-connect-horner.streamlit.app

## What it does

EduAI Connect helps teachers spot students who are falling behind before it is too late to help. It reads student grades, attendance, and engagement data, flags at-risk students, and suggests what to do next.

- Flags at-risk students with a high, medium, or low risk level
- Recommends interventions for each flagged student
- Lets teachers ask plain-language questions about their class, with follow-up questions
- Filters personal information with Bedrock Guardrails to support FERPA requirements
- Uses synthetic student data only (in Canvas LMS API format), never real student records

How it works:

- A RAG pipeline turns student records into documents, embeds them with Amazon Titan Text Embeddings v2, and stores them in a FAISS index.
- Questions are rewritten into better search queries, results are re-ranked, and Claude 3 Haiku on Amazon Bedrock writes the answer.
- Two agents run in a LangGraph workflow: a Grading Agent reviews grade trends, then an At-Risk Agent combines grades, attendance, and engagement into a risk level.
- A FastAPI backend exposes the features, and a Streamlit dashboard sits on top.

API endpoints:

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | Health check |
| POST | `/chat` | Questions and answers about student performance |
| POST | `/insights/grading` | Grade analysis from the Grading Agent |
| POST | `/insights/at-risk` | At-risk detection from the At-Risk Agent |

## How to run it

Check out the branch with the code first:

```bash
git clone https://github.com/johnathan-horner/eduai-connect.git
cd eduai-connect
git checkout eduai-latest
```

### Demo mode (no AWS account needed)

```bash
pip install -r requirements.txt
streamlit run streamlit_app/streamlit_app.py
```

### Full mode (uses Amazon Bedrock)

Requirements:

- Python 3.11 or newer
- AWS CLI configured with credentials that can call Bedrock
- Bedrock model access enabled for Claude 3 Haiku and Titan Text Embeddings v2

```bash
pip install boto3 langchain langchain-aws langchain-community langgraph faiss-cpu streamlit fastapi uvicorn faker "numpy<2"

# Generate synthetic data and build the vector index
python3 src/etl/generate_data.py
python3 src/rag/vector_store.py

# Start the API
uvicorn src.api.main:app --reload

# In a second terminal, start the dashboard
streamlit run streamlit_app/app.py
```

Then open http://localhost:8501.

## What's planned

- Bring the application code onto `main` and remove the folders from other projects
- Swap FAISS for OpenSearch Serverless in production (the infrastructure stack is already designed for this)
- Add more agents, such as attendance tracking and intervention follow-up
- Connect to a live Canvas LMS instance instead of synthetic data
- Pin the full-mode dependencies in a requirements file

## Privacy

See `docs/FERPA_COMPLIANCE.md` on the `eduai-latest` branch for the full compliance notes. Development uses synthetic data only.

Built by Johnathan Horner.
