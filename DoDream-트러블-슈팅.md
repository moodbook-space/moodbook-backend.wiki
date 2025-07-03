
## 1. For queries with named parameters 에러
|에러 내용|해결|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/9426beca-7f54-43a8-b09c-7716b9f7ca4b" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/888c1c66-f489-483b-a386-e8fd7b5e2d48" />|
- 컴파일 하는 과정에 다음과 같은 메세지가 뜨면서 에러가 발생하였습니다.
- 에러의 내용을 찾아보니 java 8버전 이상에서는 jpql 사용시에 파라미터에 스프링 데이터가 제공하는 @Param을 명시해야 된다는 내용이었습니다.
- 작성한 JPQL 구문의 파라미터 부분에 Spring에서 제공하는 @Param 어노테이션을 붙여서 해결하였습니다.

<br/>

## 2. 직렬화/역직렬화 이슈
### 이슈 내용
![image](https://github.com/user-attachments/assets/eee9e067-a6be-4221-9cc5-f4e9d188cb46)

<br/>

|해결 내용 1|해결 내용 2|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/72e89b8e-3982-4068-b444-ce8248d4c2f5" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/a7eeadd1-145c-4c1e-b297-085e765af5a9" />|

- Spring Application을 실행하는 과정에서 "Java 8 data/time type..." 에러 메세지가 발생하였습니다.
- Java 8 부터 추가된 LocalDateTime 항목을 제대로 직렬화 or 역직렬화를 못하는 현상으로 확인되었습니다.
- JSON 데이터로 직렬화/역직렬화를 할 수 있는 의존성 라이브러리를 추가한 후 @JsonSerialize(직렬화), @JsonDeserialize(역직렬화), @JsonFormat(원하는 형태의 LocalDateTime 설정) 어노테이션 사용 후 프론트엔드와 백엔드가 날짜/시간 데이터를 정상적으로 주고 받을 수 있었습니다.

<br/>

## 3. Unsatisfied dependency expressed through constructor parameter 0 에러
### 이슈 내용
|에러 메세지|
|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/4890febc-231f-453b-88c4-0316aa23ff88b" />|
- 문제집 댓글 조회 기능을 구현하던 중에 다음과 같은 에러가 발생하였습니다.

<br/>

### 코드 상황
|BookCommentLikeRepository|BookCommentLike entity|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/3eddf705-2fcc-4728-86fb-4dbe0cb272ea" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/9d0b126c-3efc-4479-b952-695380712cda" />|

- commentId라고 정의되어 있는 것을 보지 못하고 bookCommentId라고 작성한 부분을 확인하였습니다.

<br/>

### 수정된 코드
|BookCommentLikeRepository|
|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/e7a50bd7-853d-4fa5-91be-fcb3a2739600" />|
- repository를 수정하고 나니 정상적으로 기능이 동작됨을 확인하였습니다.

<br/>

## 4. 페이지네이션 이슈
### 이슈 내용
![image](https://github.com/user-attachments/assets/5fdd8a1b-ac2f-4b9a-88f5-8a5ae826131f)
![image](https://github.com/user-attachments/assets/00866f2e-8799-458e-b96f-da1771814ea3)
- 페이지네이션 구현 과정에서 다음과 같은 로그를 확인하였습니다.
- 현재 프로젝트는 Spring 3.3.4 버전을 사용 중인데 Spring 3.3 에서 Page 인터페이스 직렬화 문제로 인해 새로 들어온 스펙임을 확인하였습니다.

|AS-IS|TO-BE|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/9fcc0d35-816b-48a9-bf90-a9ccb5627bb2" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/1aaea182-805d-4016-aadb-12c4d2ad537b" />|
- 기존 페이지네이션 양식에 비해 훨씬 더 간소화 되었음을 확인하였으며 프론트 연동도 정상적으로 잘 되었습니다.

<br/>

## 5. 레디스 + 페이지네이션 이슈
### 이슈 내용
![image](https://github.com/user-attachments/assets/8083a051-3499-4ee1-895f-33f7bd1b77d4)

|해결 내용 1|해결 내용 2|
|:---:|:---:|
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/6cf2a088-fa97-4fae-b6c6-ad70e9e5d7c7" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/ed542803-c993-4122-94e6-512bd68da63c" />|
- Redis 캐싱하는 과정에서 JSON 역직렬화 에러가 발생하였는데 PageImpl 클래스에 기본 생성자가 없어서 객체 등의 데이터를 JSON으로 처리해주는 Jackson 라이브러리가 역직렬화하지 못해 에러가 발생하였습니다.
  - Redis의 Page 객체를 캐싱할 때 PageImpl 클래스가 역직렬화 되지 않았습니다.
- 커스텀 Page 클래스 CustomPageImpl을 만들어 JSON 역직렬화가 가능하도록 작성하였습니다(해결 내용 1).
  - 참고링크: https://kimdozzi.tistory.com/291

<br/>

## 6. SSE 통신 에러
|해결 내용 1|해결 내용 2|
|:---:|:---:| 
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/409d7e52-39f9-44a9-9b4d-13bd004b3485" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/7e7b3b64-934c-44b2-8580-b072aef4888a" />|
- SSE(Server-Sent-Event)는 지속 연결이 되어 있어야 하는데, Nginx에서 백엔드 WAS로 요청을 보낼 때 HTTP/1.0 을 사용하고 Connection: close 헤더를 보내주기 때문에 SSE가 제대로 동작하지 않는 이슈가 발생하였습니다.
- proxy_set_header Connection 을 'keep-alive' 로 설정하였으며 추가적으로 proxy_http_version을 1.1로 설정하였습니다.
- JPA에서 open-in-view 속성을 true로 설정하면 HTTP Connection이 열려 있는 동안 DB Connection도 같이 열려있기 때문에 이 경우 클라이언트가 SSE 연결 요청을 하는 순간 DB 커넥션이 고갈될 수 있기에 open-in-view를 false로 설정하여 사전에 발생할 수 있는 이슈 가능성을 차단하였습니다.


<br/>

## 7. 알림 메세지 오류
|문제 내용 1|문제 내용 2|
|:---:|:---:| 
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/dab657ce-e173-45f7-af64-dbfb63fd72f9" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/5321275a-d635-4837-91d3-bdc0e0b88ae5" />|
- 배포를 한 이후에 알림 메세지가 제대로 확인되지 않는 이슈를 확인하였습니다.
  - "com.dodream.book.entity..." 내용 확인
- 확인해보니 데이터가 객체 형식이어서 메세지 내용이 제대로 확인되지 않는 이슈였습니다.

|해결 내용 1|해결 내용 2|
|:---:|:---:| 
|<img width="600" alt="image" src="https://github.com/user-attachments/assets/2abd71e9-f840-45ff-9f50-766c2a56d063" />|<img width="600" alt="image" src="https://github.com/user-attachments/assets/b778bcb0-abbd-492d-b64a-1685d97a6b60" />|
- 객체 형식으로 나오지 않도록 코드를 수정하였습니다.
  - studyAnswer.getUserAnswer().getQuestion().getQuestion()
- question 필드 값만 반환하도록 코드를 수정하였습니다.

