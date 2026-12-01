# IssueTracker — 실시간 뉴스 이슈 군집·요약 서비스

같은 사건을 다룬 여러 언론사의 기사를 **하나의 이슈로 묶고**, 대표 기사·핵심 키워드·요약을 함께 보여주는 웹 서비스입니다.
사용자의 기사 열람 기록(체류 시간, 스크롤 깊이)을 모아 관심 이슈를 추천합니다.

- 기간: 2026.02.19 – 2026.03.25 (5명: Front 2 · Back 1 · AI 2)
- 담당: **팀장 · PM · AI** — 이슈 군집·요약 파이프라인, 추천 API, 행동 로그 설계

## 핵심 성과

2026-02-22 하루치 기사로 파이프라인을 돌린 결과입니다.

| 항목 | 결과 |
|---|---|
| 수집 기사 | 997건 (19개 언론사) |
| 중복·저품질 제거 | 141건 (14%) — 완전 중복 87 · MinHash 유사 중복 6 · 의심 본문 48 |
| 이슈 군집 | 420건 → 이슈 90개 (이슈당 평균 4.7건, 최대 68건) |
| 교차 언론사 병합 | 이슈 90개 중 80개(89%)가 2개 이상 언론사 기사를 묶음 (평균 3.3개 언론사) |
| 파이프라인 주기 | 15분마다 자동 갱신 (배치 스케줄러) |

## 시스템 구성

Docker Compose로 네 개 서비스를 함께 띄웁니다.

| 서비스 | 기술 | 포트 | 역할 |
|---|---|---|---|
| `server` | Node.js (Express) | 5000 | 웹 API, 로그인(Google·Kakao), 행동 로그 저장 |
| `crawler` | Python · FastAPI | 8001 | 언론사 RSS·기사 본문 주기 수집 |
| `tracking` | Python · FastAPI · PyTorch (GPU) | 8002 | 이슈 군집·중복 제거·요약 파이프라인 |
| `reco` | Python · FastAPI | 8000 | 개인화 기사 추천 |
| `front` | React (Vite) | 5173 | 사용자 화면 |

## AI 파이프라인 (`news_project/python/tracking_summary_parity_clean.py`)

1. **수집·정제** — 본문이 너무 짧거나 의심스러운 기사, 보일러플레이트(기자명·저작권 문구 등)를 걸러냅니다.
2. **중복 제거** — MinHash LSH(유사도 0.88 이상)와 제목 자카드 유사도로 같은 기사의 재전송본을 제거합니다.
3. **임베딩** — `intfloat/multilingual-e5` 계열(KoE5) 모델로 제목·리드문을 벡터화합니다.
4. **도메인 우선 군집** — 같은 언론사 안에서 코사인 유사도 0.89 이상인 기사끼리 kNN 그래프로 먼저 묶습니다.
5. **교차 도메인 병합** — 언론사가 다른 군집은 중심 벡터 유사도 0.86 이상이면서 제목·리드문 자카드 조건까지 만족할 때만 합칩니다. 서로 다른 사건이 한 이슈로 섞이지 않도록 두 단계로 나눴습니다.
6. **요약·저장** — 이슈별 키워드 추출, 대표 제목 선정, 추출형 요약(5~7줄)과 짧은 요약을 만들어 DB에 적재합니다.

### 개선 과정

- 초기 버전은 요약의 대표성이 낮고 같은 기사가 반복되는 문제가 있었습니다.
- 원인을 분석해 **도메인 1차 군집 → 교차 도메인 병합** 구조로 바꾸고, 의심 본문 필터와 보일러플레이트 제거를 추가했습니다.
- 생성형 요약 대신 **대표 기사·핵심 키워드 중심의 추출형 요약**으로 바꿔 사실과 다른 문장이 섞이지 않게 했습니다.

## 추천 (`news_project/python/reco.py`)

- 최신성 점수 + 사용자의 카테고리 선호(열람 기록 기반)를 합산합니다.
- 상위 후보를 **카테고리 다양성 재정렬**로 다시 골라 한 주제만 반복 추천되지 않게 합니다.
- 비로그인 사용자에게는 인기 기사를 보여줍니다.

## 실행 방법

`news_project/server/.env`와 `news_project/python/.env` 파일을 만들고 아래 환경 변수를 채운 뒤 실행합니다.

```bash
# 백엔드 + AI 서비스 (tracking 서비스는 NVIDIA GPU 필요)
cd news_project
docker compose up --build

# 프런트엔드
cd news_project/front && npm install && npm run dev
```

주요 환경 변수: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET`, `GOOGLE_CLIENT_ID/SECRET`, `KAKAO_CLIENT_ID/SECRET`, `TRACKING_INTERVAL_SEC`

## 기술 스택

`Python` `FastAPI` `PyTorch` `Transformers` `datasketch` `scikit-learn` `Node.js` `Express` `React` `Vite` `MySQL` `Docker Compose`
