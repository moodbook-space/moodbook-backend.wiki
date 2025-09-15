
# 트러블슈팅 / 회고 정리

## Spring Boot Log 수집 안 되는 이슈 1

- SpringBoot EC2와 ELK EC2가 다른 환경에 있으므로 Filebeat 를 설치하여 app/log 파일을<br> Logstash가 SpringBoot EC2로 전송하도록 설정
- 참고링크: https://codesche.oopy.io/238de3f7-e3a8-803c-b23a-fdefe1262771#238de3f7-e3a8-8039-8461-c5cc87241b8c

```
[백엔드 EC2]                  [ELK EC2]
app.log → Filebeat → → → Logstash → Elasticsearch → Kibana
```

<img width="732" height="199" alt="image" src="https://github.com/user-attachments/assets/152604c7-87ac-48af-906d-68496e24943e" />

<br/>

### GPG키 및 Elastic 저장소 추가

```shell
curl -fsSL https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elastic-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/elastic-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```

<br/>

### 패키지 업데이트

```shell
sudo apt update
sudo apt install filebeat -y
```

<br/>

### filebeat.yml 설정 수정

```shell
sudo vi /etc/filebeat/filebeat.yml

filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /home/ubuntu/moodbook-backend/logs/app.log  # 📌 로그 경로 수정 (절대 경로로)

output.logstash:
  hosts: ["ELK EC2 IP:5044"]  # 📌 Logstash EC2의 Public IP

# optional: 로그 수집 시작 위치 (처음부터)
filebeat.registry.flush: 1m
```

<br/>

### FileBeat 테스트 실행
- 단 logstash가 ELK EC2에서 컨테이너로 실행 중인 상태여야 한다.
- 성공 시: logstash: xx.xx.xx.xx:5044 ... OK

```shell
sudo filebeat test output

logstash: xx.xx.xx.xx:5044...
  connection...
  OK
```

<br/>

### Filebeat 서비스 시작 및 자동 시작 등록

```shell
sudo systemctl enable filebeat
sudo systemctl start filebeat
```

<img width="726" height="147" alt="image" src="https://github.com/user-attachments/assets/f73a6432-a844-483b-b0fa-754c4d1de2c1" />

<br/>
<br/>

## Spring Boot Log 수집 안 되는 이슈 2

<img width="1034" height="361" alt="image" src="https://github.com/user-attachments/assets/8404c338-163d-47a0-8f7a-ba2e53238df6" />

- Spring Boot Log가 제대로 수집이 안 되는 이슈가 발생
- 배포된 운영 환경과 로컬 환경의 구성 차이가 있었고 Dockerfile, logback-spring.xml<br>docker-compose.yml, ELK 서버 쪽 docker-compose.monitroing.yml 의 logstash volume 경로를 백엔드 로그 경로와 맞게 수정해야 함

<br/>

## Swagger 문제 해결

- Spring Boot 3.5.x 버전에서 Swagger 웹 사이트 접속 제대로 안 되는 이슈 발생
- Swagger 버전 2.7.0 버전으로 변경 후 이슈 해결

```java
package org.com.moodbook.common.config;

import io.swagger.v3.oas.models.Components;
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SwaggerConfig {

    @Bean
    public OpenAPI openAPI() {
         Info info = new Info()
            .title("감정 기반 독서 플랫폼")
            .version("v0.0.1")
            .description("MoodBook API Document: MoodBook의 API 명세서");

        return new OpenAPI()
            .components(new Components())
            .info(info);
    }

}
```

<img width="1000" height="112" alt="image" src="https://github.com/user-attachments/assets/4bf8528e-9d59-4e33-82d8-33ea0bdf99ca" />

```java
/** Recommendation (기준: 알라딘 평점순 - 높은 순으로) **/
    @GetMapping(value = "/recommendations/star")
    @Operation(summary = "알라딘 평점순 - 높은 순으로",
        description = "알라딘에서 추출한 데이터를 가지고 평점 기준으로 반환")
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "도서 리스트 반환 성공"),
        @ApiResponse(responseCode = "500", description = "도서 리스트 반환 오류")
    })
    public ResponseEntity<Page<BookResponse>> getRecommendedBooks(
        @PageableDefault(size = 10, page = 0)
        Pageable pageable) {
        Page<BookResponse> recommendedBooks = bookService.getRecommendedBooks(pageable);
        return ResponseEntity.status(HttpStatus.OK).body(recommendedBooks);
    }
```

<br/>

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

## 회고

### 좋은 점

1. Github Webhook과 Jenkins를 활용하여 배포 자동화 구축
2. Git과 코딩 컨벤션 규칙 및 그라운드 룰을 정하여 프로젝트 초기 단계의 진행 방향을 확실하게 설정
3. QueryDSL + fetch Join을 통해 JPA의 N+1 문제를 해결하여 API 응답 속도 개선
4. Spring Batch의 Chunk-Oriented Processing을 적용하여 대용량 데이터 처리에 최적화된  알라딘 OpenAPI 데이터를 수집 및 배치 단위 분할 처리
5. Jenkins, Github Actions, Nginx, Docker를 활용하여 CI/CD 파이프라인을 구축함과 동시에<br> ELK와 Grafana, Prometheus 를 활용하여 장애 발생 대비 위한 모니터링 시스템 구축


<br/>

### 아쉬운 점

1. SSE를 활용하여 실시간 알림 기능을 백엔드 쪽은 구현했으나 프론트 쪽과 연동하여 구현하지 못함
2. ElasticSearch를 좀 더 다양하게 활용하지 못함
3. 일부 기능에 한하여 프론트를 제대로 연동하지 못한 부분에 대한 아쉬움

