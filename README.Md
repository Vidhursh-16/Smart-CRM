# SmartCRM Project Brief

**Project Name**  
SmartCRM – AI-Augmented Customer Relationship Manager

**Type**  
Full-Stack + AI Personal / Portfolio Project  
(SaaS-style CRM with private RAG-powered assistant)

**Start Date**  
February 2026

**Owner / Developer**  
Vidhursh (Chennai, India)

**Project Goal**  
Build a modern, production-like CRM web application that combines classic customer relationship management features with a **private, hallucination-free AI assistant** powered by Retrieval-Augmented Generation (RAG).  
The AI helps users quickly retrieve and understand past client interactions (emails, WhatsApp exports, notes, PDFs, meeting summaries, etc.) without manual searching.

**Core Value Proposition**  
Instead of digging through scattered files/emails/WhatsApp every time, users ask natural questions in a chat interface and get accurate, grounded answers based only on their own uploaded data.

**Key Features – Phased Roadmap**

**Phase 1 – Basic CRM (Weeks 1–2)**  
- Secure user authentication & role-based access (JWT)  
- Contacts CRUD (name, email, phone, company, notes, tags)  
- Deals / Sales Pipeline (multi-stage, value, expected close date)  
- Activity / Interaction logging (calls, emails, meetings)  
- Simple dashboard: open deals by stage, upcoming follow-ups/tasks

**Phase 2 – Polish & Production Foundations (Weeks 3–4)**  
- Celery + Redis for scheduled reminders & background jobs  
- Document/file upload (proposals, contracts, emails)  
- PostgreSQL + pgvector for relational data + vector embeddings  
- Responsive UI basics

**Phase 3 – RAG AI Assistant (Weeks 4–6)**  
- Document ingestion → chunking → embedding (Hugging Face) → storage in pgvector  
- RAG pipeline (LangChain / LlamaIndex) with retrieval + generation  
- React-based chat interface with reasoning trace / source citations  
- Natural language queries over user-owned client data (e.g. “Summarize last 3 interactions with Client Rajesh”)

**Phase 4 – Deployment & Extras (Ongoing)**  
- Docker containerization  
- AWS deployment (EC2 / RDS / S3 / Lambda potential)  
- Nice-to-haves: lead scoring (Scikit-learn), basic analytics, Zoho CRM sync stub, email integration

**Fixed Tech Stack**

- **Backend**          → FastAPI (Python)  
- **Frontend**         → React.js (Vite)  
- **Database**         → PostgreSQL + pgvector extension  
- **AI / RAG**         → LangChain (preferred) or LlamaIndex  
- **Embeddings**       → Hugging Face sentence-transformers  
- **LLM**              → Local (Ollama)
- **Authentication**   → JWT  
- **Async / Tasks**    → Celery + Redis  
- **Deployment**       → Docker + AWS (EC2, RDS, S3)  

**Developer Level & Learning Goals**  
- Intermediate Python developer  
- Previous experience: VS Code, Git/GitHub, CSV/Excel data handling  
- No prior experience with: databases (PostgreSQL), FastAPI, React, AWS, RAG/LangChain  
- Learning style: step-by-step explanations, understand **why** each line is written, clear code with comment

**Current Phase (as of last update)**  
Phase 1 – Basic CRM setup (FastAPI backend + PostgreSQL connection)

Last updated: February 2026