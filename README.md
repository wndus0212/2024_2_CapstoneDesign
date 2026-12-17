# 📈 AI 주식 포트폴리오 웹 서비스

> **LLM(OpenAI) & 실시간 금융 데이터 기반 맞춤형 투자 포트폴리오 제안 · 백테스팅 웹 서비스**  
> 동국대학교 2024-2 학부 캡스톤디자인 (3인 팀 프로젝트 · 2024.09 – 2024.12)

> [!NOTE]
> 최신 통합 소스코드(Vue 3 프론트엔드 + Django 백엔드 `capstoneBackend/`)는 **`dev` 브랜치**에 있습니다.  
> 실행 시 `git checkout dev` 후 진행해 주세요.

---

## ✨ 프로젝트 개요

사용자가 자연어로 투자 성향과 조건을 입력하면 **OpenAI API**가 맞춤형 주식 포트폴리오를 제안하고, 실제 금융 데이터를 기반으로 **백테스팅(Backtesting)** 및 **몬테카를로 시뮬레이션**을 수행해 리스크와 수익률을 직관적으로 검증할 수 있는 풀스택 웹 서비스입니다.

---

## 🖼️ 주요 화면

| 실시간 금융 대시보드 | AI 포트폴리오 제안 |
| :---: | :---: |
| ![홈 대시보드](./docs/stock_ui_home.png) | ![포트폴리오 제안](./docs/stock_ui_portfolio.png) |
| **포트폴리오 비중 실시간 수정** | **백테스팅 · 시뮬레이션 결과** |
| ![포트폴리오 수정](./docs/stock_ui_edit_donut.png) | ![백테스팅 시각화](./docs/stock_ui_backtest.png) |

---

## 🚀 주요 기능

1. **반응형 금융 대시보드**
   - KOSPI / S&P 500 등 주요 지수 추이 및 11개 섹터별 일일 변동률 랭킹
   - 실시간 주가 및 기업 재무제표 요약 차트 시각화
2. **AI 맞춤형 포트폴리오 생성**
   - 자연어 조건 및 투자 성향 입력 시 OpenAI API 기반 종목·비중 추천
3. **인터랙티브 포트폴리오 수정 & 저장**
   - 사용자가 보유 수량/비중을 조정하면 총 투자 금액과 자산 배분 비율이 **도넛 차트**에 실시간 재계산되어 반영
   - Google OAuth 소셜 로그인 및 JWT 인증 기반 개인 포트폴리오 DB 저장·조회(CRUD)
4. **백테스팅 & 몬테카를로 시뮬레이션**
   - 과거 주가 기준 자산 가치 변화 곡선 및 100회 무작위 시뮬레이션 히스토그램 시각화

---

## 🛠️ 기술 스택

| 분야 | 기술 |
| :--- | :--- |
| **Frontend** | `Vue 3` `Vue Router` `ApexCharts (vue3-apexcharts)` `Axios` `JavaScript` |
| **Backend** | `Django 5` `Django REST Framework` `SimpleJWT` `Python` |
| **AI & Finance** | `OpenAI API` `yfinance` `FinanceDataReader` `Backtrader` |
| **Auth & DB** | `Google OAuth` `SQLite` |

---

## 📁 디렉토리 구조 (`dev` 브랜치 기준)

```text
2024_2_CapstoneDesign/
├── capstonedesign/           # Vue 3 프론트엔드
│   ├── public/
│   ├── src/
│   └── package.json
└── capstoneBackend/          # Django REST API 백엔드
    ├── capstoneBackend/      # 프로젝트 설정
    ├── portfolio/            # AI 포트폴리오 · 백테스팅 · 시뮬레이션 앱
    ├── stockapp/             # 금융 데이터 · 지수 · 종목 조회 앱
    ├── userapp/              # Google OAuth · 사용자 인증 앱
    ├── manage.py
    └── requirements.txt
```

---

## ⚙️ 실행 방법

```bash
# 1. 레포지토리 클론 및 최신 dev 브랜치 전환
git clone https://github.com/wndus0212/2024_2_CapstoneDesign.git
cd 2024_2_CapstoneDesign
git checkout dev
```

### Backend (Django)
```bash
cd capstoneBackend
pip install -r requirements.txt

# .env 파일에 OpenAI API 키 설정
# OPENAI_API_KEY=your_api_key_here

python manage.py migrate
python manage.py runserver
```

### Frontend (Vue 3)
```bash
cd capstonedesign
npm install
npm run serve
```

---

## 👥 팀원 및 담당 역할

| 이름 | 포지션 | 주요 담당 역할 |
| :---: | :---: | :--- |
| **박주연** | Frontend | Vue 3 기반 반응형 금융 대시보드 및 포트폴리오 생성·수정 UI 전체 개발<br>ApexCharts 데이터 시각화(지수·도넛 차트·백테스팅·시뮬레이션) 및 비중 실시간 재계산, REST API · Google OAuth 로그인 연동 |
| **신강희** | Backend | Django REST API 백엔드 개발<br>과거 주가 데이터 및 Backtrader 기반 **백테스팅 모듈** 구축, **몬테카를로 시뮬레이션** 리스크 분석 로직 구현 |
| **이지은** | Backend | Django REST API 백엔드 개발<br>**OpenAI GPT API** 연동 및 사용자 자연어 투자 성향 기반 맞춤형 포트폴리오 추천 로직 구현 |
