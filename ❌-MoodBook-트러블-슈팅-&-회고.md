
# 트러블슈팅 / 회고 정리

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

## Spring Boot Log 수집 안 되는 이슈

<img width="1034" height="361" alt="image" src="https://github.com/user-attachments/assets/8404c338-163d-47a0-8f7a-ba2e53238df6" />

- Spring Boot Log가 제대로 수집이 안 되는 이슈가 발생
- 배포된 운영 환경과 로컬 환경의 구성 차이가 있었고 Dockerfile, logback-spring.xml<br>docker-compose.yml, ELK 서버 쪽 docker-compose.monitroing.yml 의 logstash volume 경로를 백엔드 로그 경로와 맞게 수정해야 함

