# Smart HR: Multi-Agent AI System for Intelligent Resume Screening and Interview Question Generation

Smart HR is an intelligent Applicant Tracking System (ATS) designed to overcome the limitations of traditional keyword-based recruitment systems. By leveraging Large Language Models (LLMs) and advanced semantic embeddings, this multi-agent architecture accurately matches candidates to job descriptions based on genuine capability rather than basic string matching, offering a transparent, explainable, and automated recruitment workflow.

## 🏗 System Architecture
This application features a fully integrated Full-Stack platform powered by FastAPI, SQLite, and Vanilla JS/CSS, orchestrating four distinct AI Agents:

1. **Parser Agent:** Extracts structured data (skills, experience, education) from PDF resumes.
2. **Screener Agent:** Standardizes and categorizes extracted candidate capabilities.
3. **Matcher Agent:** Performs semantic matching (using `sentence-transformers`) between candidate profiles and Job Descriptions, yielding an **Explainable AI (XAI)** reasoning framework.
4. **Interviewer Agent:** Autonomously generates personalized, role-specific interview questions investigating the candidate's unique strengths and identified gap areas.

---

## 🚀 Setup & Installation

### Prerequisites
1. **Python 3.12+**
2. **Ollama**: You must have Ollama installed locally to run the local LLM inference for the agents.

### 1. Model Configuration
Ensure your local `ollama` instance is running and you have pulled the required model:
```bash
ollama serve
ollama pull mistral
```

### 2. Environment Setup
Navigate to the project root and start the `ai-service` environment.
```bash
cd "ai-service"
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
# (Note: SQLAlchemy, PyMuPDF, FastAPI, and Sentence-Transformers are required)
```

---

## 🏃 Running the Application

To spin up the Full-Stack application (both the AI API and the Recruiter UI Dashboard):

```bash
# Ensure you are inside the ai-service directory with the virtual environment activated
uvicorn main:app --reload --port 8000
```

Once started, open your web browser and navigate to:
**👉 [http://localhost:8000](http://localhost:8000)**
