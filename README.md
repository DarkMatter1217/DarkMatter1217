<h1 align="center">Hi, I'm Prabhjot Singh</h1>

<p align="center">
  Master of Computer Science (Co-op, Applied AI) student at the <b>University of Ottawa</b>.<br/>
  I build LLM and RAG systems, and I published a paper on reducing hallucinations in RAG.<br/>
  Looking for AI/ML co-op and internship roles.
</p>

<p align="center">
  <a href="https://darkmatter1217.github.io/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/prabhjot-singh-56810a270"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:prabhjot96439@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://img.amizone.net/AzureFileHandler.ashx?FileName=amitywebsite/userfiles/aijem/a30ec572.pdf"><img src="https://img.shields.io/badge/Paper-Read%20PDF-6A5ACD?style=for-the-badge" alt="Paper"></a>
</p>

---

### Research

**A Claim-Centric Multi-Source Verification Architecture for Reducing Hallucinations in Retrieval-Augmented Generation**<br/>
*Amity Journal of Computational Sciences*, Vol. 10, Issue 1 (2026) · [PDF](https://img.amizone.net/AzureFileHandler.ashx?FileName=amitywebsite/userfiles/aijem/a30ec572.pdf) · [Code](https://github.com/DarkMatter1217/ARA)

Instead of trusting whatever a RAG system retrieves, ARA splits an answer into separate claims and checks each one against independent web evidence. On 496 hand-labeled claims it gave about 80% fewer false "supported" labels than a standard RAG setup.

### LogProof

November to December 2026 · [Code](https://github.com/DarkMatter1217/logproof-) · [Write-up on my portfolio](https://darkmatter1217.github.io/#logproof)

LogProof finds failing sessions in system logs and has a language model explain each failure. Every sentence has to cite the log lines behind it, and a rule-based checker hides the sentences those lines don't support.

- Loaded 11,175,629 lines of the public HDFS log dataset into PostgreSQL and grouped them into 575,061 sessions.
- Trained four detection models. The best one, a decision tree, scored F1 0.998 on a time-ordered split and 0.969 on the 710 sessions with patterns it had not seen.
- On 100 failed sessions, the checker cut unsupported claims by about 75% compared with the same model on its own (estimate from 50 labelled claims).
- Ran it on AWS for a short test (ECS Fargate, RDS, S3, Bedrock, CloudWatch). GitHub Actions runs 105 tests on every push.

### Other projects

| Project | What it does | Built with |
|---|---|---|
| [**ARA**](https://github.com/DarkMatter1217/ARA) | Claim-by-claim fact checking for LLM answers (code for my paper) | LangGraph, FAISS, bge-m3, Exa, Chainlit |
| [**Verify Before You Link**](https://github.com/DarkMatter1217/verify-before-you-link) | Finds the code behind each software requirement with models that run on a laptop. uOttawa course project, team of 2 | Python, Java, Ollama, Qwen2.5-Coder |
| [**MeowTutor AI**](https://github.com/MeowderMon/MeowTutor.ai) | AI tutor that reads your notes and makes quizzes. Team project, I built the backend | LangChain, Pinecone, Tesseract OCR |
| [**Adobe Hackathon 1A**](https://github.com/DarkMatter1217/Adobe_1A) | Pulls the title and heading outline out of PDFs | PyMuPDF, Docker |
| [**Adobe Hackathon 1B**](https://github.com/DarkMatter1217/Adobe_1B) | Offline app that finds and summarizes the PDF sections that matter for a user's role | FAISS, TinyLlama, Docker |

### Tools I've used in these projects

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph">
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" alt="FAISS">
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square" alt="Pinecone">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" alt="AWS">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>
