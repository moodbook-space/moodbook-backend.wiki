
<img width="1200" height="650" alt="image" src="https://github.com/user-attachments/assets/43fc8783-d081-400f-a078-bbfedd86aabe" />


# 🗂️ ERD / DB

- **RDB(PostgreSQL/MySQL)**: 회원, 도서, 리뷰, 채팅방/멤버 등 정합성이 중요한 데이터  
- **MongoDB**: 채팅 메시지, 로그 등 대량 스트리밍 데이터  
- **Redis**: 세션/토큰 관리, 실시간 접속자 수, Pub/Sub  
- **Elasticsearch**: 도서 검색, 감정 기반 추천 확장  

<br/>

## 📐 주요 테이블 관계 (ERD 요약)

### 1. **Member & Auth**
- **member**  
  - 사용자 기본 정보 관리  
  - FK: review, post, chat_room_member, recent_book_views, bookmark 등과 연결  
- **authentication**  
  - `member_id` FK  
  - RefreshToken 관리 (Redis와 병행)  
- **member_profile**  
  - 닉네임, 이미지, 성별 등 부가 정보  
- **member_emotion**  
  - 감정 프로필, 추천 로직과 연결  

<br/>

### 2. **Book**
- **book**  
  - ISBN13, 제목, 저자, 출판사, 설명 등 메타데이터  
  - ERD 상 주요 연계: review, bookmark, recent_book_views, post  
- **book_count**  
  - `book_id` FK  
  - 조회수/통계성 데이터 분리 (쓰기 부하 최소화)  
- **bookmark**  
  - `member_id`, `book_id` FK  
  - Unique(member_id, book_id) → 중복 방지  
- **recent_book_views**  
  - `member_id`, `book_id` FK  
  - 최근 본 도서 이력, viewed_at 기준 정렬  

<br/>

### 3. **Review**
- **review**  
  - `book_id`, `member_id` FK  
  - 별점(star_rating), 리뷰 내용(content)  
  - N+1 발생 가능성이 있어 QueryDSL + DTO Projection 활용  

<br/>

### 4. **Notification**
- **notification**  
  - 알림 내용(content), URL, 타입(type), 읽음 여부(is_read)  
  - `member_id` FK (수신자)  
  - 알림 타입: 가입 신청, 승인, 거절  

<br/>

### 5. **Chat**
- **chat_room**  
  - 채팅방 정보(title, owner_id, limit_members, status)  
- **chat_room_member**  
  - `chat_room_id`, `member_id` FK  
  - role/status 필드로 참여 상태 관리 (OWNER, MEMBER / PENDING, APPROVED, REJECTED)  
- **admin_chat_room** (관리자용 방)  

> 메시지는 ERD상 테이블이 아닌 **MongoDB**에 저장됨  

<br/>

### 6. **Post & Community**
- **post**  
  - 독서 모임, 게시판 기능 포함  
  - `member_id` FK (작성자), `book_id` FK (관련 도서)  
  - 게시글 타입(post_type), 제목, 내용, 좋아요 수, 조회 수, 시작/종료 시간  
- **comments**  
  - `post_id`, `member_id` FK  
  - 대댓글 지원 (parent_comment_id)  
- **post_likes**  
  - `post_id`, `member_id` FK  
  - 좋아요 수 관리  

<br/>

### 7. **Emotion**
- **emotion**  
  - 감정 종류(joy, sadness 등)  
- **member_emotion**  
  - 감정-회원 매핑 테이블  
- **post_mood_tag**  
  - 게시글에 감정 태그 연결  

<br/>

### 8. **Batch / Job**
- **BATCH_JOB_INSTANCE**, **BATCH_JOB_EXECUTION**, **BATCH_STEP_EXECUTION** 등  
  - Spring Batch 기본 스키마  
  - 알라딘 OpenAPI 데이터 수집 로그 기록  

<br/>

## 📊 ERD 시각화 (요약)

```mermaid
erDiagram
  MEMBER ||--o{ REVIEW : writes
  MEMBER ||--o{ BOOKMARK : saves
  MEMBER ||--o{ RECENT_BOOK_VIEWS : views
  MEMBER ||--o{ POST : creates
  MEMBER ||--o{ CHAT_ROOM_MEMBER : joins
  MEMBER ||--o{ NOTIFICATION : receives

  BOOK ||--o{ REVIEW : has
  BOOK ||--o{ BOOKMARK : marked
  BOOK ||--o{ RECENT_BOOK_VIEWS : tracked
  BOOK ||--o{ POST : related

  CHAT_ROOM ||--o{ CHAT_ROOM_MEMBER : contains
  POST ||--o{ COMMENTS : has
  POST ||--o{ POST_LIKES : liked



