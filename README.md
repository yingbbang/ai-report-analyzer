# 🎯 AI 감사보고서 분석기 (AI Audit Report Analyzer)

## 📘 프로젝트 개요
AI 감사보고서 분석기는 **기업 감사보고서를 자동 수집·분석하여 회계 리스크와 재무 이상징후를 조기에 탐지**하는 인공지능 기반 분석 시스템입니다.  
<a href="https://opendart.fss.or.kr/" target="_blank">전자공시시스템(DART)</a>
에서 감사보고서를 자동 수집하고, **LLM + 머신러닝 모델**을 이용해 핵심 문구를 분석·요약합니다.

> **목표:** “감사보고서 한 건당 3초 요약, 리스크 자동 탐지, 리포트 자동화”

---

## 🚀 주요 기능

| 구분 | 기능명 | 설명 |
|------|--------|------|
| 1 | **공시 수집** | DART API를 통해 감사보고서 PDF 자동 수집 |
| 2 | **텍스트 추출** | OCR + 문단 구조 인식 (주석·감사의견 등 분리) |
| 3 | **LLM 분석** | GPT/KoBERT 기반 감사리스크 문맥 분석 |
| 4 | **리스크 예측모델** | 학습 데이터 기반으로 ‘한정/부적정/지속기업’ 판별 |
| 5 | **요약 리포트 생성** | 핵심 이슈 및 리스크 요약문 자동 생성 |
| 6 | **대시보드 시각화** | 기업별·업종별 리스크 트렌드 차트 제공 |

---

## 🧠 시스템 구조

```
┌───────────────────────────────┐
│ DART PDF 수집 및 OCR 전처리     │
└───────────────────────────────┘
              │
              ▼
┌───────────────────────────────┐
│ LLM 텍스트 분석 (GPT / KoBERT) │
│ → 감사문단 임베딩 추출           │
└───────────────────────────────┘
              │
              ▼
┌───────────────────────────────┐
│ 리스크 예측모델 학습 (ML)       │
│ → 손실함수 기반 성능 최적화     │
└───────────────────────────────┘
              │
              ▼
┌───────────────────────────────┐
│ 리포트 요약 및 대시보드 출력     │
└───────────────────────────────┘
```

---

## ⚙️ 모델 학습 구조 및 손실함수

| 구간 | 역할 | 손실함수 사용 여부 |
|------|------|----------------|
| 데이터 전처리 | OCR, 텍스트 추출 | ❌ |
| LLM 분석 | 문맥 임베딩 생성 | ❌ |
| **리스크 예측 모델** | **학습 및 검증 단계** | ✅ (손실함수 중심) |
| 리포트 생성 | 요약/시각화 | ❌ |

### 🔸 손실함수 예시
- **CrossEntropyLoss**: 감사의견(적정/한정/부적정) 분류  
- **MSELoss / HuberLoss**: 리스크 점수 회귀 예측  
- **Reconstruction Loss**: 이상탐지(Autoencoder 기반)

---

## 🧩 기술 스택

| 구분 | 사용 기술 |
|------|-----------|
| Backend | Spring Boot / FastAPI |
| AI Model | KoBERT, GPT-4o, LayoutLMv3 |
| OCR | Tesseract / EasyOCR |
| DB | PostgreSQL / Oracle XE |
| Frontend | React / Tailwind / Chart.js |
| Infra | Docker / AWS (EC2, S3, Lambda) |

---

## 💡 실행 방법

```bash
# 1. 환경 설정
$ git clone https://github.com/yourname/ai-audit-analyzer.git
$ cd ai-audit-analyzer
$ pip install -r requirements.txt

# 2. DART API Key 설정 (.env)
DART_API_KEY=your_api_key_here

# 3. 실행
$ python main.py
```

---

## 📈 향후 개발 계획
- [ ] 감사보고서 문단별 중요도 점수화  
- [ ] ESG 보고서 분석 기능 확장  
- [ ] AI 감사조언자(Chatbot형 Copilot) 개발  
- [ ] 금융기관·회계법인용 API 서비스화  

---

## 📜 라이선스
MIT License  
© 2025 [github.com/yingbbang]. All rights reserved.
