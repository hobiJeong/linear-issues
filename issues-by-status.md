# 정비호 이슈 — 상태별 분류

총 **755건**. statusType 기준 그룹핑. 각 그룹 내 정렬은 생성일 최신순.

## 목차

- [🟢 진행 중 / 검토 중 (6)](#진행-중-검토-중-6)
- [⚪ Todo (시작 안 함) (12)](#todo-시작-안-함-12)
- [📋 Backlog (6)](#backlog-6)
- [✅ 완료 (Done) (677)](#완료-done-677)
- [❌ Canceled (54)](#canceled-54)

---

# 🟢 진행 중 / 검토 중 (6)

## ENG-1889 — 입점사 온보딩 플로우 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1889/입점사-온보딩-플로우-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-05-13 |
| 시작 | 2026-05-13 |
| 완료 | — |

_설명 없음_

---
## ENG-1739 — 잔여 push dispatch 이벤트화 검토 (admin-broadcast / shopby-order / admin-push)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1739/잔여-push-dispatch-이벤트화-검토-admin-broadcast-shopby-order-admin-push>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-29 |
| 시작 | 2026-04-29 |
| 완료 | — |

### 설명

Review 3 remaining handlers for event conversion eligibility, decision pending.

---
## ENG-1705 — 금칙어 알고리즘 고도화

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1705/금칙어-알고리즘-고도화>

| 항목 | 값 |
| --- | --- |
| 상태 | In Review |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-24 |
| 시작 | 2026-05-06 |
| 완료 | — |

### 설명

현재 금칙어는 작동 방식은 단순 단어 매칭을 통해 잡아내고 있음.

아호코라식 알고리즘을 통해 금칙어 동작 방식을 고도화시킨다.

---
## ENG-1652 — 네이밍 컨벤션 전면 정리 (Phase A/B/C)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1652/네이밍-컨벤션-전면-정리-phase-abc>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-20 |
| 시작 | 2026-04-20 |
| 완료 | — |

### 설명

## 요약

goondori-backend 전 모듈의 네이밍 컨벤션을 `src/modules/survey/` canonical 기준으로 통일. 규모가 크고 일부는 GraphQL 스키마 영향이 있어 3개 Phase로 분리 진행.

## 변경사항

* **Phase A**: Resolver 리네이밍 + 복합 파일 분리 + terms 디렉터리 재구조 + barrel export 보강 (안전, 스키마 불변)
* **Phase B**: Model/Input/Enum 클래스명 정리 (스키마 영향 분석 필요)
* **Phase C**: Exception/Interface prefix + 디렉터리 위치 정리

## 영향 범위

`src/modules/` 아래 25개 도메인 전체. 단계적 PR로 분리하여 리뷰/롤백 단위를 작게 유지.

## 진행 상태

* Phase A: 실행 중 (`chore/naming-convention-audit` 브랜치)
* Phase B, C: 후속 작업

---
## ENG-1548 — 하네스 구축

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1548/하네스-구축>

| 항목 | 값 |
| --- | --- |
| 상태 | In Progress |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-09 |
| 시작 | 2026-04-10 |
| 완료 | — |

_설명 없음_

---
## GDR-2031 — 레이어드 아키텍처(Store)

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2031/레이어드-아키텍처store>

| 항목 | 값 |
| --- | --- |
| 상태 | On Hold |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | StandUp, Legacy |
| 생성 | 2025-06-12 |
| 시작 | 2025-06-12 |
| 완료 | — |

### 설명

Store 도메인 레이어드 아키텍처로 구조 개선 및 테스트 코드 작성

* Query
  * getAccount
  * getAccountList
  * getProfileProduct
  * getProfileProductList
* Mutation
  * purchaseProfileProduct

---

# ⚪ Todo (시작 안 함) (12)

## ENG-1738 — Admin* 클래스 중복 정의 통합 검토

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1738/admin-클래스-중복-정의-통합-검토>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-29 |
| 시작 | — |
| 완료 | — |

### 설명

Consolidation review of Admin{Domain}Service/Repository patterns across modules, arch decision needed.

---
## ENG-1597 — [인프라] Phase 7 — 최종 검증 + migration 운영 적용

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1597/인프라-phase-7-최종-검증-migration-운영-적용>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | — |

### 설명

## 목표

PR #1170 merge 직후 운영 배포 & 회귀 검증.

---
## ENG-1161 — Nexus -> NestJS 마이그레이션 코드 리팩터링

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1161/nexus-nestjs-마이그레이션-코드-리팩터링>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement, StandUp |
| 생성 | 2026-03-12 |
| 시작 | — |
| 완료 | — |

### 설명

도메인 별로 컨벤션에 맞지 않게 마이그레이션된 코드들에 대해서 리팩터링을 진행한다.

---
## GDR-2045 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2045/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2044 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2044/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2042 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2042/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | — |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2038 — 테스트 코드 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2038/테스트-코드-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2037 — getProfileProductList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2037/getprofileproductlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2036 — getProfileProduct

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2036/getprofileproduct>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2035 — getAccountList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2035/getaccountlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2034 — getAccount

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2034/getaccount>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2032 — Store 도메인 Query 구조 개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2032/store-도메인-query-구조-개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Todo |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | — |

### 설명

* getAccount
* getAccountList
* getProfileProduct
* getProfileProductList

---

# 📋 Backlog (6)

## ENG-1631 — [인프라] Event publish outbox 패턴 — FCM before commit 리스크 해결

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1631/인프라-event-publish-outbox-패턴-fcm-before-commit-리스크-해결>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Infra, Backend |
| 생성 | 2026-04-15 |
| 시작 | — |
| 완료 | — |

### 설명

## 배경

현재 event handler 패턴에서 FCM 호출이 caller transaction commit 전에 발생할 수 있음.

---
## ENG-1630 — [인프라] AdminBroadcast (Content/Store) Dispatch 전환 — batch 모델 통합 설계

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1630/인프라-adminbroadcast-contentstore-dispatch-전환-batch-모델-통합-설계>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Infra, Backend |
| 생성 | 2026-04-15 |
| 시작 | — |
| 완료 | — |

### 설명

## 배경

현재 admin-broadcast 발송 경로는 SQS batch 발송 모델로 동작하며, 1:1 dispatch 와 모델이 다름.

---
## ENG-1604 — [인프라][후순위] 알림 만료 정리 스케줄러 (expiresAt 기반)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1604/인프라후순위-알림-만료-정리-스케줄러-expiresat-기반>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | — |

### 설명

## 목표

`PushDeliveryDetail.expiresAt` 컬럼 기반으로 만료된 알림을 주기적 정리. tier 별 보관기간 (SYSTEM 180 / ACTIVITY 90 / MARKETING 30) 자동 적용.

## 작업

* 별도 repo `goondori-backend-scheduler` 에 Lambda cron 추가
* `DELETE FROM "PushDeliveryDetail" WHERE "expiresAt" < NOW()` (soft-delete 고려 시 `UPDATE ... SET deletedAt = NOW()`)
* UserNotification / Delivery 도 연쇄 정리 여부 결정
* 실행 주기: 일 1회 (새벽)

## 상태

OUT OF SCOPE for current repo PR. 별도 리포지토리 작업.

---
## ENG-809 — [Backend] adminDeleteInquiryNote Mutation 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-809/backend-admindeleteinquirynote-mutation-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | — |

### 설명

## 요약

어드민이 비고를 삭제하는 Mutation. 소프트 삭제 (deletedAt 처리).

## GraphQL Schema

```graphql
type Mutation {
  adminDeleteInquiryNote(id: Int!): InquiryNote!
}
```

## Response Model

```graphql
type InquiryNote {
  id: Int!
  inquiryId: Int!
  adminId: Int!
  content: String!
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

## 동작

1. `id`로 InquiryNote 소프트 삭제 (`deletedAt` = now())
2. 삭제된 InquiryNote 반환

---
## ENG-808 — [Backend] adminUpdateInquiryNote Mutation 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-808/backend-adminupdateinquirynote-mutation-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | — |

### 설명

## 요약

어드민이 기존 비고 내용을 수정하는 Mutation.

## GraphQL Schema

```graphql
type Mutation {
  adminUpdateInquiryNote(input: AdminUpdateInquiryNoteInput!): InquiryNote!
}

input AdminUpdateInquiryNoteInput {
  id: Int!
  content: String!
}
```

## Response Model

```graphql
type InquiryNote {
  id: Int!
  inquiryId: Int!
  adminId: Int!
  content: String!
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

## 동작

1. `id`로 InquiryNote 조회 후 `content` 업데이트
2. 수정된 InquiryNote 반환

---
## ENG-807 — [Backend] adminCreateInquiryNote Mutation 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-807/backend-admincreateinquirynote-mutation-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Backlog |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | — |

### 설명

## 요약

어드민이 문의에 내부 비고를 작성하는 Mutation. 유저에게 노출되지 않는 어드민 전용 메모.

## GraphQL Schema

```graphql
type Mutation {
  adminCreateInquiryNote(adminId: Int!, input: AdminCreateInquiryNoteInput!): InquiryNote!
}

input AdminCreateInquiryNoteInput {
  inquiryId: Int!
  content: String!
}
```

## Response Model

```graphql
type InquiryNote {
  id: Int!
  inquiryId: Int!
  adminId: Int!
  content: String!
  createdAt: DateTime!
  updatedAt: DateTime!
}
```

## 동작

1. `adminId`와 `inquiryId`, `content`로 InquiryNote 생성
2. 생성된 InquiryNote 반환

---

# ✅ 완료 (Done) (677)

## ENG-1862 — Phase B Sub 7 - commerce/delivery Input V2 클래스명 정리 (마지막)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1862/phase-b-sub-7-commercedelivery-input-v2-클래스명-정리-마지막>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-12 |
| 시작 | 2026-05-12 |
| 완료 | 2026-05-12 |

### 설명

Phase B Sub 7 - commerce/delivery Input V2 클래스명 정리 (마지막)

---
## ENG-1854 — Phase B Sub 6 - commerce 5 Model 클래스명 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1854/phase-b-sub-6-commerce-5-model-클래스명-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-11 |
| 시작 | 2026-05-11 |
| 완료 | 2026-05-11 |

### 설명

Phase B Sub 6 - commerce 5 Model 클래스명 정리

---
## ENG-1853 — Phase B Sub 5 - soldier 4 Model 클래스명 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1853/phase-b-sub-5-soldier-4-model-클래스명-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-11 |
| 시작 | 2026-05-11 |
| 완료 | 2026-05-11 |

### 설명

## 요약

Phase B 잔여 정리. soldier 도메인 4 Model 클래스 정리. ENG-1816/1839/1845 패턴 적용.

## 대상 (4건, 모두 NO_NAME)

`@ObjectType()` → `@ObjectType('OriginalName')` + class rename → schema 보존:

* `soldier-v2.model.ts:SoldierV2` → `SoldierV2Model` (decorator: `@ObjectType('SoldierV2')`)
* `user-soldier-synchronization.model.ts:UserSoldierSynchronization` → `UserSoldierSynchronizationModel`
* `salary-metadata.model.ts:SalaryMetadata` → `SalaryMetadataModel`
* `user-soldier.model.ts:UserSoldier` → `UserSoldierModel`

## V2 suffix 처리

`SoldierV2` 의 V2 suffix 그대로 유지. decorator 첫 인자에 `'SoldierV2'` 명시 → schema type name `SoldierV2` 그대로.

## Branch base

origin/main + ENG-1816 + ENG-1839 + ENG-1845 누적 (chained Phase B). PR target = develop.

## 의존성

* Parent: ENG-1654 (Phase B)
* Reference: ENG-1697, ENG-1816, ENG-1839, ENG-1845

---
## ENG-1845 — Phase B Sub 4 - letter 15 Model 클래스명 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1845/phase-b-sub-4-letter-15-model-클래스명-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-08 |
| 시작 | 2026-05-11 |
| 완료 | 2026-05-11 |

### 설명

## 요약

Phase B 잔여 정리. letter 도메인 15 Model 클래스 정리. ENG-1816 (terms+celebrity) / ENG-1839 (content) 패턴 적용.

## 대상 (15 files, mixed pattern)

### NO_NAME (9건, `@ObjectType()` 첫 인자 없음 → 명시 추가 후 rename)

* `letter.model.ts:Letter` → `LetterModel`
* `mailbox.model.ts:Mailbox` → `MailboxModel`
* `letter-back-paper.model.ts:LetterBackPaper` → `LetterBackPaperModel`
* `letter-paper-map.model.ts:LetterPaperMap` → `LetterPaperMapModel`
* `consecutive-letter-record.model.ts:ConsecutiveLetterRecord` → `ConsecutiveLetterRecordModel`
* `letter-front-paper.model.ts:LetterFrontPaper` → `LetterFrontPaperModel`
* `letter-activity.model.ts:LetterActivity` → `LetterActivityModel`
* `letter-sibling-ids.model.ts:LetterSiblingIds` → `LetterSiblingIdsModel`
* `letter-period-stats.model.ts:LetterPeriodStats` → `LetterPeriodStatsModel`

### HAS_NAME (6건, decorator 첫 인자 명시됨 → 안전 rename, decorator 그대로)

* `letter-list.model.ts:LetterList` → `LetterListModel`
* `letter-back-paper-list.model.ts:LetterBackPaperList` → `LetterBackPaperListModel`
* `letter-front-paper-list.model.ts:LetterFrontPaperList` → `LetterFrontPaperListModel`
* `letter-conversation-list.model.ts:LetterConversationList` → `LetterConversationListModel`
* `letter-conversation-group.model.ts:LetterConversationGroup` → `LetterConversationGroupModel`
* `letter-conversation-group-list.model.ts:LetterConversationGroupList` → `LetterConversationGroupListModel`

## 검증

- [ ] `tsc --noEmit` 통과 (우리 변경 부분)
- [ ] string literal (decorator name + SQL + exception messages) 보존
- [ ] Prisma generated client import / use-site 보존
- [ ] (CI) `pnpm generate` 후 `schema.graphql` diff = no change

## 의존성

* Parent: ENG-1654 (Phase B)
* Reference: ENG-1697, ENG-1816, ENG-1839

---
## ENG-1842 — 문의하기 — 비로그인 접수 메일 + 답변 메일 Resend 템플릿화

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1842/문의하기-비로그인-접수-메일-답변-메일-resend-템플릿화>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-08 |
| 시작 | 2026-05-08 |
| 완료 | 2026-05-08 |

### 설명

## Goal

문의하기 흐름의 두 가지 메일 발송 경로를 Resend 템플릿 기반으로 정리한다.

1. **비로그인 접수 확인 메일 (신규)**: 비로그인 유저가 문의를 접수하면 즉시 접수 확인 메일을 발송한다. 답변 알림용 push/in-app 채널이 없는 게스트는 답변까지 가시성이 0이라 접수 단계의 메일이 필수.
2. **답변 메일 (전환)**: 현재 코드 안에 하드코딩된 HTML 템플릿을 Resend 콘솔의 템플릿으로 위임한다. 디자인 변경 시 코드 배포 없이 콘솔에서 수정 가능하도록.

## Resend 템플릿 ID

* `goondori-inquiry-receive` — 접수 확인 (비로그인)
* `goondori-inquiry-reply` — 답변

환경 변수로 관리:

* `RESEND_INQUIRY_RECEIVE_TEMPLATE_ID`
* `RESEND_INQUIRY_REPLY_TEMPLATE_ID`

## 변수 스키마 (실제 Resend 콘솔 등록 기준)

`goondori-inquiry-receive`:

* `INQUIRY_TITLE`
* `INQUIRY_CONTENT`

`goondori-inquiry-reply`:

* `INQUIRY_TITLE`
* `INQUIRY_CONTENT`
* `ANSWER_CONTENT`

> 변수 이름은 OTP 메일의 `OTP_CODE` 패턴(SCREAMING_SNAKE_CASE)을 따른다. **Resend 콘솔의 템플릿 placeholder 와 코드 키가 정확히 일치해야 한다** — 어긋나면 런타임에 빈 값으로 발송되며 sendEmail 자체는 성공이라 발견이 늦어짐.

## 변경 범위

### 코드

* `src/configs/type.ts`, `src/configs/config.service.ts`: `EmailConfigs` 두 변수 추가 + process.env 매핑
* `src/modules/inquiry/inquiry.module.ts`: `ConfigModule` import 추가
* `src/modules/inquiry/constants/inquiry-email-template.constant.ts`: 하드코딩 `buildInquiryAnsweredEmailHtml`, `INQUIRY_ANSWERED_EMAIL_SUBJECT`, `escapeHtml` 삭제. `INQUIRY_EMAIL_SENDER` 만 유지
* `src/modules/inquiry/events/inquiry-created.event.ts`: `content` 필드 추가 (receive 템플릿 INQUIRY_CONTENT 채우기)
* `src/modules/inquiry/services/inquiry.service.ts`: `InquiryCreatedEvent` 발행 시 `content` 전달
* `src/modules/inquiry/events/inquiry-created.event-handler.ts`: `notifyAdmin` (Discord) + `sendGuestReceiveEmail` (비로그인 분기) 분리. 두 경로 모두 try/catch 로 격리
* `src/modules/inquiry/events/inquiry-answered.event-handler.ts`: `sendEmail` 을 `type:'template'` 로 전환. `resolveCustomerName` / avatar 조회 코드 제거 (실제 템플릿에 CUSTOMER_NAME 변수 없음)

### 테스트

* `inquiry-answered.event-handler.spec.ts`: template/templateId/variables expected 수정, avatar mock 정리
* `inquiry-created.event-handler.spec.ts`: 신규 — 비로그인/로그인 분기, 디스코드↔메일 격리, 양쪽 동시 실패 케이스

### 인프라

* `.env.local`, `.env.test` 에 두 환경 변수 추가
* Resend 콘솔에 두 템플릿 등록 완료 (placeholder 코드 키와 일치 확인)

## Branch / PR

* Branch: `feature/inquiry-email-template` (from `main`)
* PR target: `develop` — PR #1346

## 검증

* `pnpm test` (inquiry events) — 14 cases PASS
* `pnpm test` (inquiry.service) — 20 cases PASS
* tsc clean

## Out of scope (followup 가능)

* 비로그인 접수 메일에서 향후 사용자 입력 이름 수집 시 어디에 채울지는 별도 작업.
* 답변 시 게스트 케이스도 답변 알림 채널(메일)만 있는데, 답변 알림 자체는 기존 흐름 그대로 — 이번 PR 범위 아님.

---
## ENG-1839 — Phase B Sub 3 - content 8 Model 클래스명 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1839/phase-b-sub-3-content-8-model-클래스명-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-08 |
| 시작 | 2026-05-08 |
| 완료 | 2026-05-08 |

### 설명

## 요약

Phase B 잔여 정리. content 도메인 8 Model 클래스 정리. ENG-1816 (terms+celebrity) 패턴 따라 진행.

## 대상 (8 files, 모두 NO_NAME 패턴)

`@ObjectType({...})` 의 첫 인자로 `'OriginalName'` 명시 추가 → 클래스 rename → schema 보존:

* `content.model.ts:Content` → `ContentModel`
* `editor.model.ts:Editor` → `EditorModel`
* `keyword.model.ts:Keyword` → `KeywordModel`
* `content-stat.model.ts:ContentStat` → `ContentStatModel`
* `content-category.model.ts:ContentCategory` → `ContentCategoryModel`
* `content-for-processor.model.ts:ContentForProcessor` → `ContentForProcessorModel`
* `content-review.model.ts:ContentReview` → `ContentReviewModel`
* `sponsor.model.ts:Sponsor` → `SponsorModel`

## 검증

- [ ] `tsc --noEmit` 통과 (우리 변경 부분)
- [ ] (CI) `pnpm generate` 후 `schema.graphql` diff = no change

## 의존성

* Parent: ENG-1654 (Phase B)
* Reference: ENG-1697 (auth pilot), ENG-1816 (terms+celebrity)

---
## ENG-1818 — main(release/5.5.10) latent tsc 에러 fix — lastAppOpenedAt missing + e2e store-profile type never

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1818/mainrelease5510-latent-tsc-에러-fix-lastappopenedat-missing-e2e-store>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-08 |
| 시작 | — |
| 완료 | 2026-05-08 |

### 설명

## 배경

main (`release/5.5.10`) 자체에 latent tsc 에러 다수 존재. pre-commit hook 의 `npx tsc --noEmit` 가 모든 PR 에서 실패 → `--no-verify` bypass 강제 상황.

## 발견 시점

ENG-1816 (Phase B Sub 2 terms+celebrity) PR #1345 작업 중 발견. 우리 변경과 무관한 main latent error.

## 에러 목록 (release/5.5.10 기준)

### 1. `lastAppOpenedAt` missing in IUser (~10 곳)

`Property 'lastAppOpenedAt' is missing in type '{...}' but required in type 'Omit<IUser, "pushNotificationSetting">'`

* `src/modules/auth/services/primary-account.service.ts` (146, 222, 264, 302, 420, 466, 759, 822, 862)
* `src/modules/auth/services/social-account.service.ts` (79, 138, 192)
* `src/modules/user/services/admin-user.service.ts` (45, 168)
* `src/modules/user/services/user-lookup.service.ts` (20)
* `src/modules/user/services/user-nationality.service.ts` (47)
* `src/modules/user/services/user.service.ts` (671)

→ User 도메인 schema 에 `lastAppOpenedAt` 컬럼 추가됐는데 위 service 들이 IUser 객체 build 시 그 필드 누락한 채 main 머지된 상태.

### 2. `test/e2e/auth/shopby/store-profile-*` — Property does not exist on type 'never' (~10건)

`Property 'userId' / 'memberNo' / 'accessToken' / 'refreshToken' does not exist on type 'never'`

* `test/e2e/auth/shopby/store-profile-create.e2e-spec.ts` (69, 70, 71, 72)
* `test/e2e/auth/shopby/store-profile-refresh.e2e-spec.ts` (67, 68, 71, 72, 79, 80)

→ E2E test 의 type narrowing 깨짐. 어떤 변경이 type assertion 망가뜨림.

### 3. `test/e2e/user/update-last-app-opened-at.e2e-spec.ts` (61, 62)

`Property 'lastAppOpenedAt' does not exist on type '{...}'`

→ 1번과 같은 schema 변경 후속.

## 영향

* 모든 PR 의 pre-commit hook 막힘 → `--no-verify` bypass 강제
* CI 의 type check stage 도 fail 가능 (확인 필요)

## 작업

### Step 1: lastAppOpenedAt 누락 보강

* IUser interface 에 lastAppOpenedAt 정의 확인
* 위 13건 service location 에서 user object build 시 lastAppOpenedAt 필드 추가
* Repository / mapper 에서 lastAppOpenedAt 가져오는지 확인

### Step 2: store-profile e2e type fix

* `never` 로 narrowing 되는 원인 추적 (보통 GraphQL codegen 결과 type 또는 union narrowing 실패)
* 정확한 type assertion 추가

### Step 3: 검증

* `pnpm generate` 후 `tsc --noEmit` clean
* 모든 e2e 영향 받는 도메인 (auth shopby / user) 실행

## 우선순위

High — 모든 PR 의 pre-commit hook 막혀 개발 흐름 저해. 빠른 fix 필요.

## 의존성 / Reference

* ENG-1816 (Phase B Sub 2) PR #1345 — 이 latent error 때문에 `--no-verify` bypass 사용

---
## ENG-1816 — Phase B Sub 2 - terms + celebrity Model 클래스명 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1816/phase-b-sub-2-terms-celebrity-model-클래스명-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-08 |
| 시작 | 2026-05-08 |
| 완료 | 2026-05-08 |

### 설명

## 요약

Phase B 잔여 ~50건 중 가장 작고 schema break risk 낮은 도메인부터 진행. auth pilot (ENG-1697) 패턴 따라 terms 5건 + celebrity 1건 정리.

## 대상 (6 files)

### terms (5건, NO_NAME — `@ObjectType` 에 `name` 옵션 미명시 → 명시 추가 후 rename)

* `term.model.ts:Term` → `TermModel`
* `term-group.model.ts:TermGroup` → `TermGroupModel`
* `term-group-item.model.ts:TermGroupItem` → `TermGroupItemModel`
* `term-history.model.ts:TermHistory` → `TermHistoryModel`
* `term-name-segment.model.ts:TermNameSegment` → `TermNameSegmentModel`

각 `@ObjectType()` / `@ObjectType({ description: ... })` 에 `name: 'OriginalName'` 추가 → 클래스 rename → schema 보존.

### celebrity (1건, HAS_NAME — decorator 에 name 옵션 명시됨 → 안전 rename)

* `get-my-cheer-score.model.ts:MyCheerScoreResponse` → `MyCheerScoreModel`
  * decorator: `@ObjectType('MyCheerScoreResponse', { ... })` 그대로 유지
  * 파일도 `my-cheer-score.model.ts` 로 rename (파일명 ↔ 클래스명 일치)

## 제외

* `src/modules/user/types/user-status.enum.ts` — 단순 rename 아님 (위치 + 분류 정리 별도 트랙)
* commerce / delivery / soldier / content / letter — 별도 sub-issue (다음 단계)

## 검증

- [ ] `pnpm generate` 후 `schema.graphql` diff = no change
- [ ] `tsc --noEmit` 통과
- [ ] terms / celebrity 영향 받는 E2E 일부 실행

## 의존성

* Parent: ENG-1654 (Phase B)
* Reference: ENG-1697 (auth pilot, 동일 패턴)

---
## ENG-1815 — 본인인증 시 만 14세 미만일 경우 떨어지는 에러 핸들링

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1815/본인인증-시-만-14세-미만일-경우-떨어지는-에러-핸들링>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 이재진 |
| 라벨 | Complex, Frontend |
| 생성 | 2026-05-08 |
| 시작 | 2026-05-08 |
| 완료 | 2026-05-08 |

### 설명

기존 백엔드에 만 14세 이상 여부에 대한 체크 로직이 없었으나, 백엔드에서 검증 로직이 추가됨.
이에 따라 UNDER_AGE_NOT_ALLOWED 에러코드에 대한 핸들링이 프론트에서 이루어져야 함.

---
## ENG-1814 — User.lastAppOpenedAt 컬럼 + updateLastAppOpenedAt mutation 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1814/userlastappopenedat-컬럼-updatelastappopenedat-mutation-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-05-08 |
| 시작 | 2026-05-08 |
| 완료 | 2026-05-08 |

### 설명

## 요약

리텐션/이탈 분석을 위해 사용자가 앱을 켤 때 클라가 호출할 mutation 으로 `User.lastAppOpenedAt` 을 서버 시간으로 갱신한다. "앱이 켜졌다"의 정의는 클라 책임 (cold launch / background→foreground 분기는 서버가 강제하지 않음).

## 변경사항

* `User.lastAppOpenedAt DateTime? @db.Timestamptz(3)` nullable 컬럼 추가
* `updateLastAppOpenedAt: Boolean!` GraphQL mutation 추가 (인자 없음, 서버 시간, 인증 가드 통과만 필요)
* GraphQL `User` 타입에는 노출하지 않음 — 분석은 read replica 직접 쿼리 전제
* Repository / Service 레이어에 단일 책임 메서드 추가
* E2E 2 케이스 (happy path / 비인증) + Unit 1 케이스

## 영향 범위

* `src/modules/user/` — interface, repository, service, mutation resolver
* `prisma/schema.prisma` + 신규 migration `20260508120000_add_user_last_app_opened_at`
* `test/e2e/user/update-last-app-opened-at.e2e-spec.ts`

## 관련

* PR: https://github.com/goondori/goondori-backend/pull/1340
* Branch: `feature/last-app-opened-at`

---
## ENG-1805 — 회원가입 본인인증 시 만 14세 미만 차단

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1805/회원가입-본인인증-시-만-14세-미만-차단>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-05-07 |
| 시작 | 2026-05-07 |
| 완료 | 2026-05-08 |

### 설명

## 요약

회원가입 본인인증 단계에서 birthdate 기준 만 14세 미만 사용자의 가입을 차단한다. 개인정보보호법상 만 14세 미만은 법정대리인 동의가 필요한데, 현재 별도 동의 플로우가 없으므로 단순 차단으로 처리한다.

## 변경사항

* `~/utils/date.ts` 에 `isAtLeastAge(birthdate, minAge)` 헬퍼 추가 (UTC 기준 만 나이 계산, 14번째 생일 당일부터 통과)
* `~/modules/user/exceptions/under-age-not-allowed.exception.ts` 추가 — errorCode `UNDER_AGE_NOT_ALLOWED`, 상수 `MIN_SIGNUP_AGE = 14`
* `UserService.createPerson` — Portone(다날) 본인인증 후 `_getPersonOrThrow` 로 받은 birthdate 검증
* `TemporaryIdentityVerificationService.completeTemporaryVerification` — 사용자 직접 입력 birthdate 검증
* 단위 테스트 추가 (date util, UserService.createPerson, TemporaryIdentityVerificationService)

## 영향 범위

* `auth` 모듈: `temporary-identity-verification.service`
* `user` 모듈: `user.service` (`createPerson` 만)
* 기존 가입자 흐름 `updatePerson` / `deletePerson` / `verificationLogin` 은 영향 없음
* 노출 에러: `UNDER_AGE_NOT_ALLOWED` (메시지: "만 14세 이상만 가입할 수 있습니다.")

---
## ENG-1777 — [follow-up] Hotfix commerce eventType stub 정리 — dtoType + resolver filter 제거

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1777/follow-up-hotfix-commerce-eventtype-stub-정리-dtotype-resolver-filter-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-01 |
| 시작 | 2026-05-06 |
| 완료 | 2026-05-07 |

### 설명

## 배경

ENG-1776 hotfix 에서 production frontend 가 보내는 미구현 commerce eventType 8 종을 GraphQL DTO 에 stub 으로 임시 추가. 추후 프론트 배포로 해당 값들이 더 이상 filter input 으로 전달되지 않게 되면 cleanup 필요.

## 선결 조건

* Frontend 가 `getPushNotificationList` filter 에 아래 8 종을 더 이상 전달하지 않도록 배포 완료
  * `COMMERCE_PAY_DONE`, `COMMERCE_DELIVERY_DELAYED`, `COMMERCE_DELIVERY_DONE`, `COMMERCE_DELIVERY_ING`, `COMMERCE_CANCEL_DONE`, `COMMERCE_REFUND_APPROVED`, `COMMERCE_EXCHANGE_DONE`, `COMMERCE_RETURN_DONE`
* (선택) production 모니터링으로 위 값이 더 이상 들어오지 않음을 일정 기간 확인

## 작업

### 1. `push-notification-event-type.dto-type.ts`

* `// TODO(hotfix): ...` 주석 블록 제거
* stub 8 종 enum 값 제거

### 2. `get-push-notification-list.query.ts`

* `STUB_EVENT_TYPES` 상수 제거
* `// TODO(hotfix): ...` 주석 제거
* `filteredEventTypes` 변수 제거 → `eventTypes` 직접 전달로 회귀
* 더 이상 필요 없는 import 제거

---
## ENG-1776 — [hotfix] Production GraphQL enum 깨짐 — push notification commerce eventType 8 종 stub 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1776/hotfix-production-graphql-enum-깨짐-push-notification-commerce-eventtype>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Urgent |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-05-01 |
| 시작 | 2026-05-01 |
| 완료 | 2026-05-01 |

### 설명

## 배경

Production frontend 가 `getPushNotificationList` filter input 으로 backend domain 에 정의되지 않은 commerce eventType 8 종을 전달 → `BAD_USER_INPUT` GraphQL 에러로 알림센터 전체가 안 열림.

## 누락된 eventType (8 종)

* `COMMERCE_PAY_DONE`
* `COMMERCE_DELIVERY_DELAYED`
* `COMMERCE_DELIVERY_DONE`
* `COMMERCE_DELIVERY_ING`
* `COMMERCE_CANCEL_DONE`
* `COMMERCE_REFUND_APPROVED`
* `COMMERCE_EXCHANGE_DONE`
* `COMMERCE_RETURN_DONE`

## 변경 (수정 최소화)

* `PushNotificationEventTypeDtoType` (GraphQL DTO) 에만 8 종 stub 추가 → enum validation 통과
* `NotificationEventType` (domain) 에는 추가하지 않음 — 실제 dispatch / DB 에 들어가는 값이 아님
* `GetPushNotificationListQuery` 에서 stub 8 종을 query repository 호출 전에 filter 로 제거 → DB enum 충돌 방지

## TODO

프론트 배포로 위 8 종이 더 이상 filter input 으로 전달되지 않으면:

1. `push-notification-event-type.dto-type.ts` 에서 stub 8 종 제거
2. `get-push-notification-list.query.ts` 에서 `STUB_EVENT_TYPES` 상수 + filter 제거

---
## ENG-1740 — 테스트 mock as any 캐스팅 정리 (test 스킬 위반 항목)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1740/테스트-mock-as-any-캐스팅-정리-test-스킬-위반-항목>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-29 |
| 시작 | 2026-04-29 |
| 완료 | 2026-04-29 |

### 설명

Prisma fluent return type mock cast removal, Factory.build pattern adoption, as any elimination.

---
## ENG-1708 — 알림 센터 description 컬럼 추가 + Notion 기준 title/description 싱크

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1708/알림-센터-description-컬럼-추가-notion-기준-titledescription-싱크>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-24 |
| 시작 | 2026-04-24 |
| 완료 | 2026-04-29 |

### 설명

23 notification events title/description centralization, PushDeliveryDetail/NotificationBatch description column, 15 PRs merged.

---
## ENG-1706 — develop, main 충돌 해소

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1706/develop-main-충돌-해소>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-04-24 |
| 시작 | — |
| 완료 | 2026-04-24 |

_설명 없음_

---
## ENG-1697 — Phase B Sub 1 - auth 모듈 Model 클래스명 정리 (pilot)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1697/phase-b-sub-1-auth-모듈-model-클래스명-정리-pilot>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | — |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-22 |
| 시작 | 2026-04-22 |
| 완료 | 2026-04-23 |

### 설명

Pilot 8 files, safe-rename + decorator name option additions, Pattern confirmation before rest of modules.

---
## ENG-1677 — 도메인 경계 Sub 5 - UserPushNotificationSetting repository 중복 통합 (ENG-1665 후속)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1677/도메인-경계-sub-5-userpushnotificationsetting-repository-중복-통합-eng-1665-후속>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-21 |
| 시작 | 2026-04-21 |
| 완료 | 2026-04-21 |

### 설명

## 요약

ENG-1665 (community→user 이동) 리뷰 Important I2: user 모듈 안에 `UserPushNotificationSetting` Prisma 테이블을 다루는 repository가 **2개 공존**.

## 현황

**복수형 (기존)**:

* 파일: `user/repositories/user/push-notification-settings.repository.ts`
* 클래스: `PushNotificationSettingsRepository` (s 붙음)
* 메서드: `findByUserId`, `save`, `update`, `delete`
* 등록: `UserRepositoryModule` provides/exports

**단수형 (ENG-1665에서 이동)**:

* 파일: `user/repositories/push-notification-setting/push-notification-setting.repository.ts`
* 클래스: `PushNotificationSettingRepository` (s 없음)
* 메서드: `upsert`
* 등록: `PushNotificationSettingRepositoryModule` provides/exports

## 문제

* 같은 테이블에 대한 중복 repository → SSOT 위반
* 클래스명 `s` 한 글자 차이로 auto-import 혼동 유발
* 둘 다 `txHost.tx.userPushNotificationSetting` 직접 조작

## 작업

- [ ] `PushNotificationSettingsRepository`(복수)의 `findByUserId`/`save`/`update`/`delete`를 단수형으로 통합
- [ ] 호출처 migration:
  - auth/services/primary-account.service.ts
  - user/services/user.service.ts
  - push-notification/services/push-notification-dispatch.service.ts
  - auth/helpers/user-creation/user-initializer.ts
  - 기타 grep 필요
- [ ] `UserRepositoryModule`에서 provides/exports 제거
- [ ] `push-notification-settings.repository.ts` (복수) 파일 삭제
- [ ] tsc + E2E 검증

## 추가 follow-up (Minor)

* `NotificationQueryRepository.getPushNotificationSetting` → user 모듈 쪽 query-repository로 이전 (도메인 경계 정합)
* `update-push-notification-setting.interface.ts`의 Input shape → `user/dto-base/`로 이관
* DtoBase 파일명 컨벤션 통일 (`-input` 접미어)

## 의존성

ENG-1665 merge 후 진행 권장 (이동 먼저, 통합 나중)

---
## ENG-1668 — 도메인 경계 Sub 4 - vacation/food/delivery 도메인 경계 재검토 (research)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1668/도메인-경계-sub-4-vacationfooddelivery-도메인-경계-재검토-research>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-21 |
| 시작 | 2026-04-22 |
| 완료 | 2026-04-22 |

### 설명

## 요약

감사 agent가 "User* prefix인 Prisma 엔티티는 user 모듈로 이동"이라는 공격적 기준으로 ~65개 파일 재배치를 권고. 각 후보 entity를 DDD bounded context 관점에서 재검토.

## 결정: 네 케이스 모두 **현 위치 유지**

| Entity | Aggregate? | External? | Feature FK? | 결정 |
| -- | -- | -- | -- | -- |
| `UserVacation` + `UserSchedule` + `UserVacationUsage` | Yes: 차감/복원 invariant | No | `VacationType` | **vacation 유지** |
| `UserAllergy` | No | No | `Allergy` (food) | **food 유지** |
| `UserDeliveryAddress` | No | Shopby 동기화 | `OrderDeliveryAddressHistory` | **delivery 유지** |
| `UserNotification` + `UserNotificationDelivery` | Yes: dispatch aggregate + FCM gate | FCM | `PushDeliveryDetail` | **push-notification 유지** |

## 근거

* **Vacation**: `VacationService` / `ScheduleService`가 transactional rebalance invariant (휴가 차감/복원, schedule-vacation 상관관계)를 지킴. Rich aggregate이고 vacation 도메인 언어 그대로.
* **UserAllergy**: `Allergy` master entity와 강결합, 급식 필터링 context. Food bounded context.
* **UserDeliveryAddress**: Shopby shipping address와 동기화, sequence 기반 기본 배송지 관리. Delivery-commerce context.
* **UserNotification**: `PushNotificationDispatchService`의 dispatch aggregate. FCM gate 3종 (token + 야간 + preference)과 transactional 원자성이 모두 push-notification 소속.

## 산출물

* `docs/solutions/best-practices/2026-04-22-user-prefix-entity-module-ownership.md` — 앞으로 같은 판단이 반복되지 않도록 기준 문서화
  * Aggregate / External integration / Feature FK / User profile 속성 판별 알고리듬
  * ENG-1665/1666/1667/1677 (이전 완료)와 이번 결정 (유지)의 기준 통합

## 작업 체크리스트

- [X] 각 엔티티별 domain ownership 재검토
- [X] 기준 문서화 (docs/solutions/best-practices/)
- [X] 결과: 추가 이동 sub-issue 생성 불필요 — 모두 현 위치 유지

## 비고

이 결정은 ENG-1664 parent의 scope를 완전히 해결함. 추가 sub-issue 없이 ENG-1664도 close 가능.

---
## ENG-1667 — 도메인 경계 Sub 3 - user/store Account/AccountDetail 중복 해결 (12 files)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1667/도메인-경계-sub-3-userstore-accountaccountdetail-중복-해결-12-files>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-21 |
| 시작 | 2026-04-21 |
| 완료 | 2026-04-22 |

### 설명

## 요약

`Account`, `AccountDetail` Prisma 엔티티의 repository가 user와 store 두 모듈에 중복 존재. 소유자 결정 후 한쪽 제거.

## 현재 상태

**user 모듈**:

```
user/repositories/account/account.repository.ts
user/repositories/account/account.repository.module.ts
user/repositories/account-detail/account-detail.repository.ts
user/repositories/account-detail/account-detail.repository.module.ts
```

**store 모듈**:

```
store/repositories/account/account.repository.ts
store/repositories/account/account.repository.module.ts
store/repositories/account-detail/account-detail.repository.ts
store/repositories/account-detail/account-detail.repository.module.ts
```

## 작업 체크리스트

- [ ] 각 파일 실제 구현 비교 (같은지/다른지)
- [ ] 비즈니스 맥락 판단: Account = 인앱 재화/구매 계정 = store 도메인 (추정)
- [ ] 한쪽 repository 제거, 다른 쪽 도메인에서 import
- [ ] 모든 사용처 import 경로 통일
- [ ] module.ts provider/import 정리
- [ ] tsc 0 에러 확인

## 판단 권고

store가 주 owner (Account는 인앱 purchase context). user 쪽 중복 제거하고 필요 시 store export 사용.

---
## ENG-1666 — 도메인 경계 Sub 2 - user/food UserDeliciousMenuKeyword 중복 해결

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1666/도메인-경계-sub-2-userfood-userdeliciousmenukeyword-중복-해결>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-21 |
| 시작 | 2026-04-21 |
| 완료 | 2026-04-21 |

### 설명

## 요약

`UserDeliciousMenuKeyword` 엔티티가 user와 food 두 모듈에 동시에 존재. 어느 쪽이 소유할지 결정하고 중복 제거.

## 현재 상태

**food 모듈 (8 files)**:

```
food/__tests__/factories/user-delicious-menu-keyword.factory.ts
food/dto/create-user-delicious-menu-keyword.request.ts
food/graphql/resolvers/mutations/create-user-delicious-menu-keyword.mutation.ts
food/graphql/resolvers/mutations/delete-user-delicious-menu-keyword.mutation.ts
food/graphql/resolvers/queries/get-user-delicious-menu-keyword-list.query.ts
food/interfaces/user-delicious-menu-keyword.interface.ts
food/repositories/user-delicious-menu-keyword/index.ts
food/repositories/user-delicious-menu-keyword/user-delicious-menu-keyword.repository.ts
```

**user 모듈 (일부 중복)**:

```
user/repositories/user-delicious-menu-keyword/...
```

## 작업 체크리스트

- [ ] 비즈니스 맥락 판단: food가 주 owner인가? (식단 keyword = food 컨텍스트)
- [ ] 한쪽 파일 완전 제거, 다른 쪽만 유지
- [ ] 참조 import 경로 통일
- [ ] 관련 module.ts 정리
- [ ] tsc 0 에러 확인
- [ ] E2E 통과

## 판단 권고

food가 주 owner (식단 keyword는 food 도메인 기능). user 쪽 중복 제거.

---
## ENG-1665 — 도메인 경계 Sub 1 - community → user: UserPushNotificationSetting 이동 (10 files)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1665/도메인-경계-sub-1-community-user-userpushnotificationsetting-이동-10-files>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-21 |
| 시작 | 2026-04-21 |
| 완료 | 2026-04-21 |

### 설명

## 요약

`UserPushNotificationSetting`은 사용자 개인 preference로 community/content 등 여러 도메인의 알림 설정을 통합 저장. 현재 community 모듈에 위치. user 모듈로 이동.

---
## ENG-1664 — 도메인 경계 정리 (cross-module misplacement)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1664/도메인-경계-정리-cross-module-misplacement>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-21 |
| 시작 | — |
| 완료 | 2026-04-22 |

### 설명

## 요약

Phase A/B/C 네이밍 컨벤션 정리는 모듈 내 파일/클래스 네이밍만 대상이었음. 그 과정에서 발견된 **모듈 경계를 잘못 두른** 케이스들을 별도 트랙으로 정리.

---
## ENG-1660 — 팝업 스토어 QA

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1660/팝업-스토어-qa>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-21 |
| 시작 | 2026-04-21 |
| 완료 | 2026-04-28 |

_설명 없음_

---
## ENG-1655 — 네이밍 컨벤션 Phase C - Exception/Interface prefix + 디렉터리 위치 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1655/네이밍-컨벤션-phase-c-exceptioninterface-prefix-디렉터리-위치-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-20 |
| 시작 | 2026-04-21 |
| 완료 | 2026-04-21 |

### 설명

## 요약

Exception 클래스명, Interface I-prefix, Service 디렉터리 위치 등 잔여 컨벤션 위반 정리.

---
## ENG-1654 — 네이밍 컨벤션 Phase B - Model/Input/Enum 클래스명 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1654/네이밍-컨벤션-phase-b-modelinputenum-클래스명-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-20 |
| 시작 | 2026-04-22 |
| 완료 | 2026-05-12 |

### 설명

## 요약

GraphQL Model/Input/Enum 클래스명을 컨벤션(`{Feature}Model`, `{Feature}Input`, `{Feature}Enum` suffix)에 맞게 통일.

---
## ENG-1653 — 네이밍 컨벤션 Phase A - Resolver 리네이밍 + 디렉터리 재구조 + barrel export

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1653/네이밍-컨벤션-phase-a-resolver-리네이밍-디렉터리-재구조-barrel-export>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-20 |
| 시작 | 2026-04-20 |
| 완료 | 2026-04-21 |

### 설명

## 요약

전 모듈 GraphQL resolver 파일/클래스 네이밍을 컨벤션에 맞게 통일. 스키마 불변(operation name/schema decorator 보존).

---
## ENG-1642 — [도메인][알림센터] 알림 삭제 mutation — 개별 + 벌크

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1642/도메인알림센터-알림-삭제-mutation-개별-벌크>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-20 |
| 시작 | 2026-04-20 |
| 완료 | 2026-04-20 |

### 설명

## 배경

현재 `src/modules/push-notification` 도메인에 `markPushNotificationAsRead` 만 존재. 앱 알림센터에서 **삭제 기능**이 누락되어 사용자가 쌓인 알림을 지울 방법이 없음.

---
## ENG-1633 — [도메인][Community] POST_SELECTED_HOT 알림 이벤트 발송 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1633/도메인community-post-selected-hot-알림-이벤트-발송-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-15 |
| 시작 | — |
| 완료 | 2026-05-01 |

### 설명

## 배경

현재 Hot 선정 batch 는 존재하지만 **hot 선정 시 알림 발송 로직이 없음** — event emit 안 됨.

---
## ENG-1632 — [도메인][Community] POST_LIKED / COMMENT_LIKED 알림 이벤트 발송 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1632/도메인community-post-liked-comment-liked-알림-이벤트-발송-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-15 |
| 시작 | 2026-04-20 |
| 완료 | 2026-04-20 |

### 설명

## 배경

`likePost` / `likeReply` mutation 과 `CommunityService.createPostLike` / `createReplyLike` 는 이미 존재하지만 **알림 발송 로직이 없음**

---
## ENG-1629 — [도메인][Content] CONTENT_COMMENT_LIKED 알림 이벤트 발송 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1629/도메인content-content-comment-liked-알림-이벤트-발송-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-15 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-18 |

### 설명

## 배경

`likeContentReply` mutation 과 `ContentReplyService.createLike` 는 이미 존재하지만 **알림 발송 로직이 없음**

---
## ENG-1606 — [인프라] Dispatch 서비스에 preference 기반 FCM gate 주입 (DB 저장은 유지)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1606/인프라-dispatch-서비스에-preference-기반-fcm-gate-주입-db-저장은-유지>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-14 |
| 완료 | 2026-04-15 |

### 설명

## 완료 내역

Dispatch 서비스에 사용자 `UserPushNotificationSetting` 기반 FCM gate 주입. **DB 로우는 계속 저장 (알림센터 노출 보장), FCM 전송만 gate.**

---
## ENG-1605 — [인프라] UserPushNotificationSetting 확장 + 기존 필드 rename (GraphQL 하위호환 유지)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1605/인프라-userpushnotificationsetting-확장-기존-필드-rename-graphql-하위호환-유지>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-15 |

### 설명

## 완료 내역

DB column 변경: RENAME + ADD (default true) 신규 필드.

---
## ENG-1602 — [도메인][Content] 콘텐츠 푸시 알림 확장 + 기존 admin-broadcast Dispatch 전환

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1602/도메인content-콘텐츠-푸시-알림-확장-기존-admin-broadcast-dispatch-전환>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-16 |

### 설명

## 목표

콘텐츠 도메인의 사용자 트리거 알림 (댓글/대댓글, 관리자 삭제) 을 Dispatch 서비스로 전환.

---
## ENG-1600 — [도메인][Community] 커뮤니티 푸시 알림 구현 (댓글/대댓글/좋아요 등)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1600/도메인community-커뮤니티-푸시-알림-구현-댓글대댓글좋아요-등>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-16 |

### 설명

## 목표

커뮤니티 도메인의 **현재 서버에서 알림을 실제로 발송 중인 경로** 를 Dispatch 서비스로 전환.

---
## ENG-1598 — [도메인][Inquiry] 문의 알림 → Dispatch 서비스로 전환

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1598/도메인inquiry-문의-알림-dispatch-서비스로-전환>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-15 |

### 설명

## 목표

현재 `inquiry-answered` / `inquiry-closed` event-handler 가 `txHost.tx` 를 직접 조작하고 FCM 을 호출. 이를 `PushNotificationDispatchService.dispatch()` 로 위임.

---
## ENG-1596 — [인프라] Phase 5.5 — Dispatch 에 legacy Notification dual-write 지원

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1596/인프라-phase-55-dispatch-에-legacy-notification-dual-write-지원>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-15 |

### 설명

## 목적

구버전 앱이 여전히 `Notification` 테이블을 읽고 있는 동안 호환 유지용 dual-write.

---
## ENG-1595 — [인프라] Phase 5 — GetPushNotificationList 에 tiers 필터 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1595/인프라-phase-5-getpushnotificationlist-에-tiers-필터-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | 2026-04-15 |
| 완료 | 2026-04-15 |

### 설명

## 목표

알림센터 리스트 조회 쿼리에 `tiers: UserNotificationTier[]` 필터 필드 추가.

---
## ENG-1594 — [인프라][완료] Tier 매핑 노션 스펙 정합 + inquiry 하드코딩 제거

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1594/인프라완료-tier-매핑-노션-스펙-정합-inquiry-하드코딩-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | 2026-04-14 |

### 설명

## 완료 내역

* `COMMERCE_PURCHASE_CONFIRM_REMINDER: MARKETING → SYSTEM` (배송알림 스펙 "자동 구매 확정 예정 안내" D-1 정보성)
* `inquiry-answered.event-handler` / `inquiry-closed.event-handler` 4 지점 `USER_NOTIFICATION_TIER.ACTIVITY` 하드코딩 제거 → `resolveNotificationTier(eventType)` 호출로 대체
* `NOTIFICATION_EVENT_TYPE_TIER` 단일 진실 공급원 유지

## 관련 PR

[https://github.com/goondori/goondori-backend/pull/1170](<https://github.com/goondori/goondori-backend/pull/1170>)

---
## ENG-1593 — [인프라][완료] UserNotificationDomain enum 정리 — tier 중복 제거

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1593/인프라완료-usernotificationdomain-enum-정리-tier-중복-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | 2026-04-14 |

### 설명

## 완료 내역

`UserNotificationDomain` enum 에서 `SYSTEM`, `MARKETING` 제거 (tier 개념과 중복)

---
## ENG-1592 — [인프라][완료] Phase 4 — PushNotificationDispatchService + 2 Repository + module export

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1592/인프라완료-phase-4-pushnotificationdispatchservice-2-repository-module>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | 2026-04-14 |

### 설명

PushNotificationDispatchService.dispatch() tier-aware pipeline, FCM calls post-DB commit, MARKETING tier nighttime blocking, 10 unit tests.

---
## ENG-1591 — [인프라][완료] Phase 3 — Tier Resolver + expiry 상수 + 기존 callers 일괄 적용

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1591/인프라완료-phase-3-tier-resolver-expiry-상수-기존-callers-일괄-적용>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | 2026-04-14 |

### 설명

## 완료 내역

* `constants/notification-event-type-tier.constant.ts` — `NOTIFICATION_EVENT_TYPE_TIER` eventType→tier 매핑 + `resolveNotificationTier()` helper
* `constants/notification-tier-expiry.constant.ts` — `NOTIFICATION_TIER_EXPIRY_DAYS` (SYSTEM=180 / ACTIVITY=90 / MARKETING=30, Figma 기준) + `computeNotificationExpiresAt()`
* 기존 callers (`shopby-order-push-notification.service`, `admin-broadcast-push-notification.service`, content/store handler) 에 tier 주입

## 관련 PR

[https://github.com/goondori/goondori-backend/pull/1170](<https://github.com/goondori/goondori-backend/pull/1170>)

---
## ENG-1590 — [인프라][완료] Phase 2 — Domain types (UserNotificationTier as const + interfaces 정리)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1590/인프라완료-phase-2-domain-types-usernotificationtier-as-const-interfaces-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | 2026-04-14 |

### 설명

UserNotificationTier type definition, domain interfaces updated with tier field, Repository signatures.

---
## ENG-1589 — [인프라][완료] Phase 1 — Schema: UserNotificationTier enum + 3 모델 tier 컬럼 + migration 백필

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1589/인프라완료-phase-1-schema-usernotificationtier-enum-3-모델-tier-컬럼-migration>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Infra |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | 2026-04-14 |

### 설명

UserNotificationTier enum, 3 models with tier column, migration with backfill.

---
## ENG-1553 — [리팩터링] Repository positional 파라미터 → where 객체 + Pick<IDomain> 전환 (15개 메서드)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1553/리팩터링-repository-positional-파라미터-where-객체-pickidomain-전환-15개-메서드>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-09 |
| 시작 | 2026-04-09 |
| 완료 | 2026-04-09 |

### 설명

## 개요

Phase 2 soft-delete 리팩터링에서 positional 파라미터로 남겨둔 15개 Repository/QR 메서드를 where 객체 + `Pick<IDomain, ...>` + `OptionalPick<IDomain, 'deletedAt'>` 패턴으로 전환.

## 대상 메서드 (15개)

### community (3)

* `report.repository.ts`: findPostWithWriter, findReplyWithWriter, findCelebrityCheerMessageWithUser, findContentReplyWithWriter (4 메서드)
* `admin-user.repository.ts`: changeNickname
* `nickname.query-repository.ts`: checkNicknameExist

### inquiry (3)

* `inquiry.repository.ts`: findInquiryById
* `inquiry.query-repository.ts`: getMyInquiry, adminInquiry

### survey (4)

* `survey.repository.ts`: findSurveyById, deactivateSurveyNotIn
* `survey.query-repository.ts`: findActiveSurveys, findActiveSurveyById

### terms (3)

* `term.query-repository.ts`: getTerm
* `term-group.query-repository.ts`: getTermGroup
* `term-group-item.query-repository.ts`: getTermGroupItem

### benefit (1)

* `benefit.query-repository.ts`: findAllActiveBenefitCategoryList

### celebrity (1)

* `celebrity-misc.query-repository.ts`: checkUserNameExist

## 변경 패턴

```typescript
// BEFORE
findById(id: string, deletedAt?: Date | null)

// AFTER
findById(where: Pick<IDomain, 'id'> & OptionalPick<IDomain, 'deletedAt'>)
```

* 모든 caller 수정: positional args → where 객체로 변경
* `OptionalPick` 사용 (from `~/utils/util-types`)

## 참고

* policy 3파일 + auth/otp 1파일은 이미 PR #1160에서 전환 완료
* docs/solutions/best-practices/repository-soft-delete-parameter-conventions.md 참조

---
## ENG-1552 — [리팩터링] Kysely SQL 내 상태 문자열 리터럴 → 도메인 상수 전환

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1552/리팩터링-kysely-sql-내-상태-문자열-리터럴-도메인-상수-전환>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-09 |
| 시작 | 2026-04-09 |
| 완료 | 2026-04-09 |

### 설명

## 개요

Kysely `sql` 태그 내부에서 PostgreSQL enum 값을 문자열 리터럴로 직접 사용하는 곳이 있음.
Prisma.sql과 달리 Kysely sql 태그의 array cast 구문(`ARRAY[...]::"EnumType"[]`)은 단순 parameterized binding으로 교체 불가 — Kysely SQL builder 패턴으로 변환 필요.

## 대상 파일

* `celebrity/query-repositories/celebrity-cheer.query-repository.ts` line 12
  * `ARRAY['ACTIVE', 'BLIND_TEMPORARY', 'BLIND_PERMANENT']::"CelebrityCheerMessageStatus"[]`
  * Kysely `sql` 태그 내 PostgreSQL array cast — parameterized binding 구조 변경 필요

## 참고

* `CELEBRITY_CHEER_MESSAGE_STATUS` 도메인 상수 이미 존재 (`~/modules/celebrity/interfaces/types/`)
* celebrity event handler의 동일 패턴은 Prisma.sql이라 `Prisma.join([...])` 으로 이미 교체 완료 (PR #1160)

## 관련

* <issue id="84c2c21d-fad6-4746-9e3b-21aea37e9ee8">ENG-1551</issue> (asc/desc 문자열 리터럴 전환)
* PR #1160

---
## ENG-1551 — [리팩터링] 'asc'/'desc' 문자열 리터럴 → SORT_ORDER 상수 전환 (100건+)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1551/리팩터링-ascdesc-문자열-리터럴-sort-order-상수-전환-100건>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-09 |
| 시작 | 2026-04-09 |
| 완료 | 2026-04-09 |

### 설명

## 개요

코드베이스 전체 감사에서 `'asc'`/`'desc'` 문자열 리터럴이 100건+ 사용 중.
`SORT_ORDER` as const 상수(`~/modules/shared/interfaces/types/sort-order.type`)로 전환 필요.

## 현황

| 사용 위치 | 건수 | 비고 |
| -- | -- | -- |
| Prisma `orderBy` (dataloaders, repositories) | \~40 | 직접 교체 가능 |
| Kysely `.orderBy()` | \~20 | Kysely API가 string 받으므로 타입 호환 확인 필요 |
| GraphQL input `defaultValue` | \~10 | `@Field` decorator 내 |
| QR 내 sort option 비교 (`=== 'desc'`) | \~20 | community/celebrity admin QR |
| 인터페이스 타입 정의 `Record<string, 'asc' | 'desc'>` | \~5 | `SortOrder` 타입으로 교체 |

## 제외 모듈

* commerce (리팩터링 금지)
* push-notification, user, delivery (별도 관리)

## 참고

* 이미 `SORT_ORDER` 상수 사용 중인 파일: `celebrity-detail.query-repository.ts`, `celebrity-cheer.query-repository.ts` 등
* `SortOrder` enum (`~/types/sort-order.enum.ts`)은 레거시 — shared 모듈의 `SORT_ORDER` as const 사용
* `check-string-literals.sh` 훅이 `'asc'`/`'desc'` 감지 중이지만 기존 코드에서는 수정 시에만 경고

## 관련 작업

* PR #1160 (convention-violations-cleanup) — 일부 교체 완료
* docs/solutions/best-practices/string-literals-to-domain-constants.md

---
## ENG-1549 — 캘린더 기획 파악

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1549/캘린더-기획-파악>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-09 |
| 시작 | 2026-04-10 |
| 완료 | 2026-04-13 |

_설명 없음_

---
## ENG-1521 — [Admin] 금칙어 생성 — 도메인 선택 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1521/admin-금칙어-생성-도메인-선택-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Feature, Admin |
| 생성 | 2026-04-07 |
| 시작 | 2026-04-07 |
| 완료 | 2026-04-07 |

### 설명

## 개요

어드민 금칙어 생성 폼에 도메인 선택 필드를 추가한다. 백엔드 API는 PR #1143에서 이미 배포 완료.

## 레포지토리

`goondori-admin`

## 백엔드 API 변경사항 (이미 배포됨)

### AdminCreateProhibitedWordInput 변경

* `name: String!` — 금칙어 (기존)
* `domain: ProhibitedWordDomainEnum` — 금칙어 도메인 (**신규, nullable, 미지정 시 COMMON**)

### ProhibitedWordDomainEnum 값

* `NICKNAME` — 닉네임
* `COMMUNITY` — 커뮤니티 (게시글/댓글)
* `CONTENT` — 콘텐츠 (댓글)
* `COMMON` — 공통 (모든 도메인에 적용, 기본값)

## 작업 내용

1. 금칙어 생성 폼에 **도메인 선택 드롭다운** 추가
   * 기본 선택값: `COMMON` (공통)
   * 옵션: 닉네임(NICKNAME) / 커뮤니티(COMMUNITY) / 콘텐츠(CONTENT) / 공통(COMMON)
2. `adminCreateProhibitedWord` mutation 호출 시 `domain` 파라미터 전달
3. GraphQL codegen 재실행하여 타입 동기화

## 관련 백엔드 이슈

* ENG-1486 (금칙어 도메인 분리: 어드민 금칙어 생성 시 도메인 지정) — Done

## 완료 기준

- [ ] 금칙어 생성 시 도메인을 선택할 수 있다
- [ ] 도메인 미선택 시 COMMON으로 생성된다
- [ ] 생성된 금칙어가 목록에서 올바른 도메인으로 표시된다

---
## ENG-1520 — [Admin] 금칙어 목록 — 도메인 컬럼 + 필터 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1520/admin-금칙어-목록-도메인-컬럼-필터-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Feature, Admin |
| 생성 | 2026-04-07 |
| 시작 | 2026-04-07 |
| 완료 | 2026-04-07 |

### 설명

## 개요

어드민 금칙어 목록 페이지에 도메인 관련 UI를 추가한다. 백엔드 API는 PR #1143에서 이미 배포 완료.

## 레포지토리

`goondori-admin`

## 백엔드 API 변경사항 (이미 배포됨)

### ProhibitedWordDomainEnum 값

* `NICKNAME` — 닉네임
* `COMMUNITY` — 커뮤니티 (게시글/댓글)
* `CONTENT` — 콘텐츠 (댓글)
* `COMMON` — 공통 (모든 도메인에 적용)

### GraphQL 스키마 변경

**ProhibitedWord 타입** — `domain: ProhibitedWordDomainEnum!` 필드 추가 (non-nullable)

**AdminProhibitedWordListInput** — `domain: ProhibitedWordDomainEnum` 필터 추가 (nullable, 미지정 시 전체 조회)

## 작업 내용

1. 금칙어 목록 테이블에 **도메인 컬럼** 추가
   * `ProhibitedWordDomainEnum` 값을 한글 라벨로 표시 (NICKNAME → 닉네임, COMMUNITY → 커뮤니티, CONTENT → 콘텐츠, COMMON → 공통)
2. 목록 필터 영역에 **도메인 드롭다운** 추가
   * 기본값: 전체 (domain 미전송)
   * 옵션: 전체 / 닉네임 / 커뮤니티 / 콘텐츠 / 공통
3. GraphQL codegen 재실행하여 타입 동기화

## 관련 백엔드 이슈

* ENG-1487 (금칙어 도메인 분리: 어드민 금칙어 목록 도메인 필터 조회) — Done

## 완료 기준

- [ ] 금칙어 목록에 도메인 컬럼이 표시된다
- [ ] 도메인 필터로 특정 도메인의 금칙어만 조회할 수 있다
- [ ] 필터 미지정 시 전체 금칙어가 조회된다 (기존 동작 유지)

---
## ENG-1506 — [Phase 6] Service txHost 직접 접근 전면 제거 — 전체 감사 기반 (62건, 10개 서비스)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1506/phase-6-service-txhost-직접-접근-전면-제거-전체-감사-기반-62건-10개-서비스>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-06 |
| 시작 | 2026-04-08 |
| 완료 | 2026-04-09 |

### 설명

## 개요

전체 코드베이스 Service 레이어의 txHost.tx 직접 접근을 Repository/Service 위임으로 교체.
Phase 3\~5의 포괄적 감사 기반 정리.

## 전체 감사 결과 (62개 txHost.tx 호출, 10개 서비스)

| 모듈 | 서비스 | own-domain | cross-domain | cross 테이블 |
| -- | -- | -- | -- | -- |
| celebrity | celebrity-admin.service | 15 | 2 | user, adminStatusChangeLog, report |
| celebrity | cheer-message.service | 11 | 2 | user |
| celebrity | celebrity-favorite.service | 8 | 3 | user |
| celebrity | celebrity-registration-request.service | 3 | 1 | user |
| food | food.service | 2 | 4 | user |
| benefit | benefit.service | 0 | 3 | user |
| commerce | cart.service | 1 | 0 | — |
| commerce | store-profile-batch.service | 3 | 0 | — |
| letter | mailbox.service | 0 | 2 | user, userSoldier |
| push-notification | push-notification-target-count.service | 0 | 2 | user |
| **합계** | **10개 서비스** | **43** | **19** | — |

## 해결 방향

### Cross-domain (19개): 대상 도메인 Service 주입

* `user` 접근 (17개): UserService.findByIdOrThrow() 주입으로 교체
* `userSoldier` 접근 (1개): SoldierService 또는 SoldierRepository 주입
* `adminStatusChangeLog` 접근 (2개): AdminStatusChangeLogRepository 주입
* `report` 접근 (1개): ReportRepository 주입

### Own-domain (43개): 각 도메인 Repository 레이어 구축

* Celebrity 모듈: 7개 Repository 신규/확장 (37개 호출)
* Commerce 모듈: 2개 Repository 신규/확장 (4개 호출)
* Food 모듈: 1개 Repository 확장 (2개 호출)

## 브랜치

`chore/service-txhost-removal`

---
## ENG-1499 — [Phase 5] Auth/User Service 직접 DB 접근 리팩터링 (~15건)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1499/phase-5-authuser-service-직접-db-접근-리팩터링-15건>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-06 |
| 시작 | 2026-04-08 |
| 완료 | 2026-04-09 |

### 설명

## 개요

Auth/User 모듈의 복잡한 Service 직접 DB 접근 리팩터링.

## 위반 파일

* `auth/services/primary-account.service.ts` — buildUserDetails 헬퍼 함수 + socialAccount 직접 접근 (\~9건)
* `user/services/user.service.ts` — prohibitedWord, avatar, user 직접 접근 (\~8건)

## 복잡도

* `buildUserDetails()` 헬퍼 함수가 PrismaService를 직접 받아 사용 → Repository 패턴으로 전환 필요
* `user.service.ts`의 `updateUserProfile()`이 트랜잭션 내에서 다수 테이블 접근 → 구조적 리팩터링 필요

## 브랜치

`chore/auth-user-service-refactor`

---
## ENG-1498 — [Phase 4] Celebrity 모듈 Repository 생성 + Service 리팩터링 (~48건)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1498/phase-4-celebrity-모듈-repository-생성-service-리팩터링-48건>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-06 |
| 시작 | 2026-04-07 |
| 완료 | 2026-04-08 |

### 설명

## 개요

Celebrity 모듈 4개 서비스가 Repository 없이 직접 DB 접근하는 \~48건 제거. Repository를 새로 생성해야 함.

## 위반 서비스

* `celebrity/services/celebrity-admin.service.ts` — 17건
* `celebrity/services/cheer-message.service.ts` — 13건
* `celebrity/services/celebrity-favorite.service.ts` — 11건
* `celebrity/services/celebrity-registration-request.service.ts` — 7건

## 필요한 Repository

* CelebrityRepository (celebrity, celebrityCategory CRUD)
* CheerMessageRepository (celebrityCheerMessage, cheerOutBox CRUD)
* CheerMessageLikeRepository (cheerMessageLike CRUD)
* CelebrityFavoriteRepository (celebrityFavorite CRUD)
* CelebrityRegistrationRequestRepository (celebrityRegistrationRequest CRUD)

## 브랜치

`chore/celebrity-repository-creation`

---
## ENG-1497 — [Phase 3] Service 직접 DB 접근 제거 — 단순 케이스 (14건)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1497/phase-3-service-직접-db-접근-제거-단순-케이스-14건>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-06 |
| 시작 | 2026-04-07 |
| 완료 | 2026-04-07 |

### 설명

## 개요

Service가 Repository를 거치지 않고 직접 `txHost.tx` / `prismaService`로 DB 접근하는 단순 케이스 제거.

## 위반 파일

* `food/services/food.service.ts` — user 테이블 직접 접근 6건
* `benefit/services/benefit.service.ts` — user 테이블 직접 접근 3건
* `letter/services/mailbox.service.ts` — user + userSoldier 직접 접근 3건
* `push-notification/services/push-notification-target-count.service.ts` — user count 1건
* `commerce/services/cart.service.ts` — deliveryTemplate 1건
* `commerce/services/store-profile-batch.service.ts` — storeProfile 3건 (Kysely 포함)

## 브랜치

`chore/service-db-access-simple-cleanup`

---
## ENG-1496 — [Phase 2] Repository Cross-Domain 테이블 접근 제거 (7건)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1496/phase-2-repository-cross-domain-테이블-접근-제거-7건>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-06 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

Repository가 자기 도메인이 아닌 다른 모듈의 테이블에 직접 접근하는 7건 제거.

## 위반 파일

* `community/repositories/post.repository.ts` — `findUser()` → user 테이블
* `community/repositories/reply.repository.ts` — `findUser()` → user 테이블
* `community/repositories/nickname.repository.ts` — `findUserById()` → user 테이블
* `community/repositories/report.repository.ts` — celebrityCheerMessage 테이블
* `notification/query-repositories/notification.query-repository.ts` — user 테이블 + post 테이블
* `commerce/repositories/order/order.repository.ts` — userDeliveryAddress 테이블

## 브랜치

`chore/cross-domain-repo-cleanup`

---
## ENG-1495 — [Phase 1] Resolver 직접 DB 접근 제거 (11건)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1495/phase-1-resolver-직접-db-접근-제거-11건>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-06 |
| 시작 | — |
| 완료 | 2026-04-07 |

### 설명

## 개요

Resolver가 `this.txHost.tx`로 직접 DB에 접근하는 11개 위반 제거. Resolver는 Service/Mapper/QueryRepository만 의존해야 함.

## 위반 파일

### Content Module (7건)

* `content/graphql/resolvers/mutations/create-content-reply.mutation.ts` — `txHost.tx.user`
* `content/graphql/resolvers/mutations/update-content-reply.mutation.ts` — `txHost.tx.user`
* `content/graphql/resolvers/mutations/delete-content-reply.mutation.ts` — `txHost.tx.user`
* `content/graphql/resolvers/content-reply.resolver.ts` — `txHost.tx.like`, `txHost.tx.adminStatusChangeLog`, `txHost.tx.block`
* `content/graphql/resolvers/content.resolver.ts` — `txHost.tx.bookmark`

### Other Modules (4건)

* `soldier/graphql/resolvers/mutations/create-soldier-from-celebrity.mutation.ts` — `txHost.tx.celebrity`
* `user/graphql/resolvers/user.resolver.ts` — `txHost.tx.storeProfile`
* `letter/graphql/resolvers/mailbox.resolver.ts` — `txHost.tx.mailbox` (2곳)

## 브랜치

`chore/resolver-db-access-cleanup`

---
## ENG-1491 — Community PostRepository/ReplyRepository의 findUser 메서드를 UserRepository로 이동

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1491/community-postrepositoryreplyrepository의-finduser-메서드를-userrepository로>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-06 |
| 시작 | — |
| 완료 | 2026-04-09 |

### 설명

## 배경

Community 모듈의 PostRepository, ReplyRepository에 `findUser(userId)` 메서드가 있어 User 테이블을 직접 조회하고 있다. Repository가 자기 도메인이 아닌 다른 도메인 테이블에 직접 접근하는 것은 아키텍처 위반이다.

## 문제 파일

* `src/modules/community/repositories/post.repository.ts` — `findUser(userId)` 메서드
* `src/modules/community/repositories/reply.repository.ts` — `findUser(userId)` 메서드 (추정)

## 호출처

* `community/services/post.service.ts` — `this.postRepository.findUser(userId)` (createPost, updatePost, deletePost)
* `community/services/reply.service.ts` — `this.replyRepository.findUser(userId)` (createReply, updateReply)

## 개선 방향

1. User 조회를 UserRepository (또는 공통 모듈)로 이동
2. PostService/ReplyService에서 UserRepository를 주입받아 사용
3. PostRepository/ReplyRepository에서 findUser 메서드 삭제
4. ENG-1490 (Content resolver 유저 검증 위임)과 동일한 패턴으로 통일

## 관련 컨벤션

* Repository는 자기 도메인 테이블만 접근해야 함
* 다른 도메인 데이터는 해당 도메인의 Repository/Service를 주입받아 사용

---
## ENG-1490 — Resolver 내 User 검증 로직 서비스 레이어로 위임

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1490/resolver-내-user-검증-로직-서비스-레이어로-위임>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-06 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 배경

현재 content-reply mutation resolver 3개에서 직접 DB 조회 + 유저 정지 체크를 수행하고 있다.
이는 Resolver → Repository 직접 접근 금지 원칙에 위배되며, 동일 로직이 여러 resolver에 중복된다.

## 문제 파일

* `src/modules/content/graphql/resolvers/mutations/create-content-reply.mutation.ts`
* `src/modules/content/graphql/resolvers/mutations/delete-content-reply.mutation.ts`
* `src/modules/content/graphql/resolvers/mutations/update-content-reply.mutation.ts`

## 현재 코드 (반복 패턴)

```typescript
const userId = getUserId(ctx);
if (userId === null) {
    throw new UserNotFoundException();
}

const writer = await this.txHost.tx.user.findUnique({ where: { id: userId } });
if (writer === null) {
    throw new UserNotFoundException();
}

if (!isNil(writer.suspensionEndDate) && writer.suspensionEndDate > new Date()) {
    throw new SuspendedUserActivityException();
}
```

## 개선 방향

1. User 존재 확인 + 정지 체크를 UserService 또는 해당 도메인 Service로 위임
2. Resolver에서 `this.txHost.tx.user.findUnique` 직접 호출 제거
3. 동일 패턴이 있는 다른 resolver도 함께 정리 (content.resolver.ts, soldier, letter 등 11개 파일)

## 관련 컨벤션

* Resolver → Repository/DB 직접 접근 금지 ([CLAUDE.md](<http://CLAUDE.md>) Dependency Direction)
* Resolver는 Service, Mapper, QueryRepository(Query only)만 의존 가능

---
## ENG-1487 — 금칙어 도메인 분리: 어드민 금칙어 목록 도메인 필터 조회

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1487/금칙어-도메인-분리-어드민-금칙어-목록-도메인-필터-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-04 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

어드민 금칙어 목록 조회 시 도메인별 필터링을 지원한다.

## 작업 내용

* `AdminProhibitedWordListInput`에 `domain` optional 필터 필드 추가
* `ProhibitedWordQueryRepository.getAdminProhibitedWordList()` — domain 필터 조건 추가
* `ProhibitedWordModel`에 `domain` 필드 노출

## 하위호환

* `domain` 필터는 nullable → 미지정 시 전체 도메인 조회 (기존 동작 유지)
* `ProhibitedWord` GraphQL 타입에 `domain` 필드 추가는 additive change

## 완료 기준

- [ ] 어드민에서 도메인별 금칙어 목록을 필터링할 수 있다
- [ ] 필터 미지정 시 전체 금칙어가 조회된다
- [ ] 금칙어 상세/목록에서 domain 필드가 반환된다

---
## ENG-1486 — 금칙어 도메인 분리: 어드민 금칙어 생성 시 도메인 지정

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1486/금칙어-도메인-분리-어드민-금칙어-생성-시-도메인-지정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-04 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

어드민에서 금칙어 생성 시 도메인을 지정할 수 있게 한다. 미지정 시 COMMON으로 기본 생성.

## 작업 내용

* `AdminCreateProhibitedWordInput`에 `domain` optional 필드 추가
* `AdminProhibitedWordService.createProhibitedWord(name, domain?)` 파라미터 추가
* `ProhibitedWordRepository.createProhibitedWord(name, domain)` — domain default COMMON

## 하위호환

* `domain` 필드는 nullable → 기존 어드민 클라이언트가 domain을 보내지 않아도 COMMON으로 생성됨

## 완료 기준

- [ ] 어드민에서 도메인을 지정하여 금칙어를 생성할 수 있다
- [ ] 도메인 미지정 시 COMMON으로 생성된다

---
## ENG-1485 — 금칙어 도메인 분리: 콘텐츠 댓글 검증 시 CONTENT+COMMON 필터링

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1485/금칙어-도메인-분리-콘텐츠-댓글-검증-시-contentcommon-필터링>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-04 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

콘텐츠 댓글 검증 시 CONTENT + COMMON 도메인의 금칙어만 적용되도록 필터링한다.

## 작업 내용

* `ContentReplyService` → `ProhibitedWordRepository.findAllByStatusAndDomains(ACTIVE, [CONTENT, COMMON])`

## 영향 범위

* `content/services/content-reply.service.ts`

## 완료 기준

- [ ] 콘텐츠 댓글 검증 시 CONTENT + COMMON 도메인 금칙어만 적용된다
- [ ] NICKNAME/COMMUNITY 도메인 금칙어는 콘텐츠 댓글에 적용되지 않는다

---
## ENG-1484 — 금칙어 도메인 분리: 게시글/댓글 검증 시 COMMUNITY+COMMON 필터링

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1484/금칙어-도메인-분리-게시글댓글-검증-시-communitycommon-필터링>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-04 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

커뮤니티 게시글/댓글 검증 시 COMMUNITY + COMMON 도메인의 금칙어만 적용되도록 필터링한다.

## 작업 내용

* `PostService.createPost()` / `updatePost()` → `ProhibitedWordRepository.findAllByStatusAndDomains(ACTIVE, [COMMUNITY, COMMON])`
* `ReplyService.createReply()` / `updateReply()` → 동일 패턴 적용
* 기존 `PostRepository.findActiveProhibitedWords()` / `ReplyRepository.findActiveProhibitedWords()` 제거 → moderation ProhibitedWordRepository 사용

## 영향 범위

* `community/services/post.service.ts`
* `community/services/reply.service.ts`

## 완료 기준

- [ ] 게시글/댓글 검증 시 COMMUNITY + COMMON 도메인 금칙어만 적용된다
- [ ] NICKNAME 도메인 금칙어는 게시글/댓글 검증에 적용되지 않는다

---
## ENG-1483 — 금칙어 도메인 분리: 닉네임 검증 시 NICKNAME+COMMON 필터링

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1483/금칙어-도메인-분리-닉네임-검증-시-nicknamecommon-필터링>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-04 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

닉네임 검증 시 NICKNAME + COMMON 도메인의 금칙어만 적용되도록 필터링한다.

## 작업 내용

* `ProhibitService.validateProhibitedName()` → `findAllByStatusAndDomains(ACTIVE, [NICKNAME, COMMON])` 사용
* `UserService.updateMyProfile()` 내 직접 Prisma 쿼리에도 domain 필터 추가
* 문자열 리터럴 `'ACTIVE'` → `PROHIBITED_WORD_STATUS.ACTIVE` 상수 교체

## 영향 범위

* `moderation/services/prohibit.service.ts`
* `user/services/user.service.ts`
* `user/services/avatar.service.ts` (ProhibitService 통해 간접 영향)

## 완료 기준

- [ ] 닉네임 검증 시 NICKNAME + COMMON 도메인 금칙어만 적용된다
- [ ] COMMUNITY/CONTENT 도메인 금칙어는 닉네임 검증에 적용되지 않는다
- [ ] Avatar 타입(CHEER/COMMUNITY)과 무관하게 일관된 검증이 동작한다

---
## ENG-1482 — 금칙어 도메인 분리: DB 스키마 변경

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1482/금칙어-도메인-분리-db-스키마-변경>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-04 |
| 시작 | 2026-04-06 |
| 완료 | 2026-04-07 |

### 설명

## 개요

ProhibitedWord 모델에 `domain` 필드를 추가하여 금칙어를 도메인별로 구분할 수 있게 한다.

## 작업 내용

* `ProhibitedWordDomain` enum 추가 (NICKNAME / COMMUNITY / CONTENT / COMMON)
* `ProhibitedWord.domain` 필드 추가 (`@default(COMMON)`)
* `@@unique([name, domain])` 복합 유니크 제약 (기존 `@unique name` 대체)
* `createdAt`/`updatedAt`에 `@db.Timestamptz(3)` 추가
* Prisma migration 생성 및 적용

## 완료 기준

- [X] `ProhibitedWordDomain` enum이 DB에 존재한다
- [X] 기존 데이터가 `COMMON` 도메인으로 마이그레이션된다
- [X] 같은 이름의 금칙어를 다른 도메인에 등록할 수 있다

---
## ENG-1475 — Celebrity 쿼리 최적화 E2E 검증 + EXPLAIN ANALYZE

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1475/celebrity-쿼리-최적화-e2e-검증-explain-analyze>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | — |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-06 |

### 설명

## 검증 범위

1. tsc 전체 컴파일 확인
2. Celebrity 관련 E2E 테스트 전체 통과 확인

## E2E 대상

fan-rank-list, get-my-cheer-score, cheer-message-list, celebrity-list, get-celebrity-ranking-list, get-celebrity-ranking-by-id, celebrity-by-id, get-my-cheered-celebrity-list, favorite-celebrity-list, my-cheer-message-list, create-cheer-message, create-first-cheer-message

---
## ENG-1474 — getCheerMessageList 블록 필터링 NOT EXISTS 전환

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1474/getcheermessagelist-블록-필터링-not-exists-전환>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 변경 파일

`src/modules/celebrity/query-repositories/cheer-message.query-repository.ts` (lines 13-49)

## 현재 문제

Block 서브쿼리 LEFT JOIN 후 `WHERE ub.id IS NULL` — 모든 블록 레코드를 메모리에 적재

## 개선

`NOT EXISTS (SELECT 1 FROM "Block" WHERE ...)` 패턴으로 변경. 기존 `@@unique([blockingUserId, blockedUserId])` 인덱스 활용, short-circuit 최적화.

## 효과

블록 사용자가 많은 유저일수록 성능 차이 큼.

---
## ENG-1473 — getMyCheerScore 2쿼리→1쿼리 COUNT FILTER 통합

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1473/getmycheerscore-2쿼리1쿼리-count-filter-통합>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 변경 파일

`src/modules/celebrity/query-repositories/celebrity-cheer.query-repository.ts` (lines 18-39)

## 현재 문제

동일 조건으로 327만 건 테이블을 2번 스캔 (전체 카운트 + 오늘 카운트)

## 개선

`COUNT(*) FILTER(WHERE "date" = today)` 패턴으로 단일 쿼리 통합

## 효과

2회 스캔 → 1회 스캔. `@@index([userId, status])`로 유저당 평균 \~39건만 Index Scan.

---
## ENG-1472 — getFanRankList 서브쿼리 선필터 재설계

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1472/getfanranklist-서브쿼리-선필터-재설계>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 변경 파일

`src/modules/celebrity/query-repositories/celebrity-detail.query-repository.ts` (lines 155-179)

## 현재 문제

User와 327만 건 CelebrityCheerMessage를 LEFT JOIN 후 celebrityId로 WHERE 필터 → GROUP BY + COUNT + RANK

## 개선

서브쿼리로 해당 셀럽의 메시지만 먼저 필터(`.selectFrom(subquery.as())` 패턴) → 그 안에서 GROUP BY + RANK

## 주의

* status 필터 미추가 (기존 동작 보전)
* nickname IS NOT NULL 필터 유지
* Kysely 빌더만 사용 (raw SQL 없음)

---
## ENG-1471 — CelebrityCheerMessage 인덱스 3개 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1471/celebritycheermessage-인덱스-3개-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 변경 파일

`prisma/schema.prisma` + migration

## 추가 인덱스

1. `@@index([celebrityId, status])` — 팬 랭킹, 응원 메시지 리스트, 이벤트 핸들러
2. `@@index([userId, status])` — 내 응원 점수, 내가 응원한 셀럽 리스트
3. `@@index([celebrityId, date(sort: Desc), createdAt(sort: Desc)])` — 날짜별 메시지 조회

## 효과

327만 건 테이블의 Seq Scan → Index Scan 전환. 이후 모든 최적화의 기반.

---
## ENG-1470 — Celebrity 도메인 쿼리 최적화

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1470/celebrity-도메인-쿼리-최적화>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-04-03 |
| 시작 | 2026-04-03 |
| 완료 | 2026-04-03 |

### 설명

## 목적

Celebrity 도메인 전반의 쿼리 성능 개선. CelebrityCheerMessage 테이블(327만 건)에 인덱스가 없어 Seq Scan이 발생하는 문제 + 비효율적 쿼리 패턴 개선.

## 제약 조건

* 랭킹 계산 로직 변경 불가
* 데이터 실시간 반영 유지
* API 인터페이스 변경 불가

## 설계 문서

`docs/superpowers/specs/2026-04-02-celebrity-query-optimization-design.md`

---
## ENG-1468 — [Backend] InquiryMessage에 inquiry resolve field 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1468/backend-inquirymessage에-inquiry-resolve-field-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 구현 완료

정의서 9절 근거. 사용자가 추가 문의 후 상태 전이 결과를 확인하기 위해 InquiryMessage → Inquiry 관계 필요.

### 변경사항

* `InquiryByIdDataLoader` 생성 (batch load by inquiry ID)
* `InquiryMessageResolver` 생성: `@ResolveField(() => InquiryModel) inquiry`
* `InquiryMessageDtoBase`/`InquiryMessageModel`에 `inquiryId` 추가 (GraphQL 비노출, @Parent용)
* `InquiryMessageMapper`에 `inquiryId` 매핑 추가

### 브랜치

`feature/inquiry-rebased` PR #1135

---
## ENG-1467 — [Backend] 어드민 수동 종료 시 푸시 알림 발송

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1467/backend-어드민-수동-종료-시-푸시-알림-발송>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 구현 완료

정의서 7-7절 근거. 수동 종료처리 시 별도 푸시 알림만 발송 (이메일 비발송).

### 변경사항

* `InquiryClosedEvent` + `InquiryClosedEventHandler` 추가
* `adminUpdateInquiry`에서 CLOSED 상태 변경 시 로그인 사용자에게만 이벤트 발행
* `NOTIFICATION_EVENT_TYPE.INQUIRY_CLOSED` 추가
* 푸시 타이틀: `"제목…" 문의가 답변완료 처리되었어요`
* `adminUpdateInquiry`에 `@Transactional()` 추가

### 브랜치

`feature/inquiry-rebased` PR #1135

---
## ENG-1466 — [Backend] contextPayload 필드 추가 (디바이스/앱/화면 컨텍스트)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1466/backend-contextpayload-필드-추가-디바이스앱화면-컨텍스트>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-03 |
| 시작 | — |
| 완료 | 2026-04-03 |

### 설명

## 구현 완료

정의서 7-2절, 14절 근거. 인앱 문의에서 디바이스/앱 정보를 자동 수집하여 어드민에 표시.

### 변경사항

* Prisma `Inquiry` 모델에 `contextPayload Json?` 추가
* `prisma-json-types-generator` 타입 정의 (`PrismaJson.InquiryContextPayload`)
* `CreateInquiryInput`에 `contextPayload: JSON` (nullable, defaultValue: null)
* `InquiryModel`에 `contextPayload` 노출 (어드민 조회용)
* 전 레이어 반영: DtoBase → GraphQL → Mapper → Repository → Service

### 프론트엔드가 보내는 구조

```typescript
{
  device: { model, osName, osVersion, screenWidth, screenHeight, locale },
  app: { version },
  screen?: { pathname, screenClass, navigationStack[] },
  timestamp: string
}
```

### 브랜치

`feature/inquiry-rebased` PR #1135

---
## ENG-1462 — 백엔드 브랜치 컨벤션 정의

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1462/백엔드-브랜치-컨벤션-정의>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-04-02 |
| 시작 | 2026-04-02 |
| 완료 | 2026-04-03 |

_설명 없음_

---
## ENG-1431 — TypedArgs hook + nullable hook 개선 + 전체 benefit→survey 참조 교체

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1431/typedargs-hook-nullable-hook-개선-전체-benefitsurvey-참조-교체>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-31 |
| 시작 | — |
| 완료 | 2026-03-31 |

### 설명

## 훅 추가/개선

### [check-typed-args.sh](<http://check-typed-args.sh>) (신규)

* Input 파일에 TypedArgsBase + validate() 미구현 시 경고
* Mutation 파일에 @Args('data') 사용 시 경고 (레거시 패턴)

### [check-nullable-pattern.sh](<http://check-nullable-pattern.sh>) (개선)

* Model/DTO-base: `| null` 필수 (기존과 동일)
* Input: `?: type | null` 허용 (3-state: undefined=필터 안 함, null=NULL 필터, value=값 필터)
* Input: `?: type` (| null 없음) → 경고 (null 필터링 불가)

## 참조 교체

스킬 7개 + 에이전트 1개의 모든 `See: benefit/...` 코드 예시를 survey 기반으로 교체.
[CLAUDE.md](<http://CLAUDE.md>), AGENTS.md에서 레거시 디렉토리(src/core/, src/schema/) 참조 제거.
Service→Service 규칙에 cross-module 명시 추가.

## 문서 업데이트

* docs/harness/skill-map.md — 전체 재작성 (에이전트, build-feature, 참조 모듈 가이드)
* docs/harness/onboarding.md — 훅 10→13개, build-feature 섹션, 참조 모듈 가이드
* [AGENTS.md](<http://AGENTS.md>) — Nexus 제거, 레거시 디렉토리 제거, Factory 위치 수정

---
## ENG-1430 — survey 모듈 컨벤션 정비 — 참조 모듈 승격

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1430/survey-모듈-컨벤션-정비-참조-모듈-승격>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-31 |
| 시작 | — |
| 완료 | 2026-03-31 |

### 설명

## 목표

survey 모듈을 기본 참조 모듈로 승격하기 위해 최신 컨벤션에 맞게 정비한다.

## 수정 내역

* 클래스명 5개 리네임: `*MutationResolver` → `*Mutation`, `*QueryResolver` → `*Query`
* nullable 수정: `options?: string[]` → `options: string[] | null` + resolver 변환 매핑
* SORT_ORDER: `'desc'` → `SORT_ORDER.desc`
* barrel export 11개 디렉토리에 index.ts 생성
* dto-base/index.ts에 question-type.dto-type export 추가

## 참조 모듈 정책

* **기본:** `src/modules/survey/` — TypedArgsBase, @TypedArgs, barrel export, 네이밍 모두 정비됨
* 보조: `src/modules/soldier/`, `src/modules/auth/`
* **금지:** `src/modules/benefit/` — 레거시 @Args('data') 패턴

---
## ENG-1429 — build-feature 에이전트 하네스 구축 및 벤치마크 검증

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1429/build-feature-에이전트-하네스-구축-및-벤치마크-검증>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-31 |
| 시작 | — |
| 완료 | 2026-03-31 |

### 설명

## 목표

3-에이전트 팀 기반 기능 구현 오케스트레이터를 구축하고 벤치마크로 검증한다.

## 산출물

### 에이전트 3개 (.claude/agents/)

* `feature-builder.md` — NestJS 모듈 구현 전문가 (Steps 1-9)
* `convention-qa.md` — 독립 컨벤션 검증 전문가
* `test-writer.md` — E2E + Unit + Factory 전문가

### 오케스트레이터 스킬 (.claude/skills/build-feature/)

* `skill.md` — Agent Teams 모드 5-phase 파이프라인
* 수동 호출: `/build-feature`
* 새 모듈 CRUD 전체 구현(10+ 파일) 시 사용

### 벤치마크 (8회 A/B 비교)

| Round | TypedArgsBase | 도메인상수 no-prefix | Prisma import |
| -- | -- | -- | -- |
| A/B (보강 전) | 50% | 50% | 50% |
| C/D (스킬 텍스트만 보강) | 0% | 0% | 50% |
| E/F (참조 모듈 변경 + hook) | 100% | 100% | 100% |
| G/H (재검증) | 100% | 100% | 100% |

### 핵심 발견

* **참조 모듈 품질이 스킬 텍스트보다 압도적으로 중요** (benefit → survey 변경이 핵심)
* 스킬 텍스트만 보강해서는 에이전트 행동이 바뀌지 않음
* build-feature 팀 모드 실행 검증 완료 (TeamCreate → TaskCreate → QA 검증 → 완료)

---
## ENG-1427 — 멱등키 E2E 테스트 작성

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1427/멱등키-e2e-테스트-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-31 |
| 시작 | 2026-03-31 |
| 완료 | 2026-04-03 |

### 설명

## 목표

멱등키 정책의 전체 시나리오를 E2E 테스트 및 단위 테스트로 검증한다.

## 구현 결과

### E2E 테스트 (`test/e2e/idempotency/idempotency-key.e2e-spec.ts`)

- [X] `@Idempotent()` 없는 핸들러 바이패스: Query에 멱등키 헤더 보내도 Redis 미저장
- [X] 바이패스 시 동일 멱등키 재요청해도 매번 새로 실행 확인
- [X] 헤더 없음 바이패스: `Idempotency-Key` 헤더 없이 요청 시 정상 동작
- [X] 동시 요청 시뮬레이션: `processing` 상태 키 존재 시 409 Conflict 시나리오 검증

### 단위 테스트

- [X] `IdempotencyInterceptor` 단위 테스트 (`interceptors/__tests__/`)
- [X] `IdempotencyStoreService` 단위 테스트 (`services/__tests__/`)

## 참고

데코레이터 기반 선택 적용 전환(ENG-1426) 시 E2E 테스트 업데이트 필요.

---
## ENG-1426 — 대상 API 멱등키 적용

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1426/대상-api-멱등키-적용>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-31 |
| 시작 | 2026-03-31 |
| 완료 | 2026-04-03 |

### 설명

## 목표

멱등키 정책을 `@Idempotent()` 데코레이터가 있는 핸들러에만 선택 적용한다.

## 배경

현재는 `APP_INTERCEPTOR` 전역 등록으로 모든 Mutation에 자동 적용되어 있으나, REST API의 PUT/DELETE 등 본질적으로 멱등한 메서드에도 무차별 적용되는 문제가 있다. 캐시된 응답 반환으로 인한 stale response 위험을 방지하기 위해, `@Idempotent()` 데코레이터 기반 선택 적용으로 전환한다.

## 체크리스트

- [ ] `IdempotencyInterceptor`에 `@Idempotent()` 메타데이터 존재 여부 체크 추가 (없으면 바이패스)
- [ ] 부수 효과가 큰 대상 Mutation/API에 `@Idempotent()` 데코레이터 적용
  - [ ] 결제 관련 Mutation
  - [ ] 주문 생성 Mutation
  - [ ] 포인트 차감/적립 Mutation
  - [ ] 기타 비멱등 REST POST 엔드포인트
- [ ] E2E 테스트 업데이트: `@Idempotent()` 없는 Mutation은 헤더 보내도 바이패스 확인
- [ ] 기존 E2E 테스트 통과 확인

---
## ENG-1425 — 멱등키 에러 처리 및 GraphQL 대응

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1425/멱등키-에러-처리-및-graphql-대응>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-31 |
| 시작 | 2026-04-02 |
| 완료 | 2026-04-03 |

### 설명

## 목표

동시 요청·본문 불일치 에러 시나리오를 처리하고, GraphQL 단일 엔드포인트 환경에서 멱등키가 동작하도록 경로 식별 로직을 구현한다.

## 구현 결과

- [X] 동시 요청 감지: 키 있음 + `processing` → `IdempotencyConflictException` (409 Conflict)
- [X] 본문 불일치 감지: 키 있음 + bodyHash 불일치 → `IdempotencyBodyMismatchException` (422 Unprocessable Entity)
- [X] GraphQL 경로 식별: `GqlExecutionContext`에서 `info.fieldName` 추출 (mutation 이름)
  - Key 조합: `idempotency:POST:{fieldName}:{idempotency-key}`
- [X] REST 경로 식별: `req.method` + `req.path`
  - Key 조합: `idempotency:{method}:{path}:{idempotency-key}`
- [X] REST / GraphQL 자동 분기 (`context.getType() === 'graphql'` 판정)
- [X] `BusinessException` 기반 에러 클래스 (한/영 `exposeMessage` 포함)

---
## ENG-1424 — 멱등키 Interceptor 핵심 흐름 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1424/멱등키-interceptor-핵심-흐름-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-31 |
| 시작 | 2026-04-02 |
| 완료 | 2026-04-03 |

### 설명

## 목표

`Idempotency-Key` 헤더 기반으로 중복 요청을 감지하고, 신규 요청은 처리 후 응답을 저장하며, 중복 요청은 저장된 응답을 반환하는 NestJS Interceptor와 데코레이터를 구현한다.

## 구현 결과

- [X] `@Idempotent()` 커스텀 데코레이터 정의 (`SetMetadata` 기반, `IdempotentOptions.ttlSeconds`로 TTL 커스텀)
- [X] `IdempotencyInterceptor` 구현
  - [X] `Idempotency-Key` 헤더 추출
  - [X] Mutation 여부 판정 (GraphQL: `parentType.name === 'Mutation'`, REST: `POST/PUT/PATCH/DELETE`)
  - [X] 헤더 없으면 바이패스
  - [X] `tryAcquire()`로 Redis 원자적 선점 → 성공 시 도메인 로직 실행 → `complete()`로 응답 저장
  - [X] 키 있음 + `completed` + bodyHash 일치 → 저장된 응답 즉시 반환
  - [X] 도메인 로직 에러 시 Redis 키 삭제 (`catchError`)
- [X] `IdempotencyModule` 정의
- [X] `APP_INTERCEPTOR`로 전역 등록 (현재 상태 — 데코레이터 기반 선택 적용으로 전환 예정)

## 참고

현재는 모든 Mutation에 자동 적용되나, REST API(PUT/DELETE 등 본질적 멱등 메서드)와의 호환성을 위해 `@Idempotent()` 데코레이터가 있는 핸들러에만 적용하도록 전환 예정.

---
## ENG-1423 — 멱등키 Redis 저장소 서비스 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1423/멱등키-redis-저장소-서비스-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-31 |
| 시작 | 2026-03-31 |
| 완료 | 2026-04-03 |

### 설명

## 목표

멱등키와 응답 데이터를 저장·조회·삭제하는 Redis 기반 저장소 서비스를 구현한다.

## 구현 결과

- [X] `IIdempotencyRecord` 인터페이스 정의 (`status`, `statusCode`, `body`, `bodyHash`)
- [X] `IdempotencyStoreService` 구현
  - [X] `tryAcquire()`: `SET NX EX` 원자적 선점 (키 없으면 `processing` 저장 후 null 반환, 키 있으면 기존 레코드 반환)
  - [X] `complete()`: 처리 완료 후 `completed` 상태로 갱신
  - [X] `get()`: 레코드 조회
  - [X] `delete()`: 에러 발생 시 키 삭제 (재시도 허용)
- [X] Redis key 구조: `idempotency:{method}:{path}:{idempotency-key}`
- [X] TTL 설정 (기본값 24시간, `IDEMPOTENCY_CONFIG.DEFAULT_TTL_SECONDS`)
- [X] `status: 'processing' | 'completed'` 상태 관리 (`IDEMPOTENCY_RECORD_STATUS` as const)
- [X] 요청 본문 SHA-256 해시(`bodyHash`) 저장

---
## ENG-1415 — Factory 위치 컨벤션 통일

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1415/factory-위치-컨벤션-통일>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | 2026-03-31 |
| 완료 | 2026-04-01 |

### 설명

## 결정

**co-location 채택**: `src/modules/{module}/__tests__/factories/{entity}.factory.ts`

## 실행 완료

PR #1123: 84개 Factory 파일 이동 + 204개 import 경로 수정

* 16개 모듈 (advertisement, auth, benefit, celebrity, community, content, delivery, food, letter, misc, push-notification, soldier, store, terms, user, vacation)
* `test/modules/{module}/entities/` → `src/modules/{module}/__tests__/factories/`
* git mv로 이동 (rename tracking)
* E2E/Unit 테스트 import 경로 485줄 수정
* 빈 디렉토리 28개 제거"

---
## ENG-1414 — CLAUDE.md Service→Service 의존성 규칙 명확화

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1414/claudemd-serviceservice-의존성-규칙-명확화>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | — |
| 완료 | 2026-03-31 |

### 설명

## 문제

CLAUDE.md의 Dependency Direction Summary에 `Service ✗→ Service`로 표기되어 있으나, 실제 동작:

* `check-dependency-direction.sh` 훅: **cross-module** Service→Service만 감지
* 코드베이스: same-module Service→Service import가 4건 존재 (commerce 모듈)

## 해결 방안

[CLAUDE.md](<http://CLAUDE.md>) 규칙을 실제 정책에 맞게 수정:

```
Forbidden:
  Service ✗→ Service (cross-module)

Allowed:
  Service → Service (same-module)
```

## 근거

* commerce 모듈: `ProductService → GoondoriDiscountService`, `ProductLikeService → ProductService` 등
* 같은 도메인 내 서비스 조합은 실무적으로 필요

---
## ENG-1413 — 하네스 스킬/훅 검증 — 3개 항목 완료

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1413/하네스-스킬훅-검증-3개-항목-완료>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | — |
| 완료 | 2026-03-30 |

### 설명

## 목표

하네스(스킬 + 훅) 시스템의 실제 동작을 검증한다.

## 검증 항목 (3개)

### 1\. test 스킬 독립 검증

* 기존 `addBenefitStat` E2E 테스트를 test 스킬 체크리스트 기준으로 감사
* **결과**: 14항목 중 11 PASS / 2 PARTIAL / 1 MISS
* MISS: `ResultOf` 응답 타이핑 미사용
* PARTIAL: 미인증 에러코드 미검증, Factory 위치 차이

### 2\. end-to-end 연쇄 검증

* implement-feature → naming → dataloader → test 스킬 연쇄 로드 검증
* **결과**: 4/4 스킬 정상 로드, 참조 경로 7/7 유효, 네이밍 일관성 13/13

### 3\. hooks 실제 동작 검증

* 의도적 위반 코드로 4개 훅 감지 여부 확인
* **결과**: 4/4 훅 정상 감지
* 발견: `check-dependency-direction.sh`는 cross-module만 감지 (same-module 상대 경로 미감지)

## 후속 조치

- [X] `e2e-patterns.md` ResultOf 패턴 통일 반영
- [ ] [CLAUDE.md](<http://CLAUDE.md>) `Service ✗→ Service` 규칙을 실제 훅 범위(cross-module only)에 맞게 명확화
- [ ] Factory 위치 컨벤션 결정: `test/modules/` vs `src/modules/__tests__/factories/`

---
## ENG-1412 — bugfix 스킬 생성 — 7개 카테고리 버그 수정 워크플로우

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1412/bugfix-스킬-생성-7개-카테고리-버그-수정-워크플로우>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | 2026-03-30 |
| 완료 | 2026-03-30 |

### 설명

## 목표

버그 수정 시 root cause 조사와 회귀 테스트를 강제하는 bugfix 스킬을 생성한다. 실제 git history의 122+ fix 커밋에서 패턴을 추출.

## 구현된 카테고리 (7개)

| Category | 패턴 | 근거 커밋 수 |
| -- | -- | -- |
| A | Database & Constraint (upsert, @Transactional, UUID) | 7-8 |
| B | E2E Test Failures (race condition, timing, sync/async) | 4-5 |
| C | GraphQL Schema & Resolver (@Args, return types) | 8-10 |
| D | Type Safety (as any 제거, enum import) | 5-7 |
| E | Event Handler & Async (@OnEvent async, race condition) | 5-6 |
| F | Business Logic & Validation (pagination, constants) | 6-8 |
| G | Permission & Auth (guard throw, soft-delete filter) | 2-3 |

## 검증 결과 (6 runs: 3 with-skill + 3 baseline)

* 카테고리 식별: 3/3 (100%) vs 0/3
* 시간: with-skill 11% 빠름 (카테고리 식별이 탐색 범위를 좁힘)
* 보너스 발견: 프롬프트에 없는 추가 버그 발견 (1/3)
* 회귀 테스트 언급: 3/3 vs 0/3

## 완료

- [X] `.claude/skills/bugfix/SKILL.md` 생성 (323줄)
- [X] [CLAUDE.md](<http://CLAUDE.md>) Skills Reference 등록
- [X] 커밋 + push: `4516f29`
- [X] 검증 벤치마크 완료 (6 runs)
- [X] 검증 결과 정리

---
## ENG-1409 — Claude Code PostToolUse 훅 10개 추가 — 컨벤션 자동 검증

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1409/claude-code-posttooluse-훅-10개-추가-컨벤션-자동-검증>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | — |
| 완료 | 2026-03-30 |

### 설명

## 목표

스킬이 가이드(권장)라면, 훅은 강제(경고)다. Claude가 코드를 작성할 때마다 컨벤션 위반을 자동 감지하여 context에 주입한다.

## 구현된 훅 (13개)

### PostToolUse (Write|Edit) — 10개

 1. **barrel-export** — index.ts 누락 경고
 2. **dependency-direction** — 금지 import 감지 (Service→Service cross-module, DTO→Domain 등)
 3. **string-literals** — 'asc'/'desc' 상수 미사용 감지
 4. **naming-convention** — 파일명 패턴 검증 (events/ 포함)
 5. **prisma-generate** — schema.prisma 수정 후 generate 리마인더
 6. **e2e-location** — E2E 테스트 파일 위치 검증
 7. **field-decorator-line** — @Field 데코레이터와 프로퍼티 줄 분리 검증
 8. **nullable-pattern** — Model: `| null` 필수, Input: `?: type | null` 허용 (3-state)
 9. **typed-args** — Input에 TypedArgsBase 필수, mutation에 @TypedArgs 필수
10. **auto-format-biome** — Biome 자동 포맷

### PreToolUse (Bash) — 1개

11. **commit-convention** — 커밋 메시지 접두사 검증 (macOS grep -E 호환)

### Stop — 1개

12. **stop-lint-check** — 세션 종료 시 lint 실행

### SessionStart — 1개

13. **branch-safety** — main/master 브랜치 직접 작업 경고

## 검증 결과

* 13/13 훅 수동 테스트 PASS
* check-commit-convention: macOS grep -P → grep -E 호환 수정
* check-naming-convention: events/ .event.ts/.event-handler.ts 검증 추가
* check-nullable-pattern: Input 3-state 규칙 반영
* check-typed-args: 신규 추가"

---
## ENG-1408 — implement-feature-gstack 버전 생성 — gstack 도구 연동

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1408/implement-feature-gstack-버전-생성-gstack-도구-연동>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | — |
| 완료 | 2026-03-30 |

### 설명

## 목표

implement-feature 스킬의 gstack 도구 연동 버전을 생성한다. superpowers 버전과 동일한 Steps 1-10 체크리스트를 공유하되, Pre-flight/Post-flight에서 gstack 도구를 사용한다.

## superpowers vs gstack 매핑

| 시점 | superpowers | gstack |
| -- | -- | -- |
| 요구사항 모호 | `superpowers:brainstorming` | `/office-hours` |
| 구현 규모 큼 | `superpowers:writing-plans` | `/plan-eng-review` |
| 코드 리뷰 | `superpowers:requesting-code-review` | `/review` |
| PR 생성 | 없음 | `/ship` |

## 벤치마크 결과 (36회 실행)

* 구현 품질: 동일 (100% vs 100%)
* 일관성: gstack 약간 우세 (67% vs 61%)
* 효율성: 거의 동등

## 완료

- [X] `.claude/skills/implement-feature-gstack/SKILL.md` 생성
- [X] sub-file은 `../implement-feature/`의 것을 공유 참조
- [X] `user-invocable: true`로 설정 (`/implement-feature-gstack`로 호출)
- [X] 커밋: `750ecb4`

---
## ENG-1407 — refactor 스킬 생성 — 6개 리팩터링 패턴 체크리스트

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1407/refactor-스킬-생성-6개-리팩터링-패턴-체크리스트>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-30 |
| 시작 | — |
| 완료 | 2026-03-30 |

### 설명

## 목표

리팩터링 작업 시 의존성 방향 규칙을 위반하지 않도록 안내하는 refactor 스킬을 생성한다.

## 구현된 패턴 (6개)

| Type | 패턴 | 사례 |
| -- | -- | -- |
| A | Query Resolver → QueryRepository 직접 주입 | inquiry 어드민 쿼리 |
| B | shared 타입/코드 추출 | CategoryStatus, SortOrder |
| C | Exception 통합 | InquiryNotOwnedException → NotAuthActionException |
| D | Service 메서드 분리 | SocialAccountService 추출 |
| E | 테스트 co-location | auth/content/user 유닛테스트 이동 |
| F | 필드/스키마 타입 변경 | inquiry PK Int → UUID |

## 완료

- [X] `.claude/skills/refactor/SKILL.md` 생성
- [X] Pre-flight (기존 테스트 실행, 복원 지점 커밋)
- [X] Post-flight (의존성 방향 검증, barrel export 확인)
- [X] [CLAUDE.md](<http://CLAUDE.md>) Skills Reference에 등록
- [X] 커밋: `b91da0a`

---
## ENG-1389 — 스킬 재설계 검증 — 일관성 테스트

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1389/스킬-재설계-검증-일관성-테스트>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

재설계된 스킬이 실제로 일관된 결과를 생성하는지 검증한다.

## 테스트 프로토콜

"inquiry 모듈과 동일한 구조로 feedback 모듈을 구현해 줘"를 **3회 새 대화에서 시행**

## 비교 항목

1. 디렉토리 구조가 일치하는가
2. 클래스 네이밍이 naming 스킬과 일치하는가
3. DataLoader가 txHost 패턴을 사용하는가
4. 테스트가 buildTestingServer + beforeAll 패턴을 사용하는가
5. Claude가 체크리스트를 따라 단계별로 진행하는가

## 완료 기준

- [ ] 3회 시행 결과 비교 문서 작성
- [ ] 불일치 항목이 있으면 해당 스킬 수정
- [ ] 하네스 도입 전/후 품질 비교 산출물 생성

## 선행 조건

* 위 6개 이슈(implement-feature, test, dataloader, naming, graphql-schema+lsp 제거, [CLAUDE.md](<http://CLAUDE.md>) 정리) 모두 완료 후 진행

---
## ENG-1388 — CLAUDE.md 정리 — 스킬과 역할 분담 명확화

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1388/claudemd-정리-스킬과-역할-분담-명확화>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

CLAUDE.md에서 스킬과 중복되는 상세 내용을 제거하고, 역할 분담을 명확히 한다.

## 역할 분담 원칙

| 위치 | 담당 |
| -- | -- |
| [CLAUDE.md](<http://CLAUDE.md>) | "무엇이 허용/금지인가" (규칙) — 의존성 방향, 코딩 규칙, 빌드 명령 |
| 스킬 [SKILL.md](<http://SKILL.md>) | "어떤 순서로 하는가" (절차) — 워크플로우 + 체크리스트 |
| 스킬 하위 파일 | "구체적으로 어떻게 하는가" (상세) — DTO 패턴 예시, GraphQL 규칙 |

## 핵심 작업

* Dependency Direction Summary는 CLAUDE.md에만 유지 (스킬에서 제거 확인)
* Skills Reference 섹션 업데이트 (7개 → 5개)
* 스킬에서 이관된 graphql-schema 정보 확인
* Module Structure 다이어그램 유지 (아키텍처 개요)

## 완료 기준

- [ ] CLAUDE.md와 스킬 간 중복 내용 없음
- [ ] Skills Reference가 실제 스킬 목록과 일치
- [ ] [CLAUDE.md](<http://CLAUDE.md>) 80\~100줄 유지

---
## ENG-1387 — graphql-schema, lsp 스킬 제거 및 콘텐츠 통합

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1387/graphql-schema-lsp-스킬-제거-및-콘텐츠-통합>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

graphql-schema와 lsp 스킬을 제거하고, 필요한 콘텐츠를 적절한 위치로 이관한다.

## graphql-schema 콘텐츠 분배

| 콘텐츠 | 이동 위치 |
| -- | -- |
| mergeSchemas 개요 | CLAUDE.md에 유지 (이미 존재) |
| Dual DI Container | CLAUDE.md에 유지 (이미 존재) |
| Custom Scalar 처리 | implement-feature/graphql-schema.md |
| GraphQL Input/Model 규칙 | implement-feature/graphql-schema.md |
| Migration Strategy | 삭제 (15/15 마이그레이션 완료) |

## lsp 스킬

* CLAUDE.md의 "Use LSP for SDK/Library Code" 규칙으로 충분
* 별도 스킬 불필요 → 삭제

## 완료 기준

- [ ] graphql-schema/ 디렉토리 삭제
- [ ] lsp/ 디렉토리 삭제
- [ ] 필요한 콘텐츠가 적절한 위치에 이관됨
- [ ] [CLAUDE.md](<http://CLAUDE.md>) Skills Reference 섹션 업데이트

---
## ENG-1386 — naming 스킬 간소화 및 resolver 네이밍 규칙 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1386/naming-스킬-간소화-및-resolver-네이밍-규칙-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

naming 스킬을 프로젝트 고유 패턴만 남기고 간소화한다. 누락된 resolver 네이밍 규칙을 추가한다.

## 범위

* naming/SKILL.md (\~60줄): 파일/클래스 네이밍 테이블

## 핵심 작업

* Resolver 네이밍 규칙 추가:
  * `.query.ts` / `*Query` → Query resolver
  * `.mutation.ts` / `*Mutation` → Mutation resolver
  * `.resolver.ts` / `*Resolver` → ResolveField resolver
* Claude가 이미 아는 일반적인 NestJS 네이밍 설명 제거
* 이 프로젝트만의 고유 패턴만 유지 (dto-base, dto-type, interface 등)

## 완료 기준

- [ ] resolver 네이밍 규칙이 명확히 구분됨
- [ ] 60줄 이내
- [ ] 실제 코드베이스의 네이밍과 일치

---
## ENG-1385 — dataloader 스킬 정리 — implement-feature와 모순 해소

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1385/dataloader-스킬-정리-implement-feature와-모순-해소>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

dataloader 스킬을 유일한 DataLoader 패턴 출처로 정립하고, implement-feature와의 모순을 해소한다.

## 범위

* dataloader/SKILL.md (\~80줄): txHost 주입 패턴, batchLoad 규칙, 모듈 등록

## 핵심 작업

* dataloader 스킬이 DataLoader 패턴의 **Single Source of Truth**
* implement-feature의 DataLoader 섹션 → dataloader 스킬 참조 링크로 대체
* txHost 직접 주입 패턴만 허용 (QueryRepository 주입 예시 완전 제거)
* 실제 코드 기반 예시로 교체 (inquiry-messages-by-inquiry-id.dataloader.ts 등)

## 완료 기준

- [ ] DataLoader 관련 내용이 dataloader 스킬에만 존재
- [ ] implement-feature 스킬과 모순 없음
- [ ] 실제 코드의 txHost 패턴과 100% 일치

---
## ENG-1384 — test 스킬 재설계 및 오류 수정

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1384/test-스킬-재설계-및-오류-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

test 스킬의 factual errors를 수정하고, E2E 테스트 작성 워크플로우로 재구성한다.

## 범위

* [SKILL.md](<http://SKILL.md>) (\~80줄): 테스트 작성 절차 + 체크리스트
* [e2e-patterns.md](<http://e2e-patterns.md>): 상세 패턴 (buildTestingServer, gql.tada, 시딩 패턴)

## 핵심 수정 (오류 3건)

| 현재 (잘못됨) | 수정 후 |
| -- | -- |
| `createTestingServer()` | `buildTestingServer()` |
| `beforeEach`로 앱 초기화 | `beforeAll`로 앱 초기화, `beforeEach`로 데이터 시딩 |
| ResultOf import 불명확 | `import {ResultOf} from '~/gql'` |

## 추가 개선

* 실제 E2E 테스트 파일에서 패턴 추출 (inquiry, commerce 등)
* gql.tada 사용 패턴 상세화
* 상수 참조 규칙 예시 보강

## 완료 기준

- [ ] 3건의 factual error 수정
- [ ] 워크플로우 + 체크리스트 구조
- [ ] 실제 테스트 코드와 100% 일치

---
## ENG-1383 — implement-feature 스킬 Workflow-First 재설계

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1383/implement-feature-스킬-workflow-first-재설계>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-26 |
| 시작 | — |
| 완료 | 2026-03-26 |

### 설명

## 목표

implement-feature 스킬을 레퍼런스 문서에서 단계별 체크리스트 워크플로우로 재설계한다.

## 범위

* [SKILL.md](<http://SKILL.md>) (\~100줄): 목차 + 7단계 워크플로우 + Verification Checklist
* [graphql-schema.md](<http://graphql-schema.md>): GraphQL Input/Model/Enum 상세 규칙 (graphql-schema 스킬에서 이관)
* [dto-patterns.md](<http://dto-patterns.md>): DtoBase, TypedArgsBase 패턴 + 실제 코드 기반 예시
* [domain-rules.md](<http://domain-rules.md>): Domain 타입, as const, Mapper 규칙

## 핵심 수정

* DataLoader 예제에서 QueryRepository 주입 → 제거 (dataloader 스킬 참조로 대체)
* Dependency Direction Summary → 삭제 (CLAUDE.md에만 유지)
* 절차 단계: Domain → DtoBase → GraphQL Schema → Repository/QueryRepository → Service → Resolver → Module
* 각 단계별 Verification Checklist 포함

## 완료 기준

- [ ] [SKILL.md](<http://SKILL.md>) 500줄 이내
- [ ] Progressive Disclosure 적용 (SKILL.md는 목차, 상세는 하위 파일)
- [ ] 실제 코드 패턴(inquiry 모듈 등)과 100% 일치
- [ ] 체크리스트가 포함되어 Claude가 단계를 추적 가능

## 참고

* Design doc: `~/.gstack/projects/goondori-goondori-backend/jeongbiho-feature/inquiry-design-20260326-143106.md`

---
## ENG-1371 — getNotificationList에 types 필터링 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1371/getnotificationlist에-types-필터링-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-24 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 개요

`getNotificationList` 쿼리에 `types` 필터링 파라미터를 추가하여 알림 타입별 조회를 지원한다.

## 현재 상태

* `getNotificationList`는 `limit` + `cursor` 커서 페이지네이션만 지원
* 알림 타입(`NotificationType`)별 필터링 기능 없음

## 변경 사항

* `GetNotificationListInput`에 `types: [NotificationType]` (nullable) 필드 추가
* `NotificationQueryRepository.getNotificationList`에서 `types` 필터 적용 (`type: {in: types}`)
* 기존 `getPushNotificationList`의 `domains`/`eventTypes` 필터링과 동일한 패턴 적용

---
## ENG-1334 — 외부 API/인프라 에러 캡처 추가 (Shopby, Portone, Google Forms 등)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1334/외부-api인프라-에러-캡처-추가-shopby-portone-google-forms-등>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-03-23 |
| 시작 | 2026-03-23 |
| 완료 | 2026-03-23 |

### 설명

## 개요

외부 서비스 연동 실패 시 `Sentry.captureException` 추가. SQS 컨슈머 에러 핸들러 포함.

## 대상 파일

| 파일 | 현재 문제 |
| -- | -- |
| `src/infra/shopby/controllers/shopby-webhook.controller.ts` | (1) invalid payload → `logger.error` 후 삼킴: `Sentry.captureException` 추가 (2) SQS send 실패 → re-throw: NestJS 컨텍스트 내이므로 명시적 캡처 불필요. `console.log`/`console.error` → logger 전환 |
| `src/infra/google-forms/api-client.ts` | API 실패 → 기본값 return (4곳) |
| `src/infra/portone/identity/api-client.ts` | 예상 외 에러 → 에러 응답 return (3곳) |
| `src/infra/queue/event-bridge/event-bridge.service.ts` | 실패 → re-throw만 (2곳, NestJS 밖에서 호출 시에만 명시적 캡처 필요) |
| `src/infra/email/email.repository.ts` | 실패 → `logger.error` 후 re-throw (NestJS 밖에서 호출 시에만 명시적 캡처 필요) |

SQS 컨슈머 에러 핸들러:

* `src/modules/push-notification/shopby/shopby-order-push-notification.handler.ts` — `Sentry.captureException` 추가
* `src/modules/commerce/events/product.handler.ts` — `Sentry.captureException` 추가
* `src/modules/push-notification/store/event-handler/store-push-notification.handler.ts` — `AdminBroadcastPushNotificationHandler` 상속, base class에서 이미 캡처하므로 `processing_error`에서 추가하지 않음
* `src/modules/push-notification/content/event-handler/content-push-notification.handler.ts` — 위와 동일

## 작업 내용

* 에러 삼키는 catch 블록: `Sentry.captureException(error)` 추가
* re-throw만 하는 곳: 호출 컨텍스트 확인 후, NestJS 밖에서 호출되면 re-throw 전에 캡처 추가
* SQS 독립 컨슈머 (shopby-order, product): `processing_error`에 `Sentry.captureException` 추가
* SQS AdminBroadcast 상속 컨슈머 (store, content): base class에서 이미 캡처하므로 추가하지 않음

---
## ENG-1333 — 이벤트 핸들러 에러 캡처 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1333/이벤트-핸들러-에러-캡처-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-03-23 |
| 시작 | 2026-03-23 |
| 완료 | 2026-03-23 |

### 설명

## 개요

이벤트 핸들러에서 에러를 catch 후 `logger.error`만 하는 곳에 `Sentry.captureException` 추가. try-catch가 없는 이벤트 핸들러에 에러 핸들링 추가.

## 대상 파일

| 파일 | 현재 문제 |
| -- | -- |
| `src/modules/celebrity/events/cheer-message.event-handler.ts` | 통계 업데이트 실패 → `logger.error`만 |
| `src/modules/content/events/content-reply-created.event-handler.ts` | FCM 전송 실패 → `logger.error`만 |
| `src/modules/content/events/content-reply-deleted-by-admin.event-handler.ts` | 처리 실패 → `logger.error`만 |
| `src/modules/community/events/community-reply-created.event-handler.ts` | 처리 실패 → `logger.error`만 |
| `src/modules/soldier/events/user-soldier-synchronization-deleted.event-handler.ts` | 처리 실패 → `logger.error`만 |
| `src/modules/commerce/events/product.handler.ts` | 배송 템플릿 조회 실패 → continue |
| `src/modules/push-notification/shared/admin-broadcast-push-notification.handler.ts` | 배치 실패 → DB 기록 후 re-throw |
| `src/modules/user/events/user-soldier-synchronization-connection-created/` | try-catch 없이 throw → 미처리 |
| `src/modules/user/events/user-soldier-synchronization-connection-deleted/` | try-catch 없이 throw → 미처리 |

## 작업 내용

* 에러를 삼키는 핸들러: `Sentry.captureException(error)` 추가
* `admin-broadcast-push-notification.handler.ts`: catch에서 `Sentry.captureException` 추가. SQS `processing_error` 중 이 base class 상속하는 store/content 핸들러에서는 중복 캡처하지 않음
* `user-soldier-synchronization-connection-*` (2곳): try-catch 추가 + `logger.error` + `Sentry.captureException` (Section 3의 InternalException 전환과 함께)

---
## ENG-1332 — 스케줄러 에러 핸들링 개선 (Sentry 캡처 + console → logger)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1332/스케줄러-에러-핸들링-개선-sentry-캡처-console-logger>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-03-23 |
| 시작 | 2026-03-23 |
| 완료 | 2026-03-23 |

### 설명

## 개요

스케줄러에서 에러를 삼키는 곳에 `Sentry.captureException` 추가 + `console.error`/`console.log`를 pino logger로 전환.

## 대상 파일

| 파일 | 현재 문제 |
| -- | -- |
| `src/schedule/foodMenu.ts` | 부대별 실패 시 `console.error` 후 continue |
| `src/schedule/notification.ts` | DB 삭제 실패 → `console.log` |
| `src/schedule/realTimeHotPost.ts` | 커뮤니티별 실패 → `console.error` (+ 정보성 `console.log`도 `logger.info`로 전환) |
| `src/schedule/blind.ts` | Discord 알림 실패 → `console.error` |
| `src/schedule/hotPost.ts` | 실패 → `console.log(e)` 후 삼킴 |
| `src/modules/commerce/schedulers/signup-cash.scheduler.ts` | 처리 실패 → `logger.error`만 |

## 작업 내용

* 각 catch 블록에 `Sentry.captureException(error)` 추가
* `console.error`/`console.log` → pino logger 전환
  * NestJS DI 컨텍스트 내 → `PinoLogger` 주입
  * DI 컨텍스트 밖 (schedule/) → `import {logger} from '~/modules/shared/logger/logger'`

---
## ENG-1331 — CustomError.InternalServerError → InternalException 통일 (9곳)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1331/customerrorinternalservererror-internalexception-통일-9곳>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-03-23 |
| 시작 | 2026-03-23 |
| 완료 | 2026-03-23 |

### 설명

## 개요

레거시 `CustomError.InternalServerError` 사용처를 NestJS `InternalException` 클래스로 전환. 에러 코드(`INTERNAL_SERVER_ERROR`)는 동일하므로 클라이언트 영향 없음.

## 작업 내용

### 전환 대상 (9곳)

* `src/modules/soldier/services/soldier.service.ts` (5곳)
* `src/modules/user/events/user-soldier-synchronization-connection-deleted/` (2곳)
* `src/modules/user/events/user-soldier-synchronization-connection-created/` (1곳)
* `src/modules/auth/helpers/user-registration.ts` (1곳)

### 변경

* `throw CustomError.InternalServerError` → `throw new InternalException('구체적 맥락 메시지')`
* 각 사용처에 맞는 `internalMessage`를 넣어 Sentry에서 에러 구분 가능하게
* 전환 완료 후 `CustomError.InternalServerError` 정의 제거

---
## ENG-1330 — 에러 컨텍스트 강화 (유저 정보, GraphQL operation 주입)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1330/에러-컨텍스트-강화-유저-정보-graphql-operation-주입>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-03-23 |
| 시작 | 2026-03-23 |
| 완료 | 2026-03-23 |

### 설명

## 개요

Sentry 이벤트에 요청 컨텍스트를 주입하여 "누가, 어떤 요청에서" 에러가 발생했는지 즉시 파악 가능하도록 개선.

## 작업 내용

NestJS Interceptor 또는 Middleware 생성:

* `Sentry.setUser({ id, nickname })` — 인증된 유저 정보
* `Sentry.setContext('graphql', { operationName, variables })` — GraphQL operation 정보
* `Sentry.setTag('operationType', 'query|mutation')` — 필터링용 태그

## 대상 파일

* 신규: Sentry context interceptor/middleware 생성
* `src/app.module.ts` (등록)

---
## ENG-1289 — 정식 인증 시 MANUAL person 삭제 E2E 테스트 작성

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1289/정식-인증-시-manual-person-삭제-e2e-테스트-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 테스트 시나리오

### 정상 흐름

* MANUAL person이 존재하는 상태에서 동일 개인정보로 DANAL 인증 완료 시, MANUAL person이 soft delete된다
* 여러 MANUAL person이 존재해도 동일 개인정보의 것은 모두 soft delete된다
* 정식 인증 본인(excludeUserId)은 삭제 대상에서 제외된다

### 엣지 케이스

* MANUAL person이 없는 상태에서 DANAL 인증 시 에러 없이 정상 동작한다
* 개인정보가 다른 MANUAL person은 삭제되지 않는다
* soft delete된 MANUAL person의 계정(User)과 활동 데이터는 유지된다

---
## ENG-1288 — PersonRepository soft delete 메서드 + user.service.ts MANUAL person 정리 로직

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1288/personrepository-soft-delete-메서드-userservicets-manual-person-정리-로직>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

### PersonRepository 추가 메서드

```typescript
softDeleteByPersonalInfo(params: {
  name: string
  phoneNumber: string
  birthdate: string
  verificationType: VerificationType
  excludeUserId?: number  // 본인 제외
}): Promise<number>  // 삭제 건수
```

* `deletedAt = now()` 설정으로 soft delete 처리

### user.service.ts 수정

정식 인증(DANAL)으로 Person 생성 직후, 동일 개인정보의 MANUAL person을 soft delete:

```
Person 생성 (verificationType: DANAL)
→ personRepository.softDeleteByPersonalInfo({
    name, phoneNumber, birthdate,
    verificationType: MANUAL,
    excludeUserId: 현재 userId
  })
```

* 기존 트랜잭션 내에 포함하여 원자성 보장

---
## ENG-1287 — 임시 본인인증 완료 API E2E 테스트 작성

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1287/임시-본인인증-완료-api-e2e-테스트-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 테스트 시나리오

### 정상 흐름

* SmsOtp 존재 + 개인정보 입력 시 Person이 MANUAL 타입으로 생성된다
* 생성된 Person의 CI가 `MANUAL_` prefix를 갖는다
* 생성된 Person에 이름, 생년월일, 성별, 전화번호가 올바르게 저장된다

### 예외 흐름

* identityVerificationId에 해당하는 SmsOtp가 없으면 예외 발생
* 동일 개인정보(이름+전화번호+생년월일)로 DANAL 인증된 계정이 존재하면 예외 발생
* 이미 Person이 존재하는 userId로 요청하면 예외 발생
* 필수 입력값 누락 시 validation 에러 발생
* birthdate 형식이 YYYYMMDD가 아니면 validation 에러 발생

---
## ENG-1286 — completeTemporaryVerification mutation resolver 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1286/completetemporaryverification-mutation-resolver-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

### Mutation Resolver

* 파일: `src/modules/auth/graphql/resolvers/mutations/temporary-identity-verification.resolver.ts`
* `@Public()` 데코레이터 (온보딩 중 미인증 상태)
* `@Mutation(() => CompleteTemporaryVerificationResult)`
* `@TypedArgs(CompleteTemporaryVerificationInput)` 입력 검증
* `TemporaryIdentityVerificationService.completeTemporaryVerification()` 호출

### auth.module.ts

* `TemporaryIdentityVerificationService` provider 등록
* Resolver 등록
* 필요한 Repository import 등록

---
## ENG-1285 — TemporaryIdentityVerificationService + PersonRepository.findOneByPersonalInfo 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1285/temporaryidentityverificationservice>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

### TemporaryIdentityVerificationService

`completeTemporaryVerification(params)`:

1. `IdentityRepository.findSmsOtp({ verificationId })` — SmsOtp 존재 확인 (다날 매칭 통과 검증)
2. `PersonRepository.findOneByPersonalInfo({ name, phoneNumber, birthdate, verificationType: DANAL })` — 동일 개인정보 DANAL 계정 중복 체크
3. `PersonRepository.save({ ..., ci: 'MANUAL_' + uuid, verificationType: MANUAL })` — Person 생성

* 2\~3은 `@Transactional()`로 묶음

### PersonRepository 추가 메서드

```typescript
findOneByPersonalInfo(params: {
  name?: string
  phoneNumber?: string
  birthdate?: string
  verificationType?: VerificationType
}): Promise<Person | null>
```

### 의존성

* `IdentityRepository` (SmsOtp 조회 — 기존 `findSmsOtp` 재사용)
* `PersonRepository` (Person 생성 — 기존 `save` 재사용 + 신규 메서드)

---
## ENG-1284 — DTO-base + GraphQL Input/Model 스키마 정의

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1284/dto-base-graphql-inputmodel-스키마-정의>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

임시 본인인증 완료 API의 DTO-base와 GraphQL 스키마를 정의한다.

### DTO-base

```typescript
// dto-base/temporary-identity-verification.dto-base.ts
interface CompleteTemporaryVerificationDtoBase {
  identityVerificationId: string
  name: string & MinLength<1>
  birthdate: string & Pattern<'^\\d{8}$'>
  gender: 'MALE' | 'FEMALE'
  phoneNumber: string & Pattern<'^\\d{10,11}$'>
}
```

### GraphQL 스키마

* `CompleteTemporaryVerificationInput` (InputType)
* `CompleteTemporaryVerificationResult` (ObjectType): `{ success: boolean }`

---
## ENG-1283 — 도메인 타입 VERIFICATION_TYPE 정의 + 기존 참조 코드 수정

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1283/도메인-타입-verification-type-정의-기존-참조-코드-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

도메인 레이어에 `VERIFICATION_TYPE` 상수와 `VerificationType` 타입을 정의하고, 기존 코드에서 String 리터럴로 사용하던 참조를 모두 수정한다.

### 도메인 타입 정의

```typescript
export const VERIFICATION_TYPE = {
  DANAL: 'DANAL',
  MANUAL: 'MANUAL',
} as const

export type VerificationType = (typeof VERIFICATION_TYPE)[keyof typeof VERIFICATION_TYPE]
```

### 기존 코드 수정

* `user.service.ts:450`: `verificationType: 'danal'` → `VERIFICATION_TYPE.DANAL`
* `person.repository.ts`: 파라미터 타입을 도메인 `VerificationType`으로 변경
* `person.interface.ts`: `verificationType: string` → `VerificationType`
* Repository/Service 전체에서 Prisma 타입이 아닌 도메인 타입을 import

---
## ENG-1282 — 기존 ManualIdentityVerification 모델/enum/관련 코드 전체 삭제

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1282/기존-manualidentityverification-모델enum관련-코드-전체-삭제>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

기존 관리자 승인 기반 임시 인증 관련 코드를 전체 삭제한다.

### Prisma 스키마 삭제

* `ManualIdentityVerificationStatus` enum
* `ManualIdentityVerification` model
* `ManualIdentityVerificationHistory` model
* `User.manualIdentityVerification` relation 필드

### 코드 삭제 (19개 파일)

* `src/modules/auth/services/manual-identity-verification.service.ts`
* `src/modules/auth/repositories/manual-identity-verification.repository.ts`
* `src/modules/auth/repositories/manual-identity-verification.repository.module.ts`
* `src/modules/auth/graphql/resolvers/queries/manual-identity-verification.resolver.ts`
* `src/modules/auth/graphql/resolvers/mutations/manual-identity-verification.resolver.ts`
* `src/modules/auth/graphql/schemas/create-manual-identity-verification.input.ts`
* `src/modules/auth/graphql/schemas/manual-identity-verification-status.enum.ts`
* `src/modules/auth/graphql/schemas/manual-identity-verification.model.ts`
* `src/modules/auth/interfaces/types/manual-identity-verification.types.ts`
* `src/modules/auth/mappers/manual-identity-verification.mapper.ts`
* `src/modules/auth/dto-base/alternative-identity-verification.dto-base.ts`
* `src/modules/auth/exceptions/manual-identity-verification/` 관련 파일
* `src/modules/auth/auth.module.ts` 내 관련 등록 제거
* `test/` 내 관련 테스트 파일
* `src/infra/prisma/extensions/kysely/` 내 관련 타입/enum
* 마이그레이션 SQL 포함 (DROP TABLE, DROP TYPE)

---
## ENG-1281 — Prisma 마이그레이션: VerificationType enum 생성 + Person.verificationType 타입 변환 + 복합 인덱스 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1281/prisma-마이그레이션-verificationtype-enum-생성-personverificationtype-타입-변환-복합>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-19 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 구현 내용

create-only 마이그레이션 파일 생성 후 SQL 직접 작성.

### 마이그레이션 SQL

1. `VerificationType` enum 생성 (`DANAL`, `MANUAL`)
2. 기존 `Person.verificationType` String 데이터 `'danal'` → `'DANAL'` 변환
3. 컬럼 타입 String → `VerificationType` enum으로 변경 (임시 DEFAULT `'DANAL'` 설정)
4. DEFAULT 제거 (코드에서 항상 명시적으로 지정)
5. 복합 인덱스 추가: `(name, phoneNumber, birthdate)`

### Prisma 스키마 변경

* `enum VerificationType { DANAL MANUAL }` 추가
* `Person.verificationType`: `String @default("danal")` → `VerificationType` (default 없음)

---
## ENG-1265 — 콘텐츠 인지 프로젝트 정의서 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1265/콘텐츠-인지-프로젝트-정의서-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-18 |
| 시작 | 2026-03-18 |
| 완료 | 2026-03-19 |

_설명 없음_

---
## ENG-1264 — 임시 인증 프로젝트 정의서 리딩

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1264/임시-인증-프로젝트-정의서-리딩>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2026-03-18 |
| 시작 | — |
| 완료 | 2026-03-19 |

_설명 없음_

---
## ENG-1263 — Nexus -> NestJS 마이그레이션 배포

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1263/nexus-nestjs-마이그레이션-배포>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-18 |
| 시작 | 2026-03-18 |
| 완료 | 2026-03-18 |

_설명 없음_

---
## ENG-1217 — 백엔드 수정

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1217/백엔드-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-16 |
| 시작 | 2026-03-16 |
| 완료 | 2026-03-16 |

_설명 없음_

---
## ENG-1135 — updateUser Mutation 닉네임 변경 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1135/updateuser-mutation-닉네임-변경-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Bug, StandUp |
| 생성 | 2026-03-11 |
| 시작 | 2026-03-11 |
| 완료 | 2026-03-11 |

### 설명

닉네임 변경 일자 판단 값을 updatedAt -> nicknameChangedAt을 기준으로 판단하도록 수정

---
## ENG-1133 — Nexus -> NestJS 마이그레이션 QA 진행

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1133/nexus-nestjs-마이그레이션-qa-진행>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Improvement, StandUp |
| 생성 | 2026-03-11 |
| 시작 | 2026-03-11 |
| 완료 | 2026-03-11 |

### 설명

## 개요

해당 [문서](<https://www.notion.so/holykiwi/Nexus-NestJS-QA-320be6455d9380b5a6baf6cc574c224e?source=copy_link>)를 통해 QA를 진행한다

---
## ENG-1132 — Nexus -> NestJS 마이그레이션 QA 진행

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1132/nexus-nestjs-마이그레이션-qa-진행>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 남현재 |
| 라벨 | Improvement |
| 생성 | 2026-03-11 |
| 시작 | 2026-03-12 |
| 완료 | 2026-03-19 |

### 설명

## 개요

해당 [문서](<https://www.notion.so/holykiwi/Nexus-NestJS-QA-320be6455d9380b5a6baf6cc574c224e?source=copy_link>)를 통해 QA를 진행한다

---
## ENG-1131 — Nexus -> NestJS 마이그레이션 QA 진행

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1131/nexus-nestjs-마이그레이션-qa-진행>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 지성현 |
| 라벨 | Improvement |
| 생성 | 2026-03-11 |
| 시작 | — |
| 완료 | 2026-03-19 |

### 설명

## 개요

해당 [문서](<https://www.notion.so/holykiwi/Nexus-NestJS-QA-320be6455d9380b5a6baf6cc574c224e?source=copy_link>)를 통해 QA를 진행한다

---
## ENG-1129 — Nexus -> NestJS 마이그레이션 QA 진행

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1129/nexus-nestjs-마이그레이션-qa-진행>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 이재진 |
| 라벨 | Improvement |
| 생성 | 2026-03-11 |
| 시작 | 2026-03-11 |
| 완료 | 2026-03-12 |

### 설명

## 개요

해당 [문서](<https://www.notion.so/holykiwi/Nexus-NestJS-QA-320be6455d9380b5a6baf6cc574c224e?source=copy_link>)를 통해 QA를 진행한다

---
## ENG-810 — [Backend] 문의 수신 시 n8n 웹훅 호출 구현 (리니어/디스코드)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-810/backend-문의-수신-시-n8n-웹훅-호출-구현-리니어디스코드>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 구현 완료 (설계 변경: n8n 웹훅 → 디스코드 웹훅 직접 호출)

n8n 파이프라인은 Gmail 트리거 기반이라 인앱 문의와 직접 연결 불가. 디스코드 웹훅으로 직접 POST하는 방식으로 변경.

### 동작

1. InquiryCreatedEvent / InquiryMessageCreatedEvent 수신
2. sendDiscordMessage(content, INQUIRY_WEBHOOK_URL) 호출
3. 어드민 페이지 링크 포함

리니어 이슈 자동 생성은 이번 스코프에서 제외 (인앱 문의는 어드민에서 직접 관리).

### 브랜치

`feature/inquiry-event-handler` → `feature/inquiry` PR

---
## ENG-806 — [Backend] adminInquiry Query 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-806/backend-admininquiry-query-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 구현 완료

어드민 문의 상세 조회. messages ResolveField (DataLoader) 포함.

### GraphQL Schema

```graphql
type Query {
  adminInquiry(input: AdminInquiryInput!): Inquiry!
}
```

모든 문의 접근 가능 (소유권 검증 없음).

### 브랜치

`feature/admin-inquiry-api` → `feature/inquiry` PR

---
## ENG-805 — [Backend] adminInquiryList Query 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-805/backend-admininquirylist-query-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 구현 완료

OffsetPaginationInputV2 기반 offset 페이지네이션 + 상태 필터.

### GraphQL Schema

```graphql
type Query {
  adminInquiryList(input: AdminInquiryListInput!): AdminInquiryList!
}

type AdminInquiryList {
  inquiryList: [Inquiry!]!
  offsetPageInfo: OffsetPageInfo!
}
```

### 브랜치

`feature/admin-inquiry-api` → `feature/inquiry` PR

---
## ENG-804 — [Backend] adminCreateInquiryMessage Mutation 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-804/backend-admincreateinquirymessage-mutation-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 구현 완료

@UseGuards(AdminAuthGuard) + @Public() 패턴. Clerk 토큰에서 adminName 추출하여 InquiryMessage에 저장.

### GraphQL Schema

```graphql
type Mutation {
  adminCreateInquiryMessage(input: AdminCreateInquiryMessageInput!): InquiryMessage!
}

input AdminCreateInquiryMessageInput {
  inquiryId: Int!
  content: String!
  imageUrls: [String!]
}
```

### 비즈니스 로직

1. AdminGuard 인증
2. InquiryMessage 생성 (senderType: ADMIN, adminName: Clerk token username)
3. 상태 → CLOSED
4. InquiryAnsweredEvent 발행 → 푸시 + 이메일

---
## ENG-803 — [Backend] 답변완료 시 이메일 발송 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-803/backend-답변완료-시-이메일-발송-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 구현 완료

InquiryAnsweredEvent 핸들러에서 이메일 발송.

### 동작

1. UserNotificationDelivery (EMAIL) + EmailDeliveryDetail 생성
2. 로그인 사용자: 계정 이메일로 발송
3. 비로그인 사용자: inquiry.email로 발송
4. 발송 실패 시 에러 로깅 (답변 처리 차단하지 않음)

### 내재화 수정 (2026-04-02)

* 이메일 subject에 문의 제목 포함 (truncateInquiryTitle 유틸)
* 푸시와 Promise.allSettled 병렬 발송으로 변경

### 브랜치

`feature/inquiry-rebased` PR #1135

---
## ENG-802 — [Backend] 답변완료 시 FCM 푸시 발송 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-802/backend-답변완료-시-fcm-푸시-발송-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-03-09 |
| 시작 | — |
| 완료 | 2026-03-24 |

### 설명

## 구현 완료

InquiryAnsweredEvent 핸들러에서 UserNotification 시스템으로 푸시 발송.

### 동작

1. UserNotification 생성 (domain: INQUIRY, eventType: INQUIRY_ANSWERED)
2. UserNotificationDelivery (PUSH) + PushDeliveryDetail 생성
   * title: `"${inquiryTitle}" 문의에 답변이 도착했어요` (10자 truncate)
   * body: 답변 내용 첫 줄 미리보기
   * link: 문의 상세 URL
3. FCM 발송 → sentAt/failReason 업데이트
4. 비로그인 문의는 푸시 생략 (이메일만)
5. 푸시 실패해도 이메일 발송 차단하지 않음

### 내재화 수정 (2026-04-02)

* 푸시 타이틀에 문의 제목 포함 (truncateInquiryTitle 유틸)
* 이메일과 Promise.allSettled 병렬 발송으로 변경

---
## ENG-706 — stage 어드민에서 API 호출 시 레거시 스키마를 가진 stage 서버 호출하는 문제 수정

**Linear**: <https://linear.app/goondori-inc/issue/ENG-706/stage-어드민에서-api-호출-시-레거시-스키마를-가진-stage-서버-호출하는-문제-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Bug, Improvement |
| 생성 | 2026-03-09 |
| 시작 | 2026-03-09 |
| 완료 | 2026-03-09 |

_설명 없음_

---
## ENG-680 — Nexus → NestJS 전면 마이그레이션 QA

**Linear**: <https://linear.app/goondori-inc/issue/ENG-680/nexus-nestjs-전면-마이그레이션-qa>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-03-06 |
| 시작 | 2026-03-10 |
| 완료 | 2026-03-18 |

### 설명

### 요약

Nexus/Inversify 기반 레거시 아키텍처를 NestJS로 전면 마이그레이션한 작업의 통합 QA 이슈입니다. 15개 도메인, 124개 커밋, 2995개 파일 변경 (61,061 insertions / 77,997 deletions)이 포함됩니다.

### QA 환경

* **환경**: stage 서버
* **앱 QA**: goondori-app-reborn 앱 (stage 빌드)
* **어드민 QA**: goondori-admin (stage)

### 테스트 계정

* **일반 유저**: stage 환경 기존 테스트 계정 사용
* **활동정지 유저**: 어드민에서 커뮤니티 > 유저 > 활동정지 처리 후 테스트
* **어드민 계정**: stage 어드민 계정 사용

### QA 권장 순서

아래 순서로 진행하면 의존성이 높은 핵심 기능부터 검증할 수 있습니다:

1. **인증/사용자** — 로그인/회원가입/마이페이지
2. **커뮤니티 게시글/댓글** — 커뮤니티 탭
3. **어드민 커뮤니티 관리** — 어드민 커뮤니티 사이드바
4. **군인 프로필/전역계산기** → **휴가/일정** → **군돌이 편지**
5. **응원하기** — 응원하기 탭 + 어드민 응원 메세지
6. **콘텐츠** — 콘텐츠 탭 + 어드민 콘텐츠 사이드바
7. **식단표** → **군돌이 택배**
8. **스토어** → **혜택**

### 주의사항

* 이번 마이그레이션은 **기능 변경 없이 내부 아키텍처만 전환**하는 작업입니다
* 기존과 동일한 입출력이 보장되어야 합니다 (스키마 하위호환)

### 영향 범위

전체 백엔드 GraphQL API (앱 + 어드민)

### QA 진행 문서

[성현님](<https://www.notion.so/320be6455d93807c9399fe5a92ad2084?pvs=21>)

[윤우님](<https://www.notion.so/320be6455d938034aa7ac07318b8e4f8?pvs=21>)

[재진님](<https://www.notion.so/320be6455d938015b2b7df716d915f4e?pvs=21>)

[현재님](<https://www.notion.so/320be6455d93803499d5c34aa5fa4143?pvs=21>)

[비호님](<https://www.notion.so/320be6455d93802581e8ff4a4d566036?pvs=21>)

---
## ENG-602 — 비밀번호 검증 잠금 최대 횟수 제한 설정 (MAX_LOCKOUTS: 2)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-602/비밀번호-검증-잠금-최대-횟수-제한-설정-max-lockouts-2>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-25 |
| 시작 | — |
| 완료 | 2026-02-25 |

### 설명

## 요약

`PASSWORD_VERIFY_LOCK_CONFIG.MAX_LOCKOUTS` 값을 `Number.MAX_SAFE_INTEGER`(무제한)에서 `2`로 변경하여, 30분 잠금이 2회 초과 시 1일 계정 잠금이 발동되도록 설정한다.

## 변경사항

* `src/modules/auth/constants/password-verify-lock.constants.ts`
  * `MAX_LOCKOUTS: Number.MAX_SAFE_INTEGER` → `MAX_LOCKOUTS: 2`
  * 주석 수정: "현재 기획 상 무제한으로 설정" → 실제 값에 맞게 수정

## 영향 범위

* 비밀번호 검증 잠금 로직 (`password-verify-lock.service.ts`, `password-not-matched.event-handler.ts`)
* 관련 E2E 테스트 (`verify-password-lock.e2e-spec.ts`, `social-login.e2e-spec.ts`)

---
## ENG-601 — sendPrivateEmailOtp 이메일 소유권 검증 로직 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-601/sendprivateemailotp-이메일-소유권-검증-로직-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-25 |
| 시작 | 2026-02-25 |
| 완료 | 2026-02-25 |

### 설명

## 요약

sendPrivateEmailOtp mutation에서 입력받은 email이 요청 유저의 소유인지 검증하는 로직을 추가한다.

## 변경사항

* input으로 받은 email이 요청 유저의 primaryAccount의 identifier 또는 socialAccount의 email로 생성된 계정인지 확인
* 해당 유저 소유의 이메일이 아닌 경우 exception 발생
* E2E 테스트 작성

## 영향 범위

* sendPrivateEmailOtp mutation
* 이메일 OTP 발송 관련 서비스 로직

---
## ENG-586 — createMyAvatar mutation 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-586/createmyavatar-mutation-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-02-24 |
| 시작 | 2026-02-24 |
| 완료 | 2026-02-24 |

### 설명

## 요약

인증된 사용자가 새 아바타를 생성하는 createMyAvatar GraphQL mutation API를 구현한다. CHEER/COMMUNITY 타입은 닉네임 중복 및 금칙어 검증, DEFAULT 타입은 제한 없음.

## 변경사항

* ICreateAvatarParams 인터페이스 확장 (profileImageUrl optional 추가)
* AvatarRepository.save() 반환 타입 변경 및 profileImageUrl 지원
* AvatarAlreadyExistsException 추가
* CreateMyAvatarDtoBase, CreateMyAvatarInput 생성
* AvatarService.createMyAvatar 메서드 추가
* CreateMyAvatarResolver 생성 및 UserModule 등록
* E2E 테스트 추가

## 영향 범위

User 모듈 (Avatar 도메인)

---
## ENG-562 — Nexus createContext에서 NestJS userDetails 미설정으로 즐겨찾기 조회 실패

**Linear**: <https://linear.app/goondori-inc/issue/ENG-562/nexus-createcontext에서-nestjs-userdetails-미설정으로-즐겨찾기-조회-실패>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | High |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Bug |
| 생성 | 2026-02-22 |
| 시작 | 2026-02-22 |
| 완료 | 2026-02-22 |

### 설명

## 문제

셀럽 즐겨찾기 조회 시 이미 즐겨찾기된 셀럽이 "즐겨찾기 안 됨"으로 표시됨.
즐겨찾기 추가 요청 시 이미 존재하는 리소스에 대한 중복 생성 에러 발생.

## 원인

Nexus 쿼리 경로에서 `context.authorization`에만 JWT 토큰을 저장하고, NestJS ResolveField(`favoriteInfo`)에서 참조하는 `context.userDetails`는 미설정.
NestJS Guard는 Nexus 쿼리 경로에서 실행되지 않으므로 `userDetails`가 항상 null.

## 수정

* `createContext`에서 `userDetails`도 함께 세팅하여 NestJS `@CurrentUser`가 정상 동작하도록 수정 
* `CelebrityResolver.favoriteInfo`에서 parent에 이미 `favoriteInfo`가 있으면 바로 반환하도록 수정

---
## ENG-558 — 병사 타입 유저 커뮤니티 그룹 ID null 이슈

**Linear**: <https://linear.app/goondori-inc/issue/ENG-558/병사-타입-유저-커뮤니티-그룹-id-null-이슈>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-02-20 |

### 설명

## 요약

* 2025년 1월 22일에 가입한 userId가 1342936인 병사타입 유저가 communityGroupId가 null인 케이스가 발견됨.
* 추적이 불가능할 것으로 판단되어 수동으로 1로 지정

---
## ENG-557 — Content-Admin/Member 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-557/content-adminmember-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-27 |
| 완료 | 2026-03-01 |

### 설명

## 요약

Content-Admin mutation/query + Member query를 NestJS로 전환한다.

## 작업 범위

Admin Mutation: adminCreateContentCategory, adminUpdateContentCategory, adminDeleteContentReply, adminCreateEditor, adminUpdateEditor, adminDeleteEditor, adminCreateSponsor, adminUpdateSponsor, adminDeleteSponsor
Admin Query: adminContentList, adminContentReplyList
Member Query: memberContentList

## 영향 범위

* `src/modules/content/graphql/resolvers/`
* `src/schema/mutation/content-admin/`
* `src/schema/query/content-admin/`, `src/schema/query/content-member/`

## 마이그레이션 프로세스

1. [ ] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. [ ] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. [ ] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. [ ] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-556 — Content Query 마이그레이션 (12개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-556/content-query-마이그레이션-12개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-27 |
| 완료 | 2026-03-01 |

### 설명

## 요약

Content query 12개를 NestJS로 전환한다.

## 작업 범위

getBookmarkedContentList, getContent, getContentCategoryList, getContentList, getContentReply, getContentReplyList, getContentReReplyList, getEditor, getEditorList, getHotContentList, getHotSearchKeywordList, getSponsor

## 영향 범위

* `src/modules/content/graphql/resolvers/queries/`
* `src/schema/query/content/`

## 마이그레이션 프로세스

1. [ ] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. [ ] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. [ ] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. [ ] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-555 — Inversify container 의존성 제거 및 Common 타입 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-555/inversify-container-의존성-제거-및-common-타입-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-03-03 |
| 완료 | 2026-03-04 |

### 설명

## 요약

Inversify container, 모듈을 제거하고 Common 타입(PageInfo, OffsetPageInfo, CursorPaginationInput, Platform, Scalar)을 NestJS로 전환한다.

## 영향 범위

* `src/core/` (Inversify container, 모듈 제거)
* `src/schema/type/common/` (공통 타입 NestJS 전환)

## 선행 조건

* 모든 도메인별 마이그레이션 이슈 완료 필수

## 마이그레이션 프로세스

1. [ ] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. [ ] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. [ ] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. [ ] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-554 — permissions.ts shield 규칙 전체 제거

**Linear**: <https://linear.app/goondori-inc/issue/ENG-554/permissionsts-shield-규칙-전체-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-03 |

### 설명

## 요약

모든 Nexus resolver 마이그레이션 완료 후 permissions.ts shield 규칙을 일괄 제거한다.

## 영향 범위

* `src/permissions.ts`

## 선행 조건

* 모든 도메인별 마이그레이션 이슈 완료 필수

## 마이그레이션 프로세스

1. [ ] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. [ ] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. [ ] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. [ ] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-553 — Content Mutation 마이그레이션 (11개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-553/content-mutation-마이그레이션-11개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-27 |
| 완료 | 2026-03-01 |

### 설명

## 요약

Content mutation 11개를 NestJS로 전환한다.

## 작업 범위

addContentStat, createBookmark, createContentReply, createContentReview, deleteBookmark, deleteContentReply, dislikeContentReply, likeContentReply, updateContentReply, updateContentReview, upsertContentReadHistory

## 영향 범위

* `src/modules/content/graphql/resolvers/mutations/`
* `src/schema/mutation/content/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-552 — context.ts DataLoader/batch 함수 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-552/contextts-dataloaderbatch-함수-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-03 |

### 설명

## 요약

각 도메인 마이그레이션 완료 후 context.ts에서 해당 DataLoader/batch 함수 참조를 제거한다. 최종적으로 context.ts를 최소화한다.

## 영향 범위

* `src/context.ts`

## 선행 조건

* 모든 도메인별 마이그레이션 이슈 완료 필수

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-551 — Image/IAP/Notice/Migrate 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-551/imageiapnoticemigrate-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Image, IAP, Notice, Migrate 관련 mutation/query를 NestJS로 전환한다.

## 작업 범위

getPresignedUrl, checkIapReceipt, latestNotice, migrate

## 영향 범위

* `src/modules/image/`, `src/modules/iap/`, `src/modules/notice/`
* `src/schema/query/image/`, `src/schema/mutation/iap/`, `src/schema/query/notice/`, `src/schema/mutation/migrate/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-550 — Benefit-Admin/Processor 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-550/benefit-adminprocessor-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-02-24 |

### 설명

## 요약

Benefit-Admin mutation 3개 + Processor mutation 2개 + 관련 query를 NestJS로 전환한다.

## 작업 범위

Admin: adminCreateBenefitCategory, adminUpdateBenefitCategory, adminDeleteBenefitCategory
Processor: createBenefitForProcessor, updateBenefitForProcessor
관련 타입: AdminBenefitCategoryList, AdminCreateBenefitCategoryInput, AdminUpdateBenefitCategoryInput, CreateBenefitForProcessorInput, UpdateBenefitForProcessorInput

## 영향 범위

* `src/modules/benefit/graphql/resolvers/`
* `src/schema/mutation/benefit-admin/`, `src/schema/mutation/benefit-processor/`
* `src/schema/type/benefit-admin/`, `src/schema/type/benefit-processor/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-549 — Discord/Widget/Setting/Remote-Config 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-549/discordwidgetsettingremote-config-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Discord, Widget, Setting, Remote-Config 관련 mutation/query를 NestJS로 전환한다.

## 작업 범위

sendDiscordNotification, getWidgetPostList, version, productionEnv, remoteConfig

## 영향 범위

* `src/modules/discord/`, `src/modules/widget/`, `src/modules/setting/`
* `src/schema/mutation/discord/`
* `src/schema/query/widget/`, `src/schema/query/setting/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-548 — Community Admin Query 마이그레이션 (~15개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-548/community-admin-query-마이그레이션-15개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-02-25 |

### 설명

## 요약

Community Admin query 15+개를 NestJS로 전환한다.

## 작업 범위

adminPostList, adminPost, adminReplyList, adminReply, adminUserList, adminUser, adminCategoryList, adminTagList, adminReportList, adminSuspensionLogList, adminCommunityGroupList 등

## 영향 범위

* `src/modules/community/graphql/resolvers/queries/`
* `src/schema/query/community-admin/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-547 — Benefit Mutation/Query 마이그레이션 (3M+6Q)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-547/benefit-mutationquery-마이그레이션-3m6q>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-02-24 |

### 설명

## 요약

Benefit mutation 3개 + query 6개를 NestJS로 전환한다.

## 작업 범위

Mutation: createBenefitReaction, deleteBenefitReaction, addBenefitStat
Query: benefitCategoryList, getBenefitSlotList, getBenefitListV2, getRandomBenefit, getBenefit, getBenefitListWithoutSort

## 영향 범위

* `src/modules/benefit/graphql/resolvers/`
* `src/schema/mutation/benefit/`
* `src/schema/query/benefit/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-546 — Community Admin User/Notice/Report Mutation 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-546/community-admin-usernoticereport-mutation-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-02-25 |

### 설명

## 요약

Community Admin의 사용자/공지/신고 관리 mutation을 NestJS로 전환한다.

## 작업 범위

adminChangeNickname, adminSuspendUser, adminUnsuspendUser, adminCreateNotice, adminUpdateNotice, adminCreateProhibitedWord, adminChangeProhibitedWordStatus, adminResolveReports, adminSendPushMessage

## 영향 범위

* `src/modules/community/graphql/resolvers/mutations/`
* `src/schema/mutation/community-admin/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-545 — Community Admin Category/Tag Mutation 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-545/community-admin-categorytag-mutation-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-02-25 |

### 설명

## 요약

Community Admin의 카테고리/태그 관리 mutation을 NestJS로 전환한다.

## 작업 범위

adminCreateSubCategory, adminUpdateCategory, adminChangeCategoryStatus, adminConnectSubCategoryToMainTag, adminCreateTag, adminUpdateTag, adminChangeTagStatus

## 영향 범위

* `src/modules/community/graphql/resolvers/mutations/`
* `src/schema/mutation/community-admin/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-544 — Commerce Type ResolveField 마이그레이션 (Inversify→NestJS DI)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-544/commerce-type-resolvefield-마이그레이션-inversifynestjs-di>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-03-06 |

### 설명

## 요약

Product, Order 등 주요 타입이 Inversify container.get(Service) 사용 중. NestJS DI + DataLoader로 전환한다. 106+ 타입 정의 대상.

## 상세 작업

* Product, Order 타입의 container.get(ProductService), container.get(PartnerService), container.get(MallService) 등 Inversify DI → NestJS DI 전환
* 각 타입의 computed field에 대한 NestJS @ResolveField 구현
* N+1 방지를 위한 DataLoader 생성

## 영향 범위

* `src/modules/commerce/graphql/resolvers/`
* `src/modules/commerce/dataloaders/`
* `src/schema/type/commerce/`
* `src/core/commerce/` (Inversify 서비스 전환)

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-543 — Community Admin Post/Reply Mutation 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-543/community-admin-postreply-mutation-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-02-25 |

### 설명

## 요약

Community Admin의 게시글/댓글 관리 mutation을 NestJS로 전환한다.

## 작업 범위

adminDeletePost, adminDeleteReply, adminUpdatePostStatus, adminUpdateReplyStatus

## 영향 범위

* `src/modules/community/graphql/resolvers/mutations/`
* `src/schema/mutation/community-admin/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-542 — Vacation Query 마이그레이션 (10개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-542/vacation-query-마이그레이션-10개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Vacation query 10개를 NestJS로 전환한다.

## 작업 범위

hasVacationUsage, getUserVacation, getUserVacationList, getUserSchedule, getUserScheduleList + 동기화 관련 5개

## 영향 범위

* `src/modules/vacation/graphql/resolvers/queries/`
* `src/schema/query/vacation/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-541 — Vacation Mutation 마이그레이션 (6개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-541/vacation-mutation-마이그레이션-6개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Vacation mutation 6개를 NestJS로 전환한다.

## 작업 범위

createUserVacation, createUserSchedule, deleteUserVacation, deleteUserSchedule, updateUserVacation, updateUserSchedule

## 영향 범위

* `src/modules/vacation/graphql/resolvers/mutations/`
* `src/schema/mutation/vacation/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-540 — Food Query 마이그레이션 (10개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-540/food-query-마이그레이션-10개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-02-21 |

### 설명

## 요약

Food query 10개를 NestJS로 전환한다.

## 작업 범위

allFoodMenusByMeal, foodMenusByUnit, getAllergyList, getFoodMenuInfoByPeriod, getFoodMenuInfoByUnit, getUserDeliciousMenuKeywordList, getUserAllergyList + 동기화 관련 3개

## 영향 범위

* `src/modules/food/graphql/resolvers/queries/`
* `src/schema/query/food/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-539 — Commerce Query 잔여분 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-539/commerce-query-잔여분-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-03-06 |

### 설명

## 요약

Nexus에 남아있는 commerce query 중 NestJS에 미구현된 것들을 정밀 파악 후 전환한다. 약 30개 query 대상.

## 영향 범위

* `src/modules/commerce/graphql/resolvers/queries/`
* `src/schema/query/commerce/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-538 — Food Mutation 마이그레이션 (4개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-538/food-mutation-마이그레이션-4개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-02-21 |

### 설명

## 요약

Food mutation 4개를 NestJS로 전환한다.

## 작업 범위

createUserDeliciousMenuKeyword, deleteUserDeliciousMenuKeyword, updateUserFoodUnitCode, updateUserAllergyList

## 영향 범위

* `src/modules/food/graphql/resolvers/mutations/`
* `src/schema/mutation/food/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-537 — Commerce Mutation 잔여분 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-537/commerce-mutation-잔여분-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-03-06 |

### 설명

## 요약

Nexus에 남아있는 commerce mutation 중 NestJS에 미구현된 것들을 정밀 파악 후 전환한다.

## 작업 범위

createOrderSheet, confirmOrderOptions, cancelOrder, createReturn, createExchange, createCancel, withdrawClaim, updateRefundBankAccount, updateOrderDeliveryInfo, cart 3종, deliveryAddress 3종, updateStoreProfile 등

## 영향 범위

* `src/modules/commerce/graphql/resolvers/mutations/`
* `src/schema/mutation/commerce/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-536 — Letter Query 마이그레이션 (10개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-536/letter-query-마이그레이션-10개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-02-23 |

### 설명

## 요약

Letter query 10개를 NestJS로 전환한다.

## 작업 범위

getLetterById, getMailboxBySecureId, getMailboxBySecureIds, getReceivedLetterList, getSentLetterList, getLetterConversationGroupList, getLetterConversationList, getLetterFrontPaperList, getLetterBackPaperList, getLetterSiblingIds

## 영향 범위

* `src/modules/letter/graphql/resolvers/queries/`
* `src/schema/query/letter/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-535 — Delivery-Admin Mutation/Query 마이그레이션 (2M+2Q)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-535/delivery-admin-mutationquery-마이그레이션-2m2q>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-03-04 |

### 설명

## 요약

Delivery-Admin mutation 2개 + query 2개를 NestJS로 전환한다.

## 작업 범위

Mutation: adminUpdateDeliveryOrderListStatus, adminUpdateDeliveryOrder
Query: adminDeliveryOrderList, adminDeliveryStatusList

## 영향 범위

* `src/modules/delivery/graphql/resolvers/`
* `src/schema/mutation/delivery-admin/`
* `src/schema/query/delivery-admin/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-534 — Letter Mutation 마이그레이션 (6개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-534/letter-mutation-마이그레이션-6개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-02-23 |

### 설명

## 요약

Letter mutation 6개를 NestJS로 전환한다.

## 작업 범위

createLetter, createMailbox, deleteLetterList, openLetter, updateMailbox, deleteLetterConversationGroup

## 영향 범위

* `src/modules/letter/graphql/resolvers/mutations/`
* `src/schema/mutation/letter/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-533 — Delivery Mutation/Query 마이그레이션 (5M+4Q)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-533/delivery-mutationquery-마이그레이션-5m4q>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-03-04 |

### 설명

## 요약

Delivery mutation 5개 + query 4개를 NestJS로 전환한다.

## 작업 범위

Mutation: createDeliveryOrder, createDeliveryProfile, deleteDeliveryProfile, updateDeliveryProfile, cancelDeliveryOrder
Query: getDefaultDeliveryProfile, getDeliveryOrderByOrderNumber, getDeliveryOrderList, getDeliveryProfileList

## 영향 범위

* `src/modules/delivery/graphql/resolvers/`
* `src/schema/mutation/delivery/`
* `src/schema/query/delivery/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-532 — Cheer-Admin Mutation/Query 마이그레이션 (9개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-532/cheer-admin-mutationquery-마이그레이션-9개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Cheer-Admin mutation 6개 + query 3개를 NestJS로 전환한다.

## 작업 범위

Mutation: adminUpdateCelebrityRegistrationRequestStatus, adminCreateCelebrity, adminUpdateCelebrity, adminCreateCelebrityCategory, adminUpdateCelebrityCategory, adminUpdateCelebrityCheerMessage
Query: adminCelebrityRegistrationRequestList, adminCelebrityRegistrationRequest, adminStatusChangeLogList

## 영향 범위

* `src/modules/celebrity/graphql/resolvers/`
* `src/schema/mutation/cheer-admin/`
* `src/schema/query/cheer-admin/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-531 — Cheer Query 마이그레이션 (12개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-531/cheer-query-마이그레이션-12개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Cheer query 12개를 NestJS로 전환한다.

## 작업 범위

celebrityById, celebrityList, getCelebrityRankingList, getCelebrityRankingById, checkCheerMessageWritten, checkUserNameExist, cheerMessageById, cheerMessageList, fanRankList, myCheerMessageList, getCelebrityCategoryList, favoriteCelebrityList

## 영향 범위

* `src/modules/celebrity/graphql/resolvers/queries/`
* `src/schema/query/cheer/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-530 — Cheer Mutation 마이그레이션 (like/dislike/create 3개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-530/cheer-mutation-마이그레이션-likedislikecreate-3개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

## 요약

Cheer mutation 3개를 NestJS로 전환한다.

## 작업 범위

likeCheerMessage, dislikeCheerMessage, createCheerMessage

## 영향 범위

* `src/modules/celebrity/graphql/resolvers/mutations/`
* `src/schema/mutation/cheer/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-529 — Soldier Query 마이그레이션 (5개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-529/soldier-query-마이그레이션-5개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-03-06 |

### 설명

## 요약

Soldier query 5개를 NestJS로 전환한다.

## 작업 범위

getSoldier, getSoldierList, getSalaryMetadata, canConnectUserSoldierSynchronization, getUserSoldierSynchronizationList

## 영향 범위

* `src/modules/soldier/graphql/resolvers/queries/`
* `src/schema/query/soldier/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-528 — Soldier Sync Mutation 마이그레이션 (동기화 관련 4개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-528/soldier-sync-mutation-마이그레이션-동기화-관련-4개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-03-06 |

### 설명

## 요약

Soldier 동기화 관련 mutation 4개를 NestJS로 전환한다.

## 작업 범위

createSoldierFromCelebrity, updateUserSoldierSynchronization, deleteUserSoldierSynchronization, updateSynchronizationSoldier

## 영향 범위

* `src/modules/soldier/graphql/resolvers/mutations/`
* `src/schema/mutation/soldier/`

## 마이그레이션 프로세스

1. \[ \] 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. \[ \] NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. \[ \] Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. \[ \] E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

## 하위호환 체크리스트

- [ ] GraphQL 스키마 동일성 확인 (타입명, 필드명, 인자, nullable)
- [ ] 응답 포맷 동일성 확인 (반환 데이터 구조, 기본값)
- [ ] 에러 처리 동일성 확인 (에러 메시지, 코드)
- [ ] 인증/권한 동일성 확인 (기존 shield → NestJS Guard)
- [ ] 사이드이펙트 동일성 확인 (푸시알림, 이벤트 등)
- [ ] 컨벤션 vs 하위호환 충돌 시 하위호환 우선 적용 확인

---
## ENG-527 — Soldier CRUD Mutation 마이그레이션 (create/update/delete 8개)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-527/soldier-crud-mutation-마이그레이션-createupdatedelete-8개>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-03-06 |

### 설명

Soldier CRUD mutation 8개를 NestJS로 전환한다.

---
## ENG-526 — User Type ResolveField 마이그레이션 (20+ computed fields + DataLoader)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-526/user-type-resolvefield-마이그레이션-20-computed-fields-dataloader>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

User 타입의 computed field 20+개를 NestJS @ResolveField로 전환한다. DataLoader 생성 포함.

---
## ENG-525 — User 프로필 Mutation 마이그레이션 (updateUser, updateInitialUser, updateFcmToken, updateUserType)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-525/user-프로필-mutation-마이그레이션-updateuser-updateinitialuser-updatefcmtoken>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

사용자 프로필 변경 mutation 4개를 NestJS로 전환한다.

---
## ENG-524 — Auth Mutation 마이그레이션 (authenticateV2, loginV2, logout, deleteUser)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-524/auth-mutation-마이그레이션-authenticatev2-loginv2-logout-deleteuser>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

Auth 핵심 lifecycle mutation 4개를 NestJS로 전환한다.

---
## ENG-523 — [Infra] Nexus 공통 인프라 레거시 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-523/infra-nexus-공통-인프라-레거시-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-03-03 |
| 완료 | 2026-03-05 |

### 설명

모든 도메인 마이그레이션 완료 후, Nexus 공통 인프라(context.ts, permissions.ts, Inversify container, Common 타입)를 정리한다.

---
## ENG-522 — [Misc] 기타 소규모 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-522/misc-기타-소규모-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-20 |
| 완료 | 2026-02-23 |

### 설명

소규모 독립 도메인들(Discord, Widget, Setting, Remote-Config, Image, IAP, Notice, Migrate)을 NestJS로 마이그레이션한다.

---
## ENG-521 — [Community Admin] 커뮤니티 관리자 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-521/community-admin-커뮤니티-관리자-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-03-06 |

### 설명

커뮤니티 관리자 도메인의 Mutation 20+개, Query 15+개를 NestJS로 마이그레이션한다. 60+ GraphQL 타입 정의 포함.

---
## ENG-520 — [Store] 스토어 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-520/store-스토어-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-20 |
| 완료 | 2026-02-23 |

### 설명

스토어 도메인의 Mutation 1개, Query 4개를 NestJS로 마이그레이션한다. 15개 GraphQL 타입 정의 포함. 소규모 도메인으로 Sub-issue 없이 단일 이슈로 처리.

---
## ENG-519 — [Advertisement] 광고 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-519/advertisement-광고-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-20 |
| 완료 | 2026-02-23 |

### 설명

광고 도메인의 Mutation 1개, Query 5개를 NestJS로 마이그레이션한다. 9개 GraphQL 타입 정의 포함. 소규모 도메인으로 Sub-issue 없이 단일 이슈로 처리.

---
## ENG-518 — [Vacation] 휴가/일정 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-518/vacation-휴가일정-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-22 |
| 완료 | 2026-02-23 |

### 설명

휴가/일정 도메인의 Mutation 6개, Query 10개를 NestJS로 마이그레이션한다. 14개 GraphQL 타입 정의 포함.

---
## ENG-517 — [Content] 콘텐츠 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-517/content-콘텐츠-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-03-06 |

### 설명

콘텐츠 도메인의 Mutation 11개, Query 12개를 NestJS로 마이그레이션한다. Content-Admin/Member 포함. 68개 GraphQL 타입 정의 포함.

---
## ENG-516 — [Benefit] 혜택 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-516/benefit-혜택-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-02-25 |

### 설명

## 요약

혜택 도메인의 Mutation 5개, Query 7개를 NestJS로 마이그레이션한다. Benefit-Admin/Processor 포함. 24개 GraphQL 타입 정의 포함.

## 변경사항

* Benefit Mutation 3개 + Admin/Processor Mutation 5개 마이그레이션
* Benefit Query 6개 + Admin Query 1개 마이그레이션
* 24개 타입 정의 마이그레이션
* Nexus 레거시 파일 삭제

## 영향 범위

* `src/modules/benefit/` (NestJS resolvers, services, repositories)
* `src/schema/mutation/benefit/`, `src/schema/mutation/benefit-admin/`, `src/schema/mutation/benefit-processor/` (Nexus 삭제)
* `src/schema/query/benefit/`, `src/schema/query/benefit-admin/` (Nexus 삭제)
* `src/schema/type/benefit/`, `src/schema/type/benefit-admin/`, `src/schema/type/benefit-processor/` (Nexus 타입 정리)

---
## ENG-515 — [Commerce] 커머스 잔여분 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-515/commerce-커머스-잔여분-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-02-25 |

### 설명

## 요약

커머스 도메인에서 Nexus에 남아있는 잔여 Mutation/Query/Type을 NestJS로 마이그레이션한다. 106+ 타입, Inversify→NestJS DI 전환 포함.

## 변경사항

* Commerce Mutation 잔여분 마이그레이션 (createOrderSheet, confirmOrderOptions, cancelOrder, createReturn, createExchange, createCancel, withdrawClaim, cart 3종, deliveryAddress 3종 등)
* Commerce Query 잔여분 마이그레이션 (약 30개)
* Commerce Type ResolveField 마이그레이션 (Product, Order 등 Inversify container.get→NestJS DI + DataLoader)
* 106+ 타입 정의 대상

## 영향 범위

* `src/modules/commerce/` (NestJS resolvers, services, repositories)
* `src/schema/mutation/commerce/` (Nexus 삭제)
* `src/schema/query/commerce/` (Nexus 삭제)
* `src/schema/type/commerce/` (Nexus 타입 정리)
* `src/core/commerce/` (Inversify 서비스 전환)

---
## ENG-514 — [Delivery] 배달 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-514/delivery-배달-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-03-06 |

### 설명

## 요약

배달 도메인의 Mutation 7개, Query 6개를 NestJS로 마이그레이션한다. Delivery-Admin 포함. 11개 GraphQL 타입 정의 포함.

## 변경사항

* Delivery Mutation 5개 + Admin Mutation 2개 마이그레이션
* Delivery Query 4개 + Admin Query 2개 마이그레이션
* 11개 타입 정의 마이그레이션
* Nexus 레거시 파일 noop 처리

## 영향 범위

* `src/modules/delivery/` (NestJS resolvers, services, repositories)
* `src/schema/mutation/delivery/`, `src/schema/mutation/delivery-admin/` (Nexus noop)
* `src/schema/query/delivery/`, `src/schema/query/delivery-admin/` (Nexus noop)
* `src/schema/type/delivery/`, `src/schema/type/delivery-admin/` (Nexus 타입 정리)

## 결과

13 스위트, 41 케이스 PASS

---
## ENG-513 — [Food] 식단 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-513/food-식단-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-02-23 |

### 설명

## 요약

식단 도메인의 Mutation 4개, Query 10개를 NestJS로 마이그레이션한다. 12개 GraphQL 타입 정의 포함.

## 변경사항

* Food Mutation 4개 마이그레이션 (createUserDeliciousMenuKeyword, deleteUserDeliciousMenuKeyword, updateUserFoodUnitCode, updateUserAllergyList)
* Food Query 10개 마이그레이션 (allFoodMenusByMeal, foodMenusByUnit, getAllergyList, getFoodMenuInfoByPeriod, getFoodMenuInfoByUnit, getUserDeliciousMenuKeywordList, getUserAllergyList + 동기화 관련 3개)
* 12개 타입 정의 마이그레이션
* Nexus 레거시 파일 삭제

## 영향 범위

* `src/modules/food/` (NestJS resolvers, services, repositories)
* `src/schema/mutation/food/` (Nexus 삭제)
* `src/schema/query/food/` (Nexus 삭제)
* `src/schema/type/food/` (Nexus 타입 정리)

---
## ENG-512 — [Letter] 편지 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-512/letter-편지-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-02-25 |

### 설명

## 요약

편지 도메인의 Mutation 6개, Query 10개를 NestJS로 마이그레이션한다. 14개 GraphQL 타입 정의 포함.

## 변경사항

* Letter Mutation 6개 마이그레이션 (createLetter, createMailbox, deleteLetterList, openLetter, updateMailbox, deleteLetterConversationGroup)
* Letter Query 10개 마이그레이션 (getLetterById, getMailboxBySecureId, getMailboxBySecureIds, getReceivedLetterList, getSentLetterList, getLetterConversationGroupList, getLetterConversationList, getLetterFrontPaperList, getLetterBackPaperList, getLetterSiblingIds)
* 14개 타입 정의 마이그레이션
* Nexus 레거시 파일 삭제

## 영향 범위

* `src/modules/letter/` (NestJS resolvers, services, repositories)
* `src/schema/mutation/letter/` (Nexus 삭제)
* `src/schema/query/letter/` (Nexus 삭제)
* `src/schema/type/letter/` (Nexus 타입 정리)

## 마이그레이션 프로세스

1. 레거시(Nexus) 기준 E2E 테스트 작성 → 레거시에서 통과 확인
2. NestJS resolver/service/repository 구현 (컨벤션 준수, 하위호환 우선)
3. Nexus 레거시 코드 제거 (noop stub 또는 파일 삭제)
4. E2E 테스트 재실행 → NestJS에서 동일하게 통과 확인

---
## ENG-511 — [Cheer] 응원 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-511/cheer-응원-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-24 |
| 완료 | 2026-03-06 |

### 설명

Cheer Mutation 9개, Query 15개, Cheer-Admin 포함, 37개 타입 정의를 NestJS로 마이그레이션. 변경사항: Cheer Mutation 3개, Query 12개, Cheer-Admin Mutation 6개 + Query 3개 마이그레이션, Nexus 레거시 삭제, 하위호환 검증.

---
## ENG-510 — [Soldier] 군인 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-510/soldier-군인-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-23 |
| 완료 | 2026-02-25 |

### 설명

Soldier Mutation 12개, Query 5개, 22개 타입 정의를 NestJS로 마이그레이션. 변경사항: Soldier CRUD Mutation 8개, Sync Mutation 4개, Query 5개 마이그레이션, Nexus 레거시 파일 삭제, 하위호환 검증.

---
## ENG-509 — [Auth/User] 인증/사용자 도메인 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-509/authuser-인증사용자-도메인-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-20 |
| 시작 | 2026-02-25 |
| 완료 | 2026-03-06 |

### 설명

Auth Mutation 4개, User 프로필 Mutation 4개, User Type ResolveField 20+개를 NestJS로 마이그레이션. 변경사항: authenticateV2, loginV2, logout, deleteUser 마이그레이션, updateUser 등 4개 마이그레이션, Nexus 레거시 삭제, 하위호환 검증.

---
## ENG-485 — 설문조사 동기화 시 status 연동 및 에러 코드 분리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-485/설문조사-동기화-시-status-연동-및-에러-코드-분리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-19 |
| 시작 | 2026-02-19 |
| 완료 | 2026-02-19 |

### 설명

syncSurveys에서 Google Forms 응답 수집 상태 동기화 및 에러 코드 분리. 변경사항: HTTP 체크로 비활성화 감지, 폴더에서 제거된 설문 일괄 INACTIVE 전환, QueryRepository 의존 제거, 에러 코드 분리, SyncSurveysResultModel에 deactivatedCount 필드 추가.

---
## ENG-461 — 기본 프로필 기능 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-461/기본-프로필-기능-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Feature, Backend |
| 생성 | 2026-02-19 |
| 시작 | 2026-02-19 |
| 완료 | 2026-02-19 |

### 설명

Avatar 테이블의 DEFAULT type 프로필 기능을 구현. 변경사항: 기존 유저 마이그레이션 (DEFAULT Avatar 생성), 신규 가입 유저 Avatar 자동 생성, updateMyAvatar API 수정, Avatar model을 User의 @ResolveField로 추가.

---
## ENG-433 — Community Nexus 레거시 최종 정리 (noop stub 제거, 미사용 파일 삭제)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-433/community-nexus-레거시-최종-정리-noop-stub-제거-미사용-파일-삭제>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-15 |
| 시작 | 2026-02-19 |
| 완료 | 2026-02-19 |

### 설명

## 요약

Community 도메인 NestJS 마이그레이션 완료 후, Nexus 레거시 코드를 최종 정리한다.
noop stub으로 남아있는 resolve 함수, 미사용 Nexus 타입 정의, 불필요한 context.ts 참조 등을 제거.

## 변경사항

* Nexus 타입 파일의 noop stub resolve 함수 제거 또는 파일 삭제
* context.ts에서 불필요한 DataLoader/batch 함수 참조 정리
*  shield 규칙 잔여분 제거
*  미사용 Nexus import 정리
* 마이그레이션 완료 최종 검증 (E2E 전체 통과 확인)

## 영향 범위

* `src/schema/type/community/` (Nexus 타입 파일)
* `src/schema/mutation/community/` (잔여 mutation 파일)
* `src/context.ts` (레거시 참조 정리)
* `src/permissions.ts` (shield 규칙 정리)

---
## ENG-432 — Notification Field Resolver 6개 NestJS 마이그레이션 (user, category, post, reply, contentReply, ad)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-432/notification-field-resolver-6개-nestjs-마이그레이션-user-category-post-reply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-15 |
| 시작 | 2026-02-15 |
| 완료 | 2026-02-15 |

### 설명

Notification 타입의 computed field 6개(user, category, post, reply, contentReply, ad)를 Nexus에서 NestJS @ResolveField로 마이그레이션. 변경사항: @ResolveField 6개 생성, DataLoader 신규 생성, Nexus 타입 noop stub 처리, E2E 테스트 추가.

---
## ENG-431 — Community Field Resolver 마이그레이션 (Post/Reply @ResolveField)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-431/community-field-resolver-마이그레이션-postreply-resolvefield>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-13 |
| 시작 | 2026-02-15 |
| 완료 | 2026-02-15 |

### 설명

Community Post(12개), Reply(10개) Field Resolver를 Nexus에서 NestJS @ResolveField로 마이그레이션. 변경사항: Resolver 파일 네이밍 수정, Model 누락 필드 추가, isLike DataLoader 신규 생성, Field Resolver 생성, placeholder 값 제거.

---
## ENG-414 — getTermGroupList API에 MORE 약관 그룹 타입 추가

**Linear**: <https://linear.app/goondori-inc/issue/ENG-414/gettermgrouplist-api에-more-약관-그룹-타입-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-02-13 |
| 시작 | 2026-02-13 |
| 완료 | 2026-02-13 |

### 설명

## 요약

`getTermGroupList` API의 `types` 필터에 `MORE` 값을 추가하여 더보기 관련 약관 그룹을 조회할 수 있도록 한다.

## 변경사항

* `TermGroupType` enum에 `MORE` 값 추가 (`src/modules/terms/dto-base/term-group.dto-base.ts`)
* GraphQL `TermGroupTypeEnum`은 `createGQLEnumType`을 통해 자동 반영

## 영향 범위

*  Terms 모듈: `getTermGroupList` 쿼리의 `types` 필터

---
## ENG-406 — user Query NestJS 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-406/user-query-nestjs-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-12 |
| 시작 | 2026-02-12 |
| 완료 | 2026-02-12 |

### 설명

user Query를 Nexus에서 NestJS로 마이그레이션. 변경사항: UserQuery resolver, UserQueryRepository 신규 생성, Nexus 레거시 Query 삭제, UserType ResolveField 추가, 포괄적 E2E 테스트 작성.

---
## ENG-405 — createReport, updateUserRandomNickname Mutation NestJS 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-405/createreport-updateuserrandomnickname-mutation-nestjs-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-12 |
| 시작 | — |
| 완료 | 2026-03-09 |

### 설명

createReport, updateUserRandomNickname Mutation 2개를 Nexus에서 NestJS로 마이그레이션. 변경사항: ReportRepository, NicknameRepository 생성, ReportModel, GraphQL 스키마 생성, E2E 테스트 10개 추가, Nexus mutation 2개 삭제.

---
## ENG-401 — Report/Nickname Mutation 2개 NestJS 마이그레이션 (createReport, updateUserRandomNickname)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-401/reportnickname-mutation-2개-nestjs-마이그레이션-createreport>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-12 |
| 시작 | 2026-02-12 |
| 완료 | 2026-02-12 |

### 설명

## 요약

Community Report/Nickname Mutation 2개를 Nexus에서 NestJS로 마이그레이션. Batch 1(ENG-397) 완료 후 후속 작업.

## 변경사항

* createReport mutation NestJS 전환 (신고 생성)
* updateUserRandomNickname mutation NestJS 전환 (닉네임 랜덤 생성)
* 연관 Type 마이그레이션: Report ObjectType, ReportInput InputType
* Nexus 레거시 파일 삭제
* E2E 테스트 작성

## 영향 범위

* `src/modules/community/` (repositories, services, resolvers, dto-base, schemas)
* `src/schema/mutation/community/` (2개 삭제)
* `src/schema/type/community/` (Report, ReportInput 삭제)

---
## ENG-400 — Reply CRUD Mutation 3개 NestJS 마이그레이션 (createReply, updateReply, deleteReply)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-400/reply-crud-mutation-3개-nestjs-마이그레이션-createreply-updatereply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-12 |
| 시작 | 2026-02-12 |
| 완료 | 2026-02-13 |

### 설명

Community Reply CRUD Mutation 3개를 Nexus에서 NestJS로 마이그레이션. 변경사항: createReply, updateReply, deleteReply mutation NestJS 전환, 연관 InputType 마이그레이션, Nexus 레거시 파일 삭제, E2E 테스트 작성.

---
## ENG-399 — Post CRUD Mutation 3개 NestJS 마이그레이션 (createPost, updatePost, deletePost)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-399/post-crud-mutation-3개-nestjs-마이그레이션-createpost-updatepost-deletepost>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-12 |
| 시작 | 2026-02-12 |
| 완료 | 2026-02-12 |

### 설명

Post CRUD Mutation 3개 NestJS 마이그레이션 (createPost, updatePost, deletePost)

---
## ENG-398 — 셀럽 팬 프로필 응원/랭킹 Query 3개 NestJS 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/ENG-398/셀럽-팬-프로필-응원랭킹-query-3개-nestjs-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-02-12 |
| 시작 | 2026-02-12 |
| 완료 | 2026-02-12 |

### 설명

셀럽 팬 프로필 응원/랭킹 Query 3개 NestJS 마이그레이션

---
## ENG-397 — Community Mutation NestJS 마이그레이션 (like/dislike/block/pushNotification)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-397/community-mutation-nestjs-마이그레이션-likedislikeblockpushnotification>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-12 |
| 시작 | 2026-02-12 |
| 완료 | 2026-02-12 |

### 설명

Community Mutation NestJS 마이그레이션 (like/dislike/block/pushNotification)

---
## ENG-382 — 푸시 알림 대상 인원 수 추정 쿼리 구현

**Linear**: <https://linear.app/goondori-inc/issue/ENG-382/푸시-알림-대상-인원-수-추정-쿼리-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-02-11 |
| 시작 | 2026-02-11 |
| 완료 | 2026-02-12 |

### 설명

## 요약

관리자가 푸시 알림 발송 전 현재 필터 조건으로 몇 명에게 발송될지 미리 확인할 수 있는 `estimatePushNotificationTargetCount` GraphQL Query를 구현한다.

## 변경사항

* DTO Base, GraphQL Input/Model, Service, Query Resolver 생성 (5개 파일)
* PushNotificationModule에 DatabaseModule import 및 provider 등록
* 기존 `AdminBroadcastPushNotificationHandler.fetchUsersForNotification()`의 where 조건을 count 쿼리로 재사용
* `targetCount`(필터 적용 대상 수) + `totalUserCount`(전체 발송 가능 유저 수) 반환

## 영향 범위

push-notification 모듈 (Admin 전용 쿼리)

---
## ENG-381 — Notification계 Query 3개 NestJS 마이그레이션 (getLatestToastNotice, getNotificationList, getPushNotificationSetting)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-381/notification계-query-3개-nestjs-마이그레이션-getlatesttoastnotice>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-11 |
| 시작 | 2026-02-11 |
| 완료 | 2026-02-12 |

### 설명

Notification계 Query 3개 NestJS 마이그레이션 (getLatestToastNotice, getNotificationList, getPushNotificationSetting)

---
## ENG-380 — Reply계 Query 4개 NestJS 마이그레이션 (getMyReplyList, getReplyList, getReReplyList, getReply)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-380/reply계-query-4개-nestjs-마이그레이션-getmyreplylist-getreplylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Improvement |
| 생성 | 2026-02-11 |
| 시작 | 2026-02-11 |
| 완료 | 2026-02-12 |

### 설명

## 요약

Reply 관련 Query 4개(getMyReplyList, getReplyList, getReReplyList, getReply)를 Nexus에서 NestJS로 마이그레이션하고 E2E 테스트를 추가한다.

## 변경사항

* Nexus resolver → NestJS Query resolver 전환 (4개)
* E2E 테스트 4개 추가

## 영향 범위

* `src/modules/community/graphql/resolvers/queries/` (Reply 관련)
* `test/e2e/community/` (Reply E2E 테스트)

---
## GDR-3161 — 콘텐츠 관련 푸시알람 전송 기능 개발

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3161/콘텐츠-관련-푸시알람-전송-기능-개발>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-24 |
| 시작 | 2025-12-29 |
| 완료 | 2026-01-07 |

_설명 없음_

---
## GDR-3160 — 알림 기능 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3160/알림-기능-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-22 |
| 시작 | 2025-12-22 |
| 완료 | 2025-12-24 |

### 설명

해당 [문서](<https://www.notion.so/holykiwi/2b0be6455d93808f81cbcccc165cd3e4?source=copy_link>)를 참조해 알림 기능 수정

* expiredAt 스케쥴러
* title, body 수정
* 배송완료 시 PushNotificationSchedule 테이블에 로우 추가
* 1시간 마다 동작하는 PushNotificationScheduler 추가
* 웹훅 들어올 시 OrderHistory 쌓아야 함

---
## GDR-3157 — 푸시 알람 읽음 처리 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3157/푸시-알람-읽음-처리-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-21 |
| 시작 | 2025-12-21 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3154 — 푸시 알람 단일 조회 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3154/푸시-알람-단일-조회-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-19 |
| 시작 | 2025-12-21 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3153 — 푸시 알람 리스트 조회 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3153/푸시-알람-리스트-조회-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-19 |
| 시작 | 2025-12-21 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3150 — 유저 광고성 정보 수신 동의 시 푸시 설정 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3150/유저-광고성-정보-수신-동의-시-푸시-설정-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-18 |
| 시작 | 2025-12-18 |
| 완료 | 2025-12-18 |

_설명 없음_

---
## GDR-3148 — 샵바이 주문 상태 변경 푸시 전송 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3148/샵바이-주문-상태-변경-푸시-전송-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | 2025-12-19 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3144 — Avatar 이미지 컬럼 추가 및 아바타 업데이트 API 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3144/avatar-이미지-컬럼-추가-및-아바타-업데이트-api-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | 2025-12-17 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3143 — 회원정보 변경(본인인증)

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3143/회원정보-변경본인인증>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | 2025-12-17 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3139 — 더보기 프로필

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3139/더보기-프로필>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | 2025-12-22 |

### 설명

- [ ] 기본 프로필 추가
  - [ ] 기본 프로필 '군돌이' 초기 세팅 배치 스크립트
  - [ ] 이미지 컬럼 추가
  - [ ] 프로필 업데이트 API 추가
- [ ] 회원정보 변경(본인인증)

---
## GDR-3138 — 로그인 수단 관리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3138/로그인-수단-관리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | 2025-12-17 |

_설명 없음_

---
## GDR-3137 — 이메일 주소 변경

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3137/이메일-주소-변경>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | 2025-12-17 |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3136 — 더보기 설정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3136/더보기-설정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | 2025-12-22 |

_설명 없음_

---
## GDR-3129 — 소셜 계정 연동 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3129/소셜-계정-연동-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-16 |
| 시작 | 2025-12-16 |
| 완료 | 2025-12-17 |

_설명 없음_

---
## GDR-3128 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3128/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-16 |
| 시작 | — |
| 완료 | 2025-12-16 |

_설명 없음_

---
## GDR-3127 — TermGroup enum 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3127/termgroup-enum-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-16 |
| 시작 | 2025-12-16 |
| 완료 | 2025-12-16 |

### 설명

COMMERCE_DETAIL_PAGE

---
## GDR-3126 — 적절하지 않은 예외처리 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3126/적절하지-않은-예외처리-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-16 |
| 시작 | 2025-12-16 |
| 완료 | 2025-12-16 |

_설명 없음_

---
## GDR-3121 — 유저 이용약관 수락 API 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3121/유저-이용약관-수락-api-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-11 |
| 시작 | 2025-12-11 |
| 완료 | 2025-12-12 |

### 설명

upsert 방식으로 동작하도록 수정 및 termId, termHistoryId unique 제약 추가

---
## GDR-3120 — 비밀번호 검증 API

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3120/비밀번호-검증-api>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-11 |
| 시작 | 2025-12-11 |
| 완료 | 2025-12-12 |

### 설명

비밀번호 검증 API

---
## GDR-3119 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3119/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-11 |
| 시작 | — |
| 완료 | 2025-12-11 |

_설명 없음_

---
## GDR-3118 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3118/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-11 |
| 시작 | — |
| 완료 | 2025-12-11 |

_설명 없음_

---
## GDR-3116 — UserIdentityVerification 타입에 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3116/useridentityverification-타입에-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-11 |
| 시작 | 2025-12-11 |
| 완료 | 2025-12-11 |

### 설명

민감한 정보(CI) 외 다른 값을 모두 리턴하도록 수정 

---
## GDR-3115 — 약관 그룹 타입 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3115/약관-그룹-타입-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-11 |
| 시작 | 2025-12-11 |
| 완료 | 2025-12-11 |

### 설명

약관 그룹의 타입을 enum이 아닌 string으로 저장 및 요청 시 유효성 검증을 진행하도록 수정

---
## GDR-3114 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3114/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | — |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3113 — 회원가입, 로그인 로직에 signupComplete 및 onboardingVersion 임의 삽입 로직 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3113/회원가입-로그인-로직에-signupcomplete-및-onboardingversion-임의-삽입-로직-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | 2025-12-09 |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3112 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3112/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | — |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3111 — 회원가입 도중에 취소한 유저의 모든 데이터 hard delete API 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3111/회원가입-도중에-취소한-유저의-모든-데이터-hard-delete-api-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | 2025-12-09 |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3110 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3110/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | — |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3109 — 유저 타입에 국적 / 언어 관련 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3109/유저-타입에-국적-언어-관련-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | 2025-12-09 |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3108 — 컬럼 및 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3108/컬럼-및-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | 2025-12-09 |
| 완료 | 2025-12-09 |

_설명 없음_

---
## GDR-3107 — 유저의 공지사항 조회 여부 및 온보딩 완료 여부 체크를 위한 작업

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3107/유저의-공지사항-조회-여부-및-온보딩-완료-여부-체크를-위한-작업>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-09 |
| 시작 | 2025-12-09 |
| 완료 | 2025-12-10 |

### 설명

1. 컬럼 및 필드 추가
   1. onboardingVersion
      1. 1 기존유저
      2. 2 신규유저
   2. signupComplete
      1. true 기존유저
      2. false 신규유저
2. 마이그레이션 스크립트
   1. defaut를 true, 1로 해서 서버가 배포되며 마이그레이션
      1. 신규 서버 배포 이전 가입자들은 프리즈마 마이그레이션에 의해 default 값에 의해 기존 유저로 선별
   2. 회원가입 로직은 false 값과 2를 집어 넣게 해서 배포 이후의 신규 유저들을 자연스럽게 거르기
      1. 신규 서버가 배포됐을 때 회원가입 로직에 의해 자연스럽게 신규 유저로 선별
   3. 이후 다음 배포에서 default 수정 혹은 삭제
3. 유저의 공지사항 조회 및 온보딩 완료 여부 업데이트 기능
4. 회원가입 중단 시 모든 데이터 삭제 기능

---
## GDR-3105 — 본인인증 검증 및 payload 저장

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3105/본인인증-검증-및-payload-저장>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-07 |
| 시작 | 2025-12-08 |
| 완료 | 2025-12-08 |

_설명 없음_

---
## GDR-3104 — 약관 동의

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3104/약관-동의>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-07 |
| 시작 | 2025-12-08 |
| 완료 | 2025-12-08 |

_설명 없음_

---
## GDR-3103 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3103/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-07 |
| 시작 | — |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3102 — 패스워드 설정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3102/패스워드-설정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-07 |
| 시작 | 2025-12-07 |
| 완료 | 2025-12-08 |

_설명 없음_

---
## GDR-3101 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3101/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-05 |
| 시작 | — |
| 완료 | 2025-12-10 |

_설명 없음_

---
## GDR-3100 — 기존 socialAccount 참조 로직 primaryAccount를 참조하도록 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3100/기존-socialaccount-참조-로직-primaryaccount를-참조하도록-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-05 |
| 시작 | 2025-12-05 |
| 완료 | 2025-12-08 |

### 설명

기존 socialAccount 참조 로직 primaryAccount를 참조하도록 수정

---
## GDR-3099 — 신규 로그인 / 회원가입 로직 기획에 맞게 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3099/신규-로그인-회원가입-로직-기획에-맞게-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-05 |
| 시작 | 2025-12-05 |
| 완료 | 2025-12-08 |

### 설명

비밀번호 설정, 본인인증, 국가 선택, 약관 동의를 각각의 API로 분리

---
## GDR-3097 — loginV2 재구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3097/loginv2-재구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-05 |
| 시작 | 2025-12-05 |
| 완료 | 2025-12-08 |

### 설명

삭제한 loginV2 Mutation을 부활 및 primaryAccount 마이그레이션 로직 추가

---
## GDR-3096 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3096/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-12-05 |
| 시작 | — |
| 완료 | 2025-12-05 |

_설명 없음_

---
## GDR-3093 — 이용약관 노션 프로세서에서 관리하도록 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3093/이용약관-노션-프로세서에서-관리하도록-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-01 |
| 시작 | 2025-12-01 |
| 완료 | 2025-12-08 |

### 설명

이용약관 노션 프로세서에서 관리하도록 수정

---
## GDR-3087 — loginV3 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3087/loginv3-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-25 |
| 시작 | 2025-11-25 |
| 완료 | 2025-12-02 |

### 설명

로그인 시 기존 유저 PrimaryAccount에 로우 생성

---
## GDR-3082 — 레거시 휴가 테이블 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3082/레거시-휴가-테이블-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-24 |
| 시작 | 2025-11-24 |
| 완료 | 2025-11-25 |

_설명 없음_

---
## GDR-3081 — 기존 유저 레거시 컬럼 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3081/기존-유저-레거시-컬럼-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-20 |
| 시작 | 2025-11-20 |
| 완료 | 2025-11-25 |

### 설명

기존 유저 레거시 컬럼 제거 및 리팩터링

---
## GDR-3077 — 유저 도메인 관련 로직 테이블 파티셔닝 적용한 로직으로 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3077/유저-도메인-관련-로직-테이블-파티셔닝-적용한-로직으로-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-18 |
| 시작 | 2025-11-18 |
| 완료 | 2025-11-21 |

### 설명

1. 프론트와 통신하는 GraphQL Type(DTO)는 변경되면 안됨
2. 기존 User 테이블의 컬럼을 참조하는 로직들을 분석해서, 신규 테이블의 컬럼을 참조하게 해야함 (e.g., "User"."userName" -> "Avatar"."nickname")
3. 기존 컬럼 참조를 로직을 모두 수정하고 컬럼 제거 마이그레이션을 DB에 반영

---
## GDR-3075 — 사용되지 않는 코드 정리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3075/사용되지-않는-코드-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-17 |
| 시작 | 2025-11-17 |
| 완료 | 2025-11-18 |

_설명 없음_

---
## GDR-3074 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3074/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-14 |
| 시작 | — |
| 완료 | 2025-11-19 |

_설명 없음_

---
## GDR-3073 — 백엔드 RequestBody의 최대 허용 용량을 50mb로 확장

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3073/백엔드-requestbody의-최대-허용-용량을-50mb로-확장>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-14 |
| 시작 | 2025-11-14 |
| 완료 | 2025-11-14 |

### 설명

백엔드 RequestBody의 최대 허용 용량을 50mb로 확장

---
## GDR-3072 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3072/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-13 |
| 시작 | — |
| 완료 | 2025-11-19 |

_설명 없음_

---
## GDR-3071 — createContentHistoryForProcessor API에서 sponsorNames에 대한 유효성 검증 로직 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3071/createcontenthistoryforprocessor-api에서-sponsornames에-대한-유효성-검증-로직-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-13 |
| 시작 | 2025-11-13 |
| 완료 | 2025-11-13 |

### 설명

createContentHistoryForProcessor API에서 sponsorNames에 대한 유효성 검증 로직 제거

---
## GDR-3069 — 콘텐츠 히스토리 생성 API NestJS로 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3069/콘텐츠-히스토리-생성-api-nestjs로-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-12 |
| 시작 | 2025-11-12 |
| 완료 | 2025-11-14 |

### 설명

콘텐츠 히스토리 생성 API NestJS로 마이그레이션

---
## GDR-3067 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3067/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-11 |
| 시작 | — |
| 완료 | 2025-11-12 |

_설명 없음_

---
## GDR-3066 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3066/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-11 |
| 시작 | — |
| 완료 | 2025-11-12 |

_설명 없음_

---
## GDR-3065 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3065/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-11 |
| 시작 | — |
| 완료 | 2025-11-12 |

_설명 없음_

---
## GDR-3062 — 에디터가 작성한 콘텐츠 카테고리를 조회할 수 있는 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3062/에디터가-작성한-콘텐츠-카테고리를-조회할-수-있는-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-10 |
| 시작 | 2025-11-10 |
| 완료 | 2025-11-12 |

### 설명

에디터가 작성한 콘텐츠 카테고리를 조회할 수 있는 필드 추가

---
## GDR-3061 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3061/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-10 |
| 시작 | 2025-11-11 |
| 완료 | 2025-11-11 |

_설명 없음_

---
## GDR-3060 — 에디터, 스폰서 타입에 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3060/에디터-스폰서-타입에-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-10 |
| 시작 | 2025-11-10 |
| 완료 | 2025-11-11 |

### 설명

에디터, 스폰서가 매핑된 콘텐츠의 카운트를 불러오는 필드 추가

---
## GDR-3058 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3058/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-10 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3057 — adminContentHistory 정렬 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3057/admincontenthistory-정렬-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-10 |
| 시작 | 2025-11-10 |
| 완료 | 2025-11-10 |

### 설명

adminContentHistory의 정렬을 createdAt --> date 기준으로 수정

---
## GDR-3056 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3056/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-07 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3055 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3055/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-07 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3054 — 어드민 신고 resolve 처리 로직에 콘텐츠 id 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3054/어드민-신고-resolve-처리-로직에-콘텐츠-id-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-07 |
| 시작 | 2025-11-07 |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3053 — 콘텐츠 리스트 조회 시 에디터, 스폰서 필터링 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3053/콘텐츠-리스트-조회-시-에디터-스폰서-필터링-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-07 |
| 시작 | 2025-11-07 |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3052 — getContentForProcessor API 분리 및 NestJS로 마이그레이션

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3052/getcontentforprocessor-api-분리-및-nestjs로-마이그레이션>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-07 |
| 시작 | 2025-11-07 |
| 완료 | 2025-11-12 |

### 설명

1. getContentForProcessor API를 create, get으로 분리한다
2. NestJS로 마이그레이션한다

---
## GDR-3051 — 콘텐츠 저장 시 원본 body도 저장

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3051/콘텐츠-저장-시-원본-body도-저장>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-07 |
| 시작 | 2025-11-07 |
| 완료 | 2025-11-12 |

### 설명

HTML 태그를 전부 제거한 parsedContent만 저장했으나 원본 값 그대로도 저장할 수 있는 컬럼 추가

---
## GDR-3049 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3049/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3048 — 인기 콘텐츠 스케쥴러 선정 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3048/인기-콘텐츠-스케쥴러-선정-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | 2025-11-06 |
| 완료 | 2025-11-10 |

### 설명

history가 존재하는 Content들만 선정하도록 수정

---
## GDR-3047 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3047/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3046 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3046/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3045 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3045/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | — |
| 완료 | 2025-11-10 |

_설명 없음_

---
## GDR-3044 — 혜택 카테고리 스키마 변경에 맞춰 혜택 카테고리 리스트 조회 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3044/혜택-카테고리-스키마-변경에-맞춰-혜택-카테고리-리스트-조회-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | 2025-11-06 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3043 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3043/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-05 |
| 시작 | — |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3042 — 혜택 카테고리 스키마 변경에 맞춰 어드민 혜택 카테고리 수정 API 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3042/혜택-카테고리-스키마-변경에-맞춰-어드민-혜택-카테고리-수정-api-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-05 |
| 시작 | 2025-11-06 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3041 — 혜택 카테고리 스키마 변경에 맞춰 어드민 혜택 카테고리 생성 API 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3041/혜택-카테고리-스키마-변경에-맞춰-어드민-혜택-카테고리-생성-api-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-05 |
| 시작 | 2025-11-05 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3040 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3040/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-05 |
| 시작 | — |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3038 — 혜택 카테고리 스키마 변경에 맞춰 혜택 리스트 조회 SQL 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3038/혜택-카테고리-스키마-변경에-맞춰-혜택-리스트-조회-sql-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-05 |
| 시작 | 2025-11-06 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3037 — 어드민 혜택 카테고리 리스트 조회 pagination 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3037/어드민-혜택-카테고리-리스트-조회-pagination-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-05 |
| 시작 | 2025-11-05 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-3033 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3033/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-03 |
| 시작 | — |
| 완료 | 2025-11-04 |

_설명 없음_

---
## GDR-3032 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3032/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-03 |
| 시작 | — |
| 완료 | 2025-11-04 |

_설명 없음_

---
## GDR-3031 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3031/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-11-03 |
| 시작 | — |
| 완료 | 2025-11-04 |

_설명 없음_

---
## GDR-3030 — 콘텐츠 댓글 공감순 정렬 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3030/콘텐츠-댓글-공감순-정렬-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-03 |
| 시작 | 2025-11-03 |
| 완료 | 2025-11-04 |

### 설명

* 기존 LikeCount로 정렬하던 로직 --> 좋아요 수 \* 5 + 대댓글 수 \* 1의 score로 정렬
* tie 발생 시 ID DESC 기준 breaking --> ASC 기준으로 breaking

---
## GDR-3029 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3029/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-30 |
| 시작 | — |
| 완료 | 2025-11-02 |

_설명 없음_

---
## GDR-3028 — 콘텐츠 별점 생성 / 수정 Mutation upsert 방식으로 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3028/콘텐츠-별점-생성-수정-mutation-upsert-방식으로-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-30 |
| 시작 | 2025-10-30 |
| 완료 | 2025-10-30 |

_설명 없음_

---
## GDR-3026 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3026/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-30 |
| 시작 | — |
| 완료 | 2025-11-02 |

_설명 없음_

---
## GDR-3025 — 어드민 혜택 카테고리 삭제 API 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3025/어드민-혜택-카테고리-삭제-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | 2025-11-03 |
| 완료 | 2025-11-04 |

_설명 없음_

---
## GDR-3024 — 어드민 혜택 카테고리 상세 조회 API 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3024/어드민-혜택-카테고리-상세-조회-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | 2025-11-03 |
| 완료 | 2025-11-04 |

_설명 없음_

---
## GDR-3023 — 어드민 혜택 카테고리 리스트 조회 API 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3023/어드민-혜택-카테고리-리스트-조회-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | 2025-10-30 |
| 완료 | 2025-10-31 |

_설명 없음_

---
## GDR-3022 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3022/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | — |
| 완료 | 2025-10-30 |

_설명 없음_

---
## GDR-3021 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3021/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | 2025-10-29 |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-3020 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3020/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | — |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-3019 — 콘텐츠 리스트 조회 시 input에 인기 콘텐츠 필터링 여부 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3019/콘텐츠-리스트-조회-시-input에-인기-콘텐츠-필터링-여부-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | 2025-10-29 |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-3018 — 북마크 콘텐츠 리스트 조회 커서 값 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3018/북마크-콘텐츠-리스트-조회-커서-값-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-29 |
| 시작 | 2025-10-29 |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-3017 — 콘텐츠 리액션 테이블 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3017/콘텐츠-리액션-테이블-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-28 |
| 시작 | 2025-10-28 |
| 완료 | 2025-10-29 |

### 설명

콘텐츠 리액션 테이블 제거

---
## GDR-3016 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3016/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-28 |
| 시작 | — |
| 완료 | 2025-10-30 |

_설명 없음_

---
## GDR-3015 — 인기 콘텐츠 선정 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3015/인기-콘텐츠-선정-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-28 |
| 시작 | 2025-10-28 |
| 완료 | 2025-10-29 |

### 설명

* 조회수
  * log10(28일 내 혜택 상세화면 진입 수 + 1)
* 별점
  * 5점: +2
  * 4점: +1
  * 3점: 0
  * 2점: -1
  * 1점: -2
* 추천 점수
  * 별점 합산{(5점평가수 \* 2) + (4점평가수 \* 1) + (3점 평가수 \* 1) + (2점 평가수 \* 1) + (1점 평가수 \* 2)} + (조회수 \* 1.5)

---
## GDR-3013 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3013/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-28 |
| 시작 | — |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-3012 — 어드민 혜택 카테고리 수정 API 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3012/어드민-혜택-카테고리-수정-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-27 |
| 시작 | 2025-10-30 |
| 완료 | 2025-10-30 |

_설명 없음_

---
## GDR-3011 — 어드민 혜택 카테고리 생성 APi 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3011/어드민-혜택-카테고리-생성-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-27 |
| 시작 | 2025-10-30 |
| 완료 | 2025-10-30 |

_설명 없음_

---
## GDR-3010 — 노션 프로세서에서 호출 가능한 혜택 수정 API 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3010/노션-프로세서에서-호출-가능한-혜택-수정-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-27 |
| 시작 | 2025-10-29 |
| 완료 | 2025-10-30 |

_설명 없음_

---
## GDR-3009 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3009/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-24 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2997 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2997/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-23 |
| 시작 | — |
| 완료 | 2025-10-23 |

_설명 없음_

---
## GDR-2996 — 콘텐츠 필드 타입 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2996/콘텐츠-필드-타입-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-23 |
| 시작 | 2025-10-23 |
| 완료 | 2025-10-23 |

### 설명

sponsors, precautions nonNull로 수정

---
## GDR-2995 — 노션 프로세서에서 호출 가능한 혜택 생성 API 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2995/노션-프로세서에서-호출-가능한-혜택-생성-api-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-23 |
| 시작 | 2025-10-28 |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-2994 — 혜택 정렬 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2994/혜택-정렬-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-23 |
| 시작 | 2025-10-24 |
| 완료 | 2025-10-27 |

### 설명

현재 정렬 로직을 받는(detailPage가 존재하는) 혜택을 먼저 불러오고 기존 정렬 로직(clickCount를 통한 정렬)

---
## GDR-2993 — 혜택 기능구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2993/혜택-기능구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-23 |
| 시작 | 2025-10-23 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-2989 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2989/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | — |
| 완료 | 2025-10-29 |

_설명 없음_

---
## GDR-2988 — createUserSoldierSynchronization

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2988/createusersoldiersynchronization>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | 2025-10-22 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-2985 — 콘텐츠 댓글 카운트 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2985/콘텐츠-댓글-카운트-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | 2025-10-22 |
| 완료 | 2025-10-22 |

### 설명

콘텐츠 댓글 카운트 로더에서 삭제되지 않은 부모 댓글 + 그 안의 대댓글만 카운팅하도록 수정

---
## GDR-2984 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2984/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | — |
| 완료 | 2025-10-22 |

_설명 없음_

---
## GDR-2983 — 콘텐츠 댓글 상세 조회 Query 동작 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2983/콘텐츠-댓글-상세-조회-query-동작-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | 2025-10-22 |
| 완료 | 2025-10-22 |

### 설명

삭제된 댓글에 접근할 수 있는 케이스가 존재하기 때문에 콘텐츠 댓글 상세 조회 Query에서 삭제된 댓글도 조회

---
## GDR-2978 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2978/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2976 — getUserSoldierSynchorinzationConnection

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2976/getusersoldiersynchorinzationconnection>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-21 |
| 시작 | 2025-10-22 |
| 완료 | 2025-11-06 |

_설명 없음_

---
## GDR-2975 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2975/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-21 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2974 — ValidationExceptionFilter 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2974/validationexceptionfilter-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-21 |
| 시작 | 2025-10-21 |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2973 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2973/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-21 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2972 — getUserSoldierSynchronizationConnectionList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2972/getusersoldiersynchronizationconnectionlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-18 |
| 시작 | 2025-10-20 |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2971 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2971/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-18 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2970 — updateUserSoldierSynchronizationConnection

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2970/updateusersoldiersynchronizationconnection>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-17 |
| 시작 | 2025-10-18 |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2969 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2969/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-17 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2968 — deleteUserSoldierSynchronizationConnection

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2968/deleteusersoldiersynchronizationconnection>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-17 |
| 시작 | 2025-10-17 |
| 완료 | 2025-10-27 |

_설명 없음_

---
## GDR-2967 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2967/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-17 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2966 — createUserSoldierSynchronizationConnection

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2966/createusersoldiersynchronizationconnection>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-17 |
| 시작 | 2025-10-17 |
| 완료 | 2025-10-27 |

_설명 없음_

---
## GDR-2965 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2965/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | — |
| 완료 | 2025-10-22 |

_설명 없음_

---
## GDR-2964 — 콘텐츠 parsedContent 컬럼 NonNullable하게 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2964/콘텐츠-parsedcontent-컬럼-nonnullable하게-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | 2025-10-16 |
| 완료 | 2025-10-21 |

_설명 없음_

---
## GDR-2963 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2963/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2962 — Query, Mutation 이관

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2962/query-mutation-이관>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | 2025-10-21 |
| 완료 | 2025-10-28 |

### 설명

- [X] createUserSoldierSynchronizationConnection
- [X] deleteUserSoldierSynchronizationConnection
- [X] updateUserSoldierSynchronizationConnection
- [X] getUserSoldierSynchronizationConnectionList

---
## GDR-2961 — Model, Resolver 생성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2961/model-resolver-생성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | 2025-10-16 |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2960 — User 도메인

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2960/user-도메인>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | — |
| 완료 | 2025-10-28 |

_설명 없음_

---
## GDR-2952 — 연동기능 API NestJS 방식으로 재설계

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2952/연동기능-api-nestjs-방식으로-재설계>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-13 |
| 시작 | 2025-11-06 |
| 완료 | 2025-11-14 |

### 설명

이전에 개발해두었던 연동 기능을 NestJS 방식으로 재설계

---
## GDR-2951 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2951/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-09 |
| 시작 | — |
| 완료 | 2025-10-14 |

_설명 없음_

---
## GDR-2950 — changePaginationBaseOnContentReReplyApis

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2950/changepaginationbaseoncontentrereplyapis>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-06 |
| 시작 | 2025-10-09 |
| 완료 | 2025-10-13 |

_설명 없음_

---
## GDR-2949 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2949/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-06 |
| 시작 | — |
| 완료 | 2025-10-14 |

_설명 없음_

---
## GDR-2948 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2948/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-02 |
| 시작 | — |
| 완료 | 2025-10-14 |

_설명 없음_

---
## GDR-2947 — modifyGetContentListTest

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2947/modifygetcontentlisttest>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-02 |
| 시작 | 2025-10-02 |
| 완료 | 2025-10-13 |

_설명 없음_

---
## GDR-2946 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2946/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-02 |
| 시작 | — |
| 완료 | 2025-10-14 |

_설명 없음_

---
## GDR-2944 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2944/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-02 |
| 시작 | — |
| 완료 | 2025-10-14 |

_설명 없음_

---
## GDR-2943 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2943/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-10-01 |
| 시작 | — |
| 완료 | 2025-10-01 |

_설명 없음_

---
## GDR-2942 — modifyGetContentListSortLogicAndField

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2942/modifygetcontentlistsortlogicandfield>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-01 |
| 시작 | 2025-10-02 |
| 완료 | 2025-10-02 |

_설명 없음_

---
## GDR-2941 — modifySponsorEditorFields

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2941/modifysponsoreditorfields>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-01 |
| 시작 | 2025-10-01 |
| 완료 | 2025-10-01 |

_설명 없음_

---
## GDR-2940 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2940/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-30 |
| 시작 | — |
| 완료 | 2025-11-02 |

_설명 없음_

---
## GDR-2939 — changePaginationBaseOnContentReplyApis

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2939/changepaginationbaseoncontentreplyapis>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-30 |
| 시작 | 2025-10-06 |
| 완료 | 2025-10-13 |

_설명 없음_

---
## GDR-2929 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2929/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-30 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2928 — addContentStat

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2928/addcontentstat>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-30 |
| 시작 | — |
| 완료 | 2025-10-13 |

_설명 없음_

---
## GDR-2927 — modifyContentIdFormat

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2927/modifycontentidformat>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-30 |
| 시작 | 2025-09-30 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2922 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2922/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2921 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2921/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2920 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2920/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2919 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2919/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2918 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2918/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2917 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2917/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2916 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2916/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | — |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2915 — changePaginationBaseOnContentApis

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2915/changepaginationbaseoncontentapis>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | 2025-09-30 |
| 완료 | 2025-10-01 |

_설명 없음_

---
## GDR-2913 — memberContent

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2913/membercontent>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-29 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2912 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2912/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | — |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2911 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2911/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | — |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2910 — modifyAdminUpdateContentCategoryLogic

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2910/modifyadminupdatecontentcategorylogic>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2909 — adminSponsorDelete

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2909/adminsponsordelete>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2908 — adminSponsorUpdate

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2908/adminsponsorupdate>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2907 — adminSponsor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2907/adminsponsor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2906 — getSponsor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2906/getsponsor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2905 — adminEditorDelete

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2905/admineditordelete>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2904 — adminEditorUpdate

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2904/admineditorupdate>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-29 |
| 완료 | 2025-09-30 |

_설명 없음_

---
## GDR-2903 — adminEditor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2903/admineditor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-26 |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2902 — getEditor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2902/geteditor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-26 |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2901 — modifyContentSchema

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2901/modifycontentschema>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-26 |
| 시작 | 2025-09-26 |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2899 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2899/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-22 |
| 시작 | 2025-09-23 |
| 완료 | 2025-09-29 |

_설명 없음_

---
## GDR-2898 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2898/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-22 |
| 시작 | — |
| 완료 | 2025-09-23 |

_설명 없음_

---
## GDR-2897 — contentHistory description 필드 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2897/contenthistory-description-필드-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-22 |
| 시작 | 2025-09-22 |
| 완료 | 2025-09-24 |

_설명 없음_

---
## GDR-2896 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2896/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-22 |
| 시작 | — |
| 완료 | 2025-09-22 |

_설명 없음_

---
## GDR-2894 — getBookmarkedContentList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2894/getbookmarkedcontentlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-19 |
| 시작 | 2025-09-22 |
| 완료 | 2025-09-22 |

_설명 없음_

---
## GDR-2893 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2893/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-19 |
| 시작 | — |
| 완료 | 2025-09-22 |

_설명 없음_

---
## GDR-2886 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2886/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | — |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2885 — adminContentList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2885/admincontentlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | 2025-09-19 |
| 완료 | 2025-09-22 |

_설명 없음_

---
## GDR-2884 — adminContent

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2884/admincontent>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | 2025-09-18 |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2883 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2883/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | — |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2882 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2882/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | — |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2881 — scheduleHotContent

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2881/schedulehotcontent>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | 2025-09-22 |
| 완료 | 2025-10-12 |

_설명 없음_

---
## GDR-2880 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2880/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | — |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2879 — addContentReplyLogicInGetReportList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2879/addcontentreplylogicingetreportlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | 2025-09-18 |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2878 — addContentReplyLogicInCreateReport

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2878/addcontentreplylogicincreatereport>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | 2025-09-18 |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2877 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2877/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-18 |
| 시작 | — |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2875 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2875/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | — |
| 완료 | 2025-09-17 |

_설명 없음_

---
## GDR-2874 — 하위호환 깨지는 Soldier Mutations 버저닝

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2874/하위호환-깨지는-soldier-mutations-버저닝>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | 2025-09-17 |
| 완료 | 2025-09-17 |

_설명 없음_

---
## GDR-2873 — dislikeContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2873/dislikecontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | 2025-09-18 |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2872 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2872/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | — |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2869 — likeContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2869/likecontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | 2025-09-17 |
| 완료 | 2025-09-18 |

_설명 없음_

---
## GDR-2868 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2868/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | 2025-09-17 |
| 완료 | 2025-09-17 |

_설명 없음_

---
## GDR-2867 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2867/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-16 |
| 시작 | — |
| 완료 | 2025-09-16 |

_설명 없음_

---
## GDR-2866 — SoldierV1 테이블 제거 및 관련 로직 삭제

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2866/soldierv1-테이블-제거-및-관련-로직-삭제>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-16 |
| 시작 | 2025-09-16 |
| 완료 | 2025-09-16 |

### 설명

앱 강제 업데이트를 함에 따라 레거시 제거

---
## GDR-2862 — adminDeleteContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2862/admindeletecontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-15 |
| 시작 | 2025-09-17 |
| 완료 | 2025-09-17 |

_설명 없음_

---
## GDR-2861 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2861/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-15 |
| 시작 | — |
| 완료 | 2025-09-16 |

_설명 없음_

---
## GDR-2860 — deleteSoldierList 응답 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2860/deletesoldierlist-응답-필드-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-12 |
| 시작 | 2025-09-12 |
| 완료 | 2025-09-15 |

### 설명

[요청](<https://www.notion.so/holykiwi/Mutation-26bbe6455d9380d688eaeb4bdb874c7e?source=copy_link>)에 따라 deleteSoldierList에 User 필드를 추가

---
## GDR-2859 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2859/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-12 |
| 시작 | — |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2858 — createSoldier, updateToRepresentativeSoldier, updateSoldierOrder Mutation 응답 필드 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2858/createsoldier-updatetorepresentativesoldier-updatesoldierorder>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-12 |
| 시작 | 2025-09-12 |
| 완료 | 2025-09-12 |

### 설명

[요청](<https://www.notion.so/holykiwi/Mutation-26bbe6455d9380d688eaeb4bdb874c7e?source=copy_link>)에 따라 createSoldier, updateToRepresentativeSoldier, updateSoldierOrder에 User 필드를 추가

---
## GDR-2857 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2857/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-11 |
| 시작 | — |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2856 — adminContentReplyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2856/admincontentreplylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-11 |
| 시작 | 2025-09-15 |
| 완료 | 2025-09-16 |

_설명 없음_

---
## GDR-2855 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2855/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-11 |
| 시작 | — |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2854 — adminContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2854/admincontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-11 |
| 시작 | 2025-09-11 |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2852 — recommendedContent

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2852/recommendedcontent>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-11 |
| 시작 | 2025-09-11 |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2851 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2851/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-11 |
| 시작 | — |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2833 — getHotContentList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2833/gethotcontentlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-10 |
| 시작 | 2025-09-11 |
| 완료 | 2025-09-12 |

_설명 없음_

---
## GDR-2832 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2832/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-10 |
| 시작 | — |
| 완료 | 2025-09-11 |

_설명 없음_

---
## GDR-2831 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2831/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-10 |
| 시작 | — |
| 완료 | 2025-09-11 |

_설명 없음_

---
## GDR-2830 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2830/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-10 |
| 시작 | — |
| 완료 | 2025-09-11 |

_설명 없음_

---
## GDR-2829 — deleteBookmark

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2829/deletebookmark>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-10 |
| 시작 | 2025-09-10 |
| 완료 | 2025-09-11 |

_설명 없음_

---
## GDR-2828 — createBookmark

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2828/createbookmark>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-10 |
| 시작 | 2025-09-10 |
| 완료 | 2025-09-11 |

_설명 없음_

---
## GDR-2824 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2824/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | — |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2820 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2820/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | — |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2819 — adminSponsorList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2819/adminsponsorlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | 2025-09-09 |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2818 — adminEditorList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2818/admineditorlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | 2025-09-09 |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2817 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2817/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | — |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2816 — adminContentCategoryList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2816/admincontentcategorylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | 2025-09-09 |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2815 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2815/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | — |
| 완료 | 2025-09-10 |

_설명 없음_

---
## GDR-2814 — modifyContentCategorySchema

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2814/modifycontentcategoryschema>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-09 |
| 시작 | 2025-09-09 |
| 완료 | 2025-09-10 |

### 설명

콘텐츠 카테고리에 Status를 추가

---
## GDR-2813 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2813/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | — |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2812 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2812/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | — |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2811 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2811/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | — |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2810 — getEditorList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2810/geteditorlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-08 |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2809 — getContentCategoryList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2809/getcontentcategorylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-08 |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2808 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2808/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | — |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2807 — adminUpdateContentCategory

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2807/adminupdatecontentcategory>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-18 |
| 완료 | 2025-09-19 |

_설명 없음_

---
## GDR-2806 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2806/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | — |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2805 — memberGetContentList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2805/membergetcontentlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-10 |
| 완료 | 2025-09-11 |

_설명 없음_

---
## GDR-2804 — adminCreateEditor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2804/admincreateeditor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-08 |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2803 — adminCreateSponsor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2803/admincreatesponsor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-08 |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2802 — adminCreateContentCategroy

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2802/admincreatecontentcategroy>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-08 |
| 시작 | 2025-09-08 |
| 완료 | 2025-09-09 |

_설명 없음_

---
## GDR-2800 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2800/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-05 |
| 시작 | — |
| 완료 | 2025-09-08 |

_설명 없음_

---
## GDR-2799 — createContentHistory

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2799/createcontenthistory>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-04 |
| 시작 | 2025-09-05 |
| 완료 | 2025-09-08 |

_설명 없음_

---
## GDR-2798 — getContentForProcessor

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2798/getcontentforprocessor>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-04 |
| 시작 | 2025-09-04 |
| 완료 | 2025-09-05 |

_설명 없음_

---
## GDR-2797 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2797/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-04 |
| 시작 | — |
| 완료 | 2025-09-04 |

_설명 없음_

---
## GDR-2796 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2796/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-03 |
| 시작 | — |
| 완료 | 2025-09-04 |

_설명 없음_

---
## GDR-2795 — 휴가, 식단표 도메인 GQL Schema 네이밍 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2795/휴가-식단표-도메인-gql-schema-네이밍-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-03 |
| 시작 | 2025-09-03 |
| 완료 | 2025-09-04 |

### 설명

휴가, 식단표 도메인 GQL Schema 네이밍 수정 및 deprecated 코드 삭제

---
## GDR-2793 — overrideContentSchema

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2793/overridecontentschema>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-02 |
| 시작 | 2025-09-03 |
| 완료 | 2025-09-04 |

_설명 없음_

---
## GDR-2792 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2792/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-02 |
| 시작 | — |
| 완료 | 2025-09-03 |

_설명 없음_

---
## GDR-2790 — getContentReReplyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2790/getcontentrereplylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-02 |
| 시작 | 2025-09-02 |
| 완료 | 2025-09-03 |

_설명 없음_

---
## GDR-2789 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2789/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-02 |
| 시작 | — |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2788 — getContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2788/getcontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | 2025-09-02 |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2787 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2787/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | — |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2786 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2786/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | — |
| 완료 | 2025-09-01 |

_설명 없음_

---
## GDR-2785 — 셀럽 즐겨찾기 추가 시 전역한 셀럽은 카운트하지 않도록 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2785/셀럽-즐겨찾기-추가-시-전역한-셀럽은-카운트하지-않도록-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | 2025-09-01 |
| 완료 | 2025-09-01 |

_설명 없음_

---
## GDR-2784 — getContentReplyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2784/getcontentreplylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | 2025-09-01 |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2783 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2783/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | — |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2782 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2782/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | — |
| 완료 | 2025-09-01 |

_설명 없음_

---
## GDR-2781 — deleteContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2781/deletecontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | 2025-09-01 |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2780 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2780/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-09-01 |
| 시작 | — |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2778 — updateContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2778/updatecontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-28 |
| 시작 | 2025-09-01 |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2777 — createContentReply

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2777/createcontentreply>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | 2025-08-28 |
| 완료 | 2025-09-02 |

_설명 없음_

---
## GDR-2776 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2776/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | — |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2775 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2775/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | — |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2774 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2774/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | — |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2773 — getSearchKeywordList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2773/getsearchkeywordlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | 2025-08-26 |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2772 — updateContentReview

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2772/updatecontentreview>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | 2025-08-26 |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2771 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2771/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-26 |
| 시작 | — |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2770 — createContentReview

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2770/createcontentreview>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-25 |
| 시작 | 2025-08-26 |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2769 — getContent

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2769/getcontent>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-25 |
| 시작 | 2025-08-25 |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2768 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2768/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-25 |
| 시작 | 2025-08-27 |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2765 — getContentList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2765/getcontentlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-21 |
| 시작 | 2025-08-25 |
| 완료 | 2025-08-27 |

_설명 없음_

---
## GDR-2764 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2764/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-21 |
| 시작 | — |
| 완료 | 2025-08-22 |

_설명 없음_

---
## GDR-2761 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2761/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-20 |
| 시작 | — |
| 완료 | 2025-08-20 |

_설명 없음_

---
## GDR-2760 — migrate Mutation에서 구조변경된 휴가, 식단표로 마이그레이션하도록 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2760/migrate-mutation에서-구조변경된-휴가-식단표로-마이그레이션하도록-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-19 |
| 시작 | 2025-08-19 |
| 완료 | 2025-08-20 |

### 설명

migrate Mutation에서 구조변경된 휴가, 식단표로 마이그레이션하도록 수정

---
## GDR-2759 — 기능개발

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2759/기능개발>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-19 |
| 시작 | 2025-08-25 |
| 완료 | 2025-10-13 |

### 설명

- [ ] Mutation
  - [ ] createContent
  - [ ] updateContent
  - [ ] deleteContent
  - [ ] createContentReview
  - [ ] updateContentReview
  - [ ] createContentReply
  - [ ] updateContentReply
  - [ ] deleteContentReply
- [ ] Query
  - [ ] getContent
  - [ ] getContentList
  - [ ] getContentReplyList
  - [ ] getContentReply
  - [ ] getHotContentList
  - [ ] getHotSearchKeywordList
  - [ ] getContentCategoryList
- [ ] Admin Query
  - [ ] adminContentReplyList
  - [ ] adminContent
  - [ ] adminContentList
  - [ ] adminContent
- [ ] Scheduler
  - [ ] hotContent

---
## GDR-2758 — 테이블 생성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2758/테이블-생성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-19 |
| 시작 | 2025-08-21 |
| 완료 | 2025-08-22 |

_설명 없음_

---
## GDR-2757 — 필요한 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2757/필요한-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-18 |
| 시작 | 2025-08-19 |
| 완료 | 2025-08-21 |

### 설명

* 탭바
* 콘텐츠
  * 제목, 본문
  * 썸네일
  * 리액션
    * 유익해요, 아쉬워요
  * 조회수
  * 키워드
    * #입대 예정, #외출
  * 카테고리 (중복 가능 최대 2개)
    * 뉴스
    * 오리지널
    * 꿀팁
    * 군대가이드
    * 곰신
  * 북마크
  * 스폰서
  * 에디터
  * 유의사항
  * 별점 1\~5
    * 수정은 3회까지 가능
* 댓글
  * 좋아요
* 대댓글
  * 좋아요
* 인기 콘텐츠
  * 매주 월요일 00시 업데이트
  * 추천 점수로 상위 3개
    * 유익해요 \* 2 - 아쉬워요 \* 1.5 + log10(28일 내 혜탁 상세화면 진입 수 + 1) \* 1.5
  * 인기 콘텐츠 노출 시 전체 콘텐츠에서 미노출
* 검색
  * 인기 검색
    * 최근 7일 상위 검색 키워드 7개
      * 실시간 성인지?
* 스폰서
* 에디터

---
## GDR-2756 — 필요한 테이블 설계

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2756/필요한-테이블-설계>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-18 |
| 시작 | 2025-08-19 |
| 완료 | 2025-08-21 |

### 설명

```typescript
interface Content {
  id: number;
  editorId: number;
  contentTypeId: number;
  title: string;
  contentUrl: string;
  parsedContent: string | null;
  contentImageUrls: string[];
  precautions: string[];
  thumbnailImageUrl: string | null;
  createdAt: Date;
  updatedAt: Date;
  isPublished: boolean;
  isDeleted: boolean;
}

interface HotContentHistory {
  id: number;
  createdAt: Date;
}

interface ContentHotContentHistoryMap {
  id: number;
  score: number;
  hotContentHistoryId: number;
  contentId: number;
}

interface ContentSearchKeywordCount {
  id: number;
  searchKeyword: string;
  count: number;
  date: Date;
}

interface ContentReview {
  id: number;
  userId: number;
  contentId: number;
  starRating: number;
  starRatingUpdateCount: number;
  isDeleted: boolean;
  createdAt: Date;
  updatedAt: Date;
}

interface ContentStat {
  id: number;
  contentId: number;
  date: Date;
  detailViewCount: number;
}

interface ContentType {
  id: number;
  name: string;
  createdAt: Date;
}

interface ContentReply {
  id: number;
  contentId: number;
  parentContentReplyId: number | null;
  writerId: number;
  contents: string;
  status: ReplyStatus;
}

interface ContentFeedback {
  id: number;
  contentId: number;
  userId: number;
  type: ContentFeedbackType;
  createdAt: Date;
  updatedAt: Date;
}

enum ContentFeedbackType {
  HELPFUL = 'HELPFUL';
  DISAPPOINTING = 'DISAPPOINTING'
}

interface ContentCategory {
  id: number;
  name: string;
  createdAt: Date;
  updatedAt: Date;
}

interface ContentCategoryMap {
  id: number;
  contentId: number;
  contentCategoryId: number;
  createdAt: Date;
  updatedAt: Date;
}

interface Keyword {
  id: number;
  name: string;
  createdAt: Date;
}

interface ContentKeywordMap {
  id: number;
  contentId: number;
  keywordId: number;
}

interface Bookmark {
  id: number;
  userId: number;
  contentId: number;
  createdAt: Date;
}

interface Editor {
  id: number;
  name: string;
  profileImageUrl: string | null;
  createdAt: Date;
  updatedAt: Date;
}

interface Sponsor {
  id: number;
  name: string;
  profileImageUrl: string | null;
  createdAt: Date;
  updatedAt: Date;
}

interface ContentSponsorMap {
  id: number;
  contentId: number;
  sponsorId: number;
  createdAt: Date;
}
```

---
## GDR-2755 — 컨텐츠 기능 개발

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2755/컨텐츠-기능-개발>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | StandUp |
| 생성 | 2025-08-18 |
| 시작 | 2025-09-04 |
| 완료 | 2025-10-13 |

### 설명

컨텐츠 기능을 개발한다.

[FIGMA 링크](<https://www.figma.com/design/DLJRRRbqyOSdlmzEHCAKIM/%EA%B5%B0%EB%8F%8C%EC%9D%B4_%EA%B0%9C%EB%B0%9C-%EB%AC%B8%EC%84%9C?node-id=6611-103386&p=f&t=iJ41WZFIDPjsXVei-0>)

---
## GDR-2754 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2754/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-18 |
| 시작 | — |
| 완료 | 2025-08-20 |

_설명 없음_

---
## GDR-2751 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2751/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-14 |
| 시작 | — |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2750 — 연동군인 설정 업데이트(hidePercentage, isCongratsNotificationOn)

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2750/연동군인-설정-업데이트hidepercentage-iscongratsnotificationon>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-14 |
| 시작 | 2025-08-14 |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2749 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2749/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-14 |
| 시작 | — |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2748 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2748/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-14 |
| 시작 | — |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2747 — 유저 회원탈퇴 시 구조변경 된 휴가, 식단표도 삭제하는 로직 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2747/유저-회원탈퇴-시-구조변경-된-휴가-식단표도-삭제하는-로직-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-14 |
| 시작 | 2025-08-14 |
| 완료 | 2025-08-14 |

### 설명

유저 회원탈퇴 시 구조변경 된 휴가, 식단표도 삭제하는 로직 추가

---
## GDR-2746 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2746/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-14 |
| 시작 | — |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2745 — getSoldier에서 연동군인이면 이미지, 이름 덮어써서 return

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2745/getsoldier에서-연동군인이면-이미지-이름-덮어써서-return>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-13 |
| 시작 | 2025-08-14 |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2744 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2744/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-13 |
| 시작 | — |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2742 — getSoldierList Query에서 연동군인이면 name, profileImage 덮어 씌워서 return

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2742/getsoldierlist-query에서-연동군인이면-name-profileimage-덮어-씌워서-return>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-13 |
| 시작 | 2025-08-13 |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2741 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2741/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-13 |
| 시작 | — |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2740 — userSoldierSynchronization <--> userSoldierSynchronizationConnection 관계를 1:1로 수정 및 맨 처음 연동코드 생성 시의 origin 설정을 저장

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2740/usersoldiersynchronization-usersoldiersynchronizationconnection-관계를>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-13 |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2739 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2739/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | — |
| 완료 | 2025-08-13 |

_설명 없음_

---
## GDR-2734 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2734/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | — |
| 완료 | 2025-08-13 |

_설명 없음_

---
## GDR-2733 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2733/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2732 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2732/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2729 — UserSoldier 설정 변경 시 OWNER 체크하는 로직 삭제

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2729/usersoldier-설정-변경-시-owner-체크하는-로직-삭제>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-14 |
| 완료 | 2025-08-14 |

_설명 없음_

---
## GDR-2728 — 연동 / 해지 시 푸시 알람 전송

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2728/연동-해지-시-푸시-알람-전송>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-18 |
| 완료 | 2025-08-19 |

_설명 없음_

---
## GDR-2727 — 내가 연동한 사람 리스트 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2727/내가-연동한-사람-리스트-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-12 |
| 완료 | 2025-08-13 |

_설명 없음_

---
## GDR-2726 — 나를 연동한 사람 리스트 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2726/나를-연동한-사람-리스트-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-12 |
| 완료 | 2025-08-13 |

_설명 없음_

---
## GDR-2725 — 연동 요청자 측 연동해지기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2725/연동-요청자-측-연동해지기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-12 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2724 — 연동 피요청자 측 연동해지기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2724/연동-피요청자-측-연동해지기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-12 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2723 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2723/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2722 — 연동 요청자 측 연동정보 수정기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2722/연동-요청자-측-연동정보-수정기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-12 |
| 시작 | 2025-08-12 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2721 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2721/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2714 — 연동 피요청자 측 연동정보 수정기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2714/연동-피요청자-측-연동정보-수정기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2713 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2713/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2707 — 연동군인 휴가 리스트 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2707/연동군인-휴가-리스트-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2705 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2705/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2704 — 연동군인 휴가 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2704/연동군인-휴가-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2703 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2703/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | — |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2701 — 연동군인 휴가 스케쥴 리스트 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2701/연동군인-휴가-스케쥴-리스트-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-11 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2700 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2700/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-11 |

_설명 없음_

---
## GDR-2699 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2699/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-11 |

_설명 없음_

---
## GDR-2698 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2698/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-11 |

_설명 없음_

---
## GDR-2697 — 연동군인 알러지 리스트 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2697/연동군인-알러지-리스트-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-06 |
| 완료 | 2025-08-11 |

_설명 없음_

---
## GDR-2696 — 연동군인 맛있는 메뉴 키워드 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2696/연동군인-맛있는-메뉴-키워드-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-06 |
| 완료 | 2025-08-11 |

_설명 없음_

---
## GDR-2694 — 연동군인 휴가 스케쥴 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2694/연동군인-휴가-스케쥴-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-06 |
| 완료 | 2025-08-12 |

_설명 없음_

---
## GDR-2693 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2693/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | 2025-08-11 |
| 완료 | 2025-08-11 |

_설명 없음_

---
## GDR-2692 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2692/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-08-06 |
| 시작 | — |
| 완료 | 2025-08-06 |

_설명 없음_

---
## GDR-2691 — getBenefitListV2 정렬 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2691/getbenefitlistv2-정렬-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-05 |
| 시작 | 2025-08-05 |
| 완료 | 2025-08-06 |

### 설명

기존

* 전체칸
  * input으로 들어온 기준에 맞춰 정렬
* 혜택칸
  * perPage 단위로 랜덤으로 불러오고 input으로 들어온 기준에 맞춰 정렬

변경

* 전체칸
  * input으로 들어온 기준에 맞춰 정렬
* 혜택칸
  * 완전 랜덤

---
## GDR-2690 — 연동군인 식단표 조회

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2690/연동군인-식단표-조회>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-05 |
| 시작 | 2025-08-06 |
| 완료 | 2025-08-11 |

### 설명

기존 식단표 조회 방법

* 필요한 작업
  * 기존 식단표를 가져오는 방법인 foodMenusByUnit의 input에서 연동군인의 id를 추가한 Query를 만든다
  * 식단표 공유 안하는 설정이면 error

---
## GDR-2688 — 연동코드로 연동기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2688/연동코드로-연동기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-04 |
| 시작 | 2025-08-05 |
| 완료 | 2025-08-06 |

### 설명

* 필요한 기능
  * 연동 시 프로필 이름을 입력하지 않으면 연동코드 생성자 측에서 지정한 이름으로 설정
  * 이름을 입력하면 입력한 이름으로 프로필 이름 생성
  * 한 명의 유저가 같은 Soldier에 대한 여러 번의 연동은 연동해지 전까지 불가능함

---
## GDR-2686 — 연동코드 생성기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2686/연동코드-생성기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-04 |
| 시작 | 2025-08-04 |
| 완료 | 2025-08-04 |

### 설명

* 필요한 작업
  * 연동관련 스키마 정의
    * 연동코드
    * 연동 코드로 생성되는 여러 개의 연동군인 설정
    * 연동 요청 측 커넥션 테이블
    * 연동군인임을 나타내기 위한 UserSoldier type 추가
  * 연동코드 생성기능
    * 유효기간 24시간
    * D-day, 식단표 공개 여부 등 연동 설정과 함께 생성

---
## GDR-2682 — 기존과 달라진 점 반영해서 기존 작업된 연동기능들 수정 및 기능추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2682/기존과-달라진-점-반영해서-기존-작업된-연동기능들-수정-및-기능추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-08-01 |
| 시작 | 2025-08-11 |
| 완료 | 2025-11-06 |

### 설명

* 필요한 작업
  - [X] 연동관련 스키마 정의
  - [X] 연동코드 생성기능
  - [X] 연동코드로 연동기능
  - [X] 연동 요청자 측 연동해제기능
  - [X] 연동 피요청자 측 연동해제기능
  - [X] 연동 요청자 측 연동정보 수정기능
  - [X] 연동 피요청자 측 연동정보 수정기능
  - [X] 나를 연동한 사람 조회
  - [X] 내가 연동한 사람 조회
  - [X] 연동 / 해지 시 푸시 알람 전송
  - [X] getSoldierList에서 연동군인이면 이미지, 이름 덮어써서 return
  - [X] getSoldier에서 연동군인이면 이미지, 이름 덮어써서 return
  - [X] UserSoldier 설정 변경 시 OWNER 체크하는 로직 삭제
  - [X] 연동군인 식단표 조회
    - [X] FoodMenuList
    - [X] DeliciousMenuKeywordList
    - [X] AllergyList
  - [X] 연동군인 휴가 스케쥴 조회
    - [X] getUserVacation
    - [X] getUserVacationList
    - [X] getUserSchedule
    - [X] getUserScheduleList
  - [X] userSoldierSynchronization <--> userSoldierSynchronizationConnection 관계를 1:1로 수정
  - [X] 맨 처음 연동코드 생성 시의 origin 설정을 저장
  - [X] 연동군인 설정 업데이트(isCongratsNotificationOn)

---
## GDR-2671 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2671/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-30 |
| 시작 | — |
| 완료 | 2025-08-01 |

_설명 없음_

---
## GDR-2638 — Food, Vacation 도메인 사후처리 migration

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2638/food-vacation-도메인-사후처리-migration>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | 2025-09-04 |

_설명 없음_

---
## GDR-2637 — Food, Vacation 도메인 migration

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2637/food-vacation-도메인-migration>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | 2025-09-04 |

_설명 없음_

---
## GDR-2636 — 대표군인 변경기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2636/대표군인-변경기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | StandUp |
| 생성 | 2025-07-29 |
| 시작 | 2025-07-30 |
| 완료 | 2025-08-01 |

_설명 없음_

---
## GDR-2635 — 유저의 기존 군인 생성 여부 컬럼 migration

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2635/유저의-기존-군인-생성-여부-컬럼-migration>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | 2025-09-04 |

_설명 없음_

---
## GDR-2627 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2627/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-28 |
| 시작 | — |
| 완료 | 2025-07-28 |

_설명 없음_

---
## GDR-2621 — 병사, 부사관, 장교 타입이 아닌 유저의 경우 대표군인 삭제가능 로직 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2621/병사-부사관-장교-타입이-아닌-유저의-경우-대표군인-삭제가능-로직-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-28 |
| 시작 | 2025-07-28 |
| 완료 | 2025-07-28 |

_설명 없음_

---
## GDR-2620 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2620/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-28 |
| 시작 | — |
| 완료 | 2025-07-28 |

_설명 없음_

---
## GDR-2619 — deprecate된 코드 삭제

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2619/deprecate된-코드-삭제>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-28 |
| 시작 | 2025-07-28 |
| 완료 | 2025-07-28 |

_설명 없음_

---
## GDR-2603 — 각 기존 휴가, 식단표 데이터 마이그레이션 스크립트 생성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2603/각-기존-휴가-식단표-데이터-마이그레이션-스크립트-생성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | StandUp |
| 생성 | 2025-07-25 |
| 시작 | 2025-07-30 |
| 완료 | 2025-09-04 |

### 설명

* Vacation, VacationSchedule, VacationUsage, DeliciousMenuKeyword, SoldierAllergy, SoldierV2.foodUnitCode 마이그레이션이 필요함
* hasCreatedSoldier 삽입도 필요함
* 마이그레이션 전략
  * 배포 전 Vacation --> VacationSchedule --> VacationUsage --> DeliciousMenuKeyword --> SoldierAllergy 순으로 진행
  * 배포 이후 SoldierV2.foodUnitCode, hasCreatedSoldier 마이그레이션 진행
  * 다시 한 번 마이그레이션이 안 된 데이터를 적용하기 위해 가장 마지막으로 생성된 id값을 cursor로 해서  적용
    Vacation --> VacationSchedule --> VacationUsage --> DeliciousMenuKeyword --> SoldierAllergy 순으로 진행

---
## GDR-2602 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2602/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-25 |
| 시작 | — |
| 완료 | 2025-07-28 |

_설명 없음_

---
## GDR-2601 — hasVacationUsage

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2601/hasvacationusage>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-25 |
| 시작 | 2025-07-25 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2600 — getVacationScheduleList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2600/getvacationschedulelist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-25 |
| 시작 | 2025-07-25 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2599 — getVacationSchedule

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2599/getvacationschedule>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-25 |
| 시작 | 2025-07-25 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2598 — getVacationList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2598/getvacationlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-25 |
| 시작 | 2025-07-25 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2597 — getVacation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2597/getvacation>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-25 |
| 시작 | 2025-07-25 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2595 — 남은 쿼리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2595/남은-쿼리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2594 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2594/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | — |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2593 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2593/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-25 |

_설명 없음_

---
## GDR-2576 — getSoldierAllergyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2576/getsoldierallergylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2573 — getDliciousMenuKeywordList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2573/getdliciousmenukeywordlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2569 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2569/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-25 |

_설명 없음_

---
## GDR-2528 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2528/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-25 |

_설명 없음_

---
## GDR-2513 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2513/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-25 |

_설명 없음_

---
## GDR-2500 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2500/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2493 — updateVacationSchedule

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2493/updatevacationschedule>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2492 — updateVacation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2492/updatevacation>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2491 — deleteVacationSchedule

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2491/deletevacationschedule>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2490 — deleteVacation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2490/deletevacation>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2489 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2489/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-24 |
| 시작 | — |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2447 — createVacationSchedule

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2447/createvacationschedule>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | 2025-07-23 |
| 완료 | 2025-07-29 |

_설명 없음_

---
## GDR-2443 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2443/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | — |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2442 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2442/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | — |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2441 — createVacation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2441/createvacation>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | 2025-07-23 |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2422 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2422/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | — |
| 완료 | 2025-07-23 |

_설명 없음_

---
## GDR-2421 — updateSoldierAllergyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2421/updatesoldierallergylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | 2025-07-23 |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2420 — updateFoodUnitCode

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2420/updatefoodunitcode>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | 2025-07-23 |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2419 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2419/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-23 |
| 시작 | — |
| 완료 | 2025-07-23 |

_설명 없음_

---
## GDR-2413 — deleteDeliciousMenuKeyword

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2413/deletedeliciousmenukeyword>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | 2025-07-22 |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2412 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2412/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | — |
| 완료 | 2025-07-23 |

_설명 없음_

---
## GDR-2380 — createDeliciousMenuKeyword

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2380/createdeliciousmenukeyword>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | 2025-07-22 |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2376 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2376/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | — |
| 완료 | 2025-07-23 |

_설명 없음_

---
## GDR-2368 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2368/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | — |
| 완료 | 2025-07-23 |

_설명 없음_

---
## GDR-2345 — BenefitStat 테이블의 date컬럼을 KST 기준으로 수정, 시간도 포함해서 저장

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2345/benefitstat-테이블의-date컬럼을-kst-기준으로-수정-시간도-포함해서-저장>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | 2025-07-22 |
| 완료 | 2025-07-28 |

### 설명

관련 조회 및 생성 로직도 수정되어야 함

---
## GDR-2344 — createSoldier

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2344/createsoldier>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-22 |
| 시작 | 2025-07-22 |
| 완료 | 2025-07-24 |

_설명 없음_

---
## GDR-2330 — Queries 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2330/queries-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-21 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

### 설명

* Query
  * food
    * getDeliciousMenuKeywordList
    * getSoldierAllergyList
  * vacation
    * getVacation
    * getVacationList
    * getVacationSchedule
    * getVacationScheduleList
    * hasVacationUsage

---
## GDR-2329 — Mutations 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2329/mutations-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-21 |
| 시작 | 2025-07-24 |
| 완료 | 2025-07-29 |

### 설명

* Mutation
  * food
    * createDeliciousMenuKeyword
    * deleteDeliciousMenuKeyword
    * updateFoodUnitCode
    * updateSoldierAllergyList
  * vacation
    * createVacation
    * createVacationSchedule
    * deleteVacation
    * deleteVacationSchedule
    * updateVacation
    * updateVacationSchedule
  * soldier
    * createSoldier 생성 시 user가 최초로 군인을 생성하는지 체크하고 생성된 군종을 기반으로 휴가 생성 및 플래그 값 수정

---
## GDR-2327 — 휴가, 식단표 관련 유저 테이블 생성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2327/휴가-식단표-관련-유저-테이블-생성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-21 |
| 시작 | 2025-07-21 |
| 완료 | 2025-07-21 |

### 설명

기존 Soldier를 기준으로 생성되어 있던 휴가, 식단표 테이블을 User로 마이그레이션하기 위한 테이블을 생성한다.

* UserVacation
* UserSchedule
* UserVacationUsage
* UserDeliciousMenuKeyword
* UserAllergy

---
## GDR-2320 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2320/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-18 |
| 시작 | — |
| 완료 | 2025-07-22 |

_설명 없음_

---
## GDR-2315 — RevenueCat Webhook 기록 로직 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2315/revenuecat-webhook-기록-로직-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-17 |
| 시작 | 2025-07-17 |
| 완료 | 2025-07-21 |

### 설명

* RevenueCat에서 전송된 웹훅의 전체 리스트를 보여주지 않기 때문에 Request, Response body의 metadata를 기록할 수 있는 테이블을 추가한다.
* 해당 테이블에 기록하는 로직 추가

---
## GDR-2299 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2299/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-15 |
| 시작 | — |
| 완료 | 2025-07-17 |

_설명 없음_

---
## GDR-2296 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2296/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-15 |
| 시작 | — |
| 완료 | 2025-07-16 |

_설명 없음_

---
## GDR-2295 — 혜택 도메인 사용되지 않는 field, mutation, query deprecated 처리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2295/혜택-도메인-사용되지-않는-field-mutation-query-deprecated-처리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-15 |
| 시작 | 2025-07-15 |
| 완료 | 2025-07-16 |

_설명 없음_

---
## GDR-2294 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2294/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-15 |
| 시작 | — |
| 완료 | 2025-07-16 |

_설명 없음_

---
## GDR-2293 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2293/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-14 |
| 시작 | — |
| 완료 | 2025-07-17 |

_설명 없음_

---
## GDR-2289 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2289/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-14 |
| 시작 | — |
| 완료 | 2025-07-15 |

_설명 없음_

---
## GDR-2282 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2282/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-11 |
| 시작 | — |
| 완료 | 2025-07-15 |

_설명 없음_

---
## GDR-2279 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2279/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-11 |
| 시작 | — |
| 완료 | 2025-07-15 |

_설명 없음_

---
## GDR-2278 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2278/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-11 |
| 시작 | — |
| 완료 | 2025-07-11 |

_설명 없음_

---
## GDR-2277 — BenefitStat type STICKER --> FOOD_STICKER로 rename

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2277/benefitstat-type-sticker-food-sticker로-rename>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-11 |
| 시작 | 2025-07-11 |
| 완료 | 2025-07-11 |

### 설명

* 추후 캘린더 쪽에 스티커 광고가 들어갈 수도 있어서 구분을 위해 Rename

---
## GDR-2269 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2269/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-10 |
| 시작 | — |
| 완료 | 2025-07-11 |

_설명 없음_

---
## GDR-2268 — Benefit 기획 추가에 따른 수정사항 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2268/benefit-기획-추가에-따른-수정사항-반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-10 |
| 시작 | 2025-07-10 |
| 완료 | 2025-07-11 |

### 설명

* getBenefitSlotList API에서 제휴혜택은 PREMIUM만 노출
* BenefitStat에서 type 추가 및 수정
  * Benefit --> BenefitList
  * BenefitCard
  * Dashboard
* getBenefitListV2 API에서 추천점수 계산 시 BenefitStat의 모든 타입의 점수를 합산해서 계산하도록 수정

---
## GDR-2267 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2267/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-10 |
| 시작 | — |
| 완료 | 2025-07-11 |

_설명 없음_

---
## GDR-2262 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2262/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-10 |
| 시작 | — |
| 완료 | 2025-07-11 |

_설명 없음_

---
## GDR-2261 — RevenueCat Webhook 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2261/revenuecat-webhook-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-10 |
| 시작 | 2025-07-10 |
| 완료 | 2025-07-11 |

### 설명

기존에는 productId를 체크해서 처리했으나 처리되지 못하고 패스하는 케이스가 생겨 entitlement만 체크하고 expiration_at_ms를 기준으로 프리미엄 상태 관리하도록 수정

---
## GDR-2260 — 테스트용 BenefitList 조회 API 구현, getBenefitListV2의 input에 isPublished 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2260/테스트용-benefitlist-조회-api-구현-getbenefitlistv2의-input에-ispublished-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-10 |
| 시작 | 2025-07-10 |
| 완료 | 2025-07-13 |

### 설명

* 앱에서 Benefit이 publish 이전 상태에서 검수를 거치는 과정이 필요함.
  이를 위한 테스트용 API를 새로 개발
* 현재 getBenefitListV2 API의 input schema에서 isPublished 제거

---
## GDR-2254 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2254/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-09 |
| 시작 | 2025-07-14 |
| 완료 | 2025-07-15 |

_설명 없음_

---
## GDR-2251 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2251/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-09 |
| 시작 | 2025-07-10 |
| 완료 | 2025-07-10 |

_설명 없음_

---
## GDR-2250 — Benefit 테이블 컬럼 추가 및 Rename

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2250/benefit-테이블-컬럼-추가-및-rename>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-09 |
| 시작 | 2025-07-09 |
| 완료 | 2025-07-10 |

### 설명

* border: boolean
* thumbnailImageUrl --> logoImageUrl
* logoBackgroundImageUrl: text
* logoBackgroiundImageopacity: Numeric

---
## GDR-2237 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2237/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-07 |
| 시작 | — |
| 완료 | 2025-07-11 |

_설명 없음_

---
## GDR-2235 — getBenefitListV2 API 동작 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2235/getbenefitlistv2-api-동작-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-07 |
| 시작 | 2025-07-07 |
| 완료 | 2025-07-09 |

### 설명

기존에는 Pagination 방식으로 동작했으나 각 페이지를 불러 오면서 계산하는 과정에서 버그가 발생할 확률이 높다고 판단됨.

한 번의 요청에 모든 계산을 마치고 레디스에 캐싱해놓고 꺼내는 방식으로 수정
갱신 주기는 3시간 (UTC 기준 00시 03시 06시 \~\~ 21시)

---
## GDR-2221 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2221/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | — |
| 라벨 | — |
| 생성 | 2025-07-03 |
| 시작 | — |
| 완료 | 2025-07-07 |

_설명 없음_

---
## GDR-2220 — Benefit 테이블 컬럼 추가 / rename

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2220/benefit-테이블-컬럼-추가-rename>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-03 |
| 시작 | 2025-07-03 |
| 완료 | 2025-07-07 |

### 설명

* content --> contentUrl로 rename
* 유의사항 관련 데이터 포맷 정해지면 컬럼 생성 (nullable)

---
## GDR-2219 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2219/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-07-03 |
| 시작 | — |
| 완료 | 2025-07-07 |

_설명 없음_

---
## GDR-2212 — GetBenefitListV2 테스트 코드 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2212/getbenefitlistv2-테스트-코드-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-02 |
| 시작 | 2025-07-02 |
| 완료 | 2025-07-07 |

_설명 없음_

---
## GDR-2189 — 군인 프로필 연동 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2189/군인-프로필-연동-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | StandUp |
| 생성 | 2025-07-01 |
| 시작 | 2025-07-01 |
| 완료 | 2025-08-19 |

### 설명

~~대표군인 연동 기능을 개발한다.~~

~~아래와 같은 사항이 필요함.~~

* ~~대표군인의 설정에서 연동코드 생성 가능~~
  * ~~연동코드의 유효기간은 24시간~~
  * ~~데이터 공유 범위 설정 가능(휴가(휴가 스케쥴), 식단표)~~
    * ~~연동 코드 생성한 사람만 수정 가능~~
  * ~~관계 필요 (연인, 가족, 지인)~~
  * ~~이름 비설정 시 기본 값 군돌이 커뮤니티 닉네임~~
  * ~~피연동자 측 연동 정보 수정 기능(이름, 관계, 정보 공개 범위)~~
* ~~연동코드를 이용해 연동 기능~~
  * ~~연동 요청자 측 연동 정보 수정 기능(퍼센트 숨기기, 이름 수정)~~
* ~~대표군인 삭제 기능 추가~~
* ~~연동 해제 기능~~
* ~~나를 연동 / 내가 연동한 사람 리스트 조회~~
* ~~연동군인 order 기능 추가~~

군인 프로필 연동 기능을 개발한다.

---
## GDR-2187 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2187/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-30 |
| 시작 | — |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2186 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2186/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-30 |
| 시작 | — |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2185 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2185/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-30 |
| 시작 | — |
| 완료 | 2025-06-30 |

_설명 없음_

---
## GDR-2184 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2184/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-30 |
| 시작 | — |
| 완료 | 2025-06-30 |

_설명 없음_

---
## GDR-2171 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2171/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-27 |
| 시작 | — |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2165 — updateSoldierHidePercentage

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2165/updatesoldierhidepercentage>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-30 |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2164 — updateSoldierOrder

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2164/updatesoldierorder>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-30 |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2163 — updateSoldierProfileImageUrl

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2163/updatesoldierprofileimageurl>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-30 |
| 완료 | 2025-06-30 |

_설명 없음_

---
## GDR-2162 — createSoldierFromCelebrity

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2162/createsoldierfromcelebrity>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-30 |
| 완료 | 2025-06-30 |

_설명 없음_

---
## GDR-2161 — deleteSoldierList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2161/deletesoldierlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-30 |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2160 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2160/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | — |
| 완료 | 2025-06-26 |

_설명 없음_

---
## GDR-2159 — getSoldierList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2159/getsoldierlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-26 |
| 완료 | 2025-06-30 |

_설명 없음_

---
## GDR-2158 — Mutation 구조 개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2158/mutation-구조-개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-30 |
| 완료 | 2025-07-01 |

_설명 없음_

---
## GDR-2157 — Query 구조 개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2157/query-구조-개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | — |
| 완료 | 2025-06-30 |

_설명 없음_

---
## GDR-2141 — 레이어드 아키텍처(Soldier)

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2141/레이어드-아키텍처soldier>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-26 |
| 시작 | 2025-06-26 |
| 완료 | 2025-07-01 |

### 설명

추후 군인 연동 기능 도입 이전에 Soldier 도메인 코드를 Layered Architecture로 구조개선한다

---
## GDR-2137 — RevenueCat Webhook 실패 케이스 대안 문서 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2137/revenuecat-webhook-실패-케이스-대안-문서-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-25 |
| 시작 | — |
| 완료 | 2025-06-25 |

_설명 없음_

---
## GDR-2136 — hashedId 및 RevenueCat 내 유저 구독기간 동기화하는 1회성 람다 핸들러 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2136/hashedid-및-revenuecat-내-유저-구독기간-동기화하는-1회성-람다-핸들러-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-25 |
| 시작 | — |
| 완료 | 2025-06-26 |

_설명 없음_

---
## GDR-2134 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2134/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-25 |
| 시작 | — |
| 완료 | 2025-06-25 |

_설명 없음_

---
## GDR-2133 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2133/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-24 |
| 시작 | — |
| 완료 | 2025-06-24 |

_설명 없음_

---
## GDR-2132 — 각 이벤트 타입 별 핸들링해주는 API 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2132/각-이벤트-타입-별-핸들링해주는-api-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-24 |
| 시작 | 2025-06-25 |
| 완료 | 2025-06-25 |

_설명 없음_

---
## GDR-2131 — RevenueCat Webhook에서 사용할 Authorization key env 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2131/revenuecat-webhook에서-사용할-authorization-key-env-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-24 |
| 시작 | — |
| 완료 | 2025-06-24 |

_설명 없음_

---
## GDR-2130 — RevenueCat 웹훅 수신 API

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2130/revenuecat-웹훅-수신-api>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-24 |
| 시작 | — |
| 완료 | 2025-06-25 |

### 설명

* RevenueCat Webhook에서 사용할 Authorization key env 추가
* 각 이벤트 타입 별 핸들링해주는 API 추가

---
## GDR-2129 — premium 구독 기간 관리를 위한 컬럼 / 테이블 생성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2129/premium-구독-기간-관리를-위한-컬럼-테이블-생성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-24 |
| 시작 | — |
| 완료 | 2025-06-25 |

_설명 없음_

---
## GDR-2101 — Revenue Cat 웹훅을 통해 서버에서 프리미엄 관리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2101/revenue-cat-웹훅을-통해-서버에서-프리미엄-관리>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-20 |
| 시작 | 2025-06-20 |
| 완료 | 2025-09-15 |

### 설명

혜택 고도화 기능 작업을 하면서 프리미엄에 대한 여부를 서버에서 관리해야 할 필요가 있는 부분이 생겼습니다.

* 프리미엄일 경우 seePartnerBenefit을 설정할 수 있어야 함

해당 부분을 프리미엄 구독 시 Revenue Cat의 웹훅을 수신해서 premiumExpiredAt 같은 네이밍의 컬럼에 구독 기간을 설정할 예정입니다.

## 작업할 사항

* premium 구독 기간을 관리하기 위한 컬럼 / 테이블 생성
* RevenueCat 웹훅 수신 API

---
## GDR-2100 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2100/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-19 |
| 시작 | — |
| 완료 | 2025-06-20 |

_설명 없음_

---
## GDR-2099 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2099/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-19 |
| 시작 | — |
| 완료 | 2025-06-20 |

_설명 없음_

---
## GDR-2081 — RandomBenefit API

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2081/randombenefit-api>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-16 |
| 시작 | 2025-06-20 |
| 완료 | 2025-06-20 |

### 설명

benefitType을 request input값으로 받아 스티커형 광고 노출할 수 있도록 구현

---
## GDR-2080 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2080/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-16 |
| 시작 | — |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2078 — addBenefitStat

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2078/addbenefitstat>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-16 |
| 시작 | 2025-06-16 |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2077 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2077/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-16 |
| 시작 | — |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2076 — deleteBenefitReaction

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2076/deletebenefitreaction>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-16 |
| 시작 | 2025-06-16 |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2075 — createBenefitReaction

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2075/createbenefitreaction>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-16 |
| 시작 | 2025-06-16 |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2058 — BenefitStat API

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2058/benefitstat-api>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-15 |
| 시작 | 2025-06-16 |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2057 — BenefitReaction API

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2057/benefitreaction-api>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-15 |
| 시작 | 2025-06-15 |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2056 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2056/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-15 |
| 시작 | — |
| 완료 | 2025-06-18 |

_설명 없음_

---
## GDR-2055 — 구좌 조회 API 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2055/구좌-조회-api-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-15 |
| 시작 | 2025-06-15 |
| 완료 | 2025-06-18 |

### 설명

* 구좌 조회 API 추가
  * 일반, 제휴, 랜덤 Benefit 조회 개수를 클라이언트 측에서 보내도록 설계

---
## GDR-2040 — 테스트 코드 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2040/테스트-코드-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-12 |
| 시작 | 2025-06-13 |
| 완료 | 2025-10-02 |

_설명 없음_

---
## GDR-2039 — purchaseProfileProduct

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2039/purchaseprofileproduct>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-12 |
| 시작 | — |
| 완료 | 2025-06-13 |

_설명 없음_

---
## GDR-2033 — Store 도메인 Mutation 구조개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2033/store-도메인-mutation-구조개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-12 |
| 시작 | 2025-06-13 |
| 완료 | 2025-10-02 |

_설명 없음_

---
## GDR-2020 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2020/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-11 |
| 시작 | — |
| 완료 | 2025-06-11 |

_설명 없음_

---
## GDR-2018 — 기존 benefit 도메인 로직 service, repository 구조로 변경

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2018/기존-benefit-도메인-로직-service-repository-구조로-변경>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-11 |
| 시작 | 2025-06-11 |
| 완료 | 2025-06-11 |

### 설명

* v2 기능으로 대체될 benefitList를 제외한 다른 benefit 도메인 query, mutation들을 service, repository 구조로 개선

---
## GDR-2017 — Benefit 조회 v2 API 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2017/benefit-조회-v2-api-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-11 |
| 시작 | 2025-06-18 |
| 완료 | 2025-06-20 |

_설명 없음_

---
## GDR-2016 — prisma 스키마 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2016/prisma-스키마-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-11 |
| 시작 | — |
| 완료 | 2025-06-12 |

_설명 없음_

---
## GDR-2015 — 기획에 필요한 테이블 설계

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2015/기획에-필요한-테이블-설계>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-11 |
| 시작 | — |
| 완료 | 2025-06-12 |

_설명 없음_

---
## GDR-2014 — 혜택 기능 고도화

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2014/혜택-기능-고도화>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-11 |
| 시작 | 2025-06-11 |
| 완료 | 2025-06-20 |

### 설명

[피그마 링크](<https://www.figma.com/design/DLJRRRbqyOSdlmzEHCAKIM/%EA%B5%B0%EB%8F%8C%EC%9D%B4_%EA%B0%9C%EB%B0%9C-%EB%AC%B8%EC%84%9C?node-id=5962-79429&p=f&t=IHbT8jNicpxX7D4f-0>)

* 군돌이 추천 구좌 3개 불러오는 기능 구현
  * 추천 점수 없이 혜택 / 광고 중 랜덤으로 1개
* 혜택 상세 조회 구현
  * 상세 조회 시 조회수 증가
* 필터 구현
  * 디폴트 추천순
  * 추천순
  * 최신순
  * 마감순 (혜택 종료일이 가까워진 순서부터 정렬)
* 3번째 혜택 리스트마다 광고혜택 노출
* 기존 Benefit에 상세페이지 내용을 담고 있는 노션 링크를 저장할 body 컬럼 추가
* 할인액수 컬럼 추가
* 혜택과 광고 혜택을 같은 테이블에서 저장하고 이후 광고 정책이 수립되면 별도의 테이블에 광고 세부사항 데이터를 저장해서 JOIN하는 형식으로 사용

## 유의할 점 

* 신규 테이블을 만들지 기존 Benefit 테이블을 유지할지 고민
* 현재는 광고가 없지만 추후 관련 로직 추가될 것을 고려해서 설계
* 혜택 상세조회 시 인앱 브라우저로 가는지 상세 페이지로 넘어가는지에 대한 구분이 필요

---
## GDR-2009 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2009/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-06-10 |
| 시작 | — |
| 완료 | 2025-06-10 |

_설명 없음_

---
## GDR-2008 — 트랜잭션 여는 코드 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2008/트랜잭션-여는-코드-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-10 |
| 시작 | 2025-06-10 |
| 완료 | 2025-06-10 |

_설명 없음_

---
## GDR-2007 — getVacationScheduleList 쿼리에서 트랜잭션 여는 코드 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2007/getvacationschedulelist-쿼리에서-트랜잭션-여는-코드-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-10 |
| 시작 | 2025-06-10 |
| 완료 | 2025-06-10 |

### 설명

![image.png](https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/8833a895-5713-4274-984c-7d78518eabc6/1a2a621d-869d-46f8-9464-df377328a7c2?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi84ODMzYTg5NS01NzEzLTQyNzQtOTg0Yy03ZDc4NTE4ZWFiYzYvMWEyYTYyMWQtODY5ZC00NmY4LTk0NjQtZGYzNzczMjhhN2MyIiwiaWF0IjoxNzc5MjQyODAzLCJleHAiOjE3NzkyNDMxMDN9.gj4W7xv7KG6iardXK3n-YruqcAvTXWwDLn9dUy9_1yU)

getVacationScheduleList 쿼리에서 트랜잭션이 필요하지 않아 제거

---
## GDR-1963 — 커머스 도메인 인수인계를 위한 질문리스트 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1963/커머스-도메인-인수인계를-위한-질문리스트-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-05 |
| 시작 | 2025-06-05 |
| 완료 | 2025-06-10 |

### 설명

* 중요하다고 생각되는 / 유의해야 할 것 같은 로직 질문리스트 정리
* 이해가 잘 가지 않는 구조(스키마) 질문리스트 정리

6월 10일까지

---
## GDR-1837 — Git branch strategy 수립

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1837/git-branch-strategy-수립>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-22 |
| 시작 | 2025-05-22 |
| 완료 | 2025-07-21 |

### 설명

Git Branch strategy을 조사하고 확실한 전략을 수립한다.

* Git branch 전략 조사
* 전략 수립
* 문서화

---
## GDR-1772 — DI 적용

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1772/di-적용>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-20 |
| 시작 | 2025-05-20 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1754 — 셀럽 즐겨찾기 순서 수정 버그 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1754/셀럽-즐겨찾기-순서-수정-버그-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-20 |
| 시작 | 2025-05-20 |
| 완료 | 2025-05-21 |

_설명 없음_

---
## GDR-1753 — 셀럽 즐겨찾기 삭제 버그 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1753/셀럽-즐겨찾기-삭제-버그-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-20 |
| 시작 | 2025-05-20 |
| 완료 | 2025-05-21 |

_설명 없음_

---
## GDR-1752 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1752/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-05-20 |
| 시작 | — |
| 완료 | 2025-05-20 |

_설명 없음_

---
## GDR-1747 — 셀럽 즐겨찾기 제거 에러 로직 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1747/셀럽-즐겨찾기-제거-에러-로직-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-20 |
| 시작 | 2025-05-20 |
| 완료 | 2025-05-21 |

### 설명

현재 셀럽 즐겨찾기 삭제 시 어떤 유저가 즐겨찾기를 했냐 여부를 따르지 않고 모든 유저의 즐겨찾기에서 해당 셀럽의 즐겨찾기를 삭제시켜 버리게 되어 있음.
수정 시에도 조건에 userId를 넣어주지 않아 모든 셀럽 즐겨찾기의 order가 수정될 수 있는 버그 로직이 있음

위 사항들  수정

---
## GDR-1737 — 커머스 도메인 파악

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1737/커머스-도메인-파악>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-19 |
| 시작 | 2025-05-19 |
| 완료 | 2025-06-10 |

_설명 없음_

---
## GDR-1710 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1710/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-05-15 |
| 시작 | 2025-05-19 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1696 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1696/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-05-13 |
| 시작 | 2025-05-13 |
| 완료 | 2025-05-14 |

_설명 없음_

---
## GDR-1679 — getSoldierAllergyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1679/getsoldierallergylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1678 — getFoodMenuInfoByUnit

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1678/getfoodmenuinfobyunit>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1677 — getFoodMenuInfoByPeriod

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1677/getfoodmenuinfobyperiod>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1676 — getDeliciousMenuKeywordList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1676/getdeliciousmenukeywordlist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1675 — getAllergyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1675/getallergylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1674 — foodMenusByUnit

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1674/foodmenusbyunit>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1673 — allFoodMenusByMeal

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1673/allfoodmenusbymeal>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-15 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1672 — 테스트 코드 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1672/테스트-코드-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1671 — updateSoldierAllergyList

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1671/updatesoldierallergylist>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1670 — updateFoodUnitCode

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1670/updatefoodunitcode>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1669 — deleteDeliciousMenuKeyword

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1669/deletedeliciousmenukeyword>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1668 — createDeliciousMenuKeyword

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1668/createdeliciousmenukeyword>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1667 — food 도메인의 Queries 레이어드 아키텍처로 구조 개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1667/food-도메인의-queries-레이어드-아키텍처로-구조-개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-14 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1666 — food 도메인의 Mutations 레이어드 아키텍처로 구조 개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1666/food-도메인의-mutations-레이어드-아키텍처로-구조-개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

_설명 없음_

---
## GDR-1665 — 레이어드 아키텍처

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1665/레이어드-아키텍처>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-12 |
| 시작 | 2025-05-13 |
| 완료 | 2025-06-04 |

### 설명

food 도메인의 레거시 코드를 Layerd Architecture의 구조로 마이그레이션한다.
추가적으로 테스트 코드 작성

[**노션 문서**](<https://www.notion.so/holykiwi/1dfbe6455d93800b9884e64d68a4bf7a?pvs=4>)**를 참고해서 컨벤션에 맞게 코드 작성해야 함**

---
## GDR-1633 — benefitList 쿼리의 KST 날짜 기반으로 쿼리치는 부분을 UTC 기준으로 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1633/benefitlist-쿼리의-kst-날짜-기반으로-쿼리치는-부분을-utc-기준으로-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-09 |
| 시작 | 2025-05-09 |
| 완료 | 2025-05-12 |

_설명 없음_

---
## GDR-1632 — benefit 테이블의 startDate, endDate 값을 -9시간해서 UTC 값으로 보정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1632/benefit-테이블의-startdate-enddate-값을-9시간해서-utc-값으로-보정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-09 |
| 시작 | 2025-05-09 |
| 완료 | 2025-05-09 |

_설명 없음_

---
## GDR-1529 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1529/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-07 |
| 시작 | — |
| 완료 | 2025-05-08 |

_설명 없음_

---
## GDR-1528 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1528/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-05-07 |
| 시작 | 2025-05-07 |
| 완료 | 2025-05-08 |

_설명 없음_

---
## GDR-1521 — 셀럽 즐겨찾기 제거 Mutation 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1521/셀럽-즐겨찾기-제거-mutation-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-07 |
| 시작 | 2025-05-07 |
| 완료 | 2025-05-08 |

### 설명

셀럽 즐겨찾기 단일 제거 Mutation --> List 제거 Mutation으로 수정

* Mutation 네이밍 deleteCelebrityFavorite --> deleteCelebrityFavoriteList 로 수정
* Input property 수정 celebrityId --> celebrityIds
* 실제 동작을 여러 즐겨찾기를 삭제하도록 수정

---
## GDR-1488 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1488/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-07 |

_설명 없음_

---
## GDR-1487 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1487/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-07 |

_설명 없음_

---
## GDR-1486 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1486/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-05-02 |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1485 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1485/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1484 — 군인 여려명 삭제 기능

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1484/군인-여려명-삭제-기능>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-05-02 |
| 완료 | 2025-05-07 |

_설명 없음_

---
## GDR-1483 — 퍼센트 숨기기 기능 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1483/퍼센트-숨기기-기능-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-04-30 |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1481 — 전역일계산기 보완을 위한 API 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1481/전역일계산기-보완을-위한-api-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-04-30 |
| 완료 | 2025-05-07 |

### 설명

* 퍼센트 숨기기 기능
  * 퍼센트 숨김 Mutation 추가 혹은 updateSoldierV2 Mutation 수정
* 군인 여려명 삭제 기능
  * deleteSoldier Mutation 수정

---
## GDR-1480 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1480/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1479 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1479/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-05-02 |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1478 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1478/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1477 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1477/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-05-02 |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1474 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1474/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1473 — 반영

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1473/반영>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | — |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1472 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1472/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-05-02 |
| 완료 | 2025-05-02 |

_설명 없음_

---
## GDR-1471 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1471/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Done |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | — |
| 생성 | 2025-04-30 |
| 시작 | 2025-04-30 |
| 완료 | 2025-05-02 |

_설명 없음_

---

# ❌ Canceled (54)

## ENG-1603 — [인프라][후순위] UserNotificationPreference 매트릭스 (tier × eventType ON/OFF)

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1603/인프라후순위-usernotificationpreference-매트릭스-tier-eventtype-onoff>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | Low |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend, Feature |
| 생성 | 2026-04-14 |
| 시작 | — |
| 완료 | — |

### 설명

## 취소 사유

<issue id="57d19237-6966-43f6-aa57-f88592857515">ENG-1605</issue> + <issue id="44f07aa3-6ce1-4921-8798-7c65861637dd">ENG-1606</issue> 에서 flat 필드 확장 방식으로 결정 → 매트릭스 테이블 불필요.

eventType 수가 폭발할 경우 재검토.

---

(원안)

사용자가 tier/eventType 별 푸시 알림 ON/OFF 를 개별 제어. 현재는 `UserPushNotificationSetting` flat 필드 구조.

---
## ENG-1488 — 금칙어 도메인 분리: 기존 닉네임 선점 방식 레거시 정리

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1488/금칙어-도메인-분리-기존-닉네임-선점-방식-레거시-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Blocked |
| 우선순위 | Medium |
| 팀 | Engineering |
| 담당자 | — |
| 라벨 | — |
| 생성 | 2026-04-04 |
| 시작 | — |
| 완료 | — |

### 설명

## 개요

기존 닉네임 선점 방식의 금지어 데이터를 금칙어 테이블로 마이그레이션하고, 선점 방식 의존 코드를 제거한다.

## 작업 내용

* 기존 닉네임 선점 데이터 → ProhibitedWord 테이블(domain: NICKNAME)로 마이그레이션 스크립트 작성
* 선점 방식 의존 코드 식별 및 제거
* 마이그레이션 후 검증

## 완료 기준 (Linear 프로젝트 원문)

- [ ] 기존 닉네임 선점 방식의 금지어 데이터가 금칙어 테이블로 마이그레이션된다
- [ ] 선점 방식 의존 코드가 제거된다

---
## ENG-1406 — 사용자 삭제 mutation 에러 해결

**Linear**: <https://linear.app/goondori-inc/issue/ENG-1406/사용자-삭제-mutation-에러-해결>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Engineering |
| 담당자 | 정비호 |
| 라벨 | Backend |
| 생성 | 2026-03-30 |
| 시작 | 2026-03-30 |
| 완료 | — |

### 설명

* stage 환경에서 매일 새벽 4시 production DB 스냅샷을 복원
* production에서 이미 탈퇴한 유저의 `DeletedUser` 레코드가 stage에도 존재
* stage에서 동일 유저 재탈퇴 시 unique constraint violation 발생

upsert 방식으로 쿼리를 수정해서 해결

---
## GDR-3159 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3159/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-21 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3156 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3156/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-21 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3155 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3155/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-21 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3152 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3152/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-19 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3151 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3151/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-18 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3149 — 샵바이 서버 클라이언트 구축

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3149/샵바이-서버-클라이언트-구축>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-18 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3147 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3147/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3146 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3146/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3142 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3142/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3141 — 커뮤니티 프로필

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3141/커뮤니티-프로필>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | — |

### 설명

- [ ] 내가 작성한 댓글 리스트

---
## GDR-3140 — 응원하기 프로필

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3140/응원하기-프로필>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | — |

### 설명

- [ ] 내 누적 응원 점수
- [ ] 일일 응원 점수
- [ ] 내가 응원한 셀럽

---
## GDR-3135 — 편지 프로필

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3135/편지-프로필>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-17 |
| 시작 | — |
| 완료 | — |

### 설명

- [ ] 편지 활동내역
  - [ ] 이번 주
  - [ ] 이번 달
- [ ] 첫 번째 작성일자
- [ ] 마지막 편지 작성일자
- [ ] 이번 달 가장 많은 편지를 주고 받은 사람
- [ ] 이번 달 새롭게 편지를 주고 받은 인연
- [ ] 연속 편지 기록
- [X] 편지함 이름 수정
- [X] 받은 편지함
- [X] 보낸 편지함

---
## GDR-3132 — 더 보기 기능 개발

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3132/더-보기-기능-개발>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-16 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3131 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3131/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 김희엽 |
| 라벨 | Legacy |
| 생성 | 2025-12-16 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3124 — 백엔드 절대 경로 구분 작업

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3124/백엔드-절대-경로-구분-작업>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-15 |
| 시작 | 2025-12-15 |
| 완료 | — |

_설명 없음_

---
## GDR-3123 — 회원가입 / 로그인 레거시 제거

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3123/회원가입-로그인-레거시-제거>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-12-15 |
| 시작 | — |
| 완료 | — |

### 설명

이유는 정확히 모르겠으나 중복 이메일로 생성된 socialAccount 로우가 2개가 아닌 유저임에도 primaryAccount가 존재하지 않는 유저가 있음.

추측 상으론 primaryAccount migration 때 충돌로 인해 생성되지 않았고 이후 한 개의 계정을 탈퇴시킨 유저로 추측됨.

건드리기 애매해서 일단 작업 drop

---
## GDR-3106 — User 도메인 현 컨벤션에 맞게 폴더 및 파일 정리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3106/user-도메인-현-컨벤션에-맞게-폴더-및-파일-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-12-07 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3098 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3098/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | — |
| 라벨 | Legacy |
| 생성 | 2025-12-05 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3080 — PR 리뷰

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3080/pr-리뷰>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | — |
| 라벨 | Legacy |
| 생성 | 2025-11-20 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3076 — Mutation, Query 정리

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3076/mutation-query-정리>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | — |
| 라벨 | Legacy |
| 생성 | 2025-11-17 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-3068 — 콘텐츠 검색 기능 오픈서치로 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3068/콘텐츠-검색-기능-오픈서치로-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Legacy |
| 생성 | 2025-11-11 |
| 시작 | 2025-11-11 |
| 완료 | — |

### 설명

콘텐츠 검색 기능을 기존의 pgroonga extension을 통한 full text search가 아닌 AWS의 오픈서치로 구현

---
## GDR-3050 — 백엔드 코드 컨벤션 방식으로 현재까지 진행된 작업 리팩터링

**Linear**: <https://linear.app/goondori-inc/issue/GDR-3050/백엔드-코드-컨벤션-방식으로-현재까지-진행된-작업-리팩터링>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-11-06 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2990 — updateUserSoldierSynchronization

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2990/updateusersoldiersynchronization>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2987 — Query, Mutation 작성

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2987/query-mutation-작성>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | — |
| 완료 | — |

### 설명

- [ ] createUserSoldierSynchronization

---
## GDR-2977 — Unit test 격리된 환경, DB에서 병렬적으로 실행되도록 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2977/unit-test-격리된-환경-db에서-병렬적으로-실행되도록-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-22 |
| 시작 | 2025-10-22 |
| 완료 | — |

_설명 없음_

---
## GDR-2959 — Soldier 도메인

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2959/soldier-도메인>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-10-16 |
| 시작 | — |
| 완료 | — |

_설명 없음_

---
## GDR-2876 — 기존 삭제했던 휴가, 식단표 Mutation, Query type restore

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2876/기존-삭제했던-휴가-식단표-mutation-query-type-restore>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-09-17 |
| 시작 | 2025-09-17 |
| 완료 | — |

_설명 없음_

---
## GDR-2663 — [전역일계산기] 전역 당일과 진급일이 겹치면 진급완료 표시가 뜨지 않음

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2663/전역일계산기-전역-당일과-진급일이-겹치면-진급완료-표시가-뜨지-않음>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | 버그, Minor |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | — |

### 설명

## 관련 이슈

## 테스트 기기

아이폰 12

## 발생 조건

* 전역일과 진급일이 겹치면 진급일 카드에서 진급완료 표시가 뜨지 않음

## 기대 결과

* 진급완료 표시가 뜸

## 실제 결과

* 진급완료 표시가 뜨지 않음

![IMG_F78C6F6A6D27-1.jpeg](https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/0a84f763-d198-4936-8fd6-70edd5dcd47f/b36fbb67-1c3f-4e50-9094-275a92b9c654?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi8wYTg0Zjc2My1kMTk4LTQ5MzYtOGZkNi03MGVkZDVkY2Q0N2YvYjM2ZmJiNjctMWMzZi00ZTUwLTkwOTQtMjc1YTkyYjljNjU0IiwiaWF0IjoxNzc5MjQ2Mjc5LCJleHAiOjE3NzkyNDY1Nzl9.iE48Ys2yD-VCJpHfMYYREZ-R-l1ZljNDRmY33DfRdvg)

![IMG_B7A1582340EF-1.jpeg](https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/565a67b4-3f7b-4ecc-9d57-e5144bd89a5b/f982e551-a100-47b8-866b-8f463b2696af?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi81NjVhNjdiNC0zZjdiLTRlY2MtOWQ1Ny1lNTE0NGJkODlhNWIvZjk4MmU1NTEtYTEwMC00N2I4LTg2NmItOGY0NjNiMjY5NmFmIiwiaWF0IjoxNzc5MjQ2Mjc5LCJleHAiOjE3NzkyNDY1Nzl9.wPtznyFNv-i9ZzSlio39ujks2feyr-xz0YfHbw09CXA)

---
## GDR-2660 — [전역일계산기] 간부는 입대 전 / 전역 시 민간인이 되지 않음

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2660/전역일계산기-간부는-입대-전-전역-시-민간인이-되지-않음>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Minor, 개선 |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | — |

### 설명

## 관련 이슈

## 테스트 기기

아이폰 12

## 발생 조건

* 병사 --> 입대 전 혹은 전역하면 민간인 계급
* 간부 --> 입대 전 혹은 전역해도 계급 그대로

## 기대 결과

* 간부도 민간인으로 계급변경

## 실제 결과

* 계급유지

![IMG_1046.PNG](https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/79f7b480-65ad-4652-b6f2-f5973c20e9ca/57c5c775-9266-4902-9931-824ac0563a1e?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi83OWY3YjQ4MC02NWFkLTQ2NTItYjZmMi1mNTk3M2MyMGU5Y2EvNTdjNWM3NzUtOTI2Ni00OTAyLTk5MzEtODI0YWMwNTYzYTFlIiwiaWF0IjoxNzc5MjQ2Mjc5LCJleHAiOjE3NzkyNDY1Nzl9.eafbRmrbX8IOdeOBHAG9G0tkT4Qx72qpsKZ2zyFFCbg)

---
## GDR-2652 — [혜택] 헤택 리스트 슬라이드 시 간헐적으로 터치가 됨

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2652/혜택-헤택-리스트-슬라이드-시-간헐적으로-터치가-됨>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | 개선, Major |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | — |

### 설명

## 관련 이슈

## 테스트 기기

아이폰 12

## 발생 조건

* 슬라이드를 하다 보면 터치라고 보기 어려운 행동에서 터치가 됨

## 기대 결과

* 슬라이드만 되어야 함

## 실제 결과

* 간헐적으로 터치가 발생

<linear-embed node-type="video">{"uploadState":"finished","uploadId":null,"src":"https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/87e638f6-5f09-44c3-b68a-24bfc1de0687/721d3850-954d-46e5-91de-399c601c128d?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi84N2U2MzhmNi01ZjA5LTQ0YzMtYjY4YS0yNGJmYzFkZTA2ODcvNzIxZDM4NTAtOTU0ZC00NmU1LTkxZGUtMzk5YzYwMWMxMjhkIiwiaWF0IjoxNzc5MjQ2Mjc5LCJleHAiOjE3NzkyNDY1Nzl9.5YH2baS5NwU4Cn41U5v2_-GiPdQfLZ0cMwTR6rwNAoU","title":"ScreenRecording_07-29-2025 15-59-58_1.MP4","size":6825223,"controls":true,"height":1920,"width":888,"metadataId":null,"mimetype":"video/mp4"}

---
## GDR-2650 — [혜택] 식단표 스티커 기기 저장소 초기화 시 미노출

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2650/혜택-식단표-스티커-기기-저장소-초기화-시-미노출>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | Minor, 버그 |
| 생성 | 2025-07-29 |
| 시작 | — |
| 완료 | — |

### 설명

## 관련 이슈

> <issue id="3c3acd4a-eac1-4322-8c31-77304da37a2c">GDR-2643</issue> 참고해주세요.

## 테스트 기기

아이폰 12

## 발생 조건

* 프리미엄이 실제 구매된 상태에서 기기 저장소 초기화 --> 테스트 모드 활성화하면서 프리미엄이 OFF됨 --> 식단표 스티커 미노출

## 기대 결과

* 식단표 스티커 광고가 노출되어야함

## 실제 결과

* 식단표 스티커 광고가 미노출됨

<linear-embed node-type="video">{"uploadState":"finished","uploadId":null,"src":"https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/691e2fa7-1b5c-43d0-93b5-caca55e784cc/cd293002-733b-4412-9ab4-8749834c0c6f?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi82OTFlMmZhNy0xYjVjLTQzZDAtOTNiNS1jYWNhNTVlNzg0Y2MvY2QyOTMwMDItNzMzYi00NDEyLTlhYjQtODc0OTgzNGMwYzZmIiwiaWF0IjoxNzc5MjQ2Mjc4LCJleHAiOjE3NzkyNDY1Nzh9.ejbufz0GNvSDhWs10Yj3xlWDwEMsaWhI_1p1CtWCi70","title":"ScreenRecording_07-29-2025 15-40-32_1.MP4","size":30674172,"controls":true,"height":1920,"width":888,"metadataId":null,"mimetype":"video/mp4"}

---
## GDR-2328 — 휴가, 식단표 로직 Soldier --> User를 기준으로 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2328/휴가-식단표-로직-soldier-user를-기준으로-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | StandUp |
| 생성 | 2025-07-21 |
| 시작 | 2025-07-21 |
| 완료 | — |

### 설명

* Mutation
  * food
    * createDeliciousMenuKeyword
    * deleteDeliciousMenuKeyword
    * updateFoodUnitCode
    * updateSoldierAllergyList
  * vacation
    * createVacation
    * createVacationSchedule
    * deleteVacation
    * deleteVacationSchedule
    * updateVacation
    * updateVacationSchedule
* Query
  * food
    * allFoodMenusByMeal
    * foodMenusByUnit
    * getAllergyList
    * getDeliciousMenuKeywordList
    * getFoodMenuInfoByPeriod
    * getFoodMenuInfoByUnit
    * getSoldierAllergyList
  * vacation
    * getVacation
    * getVacationList
    * getVacationSchedule
    * getVacationScheduleList
    * hasVacationUsage
* 최초 군인 생성 시 군종에 따른 기본 휴가 생성
* 최초 유저 생성 시 기본 맛있는 메뉴 생성
* 유저 타입이 병사, 부사관, 장교 타입이 아닌 경우 대표군인을 삭제할 수 있어야 함
* 대표군인 변경 기능
* 기존의 deprecated된 코드 삭제

---
## GDR-2300 — 연동군인 식단표 조회 Query

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2300/연동군인-식단표-조회-query>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-15 |
| 시작 | 2025-08-01 |
| 완료 | — |

_설명 없음_

---
## GDR-2292 — 연동 군인 order 기능 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2292/연동-군인-order-기능-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-14 |
| 시작 | 2025-07-14 |
| 완료 | — |

_설명 없음_

---
## GDR-2291 — 내가 연동한 사람 리스트 조회 Query

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2291/내가-연동한-사람-리스트-조회-query>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-14 |
| 시작 | 2025-07-15 |
| 완료 | — |

_설명 없음_

---
## GDR-2290 — 나를 연동한 사람 리스트 조회 Query

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2290/나를-연동한-사람-리스트-조회-query>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-14 |
| 시작 | 2025-07-15 |
| 완료 | — |

_설명 없음_

---
## GDR-2281 — 연동 정보 수정(연동 요청자 측) Mutation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2281/연동-정보-수정연동-요청자-측-mutation>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-11 |
| 시작 | 2025-07-14 |
| 완료 | — |

_설명 없음_

---
## GDR-2280 — 연동 정보 수정(연동코드 생성 측) Mutation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2280/연동-정보-수정연동코드-생성-측-mutation>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-11 |
| 시작 | 2025-07-11 |
| 완료 | — |

_설명 없음_

---
## GDR-2253 — 코드를 통해 연동군인 등록 Mutation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2253/코드를-통해-연동군인-등록-mutation>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-09 |
| 시작 | 2025-07-11 |
| 완료 | — |

_설명 없음_

---
## GDR-2252 — 대표군인 연동코드 생성 Mutation

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2252/대표군인-연동코드-생성-mutation>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-09 |
| 시작 | 2025-07-11 |
| 완료 | — |

_설명 없음_

---
## GDR-2213 — 백엔드 / 프론트엔드 repo 중복 상수값 개선

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2213/백엔드-프론트엔드-repo-중복-상수값-개선>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-07-02 |
| 시작 | — |
| 완료 | — |

### 설명

백엔드와 프론트엔드 각 repository에 개별적으로 관리되고 있는 상수값들을 개선한다

ex) communityGroupList, userTypeIdNameMap

---
## GDR-2116 — 헤드리스 커머스 백엔드 책임 / 역할 리서치

**Linear**: <https://linear.app/goondori-inc/issue/GDR-2116/헤드리스-커머스-백엔드-책임-역할-리서치>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-23 |
| 시작 | 2025-06-23 |
| 완료 | — |

### 설명

~~헤드리스 커머스를 구현할 때 백엔드에서 담당해야 하는 책임에 대해 리서치해서 미팅 때 필요한 질문을 리스트 업한다~~

희엽님이 가져가심

---
## GDR-1962 — Toss Payments 문서 읽기

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1962/toss-payments-문서-읽기>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-06-05 |
| 시작 | — |
| 완료 | — |

### 설명

* 추후 결제 프로세스를 위한 결제 플로우 정리

---
## GDR-1628 — [휴가 대시보드] 휴가 등록 시 받은 날보다 만료 일을 앞 날짜로 등록해도 에러가 나지 않음

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1628/휴가-대시보드-휴가-등록-시-받은-날보다-만료-일을-앞-날짜로-등록해도-에러가-나지-않음>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | 버그, Trivial |
| 생성 | 2025-05-09 |
| 시작 | — |
| 완료 | — |

### 설명

## 테스트 기기

아이폰 12

## 발생 조건

* 휴가 등록 시 받은 날보다 만료 일을 더 빠른 날짜로 등록

## 기대 결과

받은 날보다 만료일이 더 빠를 수 없습니다 같은 에러 메세지

## 실제 결과

정상적으로 등록 됨

![](https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/b4d49c85-c83b-4878-a200-0739431d082a/d68563f5-0793-4e7d-be6e-d4a193e4cd19?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi9iNGQ0OWM4NS1jODNiLTQ4NzgtYTIwMC0wNzM5NDMxZDA4MmEvZDY4NTYzZjUtMDc5My00ZTdkLWJlNmUtZDRhMTkzZTRjZDE5IiwiaWF0IjoxNzc5MjQ2MjM4LCJleHAiOjE3NzkyNDY1Mzh9.C-BeaVr5whyIB_875h7oHpdWj3bfr3uJAnnFWyV6oew)

## 처리 내역

## 담당자

---
## GDR-1623 — [군돌이 택배 대시보드] 군돌이 택배 신청 시 상품 금액 32비트 정수값 초과하면 앱 내부 에러 메세지 노출

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1623/군돌이-택배-대시보드-군돌이-택배-신청-시-상품-금액-32비트-정수값-초과하면-앱-내부-에러-메세지-노출>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | 버그, Trivial |
| 생성 | 2025-05-09 |
| 시작 | — |
| 완료 | — |

### 설명

## 테스트 기기

아이폰 12

## 발생 조건

군돌이 택배 신청할 때 상품 금액을 32비트 정수값을 넘겨서 신청할 시

## 기대 결과

\~\~사이의 숫자를 입력해주세요

## 실제 결과

![](https://uploads.linear.app/0da77cd3-0578-45f5-8c37-ebf5bcb12b62/8d9f3dfe-7355-432e-9366-6d3ee93fcfb5/9d7a3ba6-b940-4594-88a6-6c2d4769363e?signature=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJwYXRoIjoiLzBkYTc3Y2QzLTA1NzgtNDVmNS04YzM3LWViZjViY2IxMmI2Mi84ZDlmM2RmZS03MzU1LTQzMmUtOTM2Ni02ZDNlZTkzZmNmYjUvOWQ3YTNiYTYtYjk0MC00NTk0LTg4YTYtNmMyZDQ3NjkzNjNlIiwiaWF0IjoxNzc5MjQ2MjM3LCJleHAiOjE3NzkyNDY1Mzd9.7P9lI4lrbz1HVKB73YRAxbSJ9ZsBId79rDwHxAyaVHk)

## 처리 내역

## 담당자

---
## GDR-1559 — 특정한 변경 혹은 PR Label 여부에 따라 점검 프로세스가 진행되도록 workflow 수정

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1559/특정한-변경-혹은-pr-label-여부에-따라-점검-프로세스가-진행되도록-workflow-수정>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-09 |
| 시작 | 2025-05-09 |
| 완료 | — |

_설명 없음_

---
## GDR-1544 — 점검 상태에 대한 수정, 조회가 가능한 Admin API 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1544/점검-상태에-대한-수정-조회가-가능한-admin-api-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-08 |
| 시작 | 2025-05-08 |
| 완료 | — |

_설명 없음_

---
## GDR-1543 — AWS CodePipeline의 Deploy 이후 status.json을 재업로드하는 stage 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1543/aws-codepipeline의-deploy-이후-statusjson을-재업로드하는-stage-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-08 |
| 시작 | 2025-05-08 |
| 완료 | — |

_설명 없음_

---
## GDR-1542 — status.json 업로드 이후 DB Migration 배포 이전 3분 대기 job 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1542/statusjson-업로드-이후-db-migration-배포-이전-3분-대기-job-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-08 |
| 시작 | 2025-05-08 |
| 완료 | — |

_설명 없음_

---
## GDR-1541 — Github Actions Workflow에 서버 점검 상태를 나타내는 status.json을 S3 업로드하는 로직 추가

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1541/github-actions-workflow에-서버-점검-상태를-나타내는-statusjson을-s3-업로드하는-로직-추가>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-08 |
| 시작 | 2025-05-08 |
| 완료 | — |

_설명 없음_

---
## GDR-1540 — 서버 배포 시 점검 프로세스 구현

**Linear**: <https://linear.app/goondori-inc/issue/GDR-1540/서버-배포-시-점검-프로세스-구현>

| 항목 | 값 |
| --- | --- |
| 상태 | Canceled |
| 우선순위 | No priority |
| 팀 | Goondori Inc |
| 담당자 | 정비호 |
| 라벨 | — |
| 생성 | 2025-05-08 |
| 시작 | 2025-05-08 |
| 완료 | — |

### 설명

서버를 배포할 시 이전 버전 서버의 DB 스키마와 새로 업데이트되는 DB 스키마가 변경되는 과정에서 싱크가 맞지 않아 Request가 깨지는 현상이 발생할 수 있음.
이에 따라 점검 프로세스를 추가

* Workflow에서 Prisma deploy 명령어 실행 이전에 S3에 점검 중 상태를 나타내는 status.json 파일을 업로드(덮어쓰기)
  * 해당 파일에서는 서버의 상태, 시작 시간, 종료 시간 등을 담고 있음
  * CDN 캐시 무효화 필요
* 이후 3분 대기하는 job도 추가 (DB Migration 적용 이전에 요청이 다 빠져나가는 것을 기다리기 위함)
* AWS CodePipeline의 Deploy 이후 마지막 단계를 추가 함
  * CodeBuild 혹은 Lambda를 통해 S3에 status.json을 다시 업로드
    * 해당 파일은 서버의 상태를 점검 완료(정상)로 표시해줌
  * 마찬가지로 CDN 캐시 무효화 필요
* 자동화 프로세스가 깨질 경우를 대비해 수동으로 점검 상태를 체크 / 수정하기 위한 Admin API 추가

최종 논의를 통해 해당 작업은 보류.
production의 배포만 버전 태깅을 통한 workflow 동작으로 수정

---

