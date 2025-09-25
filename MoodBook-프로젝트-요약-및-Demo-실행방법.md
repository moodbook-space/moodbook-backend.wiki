## 개발 명령어

### 빌드 & 실행
```bash
# 프로젝트 빌드
./gradlew build

# 애플리케이션 실행
./gradlew bootRun

# 빌드 산출물 정리
./gradlew clean

# 테스트 실행
./gradlew test

# 특정 테스트 클래스 실행
./gradlew test --tests "org.com.moodbook.review.service.impl.ReviewServiceImplTest"

# 특정 프로필로 애플리케이션 실행
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun
```

### Docker
```bash
# Docker Compose로 빌드 및 실행
docker-compose -f docker-compose.backend.yml up --build

# 백그라운드 모드로 실행
docker-compose -f docker-compose.backend.yml up -d
```

## 아키텍처 개요

### 멀티 데이터베이스 아키텍처
이 애플리케이션은 정교한 멀티 데이터베이스 구조를 사용합니다:

- **MySQL**: 주요 관계형 데이터 (회원, 도서, 게시글, 리뷰)
- **MongoDB**: 채팅 메시지 저장 (`ChatMessageDocument`)
- **Redis**: 캐싱, 세션 관리, pub/sub 메시징
- **ElasticSearch**: 도서 및 게시글 검색 기능

### 도메인 구조
코드베이스는 도메인 주도 설계를 따르며 다음과 같은 주요 도메인들로 구성됩니다:

- **member**: 사용자 관리 및 인증
- **book**: ElasticSearch 통합된 도서 정보
- **emotion**: 감정 기반 추천 시스템
- **post**: 모임 및 독후감 게시글 (BasePost 상속)
- **websocket**: MongoDB 영속화된 실시간 채팅
- **notification**: SSE 기반 실시간 알림
- **review**: 도서 리뷰 시스템
- **bookmark**: 사용자 북마크 기능
- **batch**: 알라딘 API와의 데이터 동기화 작업

### 주요 아키텍처 패턴

#### 멀티 데이터베이스 엔티티 관리
- MySQL용 JPA 엔티티 (예: `Member`, `Book`, `BasePost`)
- 채팅용 MongoDB 문서 (`ChatMessageDocument`)
- 검색용 ElasticSearch 문서 (`BookEsDocument`, `MeetingEsDocument`)

#### 실시간 통신
- **WebSocket**: 채팅용 STOMP 프로토콜 (`/ws-chat` 엔드포인트)
- **SSE**: 알림용 서버 전송 이벤트
- **Redis Pub/Sub**: 인스턴스 간 메시지 배포

#### 검색 전략
- ElasticSearch 저장소는 `ElasticsearchRepository` 확장
- 메인 엔티티를 미러링하는 별도 검색 문서
- `BookEsAutoCompleteDocument`를 통한 자동완성 기능

### 설정 프로필
- `local`: 로컬 데이터베이스를 사용한 개발
- `dev`: 개발 환경
- `prod`: 프로덕션 환경
- `test`: H2 데이터베이스를 사용한 테스트

### 보안 아키텍처
- 리프레시 토큰을 포함한 JWT 기반 인증
- OAuth2 통합 (Google, Kakao)
- 커스텀 인증 핸들러를 가진 Spring Security
- 역할 기반 접근 제어 (`Role` enum: USER, ADMIN)

### 외부 연동
- **알라딘 API**: Spring Batch를 통한 도서 데이터 동기화
- **OpenAI API**: AI 기반 기능
- **AWS S3**: 파일 저장
- **Email**: SMTP 기반 알림

### 이벤트 기반 기능
- 도서 생성 이벤트는 ElasticSearch 인덱싱 트리거
- 설정 가능한 전략을 통한 채팅 메시지 플러싱
- 실시간 전달을 포함한 알림 시스템

### 모니터링 & 관찰 가능성
- Spring Boot Actuator 엔드포인트
- Prometheus 메트릭 내보내기
- ElasticSearch용 커스텀 헬스 체크

## 중요 사항

### 환경 설정
- API 키와 자격 증명이 포함된 `.env` 파일 필요
- 로컬 개발에는 MySQL, Redis, ElasticSearch, MongoDB 실행 필요
- JWT 시크릿과 API 키 설정 필수

### 데이터베이스 초기화
- 로컬 프로필에서 JPA DDL 자동 업데이트 활성화
- Spring Batch 스키마 초기화는 기본적으로 비활성화
- QueryDSL은 `src/main/generated`에 Q-클래스 생성

### WebSocket 설정
- 채팅 엔드포인트: SockJS 폴백을 포함한 `/ws-chat`
- GPT 엔드포인트: AI 상호작용용 `/ws-gpt`
- 사용자 인증용 커스텀 핸드셰이크 핸들러

### 테스트 전략
- 테스트 프로필용 H2 데이터베이스
- 저장소 및 서비스용 통합 테스트 제공
- WebSocket 테스트는 특별한 설정이 필요할 수 있음

## ElasticSearch 상세 구현

### 아키텍처 구조
이 프로젝트는 ElasticSearch를 활용한 고도화된 검색 시스템을 구현했습니다:

#### 검색 도메인 분리
- **Book 검색**: `book.elasticsearch` 패키지
- **Post 검색**: `post.search` 패키지 (Meeting, Report)

#### 이중 인덱스 전략
- **book-index**: 일반 검색용
- **book-index-v2**: 자동완성 전용
- **meeting**: 모임 검색용
- **report**: 독후감 검색용

### 검색 기능별 구현

#### 1. 도서 검색 (`BookEsService`)
**다중 검색 전략**:
- **전문 검색**: `MatchAllQuery` (키워드 없을 때)
- **접두사 검색**: `PrefixQuery` (title 필드)
- **부분 문자열 검색**: N-gram 토크나이저 활용 (title.ngram)
- **퍼지 검색**: `MatchQuery`에 fuzziness="AUTO" (오타 처리)

**자동완성 기능**:
- Edge N-gram 토크나이저 사용
- `BookEsAutoCompleteDocument` 별도 관리
- 최대 10개 결과 반환

#### 2. 게시글 검색 (`MeetingEsService`, `ReportEsService`)
**통일된 검색 패턴**:
- `BoolQuery`의 `should` 절 활용
- title.autocomplete (prefix 검색)
- title.ngram (부분 문자열 검색)

### 토크나이저 설정 (`settings.json`)

#### N-gram 토크나이저
```json
{
  "type": "ngram",
  "min_gram": 2,
  "max_gram": 20,
  "token_chars": ["letter", "digit"]
}
```
- 2~20자 길이의 모든 부분 문자열 생성
- 중간 문자열 검색 지원 (예: "해리" → "해리포터" 검색 가능)

#### Edge N-gram 토크나이저
```json
{
  "type": "edge_ngram",
  "min_gram": 1,
  "max_gram": 20,
  "token_chars": ["letter", "digit"]
}
```
- 앞쪽부터 1~20자 길이의 접두사 생성
- 자동완성 기능 최적화

### 인덱스 초기화 전략
- `@PostConstruct`를 통한 애플리케이션 시작 시 자동 인덱싱
- ElasticSearch 인덱스 문서 수 확인 후 조건부 실행
- MySQL → ElasticSearch 데이터 동기화

### API 엔드포인트 구조

#### 도서 검색 API (`/api/books/search`)
- `/all`: 전체 도서 페이징 조회
- `/keyword`: 키워드 검색 (페이징 지원)
- `/autocomplete`: 자동완성 (최대 10건)

#### 게시글 검색 API
- Meeting: `/api/meetings/search`
- Report: `/api/reports/search`

### 성능 최적화 기법

#### 1. 검색 쿼리 최적화
- `BoolQuery`의 `should` 절로 다중 조건 조합
- 필드별 가중치 적용 가능한 구조

#### 2. 인덱싱 전략
- 별도 자동완성 인덱스로 성능 분리
- 엔티티 변환 메서드 (`fromEntity`) 활용

#### 3. 예외 처리
- IOException 래핑하여 RuntimeException 변환
- 로깅을 통한 디버깅 지원

### 주요 특징

#### 한글 검색 최적화
- N-gram으로 한글 부분 검색 지원
- Edge N-gram으로 한글 자동완성 지원
- 오타 허용 퍼지 검색 (3글자 이상)

#### 실시간 데이터 동기화
- JPA 엔티티 생성 시 ElasticSearch 자동 인덱싱
- 개별 문서 CRUD 지원 (`indexMeeting`, `deleteMeeting`)

#### 설정 파일 분리
- `/src/main/resources/elasticsearch/` 디렉토리
- 인덱스별 매핑 및 설정 파일 관리
- settings.json, mappings.json 분리 구조

## 전체 시스템 아키텍처

### 🏗️ 시스템 아키텍처 다이어그램

![img.png](img.png)

### 🎯 핵심 UseCase 시나리오

#### 1. 감정 기반 도서 추천 플로우
```
사용자 → 감정 태그 선택 → AI 분석 → 도서 추천 → 검색 결과 → 북마크/리뷰
  ↓         ↓           ↓        ↓          ↓         ↓
Emotion → OpenAI API → Book → ElasticSearch → User → MySQL
```

**주요 단계**:
1. **감정 선택**: 사용자가 최대 5개 감정 태그 선택
2. **AI 분석**: OpenAI API로 감정 → 도서 키워드 변환
3. **검색 실행**: ElasticSearch에서 N-gram 기반 검색
4. **결과 제공**: 감정 점수 기반 정렬된 도서 목록
5. **상호작용**: 북마크, 리뷰 작성, 독서모임 참여

#### 2. 실시간 독서모임 채팅 플로우
```
모임 생성 → 채팅방 생성 → 실시간 채팅 → 메시지 저장 → 알림 전송
    ↓         ↓           ↓          ↓          ↓
  MySQL → BookChat → WebSocket → MongoDB → SSE
```

**주요 단계**:
1. **모임 생성**: 독서모임 게시글 작성 (Meeting Entity)
2. **채팅방 연결**: WebSocket 연결 및 STOMP 설정
3. **실시간 통신**: Redis Pub/Sub으로 메시지 브로드캐스트
4. **메시지 영속화**: MongoDB에 채팅 기록 저장
5. **알림 시스템**: SSE로 실시간 알림 전송

#### 3. 도서 데이터 동기화 플로우
```
스케줄링 → 알라딘 API → 데이터 처리 → MySQL 저장 → ES 인덱싱
     ↓         ↓          ↓          ↓         ↓
Spring Batch → External → Processor → Database → Search
```

**주요 단계**:
1. **배치 실행**: Spring Batch 스케줄링
2. **API 호출**: 알라딘 Open API에서 도서 데이터 수집
3. **데이터 변환**: BookItemProcessor에서 데이터 정제
4. **데이터 저장**: MySQL에 Book 엔티티 저장
5. **검색 인덱싱**: ElasticSearch에 자동 동기화

#### 4. 통합 검색 시스템 플로우
```
검색 요청 → 키워드 분석 → 다중 쿼리 → 결과 병합 → 순위 정렬
     ↓         ↓          ↓          ↓         ↓
   User → Analyzer → BoolQuery → Results → Response
```

**검색 전략**:
1. **접두사 검색**: "해리" → "해리포터" (PrefixQuery)
2. **부분 검색**: "포터" → "해리포터" (N-gram)
3. **퍼지 검색**: "해리포터" → "해뢰포터" (fuzziness)
4. **자동완성**: Edge N-gram으로 실시간 제안

### 🔄 데이터 플로우 패턴

#### Synchronous Flow (동기 처리)
- **사용자 인증**: JWT → Spring Security → Database
- **도서 검색**: ElasticSearch → MySQL 조인
- **게시글 CRUD**: Controller → Service → JPA Repository

#### Asynchronous Flow (비동기 처리)
- **실시간 채팅**: WebSocket → Redis Pub/Sub → MongoDB
- **SSE 알림**: Event → SseEmitter → Client
- **배치 작업**: Scheduler → Spring Batch → External API

#### Event-Driven Flow (이벤트 기반)
- **도서 생성**: Book Created → ElasticSearch Indexing
- **채팅방 가입**: Join Request → Notification → SSE
- **감정 분석**: Review → OpenAI → Emotion Score

### 🚀 성능 최적화 전략

#### Database Optimization
- **읽기 복제본**: MySQL 마스터/슬레이브 구조
- **캐싱 전략**: Redis로 세션 및 자주 조회되는 데이터 캐싱
- **인덱싱**: ElasticSearch로 검색 성능 향상

#### Communication Optimization
- **연결 풀링**: 데이터베이스 커넥션 풀 관리
- **비동기 처리**: 채팅, 알림 등 실시간 기능
- **배치 처리**: 대용량 데이터 일괄 처리

#### Monitoring & Observability
- **메트릭 수집**: Prometheus + Grafana
- **로그 분석**: ELK Stack (ElasticSearch + Logstash + Kibana)
- **헬스 체크**: Spring Boot Actuator