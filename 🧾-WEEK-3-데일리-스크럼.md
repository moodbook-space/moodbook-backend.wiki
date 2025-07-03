# WEEK 3 스프린트 데일리 스크럼

- 스프린트 기간 : `2024-10-14 ~ 2024-10-18`

## 10/14 (월)

### 주간 업데이트
- 테스트 DB 설치
  - 로컬 PC에 설치
  - https://github.com/DoDreamTeam/Backend/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-DB-%EC%84%A4%EC%B9%98

### 기타 작업

- 테스트 코드 관련 스켈레톤 코드 작성 (하민성)
- 백로그에 작업할 내용 추가하기 (정서연, 하민성)
- 깃 컨벤션 정리 (하민성)
    - feat convention
    - PR convention
    - approval 설정
        - back
        - front
- backend project (박진국)
    - 백로그 작성

### 이번 주 목표

- 디자인
   - 메인 페이지
   - 문제집 메인 페이지
   - 스터디 메인 페이지
   - 마이 페이지

- 메인 페이지
  - 인기 문제집, 인기 스터디 조회

- 문제집
  - 문제집 전체 조회
  - 카테고리별 전체 조회
  - 검색 조회
  - 최신순, 북마크많은순 조회

- 스터디
  - 스터디 전체 조회
  - 카테고리별 스터디 조회
  - 검색 조회

- 마이 페이지
  - 상세 정보 조회


## 10/15 (화)
- 핵심 기능
    - 소셜 로그인 구현 - 하민성, 박진국
    - 캐싱 (Redis 활용) - 하민성
        - [[https://hstory0208.tistory.com/entry/Spring-Redis-Redis-cache를-적용해-조회-성능-개선-방법](https://hstory0208.tistory.com/entry/Spring-Redis-Redis-cache%EB%A5%BC-%EC%A0%81%EC%9A%A9%ED%95%B4-%EC%A1%B0%ED%9A%8C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0-%EB%B0%A9%EB%B2%95)](https://hstory0208.tistory.com/entry/Spring-Redis-Redis-cache%EB%A5%BC-%EC%A0%81%EC%9A%A9%ED%95%B4-%EC%A1%B0%ED%9A%8C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0-%EB%B0%A9%EB%B2%95)
    - 마이페이지 깃허브 잔디 - 박진국
    - 페이지네이션 (Redis 활용)  - 정서연, 하민성, 박진국
    - 일괄 삭제 (Spring Batch) - 하민성

### 테스트 환경 세팅

- 자기 PC에 backend, frontend 세팅
    - clone repository
    - local 환경 따로 생성 - 실제 개발은 여기서하고 완료되면 clone repository에 복사하는 방식으로 진행
- test 코드 생성 팁 공유
    - https://mangkyu.tistory.com/270
- application.yml 분리 (추후 진행 예정)
    - https://maiplesyrup.tistory.com/88

### 내가 학습한 내용 위키에 작성

- 오늘부터 내가 학습한 내용은 꼭 위키에 작성
- 하루에 게시글 하나 작성을 목표

### PR 내역 확인

- 주말 혹은 평일 오후 6시 이후에 개발 후 PR 내역이 있는 경우 회의 시간 또는 주말 번개 미팅 때 확인

### 개발 환경 세팅

- DB 테스트 관련하여 해당 내용 참고
    - ddl-auto: https://colabear754.tistory.com/136
    - 지연로딩, 즉시로딩
        - N + 1 문제 관련 내용 포함 (https://coding-ha-da.tistory.com/90)
        - https://velog.io/@k_ms1998/JPA-%EC%A7%80%EC%97%B0-%EB%A1%9C%EB%94%A9fetchFetchType.LAZY

- 참고할 스켈레톤 코드
    - 실습 때 진행했던 rest_blog 프로젝트

### 개발 순서

- 도메인 설계 → 컨트롤러 → 리포지토리 → 서비스
    - 각 계층별 테스트 코드 필요
        - repository
        - service
        - controller
        - config - 추후에 (이번 주말에 진행)
        - batch - 추후에 (이번 주말에 진행)

### 페이지네이션

- 이번 주중으로 페이지네이션 테스트


## 10/16 (수)

### application.yml 분리

- application.yml 서버별로 분리
    - https://maiplesyrup.tistory.com/88

### 카테고리(문제집, 스터디, 기타) 색상 정하기

- CS(파란색)
- 자격증(연두색)
- 기타(노란색)

### 스터디 메인 페이지 버튼 유형 정하기 (진행 중)

- 신청
- 승인 대기중
- 참여중

### 메인페이지 배너 설정(슬라이드 3개)

- 홈페이지 설명
- 문제집
- 스터디


## 10/17 (목)

### PR 확인

- MyPage 디자인

### 개발 현황 체크

- 정서연
    - 메인페이지 디자인
    - 문제집 메인페이지 디자인
    - 문제집 전체 조회 테스트 코드 및 기능 구현
- 하민성
    - 스터디 전체 조회 기능 테스트 완료
    - 스터디 레포지토리 쪽 테스트 코드 작성
        - 전체 조회
        - 카테고리별 조회 확인
    - 로그인 기능 구현 중 => 소셜 로그인 (Naver, Kakao, Google) 구현 완료
- 박진국
    - 마이페이지 디자인
        - 깃허브 잔디 기능 디자인
        - 프로필 조회
        - 문제집 목록 조회

### 수행일지 작성
- 한 주간 진행했던 내용 정리


## 10/18 (금)

### 수행일지 작성 현황

- 한 주간 진행했던 내용 정리
- 2주차에 3주차 진행내용을 작성한 것으로 확인
    - 버전 복구해서 3주차로 변경하여 작성 가능 여부 확인
- 수행일지 작성 내용 확인
- 강사님 멘토링 내역 확인 아직 안 하심

### PR 확인 및 frontend & backend git pull 하여 작업내역 업데이트

- feature/#35
- feature/#36

### 개발 현황 체크

- 정서연
    - 카테고리별 조회 어제 끝나서 오전 안에 issue 생성하고 커밋해서 PR 남기고 카톡하면 두 분 중 시간 나시는대로 merge 해주시면 감사하겠습니다
    - 로그인 PR 진행 후에 제가 프론트단에서 로그인 진행할 예정입니다
- 하민성
    - 스터디 전체 조회 기능 테스트 완료
    - 스터디 레포지토리 쪽 테스트 코드 작성 (완료)
        - 전체 조회
        - 카테고리별 조회 확인
    - 로그인 기능 구현 - Redis 캐싱 쪽도 구현 완료
        - 이슈 생성 후에 PR 진행할 예정 ⇒ 완료
    - 스터디 메인 페이지 디자인 구현 완료
- 박진국
    - 유저 정보 조회 테스트 코드 작성
    - 문제집 페이지 기능, 테스트 코드 작성 할게요

### 예외 처리

- 공통 패키지에 에러 관련 예외 처리 클래스와 ErrorCode 관련 Enum 파일 구성

