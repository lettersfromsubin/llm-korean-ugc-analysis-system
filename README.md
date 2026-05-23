# 🎧 LLM-Based Korean UGC Analysis System

## 📌 Overview
This project is an end-to-end LLM-based system for analyzing Korean user-generated content using real-world data from Naver Blog.

The system automatically:
- collects user reviews via Naver API
- performs multi-stage sentiment analysis
- extracts keywords and trends
- generates structured HTML reports
- delivers results via email

---

### Role
- End-to-End AI System Development
- LLM Pipeline Design & Implementation
- Korean UGC Data Collection Pipeline Development
- Multi-Stage Sentiment Analysis System Development
- Report Automation & Deployment Pipeline Design

### Contribution
100% (Individual Project)

---

## ⚙️ System Architecture

User Input → Naver API → Preprocessing → LLM Pipeline → HTML Report → Email Delivery

### 🔹 Key Components
- **Data Collection**: Naver Blog Search API
- **Pipeline Engine**: Dify Workflow
- **LLM Processing**:
  - LLM 1: Review-level sentiment analysis
  - LLM 2: Aggregated insights generation
  - LLM 3: HTML report generation
- **Automation**: Gmail API integration

---

## 🧠 Key Features

- Multi-stage LLM pipeline (3-step reasoning)
- Korean-language optimized analysis
- Real-world data integration (Naver)
- Automated report generation (HTML)
- End-to-end automation pipeline
- Docker-ready deployment

---

## 📊 Example Output

See full report:
👉 `docs/project-report-ko.pdf`

---

## 🧩 Workflow

Dify workflow:
👉 `workflow/dify-workflow.yml`

---

## 🚀 Technologies

- Python
- LLM (Gemini / OpenAI)
- Dify
- Naver API
- HTML/CSS (report generation)
- Docker

---

## 📈 Future Improvements

- RAG-based retrieval system
- Emotion-aware modeling (valence/arousal)
- Notion / Slack integration
- Fine-tuned Korean sentiment model

---
