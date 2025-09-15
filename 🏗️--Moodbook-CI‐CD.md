
# 🏗️ MoodBook CI/CD 구성

<p align="center">
    <img width="849" height="484" alt="image" src="https://github.com/user-attachments/assets/b2126bd9-e18f-4af4-92c2-feefcdf07bda" />
<p/>

## ELK + Jenkins 구축 스토리
- **Jenkins:** [EC2환경에서 Jenkins CI/CD 구축](https://codesche.oopy.io/261de3f7-e3a8-80fe-b719-dc2ba5474c9b)
- **ELK:** [AWS에서 ELK + Grafana + Prometheus 배포](https://codesche.oopy.io/238de3f7-e3a8-803c-b23a-fdefe1262771)

<br/>

## ⚡ 전체 개요
- **소스 저장소**: GitHub
- **CI/CD**
  - **백엔드**: Jenkins (Docker 기반 구동)
  - **프론트엔드**: GitHub Actions (또는 Jenkins) 빌드/배포
- **배포 대상**: AWS EC2 (Nginx + React + Spring Boot 컨테이너)
- **데이터/스토리지**: AWS RDS(MySQL), MongoDB Atlas, Redis
- **관측/로그**: ELK(Elasticsearch, Logstash, Kibana), Prometheus + Grafana
- **도메인**: Route53 → Nginx(리버스 프록시)

<br/>

## 🔹 파이프라인 동작 흐름 (백엔드 기준)

1. 개발자가 GitHub 저장소에 코드 **푸시**
2. **GitHub Webhook → Jenkins**로 이벤트 전달
3. Jenkins가 Spring Boot 프로젝트 빌드 (`./gradlew build`)
4. **Docker 이미지 생성 & 배포**  
   - 대상 EC2에서 `docker compose`로 Spring Boot 컨테이너 재기동
   - 프론트는 빌드 산출물을 Nginx 정적 디렉터리에 반영
5. **배포 알림**  
   - 성공/실패 여부를 **Discord** 등으로 알림

<br/>

## 🔹 런타임 토폴로지

- **Nginx (리버스 프록시)**
  - Route53 도메인 연결
  - React 빌드 산출물(정적 파일) 서빙
  - Spring Boot API로 프록시 라우팅
- **React**
  - 프론트엔드 빌드 결과물을 Nginx가 정적 자원으로 서빙
- **Spring Boot**
  - Docker 컨테이너로 실행
  - DB, Redis와 직접 통신

<br/>

## 🔹 데이터 계층

- **AWS RDS (MySQL)** → 회원, 도서 등 정형 데이터
- **MongoDB Atlas** → 리뷰, 감정 데이터 등 반정형 데이터
- **Redis (Valkey 호환)** → 세션, 토큰, 알림 캐싱

<br/>

## 🔹 관측 & 로그 관리

- **ELK 스택**
  - Elasticsearch + Logstash + Kibana
  - 로그 수집, 검색, 시각화
- **Prometheus + Grafana**
  - 애플리케이션/서버 메트릭 수집 및 대시보드 모니터링
- 별도의 EC2에서 **Docker 기반**으로 독립 운영

<br/>

## 🔹 프론트엔드 배포

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/b78b4df4-dd01-4300-af2f-0d3cef4fc87e" />

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/a8de46ff-61a8-4e80-a7a8-53690e087db4" />


- React 애플리케이션을 빌드 후 → **Nginx 정적 디렉터리**에 반영
- HTTPS 인증 작업 진행
- GitHub Actions 또는 Jenkins 파이프라인에서 자동화 가능
