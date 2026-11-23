# 바이오 CDMO 산업 이슈 대시보드 (중간프로젝트)

뉴스와 DART 공시로 바이오 CDMO 5개사(삼성바이오로직스, SK바이오사이언스, 프레스티지바이오로직스, 에스티팜, 바이넥스)의 이슈를 분석한다.

> **대시보드가 답해야 하는 질문**
> "이 산업에서 지금 무슨 일이 일어나고 있으며, 그 판단의 근거는 무엇인가."
>
> **도출한 결론** — 지금 CDMO 시장 현황은 **우호적**이다. 기회 기사가 위험 기사의 9배(2,186 대 234, CDMO 뉴스 4,727건)이고, 기회는 삼성바이오로직스의 폴리펩타이드 인수와 대형 수주, 에스티팜 올리고 수주, CDMO 특별법에, 위험은 미국 의약품 관세와 삼성바이오로직스 노사 갈등에 몰려 있다.

## 결과물

| 결과물 | 위치 |
|---|---|
| 대시보드 (배포) | https://mid-proj-bio-latest.onrender.com/ — Render 무료 요금제라 한동안 접속이 없으면 첫 접속이 느리다 |
| 리포트 | [`docs/REPORT.md`](docs/REPORT.md) · [`docs/REPORT.pdf`](docs/REPORT.pdf) — 분석 목적·데이터·EDA·AI 이슈 분석·공시 Q&A·대시보드·회고 |
| 발표자료 | [`docs/07_project-management/CDMO 이슈 대시보드 발표.pptx`](docs/07_project-management/CDMO%20이슈%20대시보드%20발표.pptx) — 24장, 사용자 흐름·화면별 설명 포함 |
| 설계·과정 문서 | [`docs/masterplan.md`](docs/masterplan.md)에서 시작. `docs/01_product-strategy` ~ `07_project-management` (전략·요구사항·데이터·AI·디자인·기술·관리) |
자주 찾는 문서: 기업 선정 근거 `docs/company_selection.md` · 데이터 구조 `docs/06_technical/DATABASE_SCHEMA.md` · EDA `docs/eda_report.md` · LLM 분류·검수 `docs/04_ai/AI_CLASSIFICATION.md`, `AI_EVALUATION.md` · 결정 기록 `docs/07_project-management/DECISIONS.md` · 배포 `docs/06_technical/DEPLOYMENT.md`

팀: `kevin110419` · `dtt-dtdt`(한주) · `10010197` — 역할 분담은 `docs/07_project-management/TASKS.md` 1절, 세션별 작업 기록은 루트의 `<닉네임>.md`

## 수행 단계

| 단계 | 수행 내용 |
|---|---|
| 데이터 수집·DB화 | DART OpenAPI 기반 공시 수집, 뉴스·공시 통합 저장 |
| EDA·시계열 분석 | 기사량 추이, 이슈 급증 시점 탐지 |
| LLM·RAG | 이슈 추출·감성 분류, 공시 문서 질의응답 |
| 스토리텔링 시각화 | 의사결정 관점의 대시보드 구성 |

## 디렉터리

| 경로 | 내용 |
|---|---|
| `02_BIO_news_3y/` | 제공 뉴스 CSV (2023-10-19 ~ 2026-10-19) |
| `03_CDMO_news_3y/` | CDMO 키워드로 재분류한 뉴스 통합본 (제공 + 추가 수집) |
| `collect/` | 수집 계층 — DART 공시, 추가 뉴스. 응답 원본을 `data/raw/` 에 저장 |
| `db/` | 적재 계층 — 통합 스키마(`schema.sql`)와 DB 구축(`build_db.py`) |
| `analysis/` | 분석 계층 — 기업 선정용 공시 가중 점수, 뉴스 통합·재분류, 텍스트 정제(`clean_text.py`), EDA(`eda.py`) |
| `rag/` | 공시 RAG — 색인(`build_index.py`), 질의응답(`qa.py`), 평가(`eval_rag.py`) |
| `tests/` | 대시보드 통합 점검 — 7개 화면 × 필터 조합 자동 실행(`check_dashboard_filters.py`, API 호출 없음). 결과는 `docs/07_project-management/TEST_PLAN.md` |
| `dashboard/` | Streamlit 대시보드 — 실행 파일(`app.py`), 공통(`core/`: 화면 부품·필터·데이터 읽기·색), 화면(`views/` S0~S6). 테마는 루트 `.streamlit/config.toml`, 테마로 안 되는 카드·버튼·결론 띠 스타일은 `core/style.py`(`DESIGN.md` 기준) |
| `data/raw/` | 수집 원본 (JSON, JSONL, zip) |
| `data/processed/` | 분석 산출물 — 기업 선정 점수, EDA 집계표(`eda_*.csv`), LLM 결과(`sentiment_llm.csv`·`issues_llm.csv`·`issue_groups.csv`·`modality_llm.csv`·`title_ko.csv`, 기사 URL 키), 뉴스-공시 연결(`news_disclosure_links.csv`), 수주 계약 금액(`contract_amounts.csv`), 요약 카드(`summary_cards.json`) |
| `data/eval/` | 표본 검수·평가 — 감성·이슈·모달리티·매칭·번역 표본과 RAG 평가 결과 |
| `data/db/` | 통합 DB `bio_cdmo.sqlite` (git 제외, 아래 순서로 재생성) |
| `chroma_db/` | 공시 RAG 색인 (git 제외, 약 692MB. 아래 "공시 RAG" 순서로 만들거나 팀원에게 폴더를 받는다) |
| `docs/` | 리포트(`REPORT.md`·`REPORT.pdf`), 01~07 섹션 문서, EDA 리포트(차트는 `docs/figures/eda/`, 리포트용 그림은 `docs/figures/report/`) |
| `.streamlit/`, `DESIGN.md` | 대시보드 테마(`config.toml`)와 디자인 기준(스타벅스 디자인 시스템 기반) |
| `Dockerfile`, `Dockerfile.data`, `requirements-app.txt` | 배포 이미지(앱 / 비공개 데이터)와 실행용 패키지 목록 — `docs/06_technical/DEPLOYMENT.md` |
| `CLAUDE.md`, `<닉네임>.md` | 협업 규칙(변경 전 확인·세션 기록)과 팀원별 작업 기록 |

## 기술 스택

수집·적재(`collect/`, `db/`)는 표준 라이브러리만 사용한다. 분석·LLM·대시보드 단계는 아래 패키지를 쓴다. 버전은 `requirements.txt` 참고.

| 영역 | 사용 도구 |
|---|---|
| 저장·처리 | SQLite, `pandas`, `numpy`, `SQLAlchemy` |
| EDA·시계열 | `statsmodels`, `ruptures`, `scikit-learn`, `kiwipiepy`(한국어 형태소 분석) — 급증 판정은 라이브러리 대신 직접 쓴 규칙(주별 z ≥ 3, `analysis/eda.py`) |
| 시각화 | `matplotlib`, `seaborn`, `plotly` |
| LLM·RAG | `openai`(감성 분류·RAG), `langchain`, `chromadb` |
| 대시보드 | `streamlit` (실행용 패키지만 `requirements-app.txt`) |
| 배포 | Docker, GitHub Container Registry(비공개), Render 웹 서비스 |

## 준비

- Python 3.10 이상 (`requirements.txt` 는 3.12 기준으로 고정).
- 가상환경을 만들고 패키지를 설치한다.

```bash
python -m venv .venv
```

```bash
.\.venv\Scripts\Activate.ps1
```

(macOS / Linux: `source .venv/bin/activate`)

```bash
pip install -r requirements.txt
```

- `.env.example` 을 복사해 프로젝트 루트에 `.env` 를 만들고 키를 넣는다. (`.gitignore` 등록됨)

```
DART_OPEN_API=발급받은_DART_인증키
OPENAI_API_KEY=발급받은_OpenAI_API_키
```

## 실행 순서 — 통합 DB 구축

모든 수집 스크립트는 받은 파일을 건너뛰므로 중간에 끊겨도 다시 실행하면 이어서 받는다.

1. 기업 코드와 후보 14개사 공시 목록 (기업 선정 단계에서 실행, `companies.json` 생성)

```bash
python collect/collect_dart_list.py
```

2. 5개사 기업명 뉴스 (구글 뉴스 RSS)

```bash
python collect/collect_news.py company
```

```bash
python collect/collect_news_selected.py
```

3. 5개사 공시 목록과 원문 (제공 뉴스와 같은 기간)

```bash
python collect/collect_dart_selected.py
```

4. CDMO 키워드 뉴스 추가 수집 (구글 뉴스 RSS, 20~30분)

```bash
python collect/collect_news_cdmo.py
```

5. 해외(영어) 뉴스 추가 수집 — CDMO 지정학 이슈를 구글 뉴스 미국판으로 검색 (`data/raw/news_global/`, 영어 원문 저장)

```bash
python collect/collect_news_global.py
```

6. 뉴스 통합본 생성 — 제공·팀원 수집(`data/raw/cdmo_*.csv`)·구글 뉴스 수집분(해외 포함)을 합치고 CDMO 키워드로 재분류 (`03_CDMO_news_3y/`, 설명은 `docs/news_sort.md`)

```bash
python analysis/build_cdmo_news.py
```

7. 통합 DB 생성 — 6번의 통합본과 3번의 공시를 적재. 뉴스 제목·본문을 정제해 `news_clean` 테이블에 함께 싣는다 (규칙은 `analysis/clean_text.py`)

```bash
python db/build_db.py
```

8. EDA — 기사량·공시 추이와 이슈 급증 시점을 집계하고 차트를 만든다 (`data/processed/eda_*.csv`, `docs/figures/eda/`, 해석은 `docs/eda_report.md`). pandas·matplotlib이 필요하다

```bash
python analysis/eda.py
```

기간은 `collect/config.py` 의 `DB_START`, `DB_END` 로 정한다. 값을 바꾸면 `data/raw/dart/list_selected/` 를 비우고 3번부터 다시 실행한다.

## 실행 순서 — LLM 분석 결과

통합 DB(위 7번)가 있어야 한다. 결과는 `data/processed/` 에 기사 URL 키 CSV로 저장되어 DB를 다시 만들어도 그대로 붙고, 대시보드는 이 파일만 읽는다. LLM 단계는 `.env` 의 `OPENAI_API_KEY` 를 쓰며 **API 비용이 든다** — 각 스크립트를 먼저 `--dry-run` 으로 실행해 건수와 예상 비용을 확인한다. 같은 모델·프롬프트 버전으로 이미 끝난 기사는 건너뛰므로 끊겨도 다시 실행하면 된다. 프롬프트·결과는 `docs/04_ai/AI_CLASSIFICATION.md`, 표본 검수는 `docs/04_ai/AI_EVALUATION.md`.

```bash
python analysis/label_sentiment.py --all       # 감성(영향) 기회·위험·중립 → sentiment_llm.csv
python analysis/extract_issues.py --all        # 이슈 추출 → issues_llm.csv
python analysis/group_issues.py                # 같은 사건 이름 묶기 → issue_groups.csv
python analysis/tag_modality.py --all          # 모달리티 태깅 → modality_llm.csv
python analysis/translate_titles.py --all      # 영어 제목 번역 → title_ko.csv
```

LLM을 쓰지 않는 단계:

```bash
python analysis/match_news_disclosure.py       # 규칙 기반 뉴스-공시 연결 → news_disclosure_links.csv
python analysis/extract_contract_amounts.py    # 수주 공시 계약 금액(정규식) → contract_amounts.csv
python analysis/build_summary_cards.py         # 요약 화면 결론·카드 → summary_cards.json
```

## 실행 순서 — 공시 RAG (공시 Q&A)

통합 DB(위 7번)가 있어야 한다. `.env` 의 `OPENAI_API_KEY` 를 쓰며 **API 비용이 든다.** 설계는 `docs/04_ai/NEWS_DISCLOSURE_MATCHING.md` 4절, 평가 결과는 `docs/04_ai/AI_EVALUATION.md` 6절.

1. 색인 — 공시 본문을 잘라 임베딩하고 `chroma_db/` 에 저장한다. 청킹·임베딩·적재가 한 번에 일어나며 따로 띄울 서버는 없다. 먼저 `--dry-run` 으로 청크 수와 예상 비용을 확인한다 (전체 864건 → 36,548청크, 약 15분, 가격표 기준 약 $0.58). 중간에 끊기면 같은 명령을 다시 실행한다

```bash
python rag/build_index.py --dry-run
python rag/build_index.py
```

2. 질의응답 — 질문 한 번에 임베딩 1회와 답변 LLM 1회를 호출한다. 근거 공시(공시명·제출일·링크)를 함께 보여 주고, 근거가 없으면 거절한다. 대시보드에서는 `rag/qa.py` 의 `ask()` 를 불러 쓴다

```bash
python rag/qa.py "SK바이오사이언스의 RSV 예방항체 기술도입 계약의 상대방은?"
```

3. 평가 — 질문 20개(`data/eval/rag_questions.csv`)로 검색 정확도와 거절 정확도를 잰다 (`data/eval/rag_eval_result.md`). `--rescore` 는 호출 없이 저장된 결과로 집계만 다시 만든다

```bash
python rag/eval_rag.py
```

## 실행 — 대시보드

저장소 루트에서 실행한다(루트의 `.streamlit/config.toml` 테마를 읽는다). 통합 DB(`data/db/bio_cdmo.sqlite`)가 있어야 하고, 공시 Q&A 화면은 `chroma_db/` 와 `.env` 의 `OPENAI_API_KEY` 도 필요하다. 없으면 그 화면만 "설정 확인" 안내를 띄우고 다른 화면은 동작한다. Q&A는 질문할 때만 API를 호출한다(질문 한 번에 1센트 미만).

```bash
streamlit run dashboard/app.py
```

요약(S0) 화면의 결론 문장과 기회·위험 카드는 `data/processed/summary_cards.json` 을 읽는다. 카드 주제·문구는 `analysis/build_summary_cards.py` 안에 정해 두었고(팀 확인), 근거 기사·건수·기간은 실행할 때 데이터에서 뽑는다(LLM 호출 없음). 감성·이슈 결과나 DB가 바뀌면 다시 만든다(위 "LLM 분석 결과" 절).

필터 반영 점검 — 7개 화면을 필터 17조합으로 자동 실행한다(119회, API 호출 없음. 결과는 `docs/07_project-management/TEST_PLAN.md`).

```bash
python tests/check_dashboard_filters.py
```

화면 구성 (2026-11-23, 모두 구현됨):

| 화면 | 답하는 질문 | 구성 |
|---|---|---|
| 공통 | — | 메뉴(산업 흐름·경쟁·근거 확인), 사이드바 필터(기간·5개사·CDMO 키워드 6종, 화면을 옮겨도 유지), 차트 아래 표 보기, 화면별 데이터 범위·한계 |
| S0 요약 | 지금 주목할 기회와 위험은? | 결론 띠("지금 CDMO 시장 현황은 우호적" — 한쪽 기사가 2배 이상이면 그쪽으로 판단), 지표 4개(기회·위험 기사, 연결 공시, 급증 시점, 최근 3개월 증감), 월별 기회 vs 위험, 공시에 물어보기, 기회 5·위험 3 카드("자세히 →" 누르면 카드 조건을 필터로 넣고 해당 화면으로), 최근 주요 공시 |
| S1 이슈·트렌드 | 가장 많이 다뤄지는 이슈, 새로 뜨는 이슈는? | 기사량 추이(월/주, 출처별/키워드별, 키워드 검색 출처 제외), 급증 시점 목록과 대표 기사·같은 시기 공시, 부상 이슈(직전 3개월 대비) |
| S2 규제·정책 | 정책·규제 변화는 기회인가 위험인가? | 기회/위험/중립 지표, 월별 감성 추이, 판단 이유가 붙은 기사 타임라인(영어 기사는 번역 제목), 언급 기업(5개사) |
| S3 기술·생산 | 어떤 모달리티·생산기술이 성장하나? | 모달리티별 언급 추이, 기업 × 모달리티 히트맵(기사 수/기업 내 비율), 증설 공시 |
| S4 기업 비교 | 경쟁사의 수주·증설·투자는 어떻게 변하나? | 주요 분류별 공시 건수, 기업별 공시 타임라인, 수주 계약 금액 추이(정정 반영) |
| S5 뉴스-공시 연계 | 뉴스의 변화가 공시로 확인되나? | 연결 지표(연결 없는 기사 비율 46.6%), 기업별 기사량과 공시 시점, 이슈별 관련 공시 |
| S6 공시 Q&A | 공시 원문에 근거한 답은? | 질문 → 답변과 근거 공시(공시명·접수일·DART 링크·인용 구절), 근거가 없으면 "공시 근거 없음" + 관련 뉴스, 질문 기록 |

## 배포

배포 주소: https://mid-proj-bio-latest.onrender.com/

대시보드를 Docker 이미지로 만들어 GitHub Container Registry(비공개)에 올리고, Render 웹 서비스가 그 이미지를 받아 공개 URL로 띄운다. 비공개 데이터(통합 DB·공시 색인·기사 원문이 든 산출물)는 별도 데이터 이미지(`Dockerfile.data`)에 넣고 앱 이미지(`Dockerfile`) 빌드 때 합친다. 이미지 빌드·push 와 Render 배포는 수동이다. 순서와 결정 사항은 `docs/06_technical/DEPLOYMENT.md`.

## 기업 선정 근거 재현

`docs/company_selection.md` 7절 참고.

