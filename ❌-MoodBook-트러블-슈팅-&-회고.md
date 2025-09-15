
# 트러블슈팅 / 회고 정리

## Frontend CI/CD 배포 과정에서의 이슈

<img width="623" height="323" alt="image" src="https://github.com/user-attachments/assets/b49511e6-02df-4099-afa1-f3c4252c4008" />

- Github Actions 으로 프론트 배포하는 과정에서 배포가 제대로 안 되는 이슈 발생
- Dockerfile에서 .env 를 COPY 할 때 yarn build 실행하기 전에 진행을 해줘야 정상 진행 됨

<br/>

## 관리자 페이지의 이미지 렌더링 이슈

<img width="1044" height="417" alt="image" src="https://github.com/user-attachments/assets/65041c19-7fa7-49ec-a056-53f757b580e6" />

- 관리자 페이지의 이미지가 제대로 렌더링 되지 않는 문제가 발생
- 도메인 주소/admin 의 경로로 받는데 nginx 쪽에 /admin 을 처리해주는 정보가 없었음<br>(추가적으로 백엔드 쪽 이미지 경로도 프론트와 연동될 수 있도록 수정)

<br/>

## Spring Boot Log 수집 안 되는 이슈

<img width="1034" height="361" alt="image" src="https://github.com/user-attachments/assets/8404c338-163d-47a0-8f7a-ba2e53238df6" />

- Spring Boot Log가 제대로 수집이 안 되는 이슈가 발생
- 배포된 운영 환경과 로컬 환경의 구성 차이가 있었고 Dockerfile, logback-spring.xml<br>docker-compose.yml, ELK 서버 쪽 docker-compose.monitroing.yml 의 logstash volume 경로를 백엔드 로그 경로와 맞게 수정해야 함

