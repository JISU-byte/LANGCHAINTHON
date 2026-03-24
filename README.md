# 🍳 K-Food Masterchef

> **RAG 기반 외국인 맞춤형 한국 요리 레시피 추천 Chatbot**  
> 응답하RAG 2025 | 모두의연구소 데이터사이언티스트 6기

---

## 🙋 나의 기여 (My Contribution)

- **데이터 전처리**: 184,991개 레시피 데이터 로드, 11개 핵심 컬럼 선택 및 한글명 정리, 상황별분류 5가지 유형(일상, 간식, 초스피드, 손님접대, 술안주)으로 축약, 결측값 처리 및 중복 제거
- **Streamlit UI / 챗봇 인터페이스 구현**: 사용자가 자연어로 상황과 감정을 입력하면 레시피를 추천받는 대화형 챗봇 화면 설계 및 구현

---

## 📌 프로젝트 개요

외국인 사용자가 한국 요리 레시피를 찾을 때 겪는 언어 장벽과 정보 과부하 문제를 해결하기 위해, RAG 기반 의미 검색과 페르소나 기반 언어 난이도 제어를 결합한 챗봇을 개발했습니다.

---

## 🛠 기술 스택

| 분류 | 내용 |
|------|------|
| Frontend | Streamlit |
| AI / RAG | LangChain, Chroma (Vector DB), HuggingFace Embeddings |
| Data | KADX 농식품 빅데이터 (184,992 rows) |
| Tools | Python, Git |

---

## ✨ 주요 기능

1. **자연어 기반 레시피 추천** — 상황/감정을 입력하면 의미 기반 검색으로 Top-K 레시피 즉시 추천
2. **페르소나 기반 언어 난이도 제어** — Easy/Advanced 모드로 한국어 레벨에 맞춤 설명 제공
3. **위트있는 레시피 제목 생성** — 예: 김치찌개 → "멘탈 회복 국물 김치찌개"
4. **다국어 대응 UI** — 외국인 사용자를 위한 인터페이스 설계

---

## 🔍 RAG 파이프라인

```
사용자 입력 (자연어)
    ↓
벡터 쿼리 변환
    ↓
Chroma DB 의미 검색 (Cosine Similarity)
    ↓
Rule-based Scoring (재료 매칭 + 난이도 + 조회수 + 스타일)
    ↓
Persona 기반 응답 생성 (LangChain)
    ↓
Streamlit UI 출력
```

---

## 📊 성능 평가 결과

| 지표 | 설명 | 결과 |
|------|------|------|
| DPS | 난이도 적합도 (0~1) | **0.987** (±0.07) |
| PPS | 추천 레시피 조회수 | **16,428** (±8675) |
| CEFR | 언어 난이도 적합도 | **0.836** (10건 표본) |
| IPS | 재료 매칭 정확도 | 0.211 (개선 필요) |

---

## 🚀 실행 방법

### 1. 레포 클론

```bash
git clone https://github.com/JISU-byte/LANGCHAINTHON.git
cd LANGCHAINTHON
```

### 2. 가상환경 설정

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. 실행

```bash
streamlit run streamlit_chat.py
```

---

## 📁 디렉터리 구조

```
LANGCHAINTHON/
├── streamlit_chat.py       # Streamlit 메인 챗봇 UI
├── rag_pipeline.py         # RAG 파이프라인
├── retriever.py            # Chroma 벡터 검색
├── requirements.txt        # 패키지 목록
└── data/                   # 레시피 데이터셋
```

- **Team**: 응답하RAG 2025 (김동현 김지수 이기화 윤가람)
