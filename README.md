# 🎧 LLM-Based Korean UGC Analysis System

> 🇰🇷 *한국어 버전은 아래에서 확인하실 수 있습니다. (Please scroll down for the Korean version)*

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

# 🇰🇷 (Korean Version)

# 🎧 LLM 기반 한국어 UGC 분석 시스템 (LLM-Based Korean UGC Analysis System)

## 📌 프로젝트 개요 (Overview)
본 프로젝트는 네이버 블로그(Naver Blog)의 실제 데이터를 활용하여 한국어 사용자 생성 콘텐츠(UGC, User-Generated Content)를 분석하는 End-to-End LLM 기반 시스템입니다.

이 시스템은 다음 과정을 자동화합니다:
- Naver API를 통한 사용자 리뷰 데이터 수집
- 다단계(Multi-stage) 감성 분석 수행
- 핵심 키워드 및 트렌드 추출
- 구조화된 HTML 결과 보고서 생성
- 이메일을 통한 분석 결과 자동 발송

---

### 담당 역할 (Role)
- End-to-End AI 시스템 기획 및 개발
- LLM 파이프라인 설계 및 구현
- 한국어 UGC 데이터 수집 파이프라인 구축
- 다단계(Multi-stage) 감성 분석 시스템 개발
- 리포트 자동화 및 배포 파이프라인 설계

### 기여도 (Contribution)
100% (개인 프로젝트)

---

## ⚙️ 시스템 아키텍처 (System Architecture)

사용자 입력(User Input) → Naver API → 데이터 전처리(Preprocessing) → LLM 파이프라인 → HTML 리포트 생성 → 이메일 발송(Email Delivery)

### 🔹 주요 구성 요소 (Key Components)
- **데이터 수집 (Data Collection):** 네이버 블로그 검색 API
- **파이프라인 엔진 (Pipeline Engine):** Dify 워크플로우
- **LLM 프로세싱 (LLM Processing):**
  - LLM 1: 리뷰 단위 감성 분석 (Review-level sentiment analysis)
  - LLM 2: 종합 인사이트 도출 (Aggregated insights generation)
  - LLM 3: HTML 리포트 문서 생성 (HTML report generation)
- **자동화 (Automation):** Gmail API 연동

---

## 🧠 주요 특징 (Key Features)

- 다단계 LLM 파이프라인 구축 (3단계 추론 / 3-step reasoning)
- 한국어 텍스트에 최적화된 분석 처리
- 실제 산업 데이터(Naver API) 연동 및 활용
- HTML 기반 구조화된 리포트 자동 생성
- 데이터 수집부터 결과 발송까지 End-to-End 자동화 파이프라인 구현
- Docker 기반 배포 환경 지원 (Docker-ready)

---

## 📊 출력 예시 (Example Output)

전체 결과 리포트 확인:
👉 `docs/project-report-ko.pdf`

---

## 🧩 워크플로우 (Workflow)

Dify 워크플로우 설정 파일:
👉 `workflow/dify-workflow.yml`

---

## 🛠 기술 스택 (Tech Stack)

- Python
- LLM (Gemini / OpenAI)
- Dify (LLM 오케스트레이션)
- Naver API
- HTML/CSS (리포트 템플릿 생성)
- Docker

---

## 📈 향후 개선 과제 (Future Improvements)

- RAG(검색 증강 생성) 기반 정보 검색 시스템 도입
- 감정 인지형 모델링(Valence/Arousal 공간) 적용
- Notion 및 Slack API 연동을 통한 결과 공유 자동화
- 한국어 감성 분석에 특화된 파인튜닝(Fine-tuned) 모델 적용
