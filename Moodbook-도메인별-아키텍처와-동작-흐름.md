# 👤 Member / Auth 도메인 아키텍처

Moodbook의 **회원(Member) / 인증(Auth)** 도메인은  
- 회원가입 및 로그인,  
- JWT 기반 인증/인가,  
- Redis를 활용한 RefreshToken 관리  

등을 담당합니다.  
Spring Security를 기반으로 `SecurityConfig`, `JwtTokenFilter`, `CustomUserDetailsService`가 유기적으로 동작하며, 보안성과 확장성을 보장합니다.  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  subgraph Client
    U[User]
  end

  U -- "POST /api/auth/login" --> MC[AuthController]
  U -- "POST /api/members/join" --> MC2[MemberController]

  MC --> AS[AuthService]
  MC2 --> MS[MemberService]

  AS --> MR[(MemberRepository)]
  AS --> AR[(AuthRepository)]
  MS --> MR

  AS --> JP[JwtTokenProvider]
  JP --> JF[JwtTokenFilter]
  AS --> RR[(Redis - RefreshToken 저장소)]

  subgraph Security
    SC[SecurityConfig]
    JF -. validates AccessToken .-> SC
    CUDS[CustomUserDetailsService] --> MR
  end

  U -. "Authorization: Bearer <AccessToken>" .-> JF
  JF --> CUDS
```
<br/>

## 🛠️ 주요 동작 흐름

1. 사용자가 **회원가입**을 요청하면 → `MemberController` → `MemberService` → `MemberRepository`를 통해 DB에 사용자 정보가 저장됩니다.  
2. 사용자가 **로그인**을 요청하면 → `AuthController` → `AuthService`에서 사용자 인증 후 JWT AccessToken과 RefreshToken을 발급합니다.  
   - AccessToken은 클라이언트에 반환  
   - RefreshToken은 **Redis**에 저장  
3. 모든 요청 시 `JwtTokenFilter`가 Authorization 헤더의 AccessToken을 검증합니다.  
4. 토큰이 만료되면 RefreshToken으로 새로운 AccessToken을 발급합니다.  

<br/>

## 💡 구현 특징

- **Spring Security + JWT**  
  - AccessToken: 클라이언트가 보관  
  - RefreshToken: Redis에 저장 (보안 강화 및 빠른 조회)  

- **토큰 기반 인증 구조**  
  - Stateless 구조 (세션 사용 X)  
  - 요청마다 AccessToken 검증  

- **확장성 고려**  
  - Redis를 통한 RefreshToken 관리로 **멀티 서버 환경 지원**  
  - CustomUserDetailsService를 통한 회원 정보 로드  
  - SecurityConfig에서 필터 체인 관리  

<br/>

# 📚 Book 도메인 아키텍처

Moodbook의 **Book 도메인**은 도서 데이터의 **저장, 조회, 조회수 관리, 리뷰 연계**를 담당합니다.  
- JPA와 QueryDSL을 활용하여 성능 최적화된 조회를 지원합니다.  
- 도서 데이터는 알라딘 OpenAPI + Spring Batch를 통해 대량으로 수집됩니다.  
- N+1 문제 해결을 위해 **Fetch Join, DTO Projection, QueryDSL**을 적극 활용합니다.  
- BookCount와 이벤트 기반 구조를 통해 조회수/검색 인덱스가 동기화됩니다.  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  BC[BookController] --> BS[BookService]
  BS --> BR[(BookRepository)]
  BS --> BCR[(BookCountRepository)]

  BR --> BE{Entity: Book}
  BCR --> BCE{Entity: BookCount}

  %% N+1 대응
  BS -. "QueryDSL / DTO Projection" .-> BR

  %% 도서 이벤트 → 인덱싱
  BS -- "publish BookCreatedEvent" --> EV[BookCreatedEvent]
  EV --> BL[BookSyncListener]
  BL --> ES[(Elasticsearch)]
```

<br/>

## 🛠️ 주요 동작 흐름

1. **도서 등록/수집**  
   - Spring Batch 또는 수동 API 호출 → `BookService` → `BookRepository`에 저장  
   - 동시에 `BookCreatedEvent` 발행 → `BookSyncListener` → Elasticsearch에 인덱싱  

2. **도서 조회**  
   - `BookService` → `BookRepository` + `BookCountRepository` 조인  
   - QueryDSL + DTO Projection으로 N+1 문제 방지  

3. **조회수 증가**  
   - 도서 상세 조회 시 `BookCountRepository`를 통해 조회수 관리  
   - 조회수 업데이트는 bulk update 처리  

<br/>

## 💡 구현 특징

- **N+1 문제 해결**  
  - Fetch Join, DTO Projection, QueryDSL 적용  
  - 페이징 + 성능 최적화  

- **데이터 수집/동기화**  
  - 알라딘 OpenAPI → Spring Batch → MySQL 저장  
  - BookCreatedEvent → Elasticsearch 인덱싱  

- **조회수 관리**  
  - `BookCount` 테이블로 분리 (읽기/쓰기 부하 분산)  
  - Bulk Insert/Update 최적화  

- **확장성**  
  - ElasticSearch 연계로 도서 검색 성능 강화  
  - 이벤트 기반 구조로 비동기 처리 가능  

<br/>

# ✍️ Review 도메인 아키텍처

Moodbook의 **Review 도메인**은 사용자가 책에 대해 작성하는 리뷰(평가, 코멘트)를 관리합니다.  
- 리뷰 CRUD(Create, Read, Update, Delete) 기능 제공  
- DTO 변환을 통한 Controller ↔ Service 간 데이터 전달  
- 페이징 및 N+1 문제 방지를 위해 **QueryDSL**과 JPA를 함께 활용  
- 단위 테스트(JUnit5 + Mockito)를 통해 비즈니스 로직을 검증  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  RC[ReviewController] --> RS[ReviewService]
  RS --> RR[(ReviewRepository)]
  RR --> RE{Entity: Review}
  RS --> MR[(MemberRepository)]
  RS --> BR[(BookRepository)]

  RC -. "DTO <-> Entity 변환" .-> RS
  RS -. "페이징(QueryDSL / Pageable)" .-> RR
```

<br/>

## 🛠️ 주요 동작 흐름

1. **리뷰 작성(Create)**  
   - 사용자가 리뷰 등록 요청 → `ReviewController` → `ReviewService`  
   - 해당 도서와 회원 유효성 검증 후 `ReviewRepository`에 저장  

2. **리뷰 조회(Read)**  
   - 특정 도서 또는 회원 기준으로 `ReviewRepository` 조회  
   - QueryDSL 기반 페이징 처리 적용  
   - DTO로 변환 후 Controller 응답  

3. **리뷰 수정(Update)**  
   - 작성자 일치 여부 검증  
   - 내용 수정 후 저장  

4. **리뷰 삭제(Delete)**  
   - 작성자 일치 여부 검증  
   - `ReviewRepository.delete()` 호출 

<br/>

## 💡 구현 특징

- **DTO 중심 설계**  
  - Controller ↔ Service 간 DTO 사용  
  - Entity는 DB 매핑에 집중   

- **예외 처리**  
  - 작성자가 아닌 경우 수정/삭제 요청 시 예외 발생  
  - GlobalExceptionHandler와 연동  

- **테스트 코드**  
  - JUnit5 + Mockito로 Service 계층 단위 테스트  
  - H2 DB 기반 Repository 통합 테스트  

<br/>

# 🔔 Notification 도메인 아키텍처

Moodbook에서 알림(Notification) 도메인은 **채팅방 참여 요청 및 처리 이벤트**를 사용자에게 실시간으로 전달하는 역할을 담당합니다.  
SSE(Server-Sent Events)를 활용하여 클라이언트는 알림을 구독하고, 서버는 이벤트 발생 시 즉시 브로드캐스트합니다.  

## 📌 알림 종류
- ✅ 채팅방 가입 신청
- ❌ 채팅방 가입 거절
- 🎉 채팅방 가입 승인

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  subgraph Client
    U[User] -- "GET /sse/subscribe" --> NC[NotificationController]
  end

  NC --> NS[NotificationService]
  NS --> NR[(NotificationRepository)]
  NR --> NE{Entity: Notification}

  NS --> ER[(EmitterRepository)]
  ER -- "active SSE streams" --> U

  %% 이벤트 트리거
  CRS[ChatRoomService] -- "채팅방 가입 신청" --> NS
  CRS -- "채팅방 가입 거절" --> NS
  CRS -- "채팅방 가입 승인" --> NS
```

<br/>

## 🛠️ 주요 동작 흐름

1. 사용자가 **채팅방 가입 신청/거절/승인 이벤트**를 발생시킵니다.  
   → 이벤트는 `ChatRoomService`에서 트리거됩니다.  

2. `NotificationService`는 이벤트를 받아 `NotificationRepository`에 저장합니다.  
   → Entity: `Notification`  

3. 동시에 `EmitterRepository`를 통해 SSE 구독자에게 알림을 실시간 전달합니다.  

4. 클라이언트(`User`)는 `/sse/subscribe` API를 통해 알림을 스트리밍으로 수신합니다.  

<br/>

## 💡 구현 특징

- **SSE(Server-Sent Events)**  
  - 실시간 알림을 위한 스트리밍 방식 채택  
  - 자동 재연결 및 타임아웃 처리  

- **알림 타입 관리**  
  - `JOIN_REQUEST` (채팅방 가입 신청)  
  - `JOIN_REJECT` (채팅방 가입 거절)  
  - `JOIN_APPROVE` (채팅방 가입 승인)  

- **확장성 고려**  
  - 추후 댓글/좋아요 이벤트와 통합 가능  
  - Redis Pub/Sub 연계 시 다중 서버 환경에서도 확장 가능  

<br/>

# 😊 Emotion 도메인 아키텍처

Moodbook의 **Emotion 도메인**은 사용자가 입력한 감정 데이터를 기반으로  
- 감정 분석,  
- 감정 점수 저장,  
- 감정 기반 도서 추천  

을 담당합니다.  
OpenAI API(LLM)와 내부 분석기를 연동하여 감정을 분류하고, 해당 감정 태그에 맞는 도서를 추천합니다.  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  EC[EmotionController] --> ES[EmotionService]
  ES --> ER[(BookEmotionScoreRepository)]
  ER --> EE{Entity: BookEmotionScore}

  ES --> EA[EmotionAnalyzer]
  EA -. "LLM / 규칙 기반 분석" .-> ES
  ES -. "감정 필터링" .-> BR[(BookRepository)]
```

<br/>

## 🛠️ 주요 동작 흐름

1. 사용자가 감정 태그를 입력하거나 텍스트를 제공  
   - `EmotionController` → `EmotionService`  

2. `EmotionAnalyzer`가 LLM(OpenAI) 또는 규칙 기반 분석을 수행  
   - 감정을 분류하여 `BookEmotionScore`에 저장  

3. `BookRepository`와 연계하여  
   - 해당 감정 태그와 매칭되는 도서 목록을 추천  

<br/>

## 💡 구현 특징

- **LLM(OpenAI) 연계**  
  - 사용자 입력 텍스트를 ChatGPT API로 분석  
  - 감정 키워드를 추출 후 추천 로직에 반영  

- **감정 점수 관리**  
  - BookEmotionScore 테이블에 감정 점수를 저장  
  - 특정 도서와 감정의 연관성을 추적  

- **추천 알고리즘**  
  - 감정 태그 기반 필터링  
  - QueryDSL과 결합해 페이징 + 조건 검색 지원  

- **확장성 고려**  
  - 감정 분석기를 모듈화하여 LLM 교체/추가 가능  
  - Elasticsearch와 연계 시 감정 기반 벡터 검색 확장 가능  

<br/>

# 🏠 BookChat 도메인 아키텍처 (채팅방 / 멤버 관리)

Moodbook의 **BookChat 도메인**은  
- 채팅방 생성/삭제,  
- 멤버 초대/참여 관리,  
- 역할(Role) 및 상태(Status) 관리  

를 담당합니다.  
채팅 메시지는 MongoDB에 저장되지만, **채팅방과 멤버 관계는 RDB**로 관리하여 안정적인 무결성을 보장합니다.  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  CRC[ChatRoomController] --> CRS[ChatRoomService]
  CRS --> CRR[(ChatRoomRepository)]
  CRS --> CMRR[(ChatRoomMemberRepository)]

  CRR --> CRE{Entity: ChatRoom}
  CMRR --> CME{Entity: ChatRoomMember}
  CME -. "role/status 관리" .-> ENUMS[(Role/Status Enum)]

  CRC -. "참여 승인/거절/조회" .-> CRS
```

<br/>

## 🛠️ 주요 동작 흐름

1. **채팅방 생성**  
   - `ChatRoomController` → `ChatRoomService` → `ChatRoomRepository`  
   - 채팅방 소유자(owner_id)가 지정  

2. **채팅방 참여 요청**  
   - `ChatRoomMemberRepository`를 통해 멤버-방 관계를 저장  
   - 기본 상태(Status)는 `PENDING`  

3. **승인/거절 처리**  
   - 방장이 요청을 수락 → 상태를 `APPROVED`로 변경  
   - 거절 시 `REJECTED` 처리  

4. **참여자 관리**  
   - Role(`OWNER`, `MEMBER`)와 Status(`PENDING`, `APPROVED`, `REJECTED`)로 권한 관리  

<br/>

## 💡 구현 특징

- **RDB 기반 관리**  
  - MongoDB는 메시지, RDB는 채팅방/멤버 관리 → 안정적 무결성 보장  

- **역할/상태 기반 권한 제어**  
  - Role: `OWNER`, `MEMBER`  
  - Status: `PENDING`, `APPROVED`, `REJECTED`  

- **알림(Notification)과 연동**  
  - 참여 신청/거절/승인 시 Notification 도메인에 이벤트 전달  

- **확장성 고려**  
  - 향후 모임(Post) 도메인과 연계하여 확장 가능  
  - 승인 프로세스 → SSE 알림으로 실시간 반영  

<br/>

# 📦 Batch 도메인 아키텍처 (알라딘 OpenAPI 데이터 수집)

Moodbook의 **Batch 도메인**은  
- 알라딘 OpenAPI를 주기적으로 호출,  
- 대량 도서 데이터를 수집/정제 후 DB에 저장  

하는 기능을 담당합니다.  
Spring Batch의 **Reader → Processor → Writer** 구조를 사용하며, 스케줄러와 결합해 자동화된 배치 파이프라인을 구현합니다.  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  SCH[BookBatchScheduler] --> JOB[Spring Batch Job]

  subgraph BatchJob
    RDR[BookApiReader] --> PRC[BookItemProcessor] --> WRT[BookItemWriter]
  end

  RDR -- "알라딘 OpenAPI 호출" --> ALD[(Aladin API)]
  PRC -. "정규화/매핑" .-> WRT
  WRT --> BR[(BookRepository)]
  WRT --> BCR[(BookCountRepository)]

  SCH -. "cron" .-> JOB
```

<br/>

## 🛠️ 주요 동작 흐름

1. **스케줄러 실행**  
   - `BookBatchScheduler`가 cron 표현식에 따라 주기적으로 실행됩니다.  

2. **Reader**  
   - `BookApiReader`가 알라딘 OpenAPI를 호출  
   - JSON 응답 데이터를 파싱  

3. **Processor**  
   - `BookItemProcessor`가 데이터를 정규화 및 DTO 매핑  
   - 불필요한 필드를 제거하고, DB 스키마에 맞게 변환  

4. **Writer**  
   - `BookItemWriter`가 변환된 데이터를 **BookRepository**와 **BookCountRepository**에 저장  
   - 성능을 위해 Bulk Insert 적용  

5. **DB 저장 후**
   - BookCreatedEvent 발행 → Elasticsearch에 인덱싱  

<br/>

## 💡 구현 특징

- **Spring Batch 구조**  
  - ItemReader → ItemProcessor → ItemWriter 파이프라인  
  - 대량 데이터 처리에 최적화  

- **스케줄링 자동화**  
  - Spring Scheduler + cron으로 매일/매주 자동 실행  

- **성능 최적화**  
  - Bulk Insert로 대량 데이터 삽입  
  - 배치 로그 테이블(`BATCH_JOB_EXECUTION`, `BATCH_STEP_EXECUTION`)로 모니터링  

- **확장성**  
  - 알라딘 API 외 다른 외부 도서 API 연계 가능
  - Elasticsearch와 연계하여 빠른 검색 인덱싱 지원 

<br/>

# 🔎 Search 도메인 아키텍처 (Elasticsearch + AI 보조 검색)

Moodbook의 **Search 도메인**은 도서에 대한 **고속 Full‑text 검색**과  
감정/키워드 기반 **AI 보조 검색(LLM)**을 결합하여 정밀한 검색 경험을 제공합니다.  
- 제목/저자/설명/카테고리의 텍스트 검색은 **Elasticsearch**로 처리  
- 필터/정렬/페이지네이션은 **QueryDSL + RDB**와 병행  
- 감정 태그/자연어 질의는 **EmotionAnalyzer(LLM)**로 전처리하여 검색 가이드 또는 부스팅 쿼리에 반영  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  AISC[AISearchController] --> AISS[AiSearchService]
  AISS --> QDSL[(QueryDSL / RDB)]
  AISS --> ES[(Elasticsearch)]
  subgraph Book.Elasticsearch
    IDX[(Index/Doc Mapping)]
  end
  ES <--> IDX
  AISS -. "LLM 보조(감정/키워드)" .-> EMJ[EmotionAnalyzer]
```
  
<br/>

## 🛠️ 주요 동작 흐름

1. **검색 요청 수신**
   - `AISearchController`가 사용자의 자연어 질의 및 필터(카테고리, 평점, 기간 등)를 수신

2. **LLM 전처리(옵션)**
   - `EmotionAnalyzer`가 질의에서 **감정 태그, 동의어, 의도**를 추출  
   - 추출 결과를 ES 쿼리의 **boosting / must / should** 절에 반영

3. **ES 질의 + RDB 결합**
   - ES에서 **Full‑text**로 후보군(문서 id, 점수)을 조회  
   - 필요 시 후보 id를 기준으로 RDB에서 **정확한 필터(가용성, 숨김 여부, 통계)**를 보강(QueryDSL)

4. **결과 정렬/페이지네이션**
   - ES 스코어 또는 사용자 선호도 기반 가중치로 정렬 후 페이지네이션 응답

<br/>

## 🧱 인덱스 설계(예시)

```json
{
  "mappings": {
    "properties": {
      "id":          { "type": "keyword" },
      "isbn13":      { "type": "keyword" },
      "title":       { "type": "text", "analyzer": "nori" },
      "author":      { "type": "text", "analyzer": "nori" },
      "description": { "type": "text", "analyzer": "nori" },
      "category":    { "type": "keyword" },
      "reputation":  { "type": "float" },
      "pub_date":    { "type": "date" },
      "moods":       { "type": "keyword" }  // 감정 태그
    }
  }
}
```

> 한국어 검색 품질을 위해 `nori` 분석기 사용. 필요 시 동의어 사전(synonym filter) 추가.

<br/>

## 💡 구현 특징

- **하이브리드 검색 파이프라인**
  - ES로 신속한 후보군 검색 → RDB로 정확한 필터/집계 보강
  - QueryDSL DTO Projection으로 최소 데이터만 응답

- **AI 보조 검색**
  - LLM으로 질의 의도/감정 추출 → ES boosting 쿼리에 반영
  - 사용자의 감정 기반 추천과 검색 결과를 **일관된 UX**로 통합

- **인덱스 동기화**
  - 도서 생성/수정 시 `BookCreatedEvent` 등으로 인덱스 최신화
  - 배치 수집 이후 **Bulk Indexing** 지원

- **성능/품질**
  - highlight, fuzziness, multi_match, function_score(인기도/조회수 가중치) 활용
  - 캐시 레이어(선택): 인기 질의, 자동완성 제안어

<br/>

# 📖 RecentBookViews 도메인 아키텍처 (최근 본 책 조회)

Moodbook의 **RecentBookViews 도메인**은  
- 사용자가 **최근 열람한 도서**를 기록,  
- 최대 N개(예: 최근 10권)까지 관리,  
- 사용자 맞춤형 UX를 위한 최근 본 책 리스트 제공  

을 담당합니다.  
단순히 조회 이력을 남기는 것이 아니라, 회원(Member)과 도서(Book)와의 관계를 추적하여 개인화된 데이터를 제공합니다.  

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  RVC[RecentBookViewsController] --> RVS[RecentBookViewsService]
  RVS --> RVR[(RecentBookViewsRepository)]
  RVR --> RVE{Entity: RecentBookView}

  RVS --> MR[(MemberRepository)]
  RVS --> BR[(BookRepository)]

  RVC -. "DTO 변환" .-> RVS
```

<br/>

## 🛠️ 주요 동작 흐름

1. **열람 기록 생성**  
   - 사용자가 도서 상세 페이지 조회 시 → `RecentBookViewsController` 호출  
   - `RecentBookViewsService`가 `memberId`, `bookId`를 기준으로 `RecentBookViewsRepository`에 저장  

2. **중복 처리**  
   - 동일한 도서를 다시 조회할 경우 → 기존 기록의 `viewed_at`만 갱신  

3. **최근 기록 조회**  
   - 특정 사용자의 최근 본 책을 `RecentBookViewsRepository`에서 `viewed_at DESC` 정렬로 조회  
   - 최대 10개 등 제한 적용  

4. **응답 변환**  
   - `BookRepository`와 조인하여 책 제목, 저자, 이미지 등을 DTO로 변환 후 응답  

<br/>

## 💡 구현 특징

- **회원 + 도서 기반 관계형 데이터**  
  - `member_id`, `book_id`, `viewed_at`을 기준으로 관리  

- **중복 방지**  
  - 같은 도서를 다시 볼 경우 새로운 row를 추가하지 않고 `viewed_at`만 업데이트  

- **페이징/정렬 최적화**  
  - 최근 본 순서대로 정렬 (`ORDER BY viewed_at DESC`)  
  - QueryDSL 기반 페이징 가능  

- **개인화 UX 지원**  
  - 홈 화면/마이페이지에서 최근 본 책 리스트 제공  
  - 추천 알고리즘과 연계 가능 (최근 본 책 기반 감정 분석)  

<br/>

# 🔖 Bookmark 도메인 아키텍처 (+ RecentBookViews 연계)

Moodbook의 **Bookmark 도메인**은 사용자가 관심있는 도서를 **즐겨찾기(북마크)**로 저장/삭제/조회하는 기능을 제공합니다.  
또한 **RecentBookViews(최근 본 책)** 도메인과 연계하여, 사용자가 최근 본 책 중에서 바로 북마크를 추가하거나, 북마크한 책을 다시 열람할 때 최근 본 목록을 갱신할 수 있도록 설계합니다.

<br/>

## 📐 아키텍처 다이어그램

```mermaid
flowchart LR
  BKC[BookmarkController] --> BKS[BookmarkService]
  BKS --> BKR[(BookmarkRepository)]
  BKR --> BKE{Entity: Bookmark}

  BKS --> MR[(MemberRepository)]
  BKS --> BR[(BookRepository)]

  %% Cross Domain (Recent Views)
  BKS -- "북마크 후 상세 이동" --> RVS[RecentBookViewsService]
  RVS --> RVR[(RecentBookViewsRepository)]
  RVR --> RVE{Entity: RecentBookView}

  %% UI 흐름 예시
  UI[Client/FE] -- "도서 상세에서 ★ 버튼" --> BKC
  UI -- "최근 본 책 리스트에서 북마크 추가" --> BKC
```

<br/>

## 🛠️ 주요 동작 흐름

1. **북마크 추가(Create)**  
   - 사용자가 도서 상세 화면에서 ★ 버튼 클릭 → `BookmarkController`  
   - `BookmarkService`가 `memberId + bookId` 중복 여부 확인 후 `BookmarkRepository.save()`  
   - 성공 시 **선택적으로** `RecentBookViewsService.recordView(memberId, bookId)` 호출하여 최근 본 목록 갱신

2. **북마크 삭제(Delete)**  
   - `BookmarkService.deleteBy(memberId, bookId)`로 단건 제거 (또는 id 기반)  
   - 소프트 삭제가 필요할 경우 `deleted_at` 컬럼 확장 고려

3. **나의 북마크 조회(Read)**  
   - `BookmarkRepository`에서 `memberId` 조건으로 조회  
   - Book 메타정보(제목/저자/이미지)는 `BookRepository` 조인 또는 DTO Projection으로 구성  
   - 정렬: 최근 추가 순 또는 `viewed_at`(RecentBookViews) 기반 하이브리드 정렬도 가능

4. **최근 본 책과의 상호작용**  
   - 최근 본 목록 화면에서 **일괄 북마크 추가** 지원  
   - 북마크한 책을 다시 열람하면 `RecentBookViews`의 `viewed_at`를 갱신

<br/>

## 🧱 DB/ERD 매핑 (요약)

- **bookmark** 테이블  
  - 컬럼: `id`, `book_id`, `member_id`, `created_at`, `updated_at`  
  - 인덱스 권장: `(member_id, book_id)` **Unique** → 중복 북마크 방지  
  - 외래키: `book(book.id)`, `member(member.id)`

- **recent_book_views** 테이블 *(연계)*  
  - 컬럼: `id`, `book_id`, `member_id`, `viewed_at`  
  - 인덱스 권장: `(member_id, viewed_at DESC)` → 사용자별 최근 본 책 빠른 조회  
  - 중복 정책: `(member_id, book_id)` Unique 후 `viewed_at` **UPDATE**

<br/>

## 💡 구현 특징

- **중복 방지 & 무결성**  
  - `Bookmark(member_id, book_id)` 유니크 제약으로 이중 저장 방지  
  - 서비스 레벨에서도 존재 여부 체크

- **성능 최적화**  
  - 조회 시 DTO Projection으로 필요한 필드만 반환  
  - 대량 조회 페이지네이션 시 QueryDSL + 커버링 인덱스 활용

- **UX 강화 (Recent 연계)**  
  - 북마크 추가 후 곧바로 상세 페이지 이동 시 RecentBookViews에 기록  
  - 최근 본 책 화면에서 북마크 **토글** 가능

- **확장성**  
  - 폴더/카테고리형 북마크(예: 즐겨찾기 컬렉션)로 확장 가능  
  - 추천 엔진과 결합해 “내가 북마크한 책과 유사한 도서” 제공
 


