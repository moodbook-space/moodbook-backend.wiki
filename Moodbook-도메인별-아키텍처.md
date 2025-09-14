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

Moodbook의 **Review 도메인**은 사용자가 책에 대해 작성하는 **리뷰(평가, 코멘트)**를 관리합니다.  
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

















