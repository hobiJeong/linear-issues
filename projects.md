# 정비호 리드 프로젝트 (9건)

Linear에서 `lead`가 정비호인 프로젝트 목록입니다.
본문(description)은 Linear `get_project` API로 풀로 가져온 원본입니다.

## 목차

- [Nexus -> NestJS 마이그레이션](#nexus-nestjs-마이그레이션) — Completed (2026-02-11)
- [[연동] 군인 연동](#연동-군인-연동) — Backlog (2026-03-08)
- [Nexus -> NestJS 마이그레이션 동작 QA](#nexus-nestjs-마이그레이션-동작-qa) — Completed (2026-03-09)
- [[콘텐츠] 신규 인앱 콘텐츠 인지 활성화](#콘텐츠-신규-인앱-콘텐츠-인지-활성화) — In Progress (2026-03-17)
- [Sentry 알람 고도화](#sentry-알람-고도화) — Completed (2026-03-19)
- [[유저] 금칙어 도메인 분리](#유저-금칙어-도메인-분리) — In Progress (2026-03-20)
- [멱등키 정책 도입](#멱등키-정책-도입) — In Progress (2026-03-30)
- [[백엔드] 예외 처리 고도화](#백엔드-예외-처리-고도화) — Backlog (2026-03-31)
- [연예인 팬 슬로우 쿼리 개선](#연예인-팬-슬로우-쿼리-개선) — Completed (2026-04-03)

---

## Nexus -> NestJS 마이그레이션

**Linear**: <https://linear.app/goondori-inc/project/nexus-nestjs-마이그레이션-24172f00b9bc>

| 항목 | 값 |
| --- | --- |
| 상태 | Completed |
| 우선순위 | Medium |
| 팀 | Engineering |
| 이니셔티브 | 개발 생산성 향상 |
| 라벨 | — |
| 생성 | 2026-02-11 |
| 시작 | 2026-02-11 |
| 완료 | 2026-03-09 |
| 시작 예정일 | 2026-02-11 |
| 타겟 | — |

### 설명

기존의 Nexus를 통해 작성된 GraphQL schema를 NestJS 기반으로 마이그레이션한다.

---

## [연동] 군인 연동

**Linear**: <https://linear.app/goondori-inc/project/연동-군인-연동-5cf9b5c9c9eb>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | No priority |
| 팀 | Engineering |
| 이니셔티브 | 앱 사용 경험 개선 |
| 라벨 | 연동 |
| 생성 | 2026-03-08 |
| 시작 | — |
| 완료 | — |
| 시작 예정일 | — |
| 타겟 | — |

### 설명

기능 요구사항

* 군인 등록 시, 연동 코드로 군인을 등록할 수 있다
* 군인 등록 시, 셀럽의 프로필을 복사하여 등록할 수 있다

---

## Nexus -> NestJS 마이그레이션 동작 QA

**Linear**: <https://linear.app/goondori-inc/project/nexus-nestjs-마이그레이션-동작-qa-944829ee3651>

| 항목 | 값 |
| --- | --- |
| 상태 | Completed |
| 우선순위 | Medium |
| 팀 | Engineering |
| 이니셔티브 | 개발 생산성 향상 |
| 라벨 | — |
| 생성 | 2026-03-09 |
| 시작 | 2026-03-09 |
| 완료 | 2026-03-18 |
| 시작 예정일 | 2026-03-09 |
| 타겟 | — |

### 설명

# 개요

기존의 Nexus, Inversify를 기반으로 작성된 코드들을 NestJS 기반으로 마이그레이션했다.

이에 대한 QA를 진행한다.

---

## [콘텐츠] 신규 인앱 콘텐츠 인지 활성화

**Linear**: <https://linear.app/goondori-inc/project/콘텐츠-신규-인앱-콘텐츠-인지-활성화-6c6cbc62b4ce>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | Low |
| 팀 | Engineering |
| 이니셔티브 | 콘텐츠 탭 이용자 활성화 |
| 라벨 | — |
| 생성 | 2026-03-17 |
| 시작 | 2026-03-17 |
| 완료 | — |
| 시작 예정일 | 2026-03-17 |
| 타겟 | — |

### 설명

# 개요

신규 인앱 콘텐츠가 업로드되어도 사용자들이 알 방법이 없어서, 현재 콘텐츠 탭이 활성화되어있지 않은 상태이다.

# 기능 요구사항

* 읽지 않은 콘텐츠 Red Dot 기능 추가
* 어드민 기능 고도화
  * 조회수, 리뷰 등 UI 추가
  * 현재 푸시 알림은 POC 수준
    * 푸시 알림 이후 데이터 트래킹이 필요해보임
      * 어떤 푸시 알림을 통해 유입이 얼마나 되었는지 등

+++ # Red Dot, New Tag 추가 - PRD

## 배경

콘텐츠 탭 사용률이 타 기능 대비 현저히 낮고(사용자당 조회수 4회, 체류시간 18초),

신규 콘텐츠 인지 수단이 없어 "들어가봤자 새 게 없다"는 부정적 기대 학습이 발생하고 있다.

Red Dot과 new 태그를 도입하여 실제 새 콘텐츠가 있을 때만 신뢰할 수 있는 신호를 보낸다.

## 완료 기준

- [ ] 로그인 사용자가 하단 네비게이션 바에서 콘텐츠 탭의 Red Dot을 확인할 수 있다
- [ ] 콘텐츠 탭 진입 시 Red Dot이 해제된다
- [ ] 마지막 진입 이후 신규 콘텐츠가 업로드되면 Red Dot이 다시 표시된다
- [ ] 콘텐츠 탭에 한 번도 진입한 적 없는 사용자에게는 Red Dot을 표시하지 않는다
- [ ] 업로드 후 7일 이내의 콘텐츠에 new 태그가 표시된다
- [ ] 업로드 후 7일이 경과하면 new 태그가 자동으로 사라진다

## 구현 방향

* Red Dot: 사용자별 마지막 콘텐츠 탭 진입 시점 서버 저장, 앱 실행/복귀 시 신규 콘텐츠 여부 확인
* new 태그: 콘텐츠 업로드 시점 기준 7일 이내 판단, 주제별 메인 + 더보기에서만 표시
* 실패 시 Red Dot 미표시 (안전한 방향)

## 특이사항

* new 태그 표시 위치, 신규+읽음 동시 표시 디자인은 TBD (디자인 확정 후 구현)
* 어드민 기능 고도화, 푸시 알림 개선, 콘텐츠 추천 로직은 별도 프로젝트로 제외

+++

---

## Sentry 알람 고도화

**Linear**: <https://linear.app/goondori-inc/project/sentry-알람-고도화-86988dc016ca>

| 항목 | 값 |
| --- | --- |
| 상태 | Completed |
| 우선순위 | High |
| 팀 | Engineering |
| 이니셔티브 | — |
| 라벨 | — |
| 생성 | 2026-03-19 |
| 시작 | 2026-03-23 |
| 완료 | 2026-03-23 |
| 시작 예정일 | 2026-03-14 |
| 타겟 | — |

### 설명

# 배경

현재 Sentry가 설정되어있지만 크리티컬한 에러를 캐치하지 못하여, 장애가 발생한 즉시 알기 어려운 현황이다.

Sentry 및 에러를 수집하는 방식을 고도화 해야한다.

# 기능 요구사항

- [ ] 에러 캡처 시, 계획된 비즈니스 에러는 제외
- [ ] 계획되지 않은 에러 (시스템 에러) 캡처
- [ ] …

---

## [유저] 금칙어 도메인 분리

**Linear**: <https://linear.app/goondori-inc/project/유저-금칙어-도메인-분리-4ad92dc28d42>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | No priority |
| 팀 | Engineering |
| 이니셔티브 | 앱 사용 경험 개선 |
| 라벨 | 유저 |
| 생성 | 2026-03-20 |
| 시작 | 2026-04-13 |
| 완료 | — |
| 시작 예정일 | 2026-04-13 |
| 타겟 | — |

### 설명

## 배경

현재 금칙어 시스템은 두 가지 구조적 문제를 안고 있다.

1. **Avatar 타입 분리에 따른 이중 관리**: 닉네임 금지어를 커뮤니티/응원하기 Avatar 타입 각각에 선점해야 하며, 타입이 추가될 때마다 선점 데이터도 늘어나 동기화가 보장되지 않는다.
2. **도메인 간 금칙어 정책 혼재**: 어드민에 등록된 금칙어는 게시글/댓글용으로만 사용되며, 닉네임에는 적용되지 않는다. 도메인별 특성이 다름에도 불구하고 (예: '빗썸'은 커뮤니티에서 홍보 차단 목적으로 금지할 수 있지만, 닉네임에서는 길이 제한 특성상 금지할 이유가 없음) 이를 구분하는 체계가 없다.

## 완료 기준

### 금칙어 도메인 분리

- [ ] 금칙어에 도메인 구분이 존재한다 (예: NICKNAME / CONTENT / COMMON)
- [ ] 닉네임 검증 시 닉네임 도메인 + 공통 도메인 금칙어가 적용된다
- [ ] 게시글/댓글 검증 시 콘텐츠 도메인 + 공통 도메인 금칙어가 적용된다
- [ ] Avatar 타입과 무관하게 일관된 금칙어 검증이 동작한다

### 어드민 금칙어 관리

- [ ] 어드민에서 도메인별 금칙어를 관리(CRUD)할 수 있다
- [ ] 기존 어드민 금칙어가 적절한 도메인으로 마이그레이션된다

### 레거시 정리

- [ ] 기존 닉네임 선점 방식의 금지어 데이터가 금칙어 테이블로 마이그레이션된다
- [ ] 선점 방식 의존 코드가 제거된다

## 구현 방향

* 금칙어 테이블에 `domain` 필드를 추가하여 도메인별 분리
* 검증 로직을 공통 서비스로 추출하여 닉네임/콘텐츠 양쪽에서 호출
* 기존 선점 데이터 → 금칙어 테이블 마이그레이션 스크립트 작성

## 특이사항

* 금칙어 판별 로직 자체는 백엔드에 구현되어 있으므로, 도메인 분리와 관리 체계 구축이 핵심

---

## 멱등키 정책 도입

**Linear**: <https://linear.app/goondori-inc/project/멱등키-정책-도입-eab9557a0c4a>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | Medium |
| 팀 | Engineering |
| 이니셔티브 | 앱 사용 경험 개선 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | 2026-04-01 |
| 완료 | — |
| 시작 예정일 | 2026-04-01 |
| 타겟 | — |

### 설명

## 배경

POST/PATCH 등 비멱등 API에서 네트워크 오류, 타임아웃, 클라이언트 재시도 시 중복 처리가 발생할 수 있다. 특히 결제, 주문 생성 등 부수 효과가 큰 API에서 중복 요청은 치명적인 문제를 야기한다.

멱등키(Idempotency Key) 정책을 서버에 도입하여, 동일한 요청이 반복되더라도 최초 1회만 실제 처리하고 이후에는 저장된 응답을 반환하는 구조를 구축한다.

**참고 자료:**

* [토스페이먼츠 - 멱등성이 뭔가요?](<https://docs.tosspayments.com/blog/what-is-idempotency>)
* [IETF - The Idempotency-Key HTTP Header Field](<https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/>)

## 완료 기준

- [X] 멱등키 처리를 위한 공통 인프라 모듈(NestJS Interceptor)이 구현되어 있다
- [X] 멱등키는 요청 헤더(`Idempotency-Key`)로 전달받는다
- [X] GraphQL Mutation: `POST:{fieldName}:{idempotency-key}`, REST: `{method}:{path}:{idempotency-key}` 조합으로 중복 요청을 식별한다
- [X] 중복 요청 시 저장된 응답을 그대로 반환하고, 도메인 로직을 실행하지 않는다
- [X] 신규 요청 시 응답을 멱등키와 함께 저장한다
- [X] 멱등키 저장소의 TTL이 기본 24시간으로 설정되어 있다
- [X] 동시 요청(같은 멱등키로 진행 중인 요청이 있을 때 재요청) 시 409 Conflict를 반환한다 (`IdempotencyConflictException`)
- [X] 같은 멱등키로 다른 요청 본문을 보낸 경우 422 Unprocessable Entity를 반환한다 (`IdempotencyBodyMismatchException`)
- [X] `@Idempotent()` 데코레이터가 있는 핸들러에만 선택 적용된다 (opt-in 방식)
- [X] Query는 자동 바이패스된다헤
- [X] E2E 테스트 및 단위 테스트로 바이패스, 동시 요청, 본문 불일치 시나리오가 검증되어 있다
- [ ] 적용 대상 API(결제, 주문 등)에 `@Idempotent()` 데코레이터가 적용되어 있다

## 구현 내용

### 저장소

* Redis 기반 멱등키 저장 (TTL 활용, 별도 DB 테이블 불필요)
* Key: `idempotency:{method}:{path}:{idempotency-key}`
  * GraphQL: `method` = `POST`, `path` = mutation field name (예: `createOrder`)
  * REST: `method` = HTTP method, `path` = request path
* Value: `{ status: 'processing' | 'completed', statusCode, body, bodyHash }`
* 본문 식별: 요청 body의 SHA-256 해시로 동일 요청 여부 판별

### 처리 흐름

1. 요청 수신 → `@Idempotent()` 메타데이터 확인 (없으면 바이패스)
2. Mutation 여부 확인 (Query면 바이패스)
3. `Idempotency-Key` 헤더 확인 (없으면 바이패스)
4. Redis `SET NX EX` 원자적 선점 시도
5. 키 없음 → `status: 'processing'`으로 선점 → 도메인 로직 실행 → 응답 저장 (`status: 'completed'`) → 응답 반환
6. 키 있음 + `processing` → 409 Conflict 반환 (`IdempotencyConflictException`)
7. 키 있음 + `completed` + 본문 해시 불일치 → 422 Unprocessable Entity 반환 (`IdempotencyBodyMismatchException`)
8. 키 있음 + `completed` + 본문 해시 일치 → 저장된 응답 반환 (도메인 로직 스킵)
9. 도메인 로직 실행 중 에러 발생 → Redis 키 삭제 (재시도 가능하도록 롤백)

### 적용 방식

* `APP_INTERCEPTOR`로 전역 등록하되, `@Idempotent()` 데코레이터가 있는 핸들러에만 동작
* `@Idempotent()` 데코레이터로 대상 API 명시적 지정 (결제, 주문 등 부수 효과가 큰 API)
* `@Idempotent({ ttlSeconds })` 옵션으로 핸들러별 TTL 커스텀 가능 (기본값: 24시간)
* REST PUT/DELETE 등 본질적 멱등 메서드에 불필요한 캐싱 방지

### 모듈 구조

```
src/modules/shared/idempotency/
├── constants/          # 헤더명, Redis 키 패턴, 기본 TTL
├── decorators/         # @Idempotent() — 적용 대상 지정 + TTL 커스텀
├── exceptions/         # IdempotencyConflictException (409), IdempotencyBodyMismatchException (422)
├── interceptors/       # IdempotencyInterceptor (핵심 로직)
├── interfaces/         # IIdempotencyRecord, status 타입
├── services/           # IdempotencyStoreService (Redis CRUD)
└── idempotency.module.ts
```

## 특이사항

* GraphQL은 단일 엔드포인트(`/graphql`)이므로, mutation field name을 경로 대체값으로 사용한다
* TTL 기본값 24시간 — `@Idempotent({ ttlSeconds: 900 })` 등으로 핸들러별 커스텀 가능
* 클라이언트(앱)에서 멱등키(UUID v4) 생성 및 헤더 전송 로직 추가 필요 (FE 협업 사항)
* 에러 발생 시 Redis 키를 삭제하여 클라이언트가 동일 멱등키로 재시도할 수 있도록 처리
* REST PUT/DELETE는 본질적으로 멱등하므로 `@Idempotent()` 적용 불필요 — POST 위주로 적용

---

## [백엔드] 예외 처리 고도화

**Linear**: <https://linear.app/goondori-inc/project/백엔드-예외-처리-고도화-8f0e94bae9c0>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | Low |
| 팀 | Engineering |
| 이니셔티브 | — |
| 라벨 | — |
| 생성 | 2026-03-31 |
| 시작 | — |
| 완료 | — |
| 시작 예정일 | — |
| 타겟 | — |

### 설명

# 배경

현재 백엔드의 예외는 Inversify 기반 레거시 프로젝트였을 당시의 커스텀 에러를 사용하고 있다.

비즈니스 로직에서 사용하는 에러들이 NestJS 필터등에 잡힐 수 있도록 NestJS 예외 컨벤션에 맞게 마이그레이션을 진행한다.

# 요구사항

- [ ] 모든 커스텀 에러를 현재 프로젝트의 예외 컨벤션에 맞춰 수정한다.
- [ ]  비즈니스 예외 props에 ko, en message가 정말 필요한지 검토

---

## 연예인 팬 슬로우 쿼리 개선

**Linear**: <https://linear.app/goondori-inc/project/연예인-팬-슬로우-쿼리-개선-1ee66e5f8442>

| 항목 | 값 |
| --- | --- |
| 상태 | Completed |
| 우선순위 | High |
| 팀 | Engineering |
| 이니셔티브 | 앱 사용 경험 개선 |
| 라벨 | 연예인팬 |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |
| 시작 예정일 | — |
| 타겟 | — |

### 설명

## 배경

Celebrity 도메인 전반의 쿼리 응답이 느림.

## 완료 기준

- [ ] 주요 쿼리 응답 시간이 측정 가능한 수준으로 개선됨
- [ ] 기존 랭킹 계산 로직, 데이터 실시간 반영, API 인터페이스 변경 없음
- [ ] E2E 테스트 전체 PASS

## 구현 방향

* 기존 동작을 깨지 않는 범위에서 최적화

---

