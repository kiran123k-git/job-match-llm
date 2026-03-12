# AI-Powered Job Matching System

## Overview
This project builds an AI-powered, **LLM-enhanced** job matching system that compares job descriptions with candidate resumes and identifies the most suitable candidates. The system leverages a large language model both for semantic resume search and for generating match explanations.

The system uses text embeddings, a vector database, and a large language model (LLM) to retrieve the most relevant resumes and generate explanations for why candidates match the job requirements.

---

## Objective
Build a system that:
- Matches job descriptions to candidate resumes
- Retrieves the top 3 most relevant candidates
- Generates an AI-based explanation for why each candidate is suitable

---

## Technologies Used
- Python
- Sentence Transformers
- Chroma Vector Database
- Groq API
- Llama 3.1 8B Instruct Model
- Jupyter Notebook
- `requirements.txt` for dependencies and `.gitignore` to exclude secrets

Key Models:
- all-MiniLM-L6-v2 – for generating text embeddings
- Llama 3.1 8B Instruct – for generating explanations

---

## Project Structure
ai-job-matching
│
├── resumes
│   ├── resume1.txt
│   ├── resume2.txt
│   ├── resume3.txt
│   └── ...
│
├── jobs
│   ├── ai_engineer.txt
│   ├── data_scientist.txt
│   └── ml_engineer.txt
│
├── job_matching.ipynb
└── README.md

Each folder contains sample data; you can replace or add your own `.txt` resumes and job descriptions. The notebook expects UTF‑8 encoded text files.

---

## How the System Works

### 1. Resume Dataset
The system loads 5–10 candidate resumes stored as plain text files.

### 2. Convert Text to Embeddings
Each resume is converted into a vector embedding using the Sentence Transformers model.

Resume Text → Embedding Vector

### 3. Store Embeddings in Vector Database
The embeddings are stored in Chroma, a vector database designed for similarity search.

### 4. Job Description Query
A job description is also converted into an embedding vector.

### 5. Similarity Search
Chroma compares the job embedding with resume embeddings and retrieves the top 3 most similar candidates.
> **Note:** The notebook now reads the job file from the `JOB_FILE` environment variable (default `jobs/ai_engineer.txt`) and uses `GROQ_API_KEY` for the Groq client. Avoid hardcoding secrets.
### 6. LLM Explanation
The retrieved resumes are analyzed by Llama 3.1 8B to generate explanations of why the candidates match the job.

---

## Workflow
Resumes
↓
Sentence Transformer (Embeddings)
↓
Chroma Vector Database
↓
Job Description Query
↓
Similarity Search
↓
Top 3 Candidates
↓
LLM (Llama 3.1 8B)
↓
Explanation Generation

---

## Example Output

Job: AI Engineer

Top Candidates:

1. Ananya Das – Matches skills: Python, NLP, HuggingFace  
2. Kavya Nair – Matches skills: Deep Learning, PyTorch  
3. Meera Nair – Matches skills: Python, NLP, Data Analysis  

Explanation:

Ananya Das is a strong candidate for the AI Engineer role due to her experience in Python and NLP. Her projects involving text summarization and AI-based resume parsing demonstrate practical AI development skills.

---

## Prerequisites

- **Python 3.8+** installed (download from python.org or use a package manager).
- A virtual environment tool such as `venv` or `conda` (optional but recommended).
- A valid Groq API key; you will need to export it as `GROQ_API_KEY`.
- Basic familiarity with the command line and Jupyter notebooks.

## Installation

```bash
cd ai-job-matching
# create and activate a virtual environment (optional)
python -m venv venv               # macOS/Linux
source venv/bin/activate          # macOS/Linux
# .\\venv\\Scripts\\activate    # Windows PowerShell

pip install --upgrade pip
pip install -r requirements.txt

# set environment variables before running the notebook
export GROQ_API_KEY="your_key_here"
export JOB_FILE="jobs/ai_engineer.txt"   # optional override
```

## Running the Project

1. Ensure your virtual environment is active and the env vars are set.
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. In the browser, open `job_matching.ipynb`.
4. Execute the cells in order from top to bottom.
5. Inspect output, then modify job descriptions or add resumes as desired.


---

## Future Improvements
- Support for PDF and DOCX resumes
- Build a web interface for recruiters
- Add candidate ranking scores
- Use larger embedding models
- Integrate with real recruitment datasets

---

## Author
Kiran  
GenAI Workshop Assessment