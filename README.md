# 대학생 혜택 통합 서비스 (TMI)

근처 매장에서 어떤 카드나 간편결제를 쓰면 좋은지 알려 주고, 조건에 맞는 장학금을 찾아 주는 웹 서비스입니다.

2026 경희대학교 넥스트클라우드 이노베이션 AI챌린지에서 05팀(싱가폴킴, 4명)으로 약 4주 동안 만들었고 우수상을 받았습니다. 이후 발전시킨 버전은 [about_money](https://github.com/Song-exp/about_money)에 있습니다.

- 지도: 근처 매장의 결제수단별 할인을 비교합니다.
- 챗봇: 프로필에 맞는 장학금을 찾고 신청서 초안을 써 줍니다.
- 마이페이지: 신청 이력, 자기소개서, 보유 카드를 관리합니다.

사용 기술: FastAPI, SQLAlchemy, SQLite/PostgreSQL(pgvector), React, TypeScript, Vite

## 나의 역할

지도와 결제 추천, 카드 혜택 데이터 정리, 크롤러, React 화면 4개를 맡았습니다. 장학금 매칭과 챗봇은 다른 팀원이 만들었습니다.

### 카드 혜택과 매장 연결

카드 혜택은 `이마트24`처럼 브랜드 이름으로 되어 있는데 지도에는 `이마트24 생협점`처럼 지점 이름으로 나옵니다. 브랜드 이름으로 시작하는 지점을 찾아 연결했습니다. 혜택이 바뀌면 브랜드 쪽만 고치면 됩니다.

### 결제수단 추천

카드 혜택 중에는 간편결제로 쓰면 할인이 안 되는 것이 많습니다. 할인율만 비교하면 틀린 추천이 나와서, 이 조건까지 확인해 더 나은 쪽을 골라 줍니다.

### 데이터 정리

할인율이 `5~20`처럼 범위로 적혀 있거나 한도에 엔화가 섞여 있는 경우가 있었습니다. DB에 넣기 전에 최솟값과 최댓값, 통화를 나눠서 저장했습니다.

## 실행

**백엔드**

```bash
pip install --only-binary=:all: -r requirements.txt
cp .env.example .env          # DEEPSEEK_API_KEY 등 (없으면 규칙기반 폴백으로 동작)

python -m app.scripts.init_all            # 매장·가맹점·카드혜택·샘플장학금 멱등 적재
python -m uvicorn app.main:app --reload   # http://localhost:8000/docs
```

`init_all`의 장학금 모드는 `sample`(기본, 외부 통신 없음) · `crawl` · `skip`. 크롤 대상 월은 `--month 2026-08 --month 2026-09`처럼 반복 지정합니다.

**프론트엔드**

```bash
cd frontend
npm install
cp .env.example .env          # VITE_KAKAO_MAP_KEY 발급 후 입력
npm run dev                   # http://localhost:5173
```

로컬 DB는 SQLite(`data/app.db`)라 별도 설치가 필요 없습니다. 개발 중 `/api` 요청은 Vite 프록시로 백엔드(8000)에 전달됩니다.

**주요 엔드포인트**

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/stores/nearby` | 카테고리별 주변 매장·혜택 조회 및 최적 결제 추천 |
| GET | `/stores/local-benefits` | 학생제휴 · 온누리 · 서울Pay+ · 제로페이 가맹점 조회 |
| GET | `/meta/options` | 카드·결제수단·통신사·카테고리 옵션 |
| POST | `/chat/message` | 챗봇 대화 (LLM + 백엔드 상태머신) |
| POST | `/scholarships/match` | 프로필 기반 장학금 매칭 |
| POST | `/ai/qa` · `/ai/draft` | 근거 기반 Q&A · 초안 생성 |
| POST | `/admin/crawl/run` · GET `/admin/crawl/runs` | 월간 크롤 수동 실행 · 이력 |

## 폴더

| 경로 | 내용 |
| :-- | :-- |
| `app/api/` | API |
| `app/services/` | 카드 혜택 정리, 장학금 매칭, 챗봇 |
| `app/crawlers/` | 장학 공고 크롤러 |
| `app/scripts/` | 초기 데이터 적재 |
| `frontend/src/pages/` | 온보딩, 지도, 챗봇, 마이페이지 |
| `legacy/` | 합치기 전 지도 서비스 |

매장 47곳과 학생 제휴, 온누리, 서울Pay+·제로페이 가맹점 1,213곳이 들어 있습니다.

## 한계

- 간편결제 할인율은 시연용 예시 값입니다. 실제 프로모션은 수집하지 못했습니다.
- 로그인이 없어 프로필이 브라우저에만 저장됩니다.
- 장학금 크롤러는 경희대 장학공지와 드림스폰만 동작합니다.

[팀 저장소](https://github.com/nxtcloud-edu/2026-khuniv-NIC-team05)에서 코드 위주로 정리한 저장소입니다.
