# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

DART 전자공시를 AI가 일반인 친화적으로 요약해 보여주는 Django 웹서비스. **`PLAN.md`가 전체 기획의 단일 출처**이며, 아키텍처 결정(스키마, 폴링 전략, 확장 설계, 로드맵)은 반드시 PLAN.md와 일치시켜야 한다.

**진행 상황 (PLAN.md 9장 기준):** 0단계 셋업 · 1단계 수집 · 2단계 AI 요약 · 3단계 웹 조회 · 4단계 검수 워크플로우 · 5단계 요약 자동 교정 · 6단계 배포까지 **완료**(PR #21까지 머지, 요약 146건 전량 v4). 로드맵이 한 번 재편되었다 — 5단계가 신설되면서 배포가 6단계로 밀렸다(PLAN.md 9.1). **서비스는 https://dartaisite.duckdns.org 에서 상시 운영 중이다**(이슈 #16 → PR #17): Lightsail 1GB + Ubuntu 24.04 + Docker Compose + SQLite(WAL) + Caddy + 호스트 cron. 구성 근거와 기각한 대안은 **PLAN.md 9.2**에 있으니 배포 관련 판단은 거기서 확인할 것. 배포 문서는 셋으로 나뉜다 — **PLAN.md 9.2**(결정 기록) · **DEPLOY.md**(무엇을 왜 이렇게 만들었나, 소개용) · **docs/RUNBOOK.md**(구축·장애 대응·복원 절차). **7단계 준실시간화까지 완료**(이슈 #22 · PR #23~#31 머지 · 이슈 종료 2026-09-09): 공시 노출 지연을 24시간 → **약 1분 20초**로 줄였다(목표 3분. 접수 → 감지 최대 1분 → 처리 21초의 계산값이며, 실측된 21초는 원문이 준비된 시점부터 화면 노출까지다 — 주의 1 · PLAN.md 9.3). 서버에서는 `deploy/pipeline.sh`가 수집~요약을 한 번에 잇고, cron이 **평일 09~18시 1분 / 그 외 1시간 / 07:05 전체 폴링**으로 부른다. **구성 판단은 반드시 PLAN.md 9.3을 먼저 볼 것** — 4.5의 원안(Celery·Redis·PostgreSQL·ASGI)은 측정 이전 설계라 **채택하지 않았다**. 실측(요약 피크 590MB · 쓰기 주체 1 · 데이터 10.7MB · 월 45건)에 근거해 **인프라를 그대로 두고 cron 주기 단축 + `flock` + 클라이언트 폴링으로 풀었다**. Celery/PostgreSQL 전환 조건은 9.3에 명시돼 있으니, 그 선을 넘지 않는 한 도입하지 말 것. **1분 주기가 만든 제약:** 실패 재시도가 곧 폭주라 원문 확보와 요약 생성 양쪽에 시도 상한이 있다(`fetch_documents.MAX_FETCH_ATTEMPTS` · `models.MAX_SUMMARY_ATTEMPTS`). 새 실패 경로를 만들 때 상한을 함께 둘 것. **재시도 정책의 단일 출처는 `disclosures/retry_policy.py`다** — 두 명령과 `pending_work`가 모두 그것을 본다. 원문 확보 사다리는 2026-09-11에 6회(31시간)에서 **63회(24시간, 첫 30분은 1분 간격)**로 다시 짰다 — **사다리 간격이 곧 노출 지연의 최악값**인데 DART 한도 여유가 97%였다(PLAN.md 9.3). 간격을 손볼 때는 호출 수가 아니라 **매분 늘어나는 Django 프로세스**를 먼저 볼 것. **만기 판정은 시도 시각의 초를 버린다**(`is_retry_due`) — cron이 매분 00초에만 뜨므로 초가 남아 있으면 만기가 분 중간에 걸려 그 눈금을 통째로 버린다. 실제로 1분 칸이 2분마다 돌고 있었다(2026-09-15 발견, 이슈 #38). 재시도 간격을 시간 단위로 바꿀 때 이 전제를 깨지 말 것. **8단계까지 완료했다 — 2026-09-23에 운영 반영을 마쳤다(이슈 #44, PLAN.md 9.4, RUNBOOK 4장)** — 운영자가 고른 반도체 10곳 대신 **사용자가 카카오 로그인 후 관심 기업을 고르고**(계정당 10곳), 요약은 **누군가 요청한 공시만** 만든다(월 AI 비용 상한 $7). 반도체 10곳 운영은 중단하되 **기존 요약은 지우지 말 것.** 회원 기능은 `accounts` 앱에 있고, 저장하는 개인정보는 카카오 회원번호와 닉네임뿐이다 — allauth는 이메일을 extra_data와 **별도 경로**(`User.email`·`EmailAddress`)로도 저장하므로 둘 다 막혀 있다(`accounts/adapter.py`). 수집 항목을 늘리면 `accounts/templates/accounts/privacy.html`도 함께 고칠 것. **추적 대상(`Company.is_active`)은 사람이 켜지 않는다** — 한 명 이상이 관심 기업으로 고르면 켜지고 아무도 안 보면 꺼진다. 정책의 단일 출처는 `disclosures/watchlist.py`(계정당 10곳 · 하루 추가 20번 · 백필 30일)이고, `seed_companies`는 운영에서 쓰지 않는다. 기업 검색은 DART가 아니라 하루 1회 받아 둔 사본(`ListedCorp`, `sync_listed_corps`)만 본다. 새로 추적하는 기업의 백필은 **기업 1곳에 DART 10회**라 실행당·하루 상한이 있다(`poll_dart.BACKFILL_*`). **자동 요약은 없다** — 원문 확보·요약·`pending_work`가 모두 `summary_requested_at`이 있는 공시만 본다(`retry_policy.unfetched_targets`·`unsummarized_targets`). 이 조건을 빼면 사용자가 관심 기업을 늘리는 만큼 돈이 나간다. **월 AI 비용 상한의 단일 출처는 `disclosures/ai_budget.py`**(기본 $6.5)이고 장부는 `AiUsage`다 — OpenAI를 부르는 새 경로를 만들면 반드시 `on_usage` 콜백으로 장부에 적을 것. 적지 않으면 상한이 그 비용을 모른다. 밤·주말에는 `pipeline.sh --requests`가 매분 요청만 처리하고, 정각 감지·전체 폴링은 `--wait`로 잠금을 기다린다(9.3 주의 3). 웹이 DB에 쓰기 시작하므로 9.2 PostgreSQL 전환 트리거 3번과 9.3 Celery 전환 조건 3번에 닿았으나 **둘 다 유지하기로 했다**(9.4) — 버튼은 요청을 DB에 표시만 하므로 Celery를 넣어도 사용자가 보는 흐름이 같고, 줄어드는 대기는 평균 30초인데 메모리 +245MB와 PostgreSQL 동반 전환이 따라온다. 다시 볼 시점은 9.3 조건 1·2·4가 실제로 측정될 때다. **9단계까지 완료했다 — 화면 디자인·정보 구조(PLAN.md 9.5, 2026-10-16).** 프런트엔드 프레임워크(React·Vue 등)는 **도입하지 않는다** — 재배포가 1GB 서버에서 `docker compose up -d --build`로 돌아 npm 빌드를 얹으면 배포마다 OOM 위험이고, 상호작용이 셋(로그인·기업 추가·요약 요청)뿐이며 나머지는 읽는 화면이다. 빌드 체인·외부 CDN을 추가하지 말 것 — 글꼴은 Pretendard 가변 폰트를 **자체 호스팅**한다. 중간 단계는 htmx·Alpine이고 다시 볼 조건 4개는 9.5에 있다. 자바스크립트는 둘뿐이다(`live-updates.js` 자동 갱신 · `ui.js` 좁은 화면 메뉴와 절 탭) — **둘 다 없어도 화면이 동작해야 한다.** 디자인을 바꿀 때도 **면책 문구 전 페이지 노출(`base.html`)·요약 옆 DART 원문 링크·중요도 3단계와 검수 상태가 서로 구분되는 것**은 유지한다. 다만 **구분하는 수단이 색에서 모양으로 바뀌었다** — 중요도는 게이지의 **칸 수**(3/2/1), 검수 상태는 **8px 네모**(초록=검토됨 · 속 빈=미검수 · 주황=수치 확인 · 점선=요약 대기)다. 전에는 둘 다 색 배지라 한 줄에 넷이 늘어서면 무엇이 중요도인지 알 수 없었다. 색을 더하는 방향으로 되돌리지 말 것. 세 화면이 `_summary_signals.html` 하나를 공유하므로 신호가 어긋나지 않는다. **파랑(`#1c69d4`)이 서는 자리는 셋뿐이다** — 채움 1차 버튼 · 머리말의 현재 메뉴 · 키보드 초점. 본문 링크와 켜진 필터 칩은 먹이다(대비 때문이 아니라 파랑의 뜻을 하나로 묶기 위해서다). 외형의 단일 출처는 저장소 루트의 **`DESIGN.md`**이고 `style.css`가 그 토큰을 옮겨 둔 것이다(주석의 `{...}`가 원 토큰 이름). 색·크기를 바꿀 때는 `style.css`가 아니라 DESIGN.md를 먼저 본다. DESIGN.md가 통째로 바뀌면 브랜드가 바뀌는 것이므로 CSS도 전면 재작성한다 — 실제로 9단계에서 두 번 그렇게 했다. **화면을 손볼 때는 반드시 브라우저로 띄워 놓고 할 것** — 테스트 571개가 모두 통과하는 상태에서 눈으로만 잡히는 결함 일곱을 고쳤다(PLAN.md 9.5 표). **10단계까지 완료했다 — 운영 모니터링(PLAN.md 9.6, 이슈 #56 · PR #57, 2026-10-27 운영 반영).** 판정은 "실패"가 아니라 **"마지막 성공이 너무 오래됨"**으로 한다 — 큰 사고 셋이 모두 실패가 아니라 아예 돌지 않은 것이었다. **판정의 단일 출처는 `disclosures/health.py`**이고, 메일(`check_health`, cron 10분)과 대시보드(`/admin/monitoring/`)가 같은 함수를 쓴다. `health.py`의 감지 기한 상수는 crontab 일정을 옮겨 적은 것이라 **cron 일정을 바꾸면 함께 고칠 것.** 헛도는 실행은 DB에 쓰지 않는다(`JobStatus`는 종류별 한 행, `PipelineRun`은 일이 있었던 실행만). 파이프라인 밖의 기록(백업·점검)도 같은 `flock`을 잡는다 — 쓰기 주체는 여전히 하나다. 알림 메일은 **운영자에게만** 간다(`ALERT_EMAIL_TO`) — 사용자 이메일은 수집하지 않는다. 서버가 통째로 죽는 경우는 외부 UptimeRobot이 맡는다. **미착수:** Celery/Redis. **주의 1:** 7단계 수치는 2026-09-09 첫 실제 요약에서 측정됐다 — 원문 확보+요약 생성 **21초**(목표 3분), **$0.0241/건**(월 $1.08 추정), 호출량 614회/일, 감지 누락 0건(PLAN.md 9.3). **요약 중 메모리 피크는 2026-09-14에 측정됐다 — 최저 가용 269MB**(목표 200MB 이상, 요약 1건이 약 100~125MB를 쓴다). `pipeline.sh`가 일이 있는 실행에서만 2초 간격으로 재고 `메모리 최저 가용 …MB` 한 줄을 남긴다. **7단계에 미측정으로 남은 항목은 없다.** 원문 공개 지연 분포도 쌓이기 시작했다 — 2분 / 6~8분 / 22~83분(PLAN.md 9.3). **주의 2:** 서버는 UTC였다 — 파이프라인이 한국시간 16:00에 돌고 있었고 2026-09-01에 `Asia/Seoul`로 고쳤다. cron은 OS 시간대를, Django는 `TIME_ZONE`을 따른다. **주의 3:** cron 일정을 손볼 때는 **같은 분에 두 줄이 겹치지 않는지** 확인할 것 — 겹치면 `flock`에 밀린 쪽이 "정상"을 찍고 종료 0으로 끝나 조용히 죽는다. 실제로 전체 폴링이 이틀간 한 번도 돌지 못했다(PLAN.md 9.3). **주의 4:** 파이프라인의 조기 종료를 손볼 때는 **재시도 대기 건이 함께 잘리지 않는지** 볼 것 — `pipeline.sh`가 "신규 없음"에 곧바로 끝내는 바람에 재시도 사다리가 5일에 6번으로 늘어져 있었다(2026-09-08 발견, PLAN.md 9.3). 지금은 `pending_work`에 물어보고 끝낸다. **주의 5:** 재구축 리허설을 2026-09-16에 실시했다(이슈 #42, PLAN.md 9.1-(5)) — `deploy/restore.sh`는 수정 없이 돌았고 **문제는 전부 절차 문서 쪽이었다**(구멍 5개). RUNBOOK 6장이 2.7·2.9의 단계를 건너뛰어, 시간대·`data` 소유권·`/var/log/dart`가 빠진 서버가 만들어졌다. **6장을 고칠 때는 2.7·2.9와의 참조 관계를 깨지 말 것.** 고정 IP 재연결(6장 2번)만은 운영을 내려야 해 여전히 미검증이다.

## 명령어

가상환경은 `venv/`에 있고, Windows에서는 `.\venv\Scripts\python.exe`로 직접 실행한다.

```powershell
.\venv\Scripts\python.exe manage.py runserver        # 개발 서버
.\venv\Scripts\python.exe manage.py makemigrations   # 마이그레이션 생성
.\venv\Scripts\python.exe manage.py migrate
.\venv\Scripts\python.exe manage.py test             # 테스트 전체 — disclosures + accounts (단일: test disclosures.tests.TestClass.test_method)
.\venv\Scripts\python.exe manage.py seed_companies   # 반도체 10개 기업 시드 + corpCode.xml로 corp_code 매핑
.\venv\Scripts\python.exe manage.py poll_dart --days 3  # DART 공시 폴링·적재 (멱등)
.\venv\Scripts\python.exe manage.py poll_dart --bgn 20260101 --end 20260630  # 임의 구간 백필 (89일 창으로 자동 분할)
.\venv\Scripts\python.exe manage.py apply_selection --dry-run   # 요약 대상 선별 정책 적용
.\venv\Scripts\python.exe manage.py fetch_documents --limit 5   # 선별 대상 원문 확보·전처리 (원문은 크다, --limit 먼저)
.\venv\Scripts\python.exe manage.py revalidate_summaries        # 저장된 요약 재검증 (LLM 미호출, 멱등)
```

파이프라인 순서: `poll_dart` → `apply_selection` → `fetch_documents` → `summarize_disclosures` → (`revalidate_summaries`).
서버에서는 이 넷을 `deploy/pipeline.sh`가 한 번에 잇고 `flock`으로 중복 실행을 막는다 — 주기를 줄여도 **DB에 쓰는 프로세스는 하나**이며, 이것이 SQLite를 유지하는 근거다(PLAN.md 9.3).

**⚠ `summarize_disclosures`는 비용이 발생하는 유일한 명령이며, 에이전트 실행이 훅으로 차단된다** (`.claude/hooks/block_llm_calls.py`). 실행은 사용자가 직접 판단해 수행한다. 요약 품질·검증기 수정 효과는 LLM을 부르지 않는 `revalidate_summaries`로 측정한다.

`DART_API_KEY`는 `.env`에서 로드된다(`settings.DART_API_KEY`). 키가 없으면 DART 호출 명령은 `DartApiError`로 실패한다.

## 아키텍처

### 핵심 설계 원칙 (PLAN.md 전반을 관통)

**사용자 요청과 DART API 호출의 완전 분리.** 웹 요청은 항상 로컬 DB에서만 읽고, DART API는 수집 파이프라인(`poll_dart`)만 호출한다. DART 호출 수는 사용자 트래픽과 무관해야 하며, 이 원칙을 깨는 코드(뷰에서 DART 직접 호출 등)를 넣지 말 것.

### 데이터 흐름

```
poll_dart (관리 명령, 추후 Celery 태스크로 이전 예정)
  → dart.py: list.json을 corp_code 없이 날짜 범위로 전체 조회 (페이지네이션)
  → 로컬에서 추적 기업(Company.is_active)만 필터링   ← 기업 수가 늘어도 호출 수 불변 (PLAN.md 12.2)
  → Disclosure.get_or_create(rcept_no=...)          ← rcept_no unique가 멱등성·중복 요약 방지의 근간
apply_selection  → 요약 대상 선별 (selection.py)
fetch_documents  → document.xml 원문 확보·전처리 (대형 서식은 KEY_SECTIONS_BY_TYPE로 섹션 추출)
summarize_disclosures → LLM 요약 → DisclosureSummary   ← 비용 발생 지점, 공시당 1회
revalidate_summaries  → 원문 대조 재검증 (LLM 미호출)
```

### 모델 체인 (disclosures/models.py)

`Sector → Company → Disclosure → DisclosureSummary(OneToOne)`. 요약은 공시당 정확히 1회 생성 후 영구 재사용하는 것이 LLM 비용 통제의 핵심(PLAN.md 11). 요약을 **삭제하지 않고 감추는**(`is_published`/`hidden_reason`) 이유도 같다 — 지우면 재수집 시 LLM을 다시 부른다.

검수는 Django admin에서 수행하며, `templates/admin/disclosures/disclosuresummary/`의 `change_form.html`·`_review_panel.html`이 검수 패널을 얹는다. `is_reviewed`가 게이트이고, `review_warnings`(자동 검증 경고)·`llm_original`(사람 수정 전 LLM 원본 스냅샷)이 검수 판단 근거다.

**숫자 표기 주의:** 한국어 수 단위(만·억·조)는 4자리로 끊고 콤마는 3자리로 끊는다. 이 어긋남이 실제 요약 오류의 원인이었으므로, **단위 환산은 LLM이 아니라 코드가 한다**.

### DART 클라이언트 (disclosures/dart.py)

Django 독립적인 얇은 함수 모음. 오류는 `DartApiError(status, message)`로 통일한다. DART 응답 특성: corpCode.xml·document.xml은 ZIP으로 오고, 오류 시에만 XML 본문이 온다(코드가 이를 분기 처리함). `list.json`의 status `000`=정상, `013`=결과 없음(정상 취급).

## 하네스: DART 공시 요약 서비스 개발

**목표:** 에이전트 팀(analyst·backend·ai-prompt·frontend·qa)으로 로드맵(PLAN.md 9장) 단계를 구현한다.

**트리거:** 기능 구현·로드맵 단계 착수 등 여러 영역에 걸친 개발 작업 요청 시 `dart-dev-orchestrator` 스킬을 사용하라. 단일 파일 수정이나 단순 질문은 직접 응답 가능.

**변경 이력:**
| 날짜 | 변경 내용 | 대상 | 사유 |
|------|----------|------|------|
| 2026-07-23 | 초기 구성 (에이전트 5 + 스킬 3) | 전체 | PLAN.md 8장 파이프라인 패턴 |
| 2026-07-27 | DART 실측 지식 축적 (인코딩·토큰량·89일 제한) | skills/dart-api-know-how | 2단계 실행 중 문서만으로는 모르는 함정 발견 |
| 2026-07-27 | 권한 정책 추가 (`rm`·`git push`·`.env` deny) | settings.json | 에이전트 사고 방지 |
| 2026-08-14 | **하네스 감사 및 4개 항목 보완** | settings.json · hooks · agents 3 · skills 2 · CLAUDE.md | 아래 참조 |
| 2026-10-16 | 9단계 완료 반영 (디자인 언어 교체 · 신호를 색에서 모양으로) | CLAUDE.md · PLAN.md 9.5 · DESIGN.md | 중요도·검수 상태가 둘 다 색 배지라 한 줄에 넷이 서면 구분되지 않았다 |

2026-08-14 감사에서 확인된 것 — 3·4단계 실행 중에는 하네스가 한 번도 갱신되지 않았고, 그 사이 절대 제약·파일 소유권·Phase 구조가 매 실행 `_workspace/00_input.md`에 수작업으로 재작성되고 있었다. 반복되는 규칙을 하네스로 승격하고, 비용 발생 경로(`summarize_disclosures`)에 실행 훅 가드를 추가했다.

## 컨벤션

- 모델 필드·admin에는 한국어 `verbose_name`을 붙인다. 주석·docstring·커밋 메시지도 한국어.
- 서비스 요약 출력에는 항상 DART 원문 링크(`dart_viewer_url`)를 병기하고, 투자 자문이 아니라는 면책 문구를 UI에 상시 노출한다(PLAN.md 1.4, 5.3).
- **템플릿의 여러 줄 메모는 `{% comment %}...{% endcomment %}`로 쓴다.** `{# #}`는 한 줄 안에서만 주석이고, 여러 줄이면 **사용자 화면에 글자 그대로 나온다.** 운영 사이트에서 개발자 메모가 한 화면에 23곳 보이고 있었다(이슈 #46). `disclosures/test_templates.py`가 막는다.

### 깃 워크플로우

- **이슈와 PR은 반드시 `.github/ISSUE_TEMPLATE.md`·`.github/PULL_REQUEST_TEMPLATE.md`의 구조를 그대로 따라 작성한다.** 섹션을 임의로 지우거나 순서를 바꾸지 말고, 해당 없는 섹션에는 "해당 없음"이라고 적는다. 안내 주석(`<!-- -->`)은 제출 전에 지운다.
- 제목에는 `[BUG]`·`[FEAT]`·`[TASK]` 접두어를 붙인다.
- PR 본문에는 `Closes #번호`로 이슈를 연결한다.
- 파일을 수정하기 전에 브랜치를 만든다. `main`에서는 편집하지 않는다. 브랜치 이름은 `유형/주제` 형태를 쓴다(`fix/stage7-exposure-latency`, `docs/github-templates`).
- 템플릿 파일의 위치는 GitHub이 자동으로 읽는 `.github/`다. 다른 곳으로 옮기면 이슈·PR 작성 화면이 빈 칸으로 뜬다.
