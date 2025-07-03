# WEEK 2 스프린트 데일리 스크럼

- 스프린트 기간 : `2024-10-07 ~ 2024-10-11`

## 10/7 (월)
### 체크리스트 간략하게 정리

- [x]  디자인 구현
- [x]  Github 위키, 프로젝트 생성
- [x]  Branch 전략
- [x]  깃 컨벤션 (Commit, Issue, PR)
- [x]  기술 스택 작성 완료
- [x]  이슈, PR 템플릿 구성 (Front 쪽 HTML/CSS 관련 이슈 템플릿 구성 필요)
- [x]  IDE 활용 (인텔리제이로 통일)
- [x]  Ground Role
- [x]  협업 가이드 작성
- [x]  코드 리뷰 문화 작성
- [x]  인텔리제이 단축키 관련 페이지 작성
- [x]  데일리 스크럼, 주간 스프린트, 주간 회고록 양식 정리
- [x]  요구사항 명세서 작성

### IntelliJ Ultimate Version 설치 (10/11 설치)

- 처음 설치 시 평가판으로 30일 사용 가능
- 30일 이후 청구되는 금액은 스터디 지원 비용으로 결제

### IntelliJ Plugin

- 참고: 
  - https://velog.io/@jwkwon0817/IntelliJ-%EC%B6%94%EC%B2%9C%ED%95%98%EB%8A%94-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8
    - Atom Material icons
        - 파일이나 폴더의 아이콘을 이름에 맞게 바꿔주며 사이드 메뉴에서 클래스, 함수 등을 구분할 수 있게 해준다.
    - GitToolBox
        - 코드 옆에 누가 언제 커밋을 했는지에 대한 정보를 표시해준다.
    - Gitmoji Plus: Commit Button
        - Github 커밋하는 곳에서 이모지를 간편하게 사용할 수 있다.
        - https://code-boki.tistory.com/183

### Backend Convention

[https://github.com/DoDreamTeam/Backend/wiki/Convention:-Back‐End](https://github.com/DoDreamTeam/Backend/wiki/Convention:-Back%E2%80%90End)

### 개발 루틴

- Github 프로젝트에 백로그 생성(기능별) → 이슈 생성 or 전환 → IDE에서 새 브랜치(dev) 생성 후 이동 → 개발 → 커밋 컨벤션 적용한 메시지 작성 후 커밋 → 푸시 → PR(PR 컨벤션 적용한 내용 작성) → dev or Main 브랜치로 Merge

### 작업 루틴

- [https://github.com/DoDreamTeam/Backend/wiki/💻-개발-블로그](https://github.com/DoDreamTeam/Backend/wiki/%F0%9F%92%BB-%EA%B0%9C%EB%B0%9C-%EB%B8%94%EB%A1%9C%EA%B7%B8)
- 주차별로 프로젝트 진행 시 학습한 내용들은 개인 블로그 혹은 Github Wiki에 작성한다.
    - 개인 블로그 링크를 Github Wiki에 업로드 하는 형태로 작업해도 상관없다.
- 이번 주부터 개인 회고록 작성
    - 프로젝트 진행을 하면서 느낀 점이나 혹은 공부해야 하는 것 등 프로젝트와 관련된 주제를 가지고 자유롭게 작성한다.
    - 최소한 주제 하나를 선정하여 관련 내용을 작성하는 것을 목표로 한다.
    

### feature 브랜치 자동 삭제 (Front, Back 설정 완료)

- 리포지토리 Settings 에서 다음과 같이 설정
    - feature 브랜치는 삭제해주는 게 좋다.
    - 복원이 언제든지 가능하다.
    - feature 브랜치 개발이 끝나면 바로 삭제한다.
    - 개발 끝난 feature 브랜치 자동 삭제 가능.


### 이번 주 내로 마무리 해야 할 일들 (프로젝트 Step 내용 참고하여 진행)

1. **담당 역할 구분하기 (긴급!)**
    1. 담당 역할별로 구분
        1. 분류 - 확정
            1. 문제집 (정서연)
            2. 스터디 (하민성)
            3. 마이페이지 (박진국)
            4. 프로필 사진 - AWS S3 적용 
            5. 로그인
                1. 프로젝트 중후반?!
        2. 담당 역할 정해지는 대로 유즈케이스, Database 설계, API 명세서 작성
2. **API 명세서 작성** 
    1. 처음에는 Notion 에 작성
    2. Postman Online Document 로 구성
        1. Postman으로 API 문서 작성하기
            1. [https://velog.io/@ollie221/Postman으로-API-문서-작성하기](https://velog.io/@ollie221/Postman%EC%9C%BC%EB%A1%9C-API-%EB%AC%B8%EC%84%9C-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
            2. https://kbs4674.tistory.com/180
    3. 작성 예시: https://cobinding.tistory.com/165
    4. 참고 양식
    

1. **유즈케이스 작성**
    - [Draw.io](http://draw.io/) 활용
    - [유즈 케이스 작성하기](https://www.notion.so/2e73d2cb88664f8ea9245f4ef10168f8?pvs=21]
2. **ERD 설계서 작성 (DB 설계서)**
    1. ERD Cloud에서 DoDream DB 정보 저장소 만들기
        - https://www.erdcloud.com/d/GCgXbBq6JxGBgPGcm
3. **요구사항 정의서 작성 ⇒ 하민성**
    1. 요구사항 명세서 참고하여 작성 마무리
    2. 각각의 요구사항 내용을 케이스 번호로 구분하여 작성 (ex. DODR-001. 로그인)
    3. [https://velog.io/@juyeon/요구사항-정의서-작성하는-법](https://velog.io/@juyeon/%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94-%EB%B2%95)
    4. https://brunch.co.kr/@toqha7822/15
4. **프로젝트 기획서 작성 (Word 파일 작성 완료해야 함)**
5. **시스템 아키텍처 다이어그램 (CI/CD 구조도) ⇒ 하민성**
6. **테스트 계획서 ⇒ 하민성**
    1. 참고링크: 
    https://devfancy.github.io/SpringBoot-TestCode-Integration-Testing/
    2. 각 기능별 테스트 일정 및 테스트 방법 + 시나리오 내용 작성
        1. 단위 테스트?!
        2. 통합 테스트?!
    3. 1차 테스트 일정
    4. 2차 테스트 일정 (선택)
    5. 최종 테스트
7. **프로젝트 계획서 작성 ⇒ 하민성**
    1. 전체 프로젝트의 일정
        - 프로젝트 기간: `9/30 ~ 11/12`
        - 6주 스프린트
            - 현재는 10/07(월) 기준으로 2주차 스프린트 진행 중
    - 리소스
        - 참여 인원: 3명
        - OS : Windows 2명, MacOS 1명
        - 기술스택
            - [https://github.com/DoDreamTeam/Backend/wiki/🗂-기술-스택](https://github.com/DoDreamTeam/Backend/wiki/%F0%9F%97%82-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
    - 인력 배분 > 10/4 (금) 정하기
        - 담당 역할별로 구분
    - 관리 계획
        - Github에서 제공하는 Tool과 기능들을 활용하여 프로젝트 진행상황을 관리
            - Github Wiki - 프로젝트 관련 블로그 운영
                - https://github.com/DoDreamTeam/Backend/wiki
            - Github Project
                - https://github.com/orgs/DoDreamTeam/projects/8/views/2
            - Github Action - CI/CD
    - WBS(Work Breakdown Structure) : 프로젝트 작업 단계별 순서 정리
        - Github Project 생성 후 칸반 생성 시 동기화된 리스트로 정리
        - https://github.com/orgs/DoDreamTeam/projects/8/views/10
8. **프로젝트 진행에 필요한 소스 및 아이디어 수집**
    1. Github Wiki 에 작성 or 개인 블로그에 작성하여 Github Wiki에 업데이트
    2. 테스트 코드 작성 ⇒ 검색, 수집
        1. Repository
        2. Controller
        3. Service

---

### 프로젝트 Step

1. 프로젝트 기획서 : 프로젝트의 목표, 비전, 시장 조사, 주요 기능 등
    1. 지금까지 우리가 참고했던 여러 자료들을 바탕으로 알짜 내용만 정리하여 기획안에 
    작성
2. 요구사항 정의서 : 사용자, 이해관계자 등의 요구를 분석하여 구체적으로 정리
    1. 참고자료:
        1. [https://velog.io/@juyeon/요구사항-정의서-작성하는-법](https://velog.io/@juyeon/%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%9E%91%EC%84%B1%ED%95%98%EB%8A%94-%EB%B2%95)
        2. https://brunch.co.kr/@toqha7822/15
3. ~~요구사항 명세서 : 
요구사항을 기능적 요구사항과 비기능적 요구사항으로 구분하여 상세히 명시~~
    1. ~~완료~~
4. 유스케이스 다이어그램 : 주요 기능에 대한 사용자의 상호작용을 다이어그램으로 시각화 (각 요구사항에 따른 시나리오 정의)
    1. [https://app.diagrams.net/#G1PNjeCkW5pUnBa4mb3e-wUftCAGZqH0l2#{"pageId"%3A"RLRVev52Du8aNLpb2Tkz"}](https://app.diagrams.net/#G1PNjeCkW5pUnBa4mb3e-wUftCAGZqH0l2#%7B%22pageId%22%3A%22RLRVev52Du8aNLpb2Tkz%22%7D)
    
    
5. 프로젝트 계획서 : 거의 마무리 단계
    - 전체 프로젝트의 일정
        - 9/30 ~ 11/12
    - 리소스
        - 참여 인원
        - 사용하는 OS
        - 기술스택
            - Front
            - Back
    - 인력 배분 > 10/4 (금) 정하기
        - 담당 역할별로 구분
    - 관리 계획
        - Github에서 제공하는 Tool과 기능들을 활용하여 프로젝트 진행상황을 관리
            - Github Wiki - 프로젝트 관련 블로그 운영
            - Github Project - 프로젝트 관리
            - Github Action - CI/CD
    - WBS(Work Breakdown Structure) : 프로젝트 작업 단계별 순서 정리**
        - Github Project 생성 후 칸반 생성 시 동기화된 리스트로 정리
6. ~~화면 설계서 : 화면 UI 설계 및 화면 흐름 정의 (와이어프레임, 목업)~~
    1. ~~Figma 로 구현 완료~~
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

### 오늘 진행한 작업내용 정리
- API 명세서 작성 (90% 이상)
- ERD 다이어그램 작성 (80% 이상)
- 유스케이스 다이어그램 작성 (90% 이상)

## 10/8 (화)
- API 명세서 request, response 쪽 작성 중
  - 목요일까지 작성 완료하기
- 유스케이스 작성 완료
- 시스템 아키텍쳐 다이어그램 작성 완료
- 이번 주 마무리 해야 할 업무 배정표
- 10/9 휴일 (한글날)

|담당자|업무 내용|
|---|---|
|정서연|API 명세서(문제집), 프로젝트 기획서, 프로젝트 수행일지|
|하민성|API 명세서(스터디, 로그인/로그아웃), 프로젝트 계획서, 테스트 계획서|
|박진국|API 명세서(마이페이지, 알림), 요구사항 정의서|


## 10/9 (수)


## 10/10 (목)
1. 중간보고 (진행 현황 체크)
    1. 프로젝트 수행계획
    2. 프로젝트 기획서, 프로젝트 수행일지 확인
        1. 70 - 80% 작성
    3. 요구사항 정의서 확인
        1. https://docs.google.com/spreadsheets/d/1g17Xbvf5yrL2r81Cd5hH4bgbfVGxLY37GoG2PPLW45M/edit?gid=192553447#gid=192553447
    4. API 명세서 확인
        1. 스터디방 관리자 페이지는 어떻게 이동하는가?
2. ERD “**소문자”** 로 작성
3. 문제 수정, 삭제는 어떻게 진행되는가?
4. 문제집 페이지에 댓글, 좋아요 표시 화면 구성에 대해?!
    1. 문제집 페이지에 표시되는 게 맞는가?!
5. 스터디 페이지
    1. 스프링 배치 적용
        1. 일괄 삭제 기능 적용
            1. 스터디방 관리자에서 문제 데이터 저장 기간 설정
                1. 관리자 페이지에서 설정 가능
                2. 해당 기간이 지나면 자동 삭제

## 10/11 (금)

### 다음주 일정

1. 개발
    1. 메인화면
        1. FE or BE
            1. 메인페이지 디자인 → 정서연
        2. 전체 조회 (필터링)
            1. 카테고리별 조회
    2. 파트
        1. 문제집
            1. FE or BE
            2. 메인화면
                1. 전체 조회 (필터링)
                    1. 카테고리별 조회
            3. CRUD
        2. 스터디
            1. FE or BE
            2. 메인화면
                1. 전체 조회 (필터링)
                    1. 카테고리별 조회
            3. CRUD
        3. 마이페이지
            1. FE or BE
            2. 메인화면
            3. RUD
    3. 디자인 협의
        1. 다음 주 월요일까지 진행
    4. 스켈레톤 코드
        1. FE (정서연)
            1. 메인화면 디자인 관련 코드 작성
        2. BE (하민성)
            1. 메인화면 API 관련 코드 작성
    5. 개발 목표
        1. FE
            1. 문제집 메인화면 디자인 구현
            2. 스터디 메인화면 디자인 구현
            3. 마이페이지 메인화면 디자인 구현
        2. BE
            1. CRUD 테스트코드 작성
            2. 문제집 조회
            3. 마이페이지 조회
            4. 스터디 조회
2. 폴더 구조
    1. FE (정서연)
        1. 참고: https://duklook.tistory.com/499
    2. BE
3. 플러그인
    1. 위키에 정리
        1. FE
            1. React 패키지 설치
        2. BE
            1. 인텔리제이 관련 패키지 설치

