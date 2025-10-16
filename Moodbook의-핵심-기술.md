
## Spring Batch 활용한 알라딘 OpenAPI 데이터 처리

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/a067f3d4-2220-4ea1-8e64-a79390488a06" />

Chunk-Oriented Processing 방식을 적용해 알라딘의 OpenAPI 데이터를 배치 단위로 분할 처리.

### 문제 및 접근방식
1. 알라딘 OpenAPI 를 통해 대량의 도서 데이터를 안정적으로 수집해야 했음  
2. 단일 호출 시 호출 제한 횟수, 네트워크 오류, 대규모 데이터 저장 시 트랜잭션 이슈 발생  

➡️ 해결: Spring Batch의 **Chunk-Oriented Processing** 방식을 도입하여 안정적 데이터 처리 구조 설계

### 해결 방법 및 처리 흐름

<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/e71249dc-6523-46c7-9f86-d494397d2e99" />

- **Reader → Processor → Writer 구조**
  - Reader: 알라딘 OpenAPI 데이터를 페이징 단위로 수집  
  - Processor: 수집 데이터 정제, 검증, 중복 제거  
  - Writer: 가공 데이터 DB에 Chunk 단위 Bulk Insert/Update  
- Chunk 단위 Commit 으로 트랜잭션 안정성 확보  
- 오류 발생 시 Retry/Skip 정책 적용  

### 사용한 필드와 테스트 결과

**❓ 도서번호 필드를 isbn이 아닌 isbn13으로 도입하는 이유**

- 알라딘 OpenAPI에서 같은 도서라도 isbn과 isbn13 둘 다 포함되어 있는 경우가 많음
- isbn은 일부 출판물에서 누락되거나 동일 도서임에도 다른 값이 들어갈 수 있음
- isbn13은 모든 도서에 유일하게 부여되는 식별자이므로 isbn이 아닌 isbn13으로 결정

### 성과 및 효과
1. Chunk-Oriented Processing 기반으로 1,000권 이상의 도서 데이터 안정적으로 저장
2. 재시도 및 예외 처리 전략 덕분에 API 오류와 네트워크 불안정 상황 대비한 도서 데이터 수집 가능
3. 대규모 데이터 환경을 고려한 고가용성과 확장성 있는 데이터 수집 파이프라인 구축

<br/>

## QueryDSL 기반 성능 최적화 및 N+1 문제 해결 (100% 기여)

<img width="978" height="446" alt="image" src="https://github.com/user-attachments/assets/95b3b48e-6e50-4ebd-9b63-d84432db2cc8" />

```java
/**
   * Recommendation (기준: 알라딘 평점순 - 높은 순으로)
   **/
  @Override
  @Transactional(readOnly = true)
  public Page<BookResponse> getRecommendedBooks(Pageable pageable, Long memberId) {
    QBook book = QBook.book;

    // 로그인 안 한 경우 처리
    if (memberId == null) {
      throw BaseException.UNAUTHORIZED_ACCESS;
    }

    List<Book> content = queryFactory
        .selectFrom(book)
        .leftJoin(book.bookCount).fetchJoin()
        .orderBy(
            book.reputation.desc().nullsLast(),         // 1차 정렬: 평점
            book.createdAt.desc()                       // 2차 정렬: 생성일
        )
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .fetch();

    // count 쿼리 생략 시에도 동작은 가능하지만 정확한 totalCount가 필요하면 아래 포함
    Long total = queryFactory
        .select(book.count())
        .from(book)
        .fetchOne();

    return PageableExecutionUtils.getPage(
        content.stream().map(BookResponse::from).toList(),
        pageable,
        () -> total != null ? total : 0L
    );
  }
```

### 문제 및 접근방식
- 회원별 최근 조회한 도서를 불러올 때 Book(도서)과, BookCount(책 조회 수) 연관 엔티티가  지연 로딩으로 인해 N+1 쿼리 발생
- 도서 1개 조회 시 Review/Count 등 추가 쿼리 발생하여 쿼리 수가 급증하여 성능 저하 발생

➡️ 해결: **QueryDSL + Fetch Join** 적용

<br/>

### 해결 방법 및 처리 흐름
- QueryDSL + Fetch Join 적용
  - recentBookView(최근 조회한 도서) -> Book(도서) -> BookCount(도서 조회 수) 를  한 번의 쿼리로 로딩
  - Pageable 활용한 페이징 처리 및 PageImpl로 전체 count 쿼리 분리
- 예외 처리 및 안정성 확보
  - 잘못된 입력(memberId 가 null)인 경우 예외 처리
  - DB 접근 중 오류 발생 시 로깅 및 사용자 정의 예외 반환
 
<br/>

### 성과 및 효과
- 쿼리 최적화: 기존 다중 쿼리(N+1) -> 단일 쿼리로 축소
- 성능 개선: API 응답 속도 및 DB 부하 감소
- 유지보수성 향상: QueryDSL로 조건/정렬을 명시적으로 작성하여 가독성과 확장성을 확보

<br/>

## SSE 활용한 독서모임 가입 알림 기능 개발

<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/07f50faf-241e-403c-9bba-25db947ee56d" />

### 문제 및 접근방식
- 독서모임(Chat Service) 가입에 대한 요청을 실시간으로 확인해야 한다는 요청사항이 있었음
- WebSocket 대비 구현 리소스가 크지 않고 ‘가입 신청/승인/거절’ 같은 알림을 실시간으로 전달하기에 적합하다고 판단하여 SSE를 활용  

<br/>

### 해결 방법 및 처리 흐름

<img width="1000" height="230" alt="image" src="https://github.com/user-attachments/assets/072670f9-ff2d-499d-92bc-604a7466b8b8" />

- 클라이언트는 EventSource를 통해 `/api/notifications/subscribe` 엔드포인트에 연결하고, 서버에서 발생하는 알림을 수신
- NotificationController는 구독 요청을 받아 `SseEmitter`를 생성하고 EmitterRepository에 등록
- 독서모임에서 가입 신청/승인/거절 이벤트 발생 시 `ChatService`가 이를 감지
- 해당 이벤트는 NotificationService로 전달되어 구독자 정보를 조회하며 `SseEmitter.send()`를 통해 이벤트가 실시간으로 클라이언트에게 전송됨  

<br/>

### 테스트 및 핵심 구현 내용

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/33faa2dc-b909-40e9-bf8b-085394b58a49" />

- 구독 API: `/connect` 호출 시 SSE 채널 연결  
- emitter 관리: 연결/타임아웃 시 정리, lastEventId 이후 이벤트 재전송  
- 알림 JSON 전송, 실패 시 emitter 제거 및 로그 기록  

<br/>

## CI/CD, 모니터링 시스템 구축

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/c515472f-f6ef-4072-974e-7db0dba4e46f" />

사용자 요청은 Route53 → Nginx → React → Spring Boot 서버로 전달.  
Spring Boot는 Redis, MySQL, MongoDB 활용.  
배포는 **Jenkins + GitHub Actions + Docker + AWS**로 자동화.  
로그/모니터링은 **ELK + Prometheus + Grafana** 기반.

### CI/CD 구축 배경

<img width="1298" height="620" alt="image" src="https://github.com/user-attachments/assets/e6a8cb19-85f2-4251-9a65-8aa14bfcd484" />

<img width="609" height="136" alt="image" src="https://github.com/user-attachments/assets/f4d8ff31-c4ab-408d-a664-40e1145d12c1" />

<br/>

### 부하 분산을 위한 EC2 환경 분리

- 단일 서버에 부하가 집중되어 발생할 수 있는 장애 방지를 위해 3대의 EC2를 운영 
- Jenkins EC2를 t3.medium 으로 구성한 이유는 t3.small 유형으로 EC2를 운영할 경우 메모리 부족 이슈로 인해 Jenkins가 제대로 동작하지 않는 문제가 발생하여 t3.small 에서 t3.medium 으로 전환
- Spring Boot와 연계된 도메인과 그에 대한 데이터 처리량이 많아질 것을 고려하여 t3.small 대신 t3.medium 유형으로 사용
- ELK와 Grafana, Prometheus 같은 경우 차지하는 메모리 비중이 크다 보니 t3.medium 보다 t3.large가 적합하다고 판단
- RDS, Atlas, ElasticCache를 활용하여 RDB와 NoSQL의 데이터가 한 곳에 저장되지 않도록 처리

<br/>  

### 개선할 점
1. **로드 밸런싱 강화**: AWS ALB/NLB + Auto Scaling Group  
2. **대용량 대응**: Redis 분산 캐시 확장, RDS Read Replica  
3. **모니터링 알림**: Prometheus + Grafana Alert 규칙 적용  

<br/>

## Frontend CI/CD

- Nginx reverse proxy 로드 밸런싱

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/c1978abd-d0ee-42a6-a39a-333d3e4bfc72" />

<br/>
  
- HTTPS 인증 적용  

<img width="916" height="390" alt="image" src="https://github.com/user-attachments/assets/9be7140e-334e-4572-bb2c-8220d810c755" />

<br/>

- GitHub Actions workflow로 자동 배포 + Discord Webhook 알림 

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/6a1b1b8d-045a-49dc-9258-19288269895b" />
 

<br/>

## Backend CI/CD

<img width="942" height="758" alt="image" src="https://github.com/user-attachments/assets/2498a247-1ed1-4e3f-8c21-fc60c27d43d2" />

<img width="964" height="304" alt="image" src="https://github.com/user-attachments/assets/35b5adba-0742-477b-bcbc-00515fb8118c" />

- Jenkins script 작성하여 Moodbook-jenkins EC2에 자동 배포 진행 
- Jenkins 배포에 필요한 플러그인 설치
- Jenkins EC2의 public key를 배포 대상 EC2인 Moodbook-server에 등록
- Discord Webhook을 통해 배포 성공/실패 알림 이벤트 구성 

<br/>

## ELK 기반 로그 수집

<img width="980" height="1104" alt="image" src="https://github.com/user-attachments/assets/d7f28792-3502-4144-a4c4-6c82b4e5362b" />

- ELK(ElasticSearch + Logstash + Kibana) 를 활용한 Spring Boot의 로그 수집 및 모니터링
- Spring Boot 실행 시 실시간으로 발생하는 이슈 및 이벤트 현황 확인 가능
- 도서 조회 비율에 대한 book-index 를 파이 차트 형태로 확인 가능
- Filebeat를 도입하여 app.log 파일을 Logstash가 SpringBoot EC2로 전송하도록 설정

<br/>

### FileBeat 도입 배경

<img width="964" height="92" alt="image" src="https://github.com/user-attachments/assets/2205438e-98e1-4d5f-8513-dbdc181e42e8" />

<img width="615" height="171" alt="image" src="https://github.com/user-attachments/assets/64c4c9a7-ffed-44e1-bc51-4694ab82ee39" />

EC2 구축 환경을 고려했을 때 Spring Boot EC2와 ELK EC2가 서로 다른 환경에 있으므로 Filebeat 를 설치하여<br> app.log 파일을 Logstash가 SpringBoot EC2로 전송할 수 있도록 진행

## 모니터링

<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/a345e3ab-f216-4873-b604-e95d76facc65" />

- 애플리케이션의 JVM 메트릭(CPU, 메모리, GC, 스레드 상태 등)을 Grafana 대시보드로 시각화하여 성능 병목과 장애 발생에 대비
- Garbage Collection, Class Loading, Thread States 등의 지표 수집 및 분석 => 자원 사용 패턴 추적 + 안정적인 애플리케이션 운영을 위한 최적화

<br/>

## 메모리 이슈 해결

<img width="964" height="382" alt="image" src="https://github.com/user-attachments/assets/f5849123-df39-4589-9e86-2f63e0ad93c2" />

<img width="613" height="123" alt="image" src="https://github.com/user-attachments/assets/cdb1e851-b05a-4f2d-b1de-137cfe0a6581" />

### Swap 파일 설정 + JVM 메모리 최적화

<img width="976" height="444" alt="image" src="https://github.com/user-attachments/assets/d36d7c1f-f5c1-4b4d-80c3-bf468da76636" />

- ELK EC2 메모리 부족 → Swap 파일 설정 + JVM 메모리 최적화



<br/>

## 회고

Moodbook 프로젝트를 통해 OpenAPI 데이터 처리, 실시간 알림, CI/CD 및 모니터링 구축 등 실제 서비스 운영 환경에 가까운 다양한 기술을 경험할 수 있었지만 실제 대규모 트래픽에서의 Soak Test(장기적인 부하 테스트) 및 Chaos Engineering을 통한 장애 대응 검증을 진행하지 못한 게 아쉬움으로 남음


### 좋은 점
1. QueryDSL + Fetch Join으로 N+1 문제 해결  
2. Spring Batch로 알라딘 OpenAPI 대용량 데이터 안정적 수집  
3. Jenkins, GitHub Actions, Nginx, Docker 기반 CI/CD 구축  
4. ELK, Grafana, Prometheus 활용한 모니터링 시스템 구축  
5. Git 컨벤션/그라운드 룰 설정으로 팀워크 강화  

<br/>

### 아쉬운 점
1. SSE 알림은 백엔드만 구현, 프론트 연동 미흡  
2. ElasticSearch 활용을 다양하게 확장하지 못함  
3. Soak Test, Chaos Engineering 같은 실 서비스 검증 미흡  


