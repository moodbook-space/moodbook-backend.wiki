# WEEK 6 스프린트 데일리 스크럼

- 스프린트 기간 : `2024-11-04 ~ 2024-11-10`


## 11/4 (월)

### 이번 주 목표

- 프론트 연동 완료 + CI/CD 구성

![image](https://github.com/user-attachments/assets/8df7ca16-1c73-482f-a687-0dbd85eb0147)


### 남은 시간

- **D-4일 (2024.11.4 기준) ⇒ 11월 8일까지**

### 확인사항

- git pull(front, back update)
- PR, WBS 확인 및 업데이트
- 수행일지 체크
- 기타 이슈 사항
    - Spring batch는 교육기간 끝난 후 고도화 작업 기간(약 2주 정도)에 진행
        - 문제 일괄 삭제(1000개 이상 or , 알림 일괄 삭제(7일 후)
- 메인 작업 내역 정리
    - 스터디 api 명세서 최신화
    - **파트별 프론트엔드 연동 (진행중)**
        - 문제집
        - 스터디
            - 스터디 메인 페이지
            - 스터디방 메인 페이지
            - 스터디방 관리자 메인 페이지
            - 누군가의 답변 페이지
        - 마이페이지
    - DevOps Setting
        - RDS (세팅 완료 - 2024. 11. 3)
        - Elastice Cache (세팅 완료 - 2024. 11. 3)
        - Route53
        - Github_Action (이번 주 내로 마무리)
            - front
            - back

## 11/5 (화)

### 남은 시간

- **D-3일 (2024.11.4 기준) ⇒ 11월 8일까지**

### 확인사항

- git pull(front, back update)
- 수행일지 체크
- WBS 업데이트
- 메인 작업 내역 정리
    - 스터디 api 명세서 최신화
    - **파트별 프론트엔드 연동 (진행중)**
        - 문제집
        - 스터디
            - 스터디 메인 페이지
            - 스터디방 메인 페이지
            - 스터디방 관리자 메인 페이지
            - 누군가의 답변 페이지
        - 마이페이지


## 11/6 (수)
- git pull(front, back update)
- PR, WBS 확인 및 업데이트
- **수행일지 체크**
- **WBS 업데이트**
- 메인 작업 내역 정리
    - **파트별 프론트엔드 연동 (진행중)**
        - 문제집
        - 스터디
            - 스터디 메인 페이지
            - 스터디방 메인 페이지 (오늘까지 진행해보고 안 되면 분담해서 진행)
            - 스터디방 관리자 메인 페이지
            - 누군가의 답변 페이지
        - 마이페이지

## 11/7 (목)

### 확인사항

- git pull(front, back update)
- PR, WBS 확인 및 업데이트
- **수행일지 체크**
- **WBS 업데이트**
- 메인 작업 내역 정리
    - **파트별 프론트엔드 연동 (진행중)**
        - 문제집
        - 스터디
            - 스터디 메인 페이지
            - 스터디방 메인 페이지 (오늘까지 진행해보고 안 되면 분담해서 진행)
            - 스터디방 관리자 메인 페이지
            - 누군가의 답변 페이지
        - 마이페이지
    - 스터디 메인화면, 스터디방 화면 마무리 작업 진행
    - redis 캐싱 이슈 해결
    - CI/CD 작업 진행
        - AWS Route53 세팅
            - [https://www.notion.so/quiettcoding/2024-9-27-Docker-CI-CD-10ede3f7e3a88074aa58d009a7f514c6](https://www.notion.so/2024-9-27-Docker-CI-CD-10ede3f7e3a88074aa58d009a7f514c6?pvs=21)
            - [https://www.notion.so/quiettcoding/2024-9-30-Github-Action-110de3f7e3a88065a04cc032424bc41b](https://www.notion.so/2024-9-30-Github-Action-110de3f7e3a88065a04cc032424bc41b?pvs=21)
            - [https://www.notion.so/quiettcoding/2024-9-30-Docker-Github-Action-111de3f7e3a8808d8e1bedadbb2eeb3d](https://www.notion.so/2024-9-30-Docker-Github-Action-111de3f7e3a8808d8e1bedadbb2eeb3d?pvs=21)
        - Dockerfile, docker-compose.yaml 파일 작성
        - backend github action dodream-back.yaml 파일 작성

## 11/8 (금)

### 확인사항

- git pull(front, back update)
- PR, WBS 확인 및 업데이트
- **수행일지 체크**
- **WBS 업데이트**
- 메인 작업 내역 정리
    - **파트별 프론트엔드 연동 (진행중)**
        - 문제집
        - 스터디
            - 스터디 메인 페이지
            - 스터디방 메인 페이지 (오늘까지 진행해보고 안 되면 분담해서 진행)
            - 스터디방 관리자 메인 페이지
            - 누군가의 답변 페이지
        - 마이페이지
        - 각 페이지별로 발생하고 있는 버그 해결
    - redis 캐싱 이슈 해결
    - CI/CD 작업 진행
        - front, back 배포 작업 세팅은 완료했으나 제대로 배포가 되지 않는 문제 확인
