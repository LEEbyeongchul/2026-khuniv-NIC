# 대학생 혜택 통합 서비스

> 내 주변 매장의 **결제수단별 할인**을 비교해 지출을 막고, 소득분위 기반 **장학금 매칭**으로 수입을 만드는 앱.
> 2026 경희대학교 Nexus Innovation Challenge — 05팀 (싱가폴킴)

```
지도 탭   위치 → 주변 매장 조회 → 카드·간편결제 혜택 비교 → "이 매장은 OO페이가 유리"
챗봇 탭   프로필 입력 → 자격 하드필터 → 장학금 랭킹 → 초안 생성 → 신청 기록 아카이빙
마이 탭   신청 이력 · 재사용 자기소개서 · 보유 카드
```

| | |
| :-- | :-- |
| 기간 | 2026.08 (약 4주) |
| 팀 | **4인** — 장학금 챗봇 / **지도·결제추천 · 데이터 · 프론트(본인)** |
| 데이터 | 매장 47 · 지역화폐/제휴 가맹점 1,213 · 카드 혜택 브랜드 단위 · 장학 공고 크롤링 |
| 스택 | Python 3 · FastAPI · SQLAlchemy · SQLite/PostgreSQL(pgvector) · React + Vite + TS |

### 역할 분담

| 담당 | 범위 |
| :-- | :-- |
| 장학금 트랙 | 매칭 엔진 · RAG · 챗봇 상태머신 · 신청서 플라이휠 |
| **지도·결제추천 / 데이터 / 프론트 (본인)** | **매장·혜택 도메인과 최적 결제 추천 · 카드 혜택 정규화 · 크롤러와 시드 파이프라인 · React 프론트 4개 화면** |

아래 1·2절은 제가 맡은 트랙의 기록입니다. 장학금 트랙 코드와 문서는 팀 공동 산출물입니다.

---

## 1. 무엇이 어려운 문제였나

"주변 편의점 할인 보여주기"는 쉬워 보이지만, **어느 결제수단이 실제로 유리한지 답하는 것**이 어렵습니다.

**카드 혜택과 지도 매장은 단위가 다릅니다.** 카드사는 `이마트24` 같은 **브랜드 단위**로 혜택을 걸고, 지도에는 `이마트24 생협점` 같은 **점포**가 찍힙니다. 이름이 다르니 그냥 조인하면 혜택이 하나도 안 붙습니다. 매장마다 혜택을 복제해 넣으면 붙기야 하지만, 카드 약관이 바뀔 때마다 수천 행을 고쳐야 합니다.

**할인율이 높은 쪽이 유리한 쪽이 아닙니다.** 카드 혜택 상당수에 `간편결제 제외` 조건이 붙어 있습니다. 카드 10%와 간편결제 5%가 있을 때 그 카드를 페이에 물려 쓰면 할인은 0%입니다. 숫자만 비교하면 사용자를 손해 보게 만듭니다.

**원본 표기가 제각각입니다.** 할인율이 `5~20` 같은 범위 문자열로, 한도가 `건당 1,000엔(JPY)`처럼 통화가 섞인 채로 들어옵니다. 그대로 숫자로 캐스팅하면 터지거나, 더 나쁘게는 조용히 틀립니다.

## 2. 어떻게 풀었나

### 브랜드 키로 조인하고, 접두어는 prefix 매칭으로 흡수

혜택을 매장마다 복제하지 않고 `cards × card_benefits`를 **`brand_key`로 조인**했습니다. `이마트24 생협` → `이마트24`처럼 접미어가 붙은 점포도 붙도록 표준 브랜드 키 목록과 prefix 매칭을 함께 씁니다. 약관이 바뀌면 브랜드 행 하나만 고치면 됩니다.

### 유리한 쪽을 API가 계산해서 내려준다

`간편결제 제외` 같은 배타 조건을 반영해 **간편결제 혜택과 카드 혜택 중 실제로 더 나은 쪽**을 `best_deal`로 계산합니다. 정렬도 둘 중 큰 값 기준입니다. 프론트는 판단하지 않고 받은 답을 보여주기만 합니다 — 같은 규칙이 두 곳에 흩어지지 않도록.

### 지저분한 원본은 적재 전에 정규화한다

`card_normalize.py`에서 복합 가맹점 문자열을 브랜드 목록으로 쪼개고, `5~20` 범위를 `(min, max)`로, 통화가 섞인 한도를 통화 구분 + 숫자로 분리합니다. 파싱 실패를 적재 시점에 드러내서, 조회 시점에 조용히 틀리지 않게 했습니다.

### 크롤링은 멱등하게, 이력을 남기며

공공·민간 어댑터를 `registry`로 등록하고 매월 1일 04:00 KST에 APScheduler가 돌립니다. 만료 공고를 `closed`로 내리고 당월+익월을 수집한 뒤 **`content_key` 기준 upsert**라 여러 번 돌려도 중복되지 않습니다. 실행마다 `CrawlRun` 이력을 남겨 무엇이 언제 몇 건 들어왔는지 추적됩니다. 시드 스크립트도 전부 멱등이라 `init_all`을 반복 실행해도 안전합니다.

### 로컬은 설치 없이, 배포는 벡터 검색까지

`app/core/types.py`에 **방언 독립 타입**을 두어 로컬은 SQLite(`data/app.db`), 배포는 `DATABASE_URL`만 바꿔 PostgreSQL + pgvector로 전환됩니다. 팀원이 DB 설치 없이 바로 받아 돌릴 수 있게 하려는 의도였고, 실제로 온보딩 비용이 거의 0이었습니다.

---

## 3. 저장소 구성

| 경로 | 내용 |
| :-- | :-- |
| `app/api/` | `stores` · `meta` · `me` · `chat` · `scholarships` · `ai` · `applications` · `admin` |
| `app/services/` | `card_normalize` · `matching` · `rag` · `chat`(상태머신) · `indexing` · `llm` · `scheduler` |
| `app/crawlers/` | 공공·민간 어댑터 · `date_parser` · `registry` · 월간 파이프라인 |
| `app/models/` | `store` · `card` · `local_benefit` · `scholarship` · `application` · `crawl_run` · `user` |
| `app/core/` | 설정 · DB 세션 · **방언 독립 타입**(SQLite ↔ PostgreSQL) |
| `app/scripts/` | `init_all` 및 개별 시드 (전부 멱등) |
| `frontend/src/pages/` | `OnboardingPage` · `MapPage` · `ChatPage` · `MyPage` |
| `legacy/` | 통합 전 정적 지도 서비스 원본 (`seed_stores`의 파싱 대상) |

**데이터 구조 요약**

- `stores` × `store_offers` — 편의점·카페·음식점·마트·베이커리·H&B와 결제수단별 할인. `category`로 지도 필터링
- `local_benefit_merchants` — 학생제휴 33 · 온누리 40 · 서울Pay+/제로페이 1,140. 원본 주소·조건을 보존하고 Kakao 주소검색으로 좌표 표시
- `cards` × `card_benefits` — 브랜드 단위 카드 혜택
- `scholarships` / `user_applications` × `application_documents` — 공고와 신청서(문항 단위)

## 4. 실행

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
| GET | `/stores/nearby` | 카테고리별 주변 매장·혜택 조회 및 **최적 결제 추천** |
| GET | `/stores/local-benefits` | 학생제휴 · 온누리 · 서울Pay+ · 제로페이 가맹점 조회 |
| GET | `/meta/options` | 카드·결제수단·통신사·카테고리 옵션 |
| POST | `/chat/message` | 챗봇 대화 (LLM + 백엔드 상태머신) |
| POST | `/scholarships/match` | 프로필 기반 장학금 매칭 |
| POST | `/ai/qa` · `/ai/draft` | 근거 기반 Q&A · 초안 생성 |
| POST | `/admin/crawl/run` · GET `/admin/crawl/runs` | 월간 크롤 수동 실행 · 이력 |

## 5. 남은 한계

- **간편결제 시드가 예시값입니다.** 매장별·기간별 실제 프로모션을 수집하지 못해 동일 할인율로 넣었습니다. 구조는 실제 데이터를 받을 수 있게 되어 있지만, 지금 숫자 자체는 시연용입니다.
- **프로필이 `localStorage`에 있습니다.** 사용자 인증을 붙이지 못해 기기를 바꾸면 사라집니다. 서버 이전이 필요합니다.
- **크롤러 커버리지가 2곳입니다.** 경희대 장학공지와 드림스폰만 실제 동작하고, 온통청년은 API 키 승인 대기 상태로 남았습니다.
- Alembic 마이그레이션 · 마감 리마인더 알림 · 관리형 PostgreSQL 배포 구성 미적용

## 6. 이 저장소에 대하여

4주간의 작업 저장소에서 **읽을 만한 것만 추렸습니다.**

| 제외 | 이유 |
| :-- | :-- |
| 발표 템플릿(pptx/pdf) · 마스코트 GIF | 코드와 무관 |
| 통합 전 루트에 흩어져 있던 중복 JSON·JS | `legacy/`에 동일 사본이 있어 제거 |
| 팀 내부 인수인계 문서 | 팀 안에서만 뜻이 통하는 기록 |

`.env.example`의 키 값은 전부 플레이스홀더입니다. 실제 키는 `.env`에만 넣습니다.

원본 팀 저장소: [`nxtcloud-edu/2026-khuniv-NIC-team05`](https://github.com/nxtcloud-edu/2026-khuniv-NIC-team05)
