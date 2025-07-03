# WEEK 1 스프린트 데일리 스크럼

- 스프린트 기간 : `2024-09-30 ~ 2024-10-04`

## 9/30 (월)

### Github 잔디심기 기능 적용

- EChart.react Custom
    - theme builder : https://echarts.apache.org/en/theme-builder.html
    - echart-for-react 라이브러리 : https://github.com/hustcc/echarts-for-react
    - 적용 예시 1: [https://velog.io/@chojs28/React에서-ECharts-사용하기](https://velog.io/@chojs28/React%EC%97%90%EC%84%9C-ECharts-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
    - 적용 예시 2: https://velog.io/@iui9686/React-echarts
    - 적용 예시 3: https://dullyshin.github.io/2019/07/26/Echarts-heatmap/
- 깃허브 chart api : https://github.com/2016rshah/githubchart-api?tab=readme-ov-file
- **React Activity Calendar :**
    - https://www.npmjs.com/package/react-activity-calendar
    - https://grubersjoe.github.io/react-activity-calendar/?path=/docs/react-activity-calendar--docs

```json
[
  {
    "date": "2023-06-14",
    "count": 2,            // 문제 푼 횟수
    "level": 1
  },
  {
    "date": "2023-06-22",
    "count": 16,
    "level": 3
  }
]
```

### 비회원 / 회원

- 비회원
    - 문제만 볼 수 있음, 제출은 안 됨
    - Read만 됨
    - 문제 생성 클릭 시 로그인
- 회원
    - 스터디방 접근 페이지
        - 스터디 목록은 보이는데 들어가지지 않음
        - 신청도 안 됨

### 스터디방

- 스터디방 가입 시 이메일 인증 절차!? => 고려 중
- 참고링크
  - https://www.google.com/search?q=Springboot+%EC%95%8C%EB%A6%BC+sSE&rlz=1C5CHFA_enKR1067KR1068&oq=Springboot+%EC%95%8C%EB%A6%BC+sSE&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIKCAEQABgIGA0YHjIKCAIQABiABBiiBDIKCAMQABiABBiiBDIKCAQQABiABBiiBDIKCAUQABiABBiiBNIBCDY1NzRqMGo3qAIAsAIA&sourceid=chrome&ie=UTF-8
  - https://back-stead.tistory.com/105
  - https://afuew.tistory.com/22
  - https://velog.io/@no-oneho/Spring-Boot%EB%A1%9C-SSE%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%95%8C%EB%9E%8C-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0


### 알람 기능

- 내 문제집 댓글이 달렸을 때
- 내 페이지에 댓글 달렸을 때
- 스터디 가입 승인 (능동 / 수동)
    - 문제집
    - 스터디
    - 공개/비공개 - 승인 절차 필요
- 스프링부트 알림 기능
    - SSE 활용하여 알림 기능 구현하기

### MVP

- 로그인 (소셜 로그인 기능만 구현)
    - Google
    - KaKao
    - Naver
    - 로그인 후 기본 문제집 제공
- 문제집 만들기
    - 새로운 문제집 만들기 버튼 필요
    - 문제집 생성 입력란
        - 제목
        - 카테고리
        - 공개/비공개 여부
- 문제 만들기
    - 두 가지 케이스
        - 내가 직접 만들기
        - 북마크에서 내 문제 추가하기

### 미팅 일정
- 이번 주는 쉬는 날이 많아 오프라인 미팅을 이외에 온라인 미팅 일정 잡아서 프로젝트 진행
- 수요일 데일리 스크럼에서 협의


## 10/2 (수)
### MVP

- 로그인
    - Google
    - KaKao
    - Naver
    - 로그인 후 기본 문제집 제공
    - 참고
        - [[https://velog.io/@chaewon22/Spring-Security-JWT-Redis-회원가입로그인-기능-구현](https://velog.io/@chaewon22/Spring-Security-JWT-Redis-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)](https://velog.io/@chaewon22/Spring-Security-JWT-Redis-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)
    - 로그인 후 기본문제집 생성 (디폴트)
- 문제집
    - 문제집이 없으면 “**새 문제집 만들기**” 버튼 보여주기
    - 문제집 만들기
        - 새로운 문제집 만들기 버튼 필요
        - 문제집 생성 입력란
            - **제목**
            - **카테고리**
            - **공개/비공개 여부**
    - 문제집 페이지의 평가순 → 내가 푼 문제집 순으로 변경
        - 문제 풀이 완료 → count
        - 평가하기 - enum type
            - 학습하기
            - 이해완료
            - 애매해요
            - 모르겠어요
        - 컬럼 추가
            - 학습하기 → 애매하기, 완료
    - 문제집 수정
    - 문제집 삭제
- 문제
    - 문제 만들기
        - 내가 직접 만들기
    - 문제 저장하기
        - 북마크 클릭 시 내 문제집에 추가하기
            - 문제집이 없을 시
                - 새 문제집 만들기 추가하기
    - 문제 풀었을 때
        - 스터디에 추가하기 기능
            - 다중 선택으로 구현
                - 스터디 여러 개 선택 가능하도록
        - 평가하기
            - 이해 완료
            - 애매해요
            - 모르겠어요
    - 문제 수정
    - 문제 삭제
- 스터디
    - 스터디 메인페이지
        - 스터디 방 클릭 시 가입이 안 되어 있으면 가입 페이지으로 넘어감 ⇒ 모달 창으로 개발
        - 스터디 방 클릭 시 가입이 되어 있으면 스터디 방 페이지로 넘어감
    - 스터디 메인페이지 - 참여순
        - 스터디방에 가입한 회원 정보 참고
        - 카테고리 필터링
            - 최신순
            - 내 답안 제외
            - 내가 풀어야 할 문제
    - 누군가의 답변 페이지
        - 질문
        - 모범답안
        - 회원(닉네임)이 작성한 답안
        - 댓글
        - 좋아요
    - 스터디 만들기
        - 새로운 스터디 만들기 버튼 필요
    - 스터디 수정
    - 스터디 삭제
    - 스터디 생성 입력란
        - **스터디 제목**
        - **스터디 카테고리**
        - **스터디 설명**
        - 공지사항 (선택)
    - 스터디방 메인페이지에서 공지사항 수정, 삭제 가능
- Footer
    - 서비스 소개
    - DoDream Github 링크 (Word)

- 스터디방 관리자
    - 관리자만 보이는 톱니바퀴 버튼 기능 구현
    - 회원 관리
        - 회원 리스트 조회
        - 회원 상태
            - 승인 요청 (REQUEST)
            - 승인 완료 (COMPLETE)
            - 탈퇴 (WITHDRAW)
    - 방장 옮기기
        - 공지사항 안에 댓글 추가 (공지사항 댓글 테이블)
        - 회원 리스트 → 선택
        - 방장 선택된 이후에 알람
    
- 알림 (**SSE 활용)**
    - 내가 만든 문제집에 댓글이 달렸을 때
    - 내가 만든 스터디에 가입 신청을 했을 때
    - 내가 신청한 스터디에 가입 승인/거절 이 되었을 때
    - 나에게 방장 신청이 왔을 때
    - 스터디의 방장이 변경되었을 때
    
- 마이페이지
    - 공통페이지
        - 프로필 수정
        - 문제집
        - 공부한 내용 잔디 인증
    - 마이페이지
        - 내 문제집 - 페이지
            - 공개된 문제집
            - 북마크한 문제집
                - 문제 이동 기능?!
        - 내가 푼 문제들 - 페이지
        - 회원 탈퇴
            - 유저 테이블에서만 탈퇴 처리
                - WITHDRAW
                - 닉네임(inactive or 탈퇴한 사용자) 처리
        - 내가 참여중인 스터디 - 페이지
        - 공부내역
            - github 잔디와 비슷하게 구현
    - 좋아요, 댓글
        - 문제집 기준으로 보여주기
        - 좋아요 선택 스터디, 문제집 선택 가능
        - 댓글은 조회만 가능

***

### 기술 스택

- Front
    - React
    - React Router(react-router-dom)
    - tailwind CSS
    - Axios
    - Figma
- Back
    - Java 17
    - Framework
        - SpringBoot: 3.3.4
        - SpringSecurity
    - ORM
        - JPA(Java Persistence API**)**
    - DB
        - MySQL 8 버전
        - Redis : Cashing
    - 객체 스토리지 (프로필 이미지)
        - AWS S3(Simple Storage Storage)
- CI/CD
    - AWS EC2
    - Github Action
    - Docker

- 인텔리제이 Setting 관련
    - Github Wiki에 작성

- 테스트코드
    - Mockito
    - Junit

- API
    - Postman 문서로 구성

## 10/3 (목)

### 현재 진행 현황

- 요구사항 명세서 90% 진행 완료
- 디자인 90% 진행 완료
- 기술 스택 정리 완료

### 이번 주 내로 마무리 해야 할 것들

- 기술 스택 작성 (Github Wiki)
    - Front, Back 구분하여 작성
    - 참고:
        - [[https://github.com/boostcampwm-2022/web06-weview/wiki/🗂-기술-스택](https://github.com/boostcampwm-2022/web06-weview/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](https://github.com/boostcampwm-2022/web06-weview/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
- 이슈, PR 템플릿 생성
    - 이슈: [https://github.com/boostcampwm-2022/web06-weview/wiki/Git-이슈-컨벤션](https://github.com/boostcampwm-2022/web06-weview/wiki/Git-%EC%9D%B4%EC%8A%88-%EC%BB%A8%EB%B2%A4%EC%85%98)
    - PR: [https://github.com/boostcampwm-2022/web06-weview/wiki/Pull-Request-컨벤션](https://github.com/boostcampwm-2022/web06-weview/wiki/Pull-Request-%EC%BB%A8%EB%B2%A4%EC%85%98)
- 유즈케이스 60% 이상 작성
    - [[Draw.io](http://draw.io/)](http://Draw.io) 활용
- Github Project 생성 및 Workflow 구성하기
    - 백엔드 쪽 Workflow 오늘 구성할 예정
- 인텔리제이 Backend 프로젝트 생성하여 Backend Repository에 커밋하기
    - 작업하기에 앞서 이슈, PR 템플릿 미리 생성한 후에 진행
- ERD Cloud에서 DoDream DB 정보 저장소 만들기
    - https://www.erdcloud.com/d/GCgXbBq6JxGBgPGcm
- 인텔리제이 매뉴얼 작성
    - Windows 기준

### 프로젝트 Step

1. **프로젝트 기획서** : 프로젝트의 목표, 비전, 시장 조사, 주요 기능 등
    1. 지금까지 우리가 참고했던 여러 자료들을 바탕으로 알짜 내용만 정리하여 기획안에 작성
2. 요구사항 정의서 : 사용자, 이해관계자 등의 요구를 분석하여 구체적으로 정리
    1. 참고자료:
        1. https://velog.io/@juyeon/%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94-%EB%B2%95
        2. https://brunch.co.kr/@toqha7822/15
3. **요구사항 명세서** : 요구사항을 기능적 요구사항과 비기능적 요구사항으로 구분하여 상세히 명시
    1. 90% 이상 완료
4. 유스케이스 다이어그램 : 주요 기능에 대한 사용자의 상호작용을 다이어그램으로 시각화 (각 요구사항에 따른 시나리오 정의)
    1. [Draw.io](http://draw.io/)
5. 프로젝트 계획서 :
    - 전체 프로젝트의 일정
        - 9/30 ~ 11/12
    - 리소스
        - 참여 인원
        - 사용하는 OS
        - 기술스택
            - Front
            - Back
    - **인력 배분 > 10/4 (금) 정하기**
        - 담당 역할별로 구분
    - 관리 계획
        - Github에서 제공하는 Tool과 기능들을 활용하여 프로젝트 진행상황을 관리
            - Github Wiki - 프로젝트 관련 블로그 운영
            - Github Project - 프로젝트 관리
            - Github Action - CI/CD
    - WBS(Work Breakdown Structure) : 프로젝트 작업 단계별 순서 정리**
        - Github Project 생성 후 칸반 생성 시 동기화된 리스트로 정리
6. **화면 설계서** : 화면 UI 설계 및 화면 흐름 정의 (와이어프레임, 목업)
    1. Figma 로 구현 완료
7. DB 설계서 : 데이터베이스 구조 설계, 테이블 컬럼 및 관계 정의 (ERD)
    1. ERD Cloud
8. 시스템 아키텍처 다이어그램 : 시스템 구성 요소와 상호작용 다이어그램
    1. 개발, CI/CD 구조도 구현
9. API 명세서 : 백엔드 API의 상세한 스펙 정의
    1. 처음에는 Notion에 작성
    2. Postman Online Document로 구성
10. 테스트 계획서 : 각 기능별 테스트 방법과 시나리오 정의
    1. 각 기능별 테스트 일정 및 테스트 방법 + 시나리오 내용 작성
        1. 단위 테스트?!
        2. 통합 테스트?!

### 내일까지 진행되어야 할 사항

1. 프로젝트 Step 관련
    1. **인력 배분 > 10/4 (금) 정하기**
        - 담당 역할별로 구분
    - ERD
    - API 명세서
2. backend, frontend 리포지토리에 기본 프로젝트 푸시



## 10/4 (금)

### 이번 주 내로 마무리 해야 할 것들

- API 명세서 작성 (50%)
- **기술 스택 작성 (Github Wiki**)
    - Front, Back 구분하여 작성
    - 참고:
        - [[https://github.com/boostcampwm-2022/web06-weview/wiki/🗂-기술-스택](https://github.com/boostcampwm-2022/web06-weview/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](https://github.com/boostcampwm-2022/web06-weview/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
- **이슈, PR 템플릿 생성 (완료)**
    - 이슈: [https://github.com/boostcampwm-2022/web06-weview/wiki/Git-이슈-컨벤션](https://github.com/boostcampwm-2022/web06-weview/wiki/Git-%EC%9D%B4%EC%8A%88-%EC%BB%A8%EB%B2%A4%EC%85%98**)
    - PR: [https://github.com/boostcampwm-2022/web06-weview/wiki/Pull-Request-컨벤션](https://github.com/boostcampwm-2022/web06-weview/wiki/Pull-Request-%EC%BB%A8%EB%B2%A4%EC%85%98)
- **유즈케이스 60% 이상 작성**
    - [[Draw.io](http://draw.io/)](http://Draw.io) 활용
- **Github Project 생성 및 Workflow 구성하기**
    - https://github.com/orgs/DoDreamTeam/projects/8/views/2
    - 이슈 템플릿, PR 템플릿 생성 관련 내용 참고
        - https://jjang-j.tistory.com/79
    - 개발 진행 절차
        - **이슈 생성 (2가지 방법)**
            - 깃허브 프로젝트에서 이슈 전환 후 이슈 컨벤션 적용한 내용 작성 후 이슈를 생성
            - 이슈에서 템플릿 선택 후 이슈 컨벤션 적용한 내용 작성하여 이슈 생성
        - 개발 루틴
            - 백로그 생성(기능별) → 이슈 생성 → IDE에서 새 브랜치(dev) 생성 후 이동 → 개발 → 커밋 컨벤션 적용한 메시지 작성 후 커밋 → 푸시 → PR(PR 컨벤션 적용한 내용 작성) → dev or Main 브랜치로 Merge
- 프로젝트 Step 관련
    1. **인력 배분 > 10/4 (금) 정하기 > 10/7 (월) 정하기**
        - 담당 역할별로 구분
        - 분류 - 예정 (확정 X)
            - 문제집 (정서연)
            - 스터디 (하민성)
            - 마이페이지 (박진국)
                - 프로필 사진 - AWS S3 적용
            - 로그인
    - ERD
- ERD Cloud에서 DoDream DB 정보 저장소 만들기
    - https://www.erdcloud.com/d/GCgXbBq6JxGBgPGcm
- 인텔리제이 매뉴얼 작성
    - Windows 기준

### 프로젝트 Step

1. **프로젝트 기획서** : 프로젝트의 목표, 비전, 시장 조사, 주요 기능 등
    1. 지금까지 우리가 참고했던 여러 자료들을 바탕으로 알짜 내용만 정리하여 기획안에 작성
2. 요구사항 정의서 : 사용자, 이해관계자 등의 요구를 분석하여 구체적으로 정리
    1. 참고자료:
        1. [[https://velog.io/@juyeon/요구사항-정의서-작성하는-법](https://velog.io/@juyeon/%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94-%EB%B2%95)](https://velog.io/@juyeon/%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94-%EB%B2%95)
        2. https://brunch.co.kr/@toqha7822/15
3. **요구사항 명세서** : 요구사항을 기능적 요구사항과 비기능적 요구사항으로 구분하여 상세히 명시
    1. 완료
4. 유스케이스 다이어그램 : 주요 기능에 대한 사용자의 상호작용을 다이어그램으로 시각화 (각 요구사항에 따른 시나리오 정의)
    1. [Draw.io](http://draw.io/)
5. 프로젝트 계획서 :
    - 전체 프로젝트의 일정
        - 9/30 ~ 11/12
    - 리소스
        - 참여 인원
        - 사용하는 OS
        - 기술스택
            - Front
            - Back
    - **인력 배분 > 10/4 (금) 정하기**
        - 담당 역할별로 구분
    - 관리 계획
        - Github에서 제공하는 Tool과 기능들을 활용하여 프로젝트 진행상황을 관리
            - Github Wiki - 프로젝트 관련 블로그 운영
            - Github Project - 프로젝트 관리
            - Github Action - CI/CD
    - WBS(Work Breakdown Structure) : 프로젝트 작업 단계별 순서 정리**
        - Github Project 생성 후 칸반 생성 시 동기화된 리스트로 정리
6. **화면 설계서** : 화면 UI 설계 및 화면 흐름 정의 (와이어프레임, 목업)
    1. Figma 로 구현 완료
7. DB 설계서 : 데이터베이스 구조 설계, 테이블 컬럼 및 관계 정의 (ERD)
    1. ERD Cloud
8. 시스템 아키텍처 다이어그램 : 시스템 구성 요소와 상호작용 다이어그램
    1. 개발, CI/CD 구조도 구현
9. API 명세서 : 백엔드 API의 상세한 스펙 정의
    1. 처음에는 Notion에 작성
    2. Postman Online Document로 구성
10. 테스트 계획서 : 각 기능별 테스트 방법과 시나리오 정의
    1. 각 기능별 테스트 일정 및 테스트 방법 + 시나리오 내용 작성
        1. 단위 테스트?!
        2. 통합 테스트?!

### 다음 주까지 진행되어야 할 사항

- API 명세서 작성 (50%)
- **기술 스택 작성 (Github Wiki**)
    - Front, Back 구분하여 작성
    - 참고:
        - [[https://github.com/boostcampwm-2022/web06-weview/wiki/🗂-기술-스택](https://github.com/boostcampwm-2022/web06-weview/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](https://github.com/boostcampwm-2022/web06-weview/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
- **유즈케이스 60% 이상 작성**
    - [[Draw.io](http://draw.io/)](http://Draw.io) 활용
- **인력 배분 > 10/4 (금) 정하기 > 10/7 (월) 정하기**
    - 담당 역할별로 구분
    - 분류 - 예정 (확정 X)
        - 문제집 (정서연)
        - 스터디 (하민성)
        - 마이페이지 (박진국)
            - 프로필 사진 - AWS S3 적용
        - 로그인
- ERD 구성
    - ERD Cloud에서 DoDream DB 정보 저장소 만들기
        - https://www.erdcloud.com/d/GCgXbBq6JxGBgPGcm


