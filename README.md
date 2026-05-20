# 정비호 Linear 아카이브

군돌이(goondori-inc) Linear 워크스페이스에서 **정비호** (deactivated user, id `89321750-4616-4bb7-9c5f-8ede2bca2964`) 가 만든 이슈와 본인이 리드인 프로젝트를 모은 아카이브입니다.

> 비활성 사용자라 Linear `list_users` API에서는 더 이상 노출되지 않지만, 이슈 객체의 `createdBy` 필드와 프로젝트 객체의 `lead` 필드에는 흔적이 남아있어 그것을 기준으로 수집했습니다.

수집 기준일: **2026-05-20**

---

## 요약

| 항목 | 수치 |
| --- | --- |
| 생성 이슈 총합 | **755건** |
| 리드 프로젝트 총합 | **9건** |
| 가장 오래된 이슈 | 2025-04-30 (`GDR-1907` 기준) |
| 가장 최근 이슈 | 2026-05-13 (`ENG-1889` 입점사 온보딩 플로우 구현) |

### 이슈 — 팀별

| 팀 | 건수 |
| --- | --- |
| Goondori Inc (GDR) | 540 |
| Engineering (ENG) | 215 |

### 이슈 — 상태별

| 상태 | 건수 |
| --- | --- |
| Done | 677 |
| Canceled | 53 |
| Todo | 12 |
| Backlog | 6 |
| In Progress | 4 |
| Blocked | 1 |
| In Review | 1 |
| On Hold | 1 |

### 이슈 — 월별 생성 추이

- **2026-05** — 14건
- **2026-04** — 72건
- **2026-03** — 59건
- **2026-02** — 70건
- **2025-12** — 59건
- **2025-11** — 44건
- **2025-10** — 62건
- **2025-09** — 107건 ← 피크
- **2025-08** — 65건
- **2025-07** — 90건
- **2025-06** — 61건
- **2025-05** — 37건
- **2025-04** — 15건

---

## 파일 구성

| 파일 | 내용 |
| --- | --- |
| [`issues.md`](./issues.md) | 정비호가 생성한 전체 이슈 755건 (최신순 단일 테이블) |
| [`issues-by-status.md`](./issues-by-status.md) | 상태별로 그룹핑된 이슈 목록 (진행/완료/취소 등) |
| [`projects.md`](./projects.md) | 정비호가 리드인 프로젝트 9건 상세 |
| [`data/biho-issues.json`](./data/biho-issues.json) | 이슈 원본 JSON (Linear MCP `list_issues` 결과 필터링) |
| [`data/biho-projects.json`](./data/biho-projects.json) | 프로젝트 원본 JSON |

---

## 정비호 리드 프로젝트 (요약)

| 프로젝트 | 상태 | 생성 |
| --- | --- | --- |
| [Nexus -> NestJS 마이그레이션](https://linear.app/goondori-inc/project/nexus-nestjs-마이그레이션-24172f00b9bc) | Completed | 2026-02-11 |
| [[연동] 군인 연동](https://linear.app/goondori-inc/project/연동-군인-연동-5cf9b5c9c9eb) | Backlog | 2026-03-08 |
| [Nexus -> NestJS 마이그레이션 동작 QA](https://linear.app/goondori-inc/project/nexus-nestjs-마이그레이션-동작-qa-944829ee3651) | Completed | 2026-03-09 |
| [[콘텐츠] 신규 인앱 콘텐츠 인지 활성화](https://linear.app/goondori-inc/project/콘텐츠-신규-인앱-콘텐츠-인지-활성화-6c6cbc62b4ce) | In Progress | 2026-03-17 |
| [Sentry 알람 고도화](https://linear.app/goondori-inc/project/sentry-알람-고도화-86988dc016ca) | Completed | 2026-03-19 |
| [[유저] 금칙어 도메인 분리](https://linear.app/goondori-inc/project/유저-금칙어-도메인-분리-4ad92dc28d42) | In Progress | 2026-03-20 |
| [멱등키 정책 도입](https://linear.app/goondori-inc/project/멱등키-정책-도입-eab9557a0c4a) | In Progress | 2026-03-30 |
| [[백엔드] 예외 처리 고도화](https://linear.app/goondori-inc/project/백엔드-예외-처리-고도화-8f0e94bae9c0) | Backlog | 2026-03-31 |
| [연예인 팬 슬로우 쿼리 개선](https://linear.app/goondori-inc/project/연예인-팬-슬로우-쿼리-개선-1ee66e5f8442) | Completed | 2026-04-03 |

상세는 [`projects.md`](./projects.md) 참고.

---

## 수집 방법

1. `list_users` 로는 비활성 계정이 잡히지 않아, 이슈 한 건을 샘플 조회하여 `createdBy="정비호"`, `createdById="89321750-4616-4bb7-9c5f-8ede2bca2964"` 임을 식별
2. `list_issues(includeArchived: true, orderBy: createdAt, limit: 250)` 로 14페이지 페이지네이션 → `createdById` 매칭 필터
3. `list_projects(includeArchived: true, limit: 50)` 로 3페이지 페이지네이션 → `lead.id` 매칭 필터
4. `jq` 로 추출/병합 후 마크다운으로 정리

> 제약: Linear 프로젝트 객체는 `createdBy`/`creator` 필드를 노출하지 않으므로, 정비호가 **만들었지만 리드가 다른 사람으로 변경된** 프로젝트는 누락될 수 있습니다. 이슈는 `createdBy` 기준이므로 누락 없이 잡힙니다.
