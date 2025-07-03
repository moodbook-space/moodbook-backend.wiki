
## 네이밍 컨벤션

<br/>

|유형|규칙|
|:---:|:---:|
|상수|CAPITAL_SNAKE_CASE|
|변수/함수|camelCase|
|클래스/컴포넌트/인터페이스|PascalCase|
|[Back] 패키지명|소문자|
|[Front] 하위 컴포넌트 디렉토리명|소문자|
|[ETC] 통신규격|JSON(camelCase)
|이벤트핸들러|[Front] camelCase(handleLoginButtonClick / onCllickLoginButton)|
|Socket|camelcase|

## 적용 예시
```javascript
`상수`

const MY_NAME = 'thomas';

`변수, 함수`

const roomNumber = 3;
const getYourData = ()=> console.log("hello world");

`클래스, 컴포넌트, 인터페이스 예시`

class Person{}

const Person = () => {}

interface Person{}
```

## JSON 규격
```plain text
{
     state: true,
     message: "이것은 테스트여!",
     data: {
	nowUser: [1, 2, 3, 4, 5],
	helloWorld: "안냥",
     }
}
```

## Front-End 디렉토리 구조
```shell
.
├── App.css
├── App.js
├── App.test.js
├── api
│   ├── api.js
│   └── services
│       ├── favorite.js
│       ├── post.js
│       └── user.js
├── components
│   ├── auth
│   │   └── SignUp.jsx
│   ├── common
│   │   └── Error.jsx
│   ├── favorite
│   │   ├── FavAccordion.jsx
│   │   ├── FavForm.jsx
│   │   └── FavList.jsx
│   ├── layouts
│   │   ├── Drawer.jsx
│   │   ├── Header.jsx
│   │   ├── Layout.jsx
│   │   └── Main.jsx
│   ├── posts
│   │   ├── Post.jsx
│   │   ├── PostCard.jsx
│   │   ├── PostDetail.jsx
│   │   └── PostForm.jsx
│   └── users
│       └── User.jsx
├── index.css
├── index.js
├── logo.svg
├── reportWebVitals.js
└── setupTests.js
```


## Back-End 디렉토리 구조
```shell
.
├── HELP.md
├── Readme.md
├── build
│   ├── classes
│   │   └── java
│   │       ├── main
│   │       │   └── com
│   │       │       └── example
│   │       │           └── msblog
│   │       │               ├── MsblogApplication.class
│   │       │               ├── config
│   │       │               │   ├── TokenAuthenticationFilter.class
│   │       │               │   ├── WebOAuthSecurityConfig.class
│   │       │               │   ├── jwt
│   │       │               │   │   ├── JwtProperties.class
│   │       │               │   │   └── TokenProvider.class
│   │       │               │   └── oauth2
│   │       │               │       ├── OAuth2AuthorizationRequestBasedOnCookieRepository.class
│   │       │               │       ├── OAuth2SuccessHandler.class
│   │       │               │       └── OAuth2UserCustomService.class
│   │       │               ├── controller
│   │       │               │   ├── BlogApiController.class
│   │       │               │   ├── BlogViewController.class
│   │       │               │   ├── ExampleController$Person.class
│   │       │               │   ├── ExampleController.class
│   │       │               │   ├── TokenApiController.class
│   │       │               │   ├── UserApiController.class
│   │       │               │   └── UserViewController.class
│   │       │               ├── domain
│   │       │               │   ├── Article$ArticleBuilder.class
│   │       │               │   ├── Article.class
│   │       │               │   ├── RefreshToken.class
│   │       │               │   ├── User$UserBuilder.class
│   │       │               │   └── User.class
│   │       │               ├── dto
│   │       │               │   ├── AddArticleRequest.class
│   │       │               │   ├── AddUserRequest.class
│   │       │               │   ├── ArticleListViewResponse.class
│   │       │               │   ├── ArticleResponse.class
│   │       │               │   ├── ArticleViewResponse.class
│   │       │               │   ├── CreateAccessTokenRequest.class
│   │       │               │   ├── CreateAccessTokenResponse.class
│   │       │               │   └── UpdateArticleRequest.class
│   │       │               ├── repository
│   │       │               │   ├── BlogRepository.class
│   │       │               │   ├── RefreshTokenRepository.class
│   │       │               │   └── UserRepository.class
│   │       │               ├── service
│   │       │               │   ├── BlogService.class
│   │       │               │   ├── RefreshTokenService.class
│   │       │               │   ├── TokenService.class
│   │       │               │   ├── UserDetailService.class
│   │       │               │   └── UserService.class
│   │       │               └── util
│   │       │                   └── CookieUtil.class
│   │       └── test
│   │           └── com
│   │               └── example
│   │                   └── msblog
│   │                       ├── MsblogApplicationTests.class
│   │                       ├── config
│   │                       │   └── jwt
│   │                       │       ├── JwtFactory$JwtFactoryBuilder.class
│   │                       │       ├── JwtFactory.class
│   │                       │       └── TokenProviderTest.class
│   │                       └── controller
│   │                           ├── BlogApiControllerTest.class
│   │                           └── TokenApiControllerTest.class
│   ├── generated
│   │   └── sources
│   │       ├── annotationProcessor
│   │       │   └── java
│   │       │       ├── main
│   │       │       └── test
│   │       └── headers
│   │           └── java
│   │               ├── main
│   │               └── test
│   ├── resources
│   │   └── main
│   │       ├── application.yml
│   │       ├── data.sql
│   │       ├── static
│   │       │   ├── img
│   │       │   │   └── google.png
│   │       │   └── js
│   │       │       ├── article.js
│   │       │       └── token.js
│   │       └── templates
│   │           ├── article.html
│   │           ├── articleList.html
│   │           ├── example.html
│   │           ├── login.html
│   │           ├── newArticle.html
│   │           ├── oauthLogin.html
│   │           └── signup.html
│   └── tmp
│       ├── compileJava
│       │   ├── compileTransaction
│       │   │   ├── backup-dir
│       │   │   └── stash-dir
│       │   └── previous-compilation-data.bin
│       └── compileTestJava
│           ├── compileTransaction
│           │   ├── backup-dir
│           │   └── stash-dir
│           │       └── BlogApiControllerTest.class.uniqueId0
│           └── previous-compilation-data.bin
├── build.gradle
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew
├── gradlew.bat
├── out
│   └── production
│       ├── classes
│       │   └── com
│       │       └── example
│       │           └── msblog
│       │               ├── MsblogApplication.class
│       │               ├── controller
│       │               │   ├── BlogApiController.class
│       │               │   ├── BlogViewController.class
│       │               │   ├── ExampleController$Person.class
│       │               │   └── ExampleController.class
│       │               ├── domain
│       │               │   ├── Article$ArticleBuilder.class
│       │               │   └── Article.class
│       │               ├── dto
│       │               │   ├── AddArticleRequest.class
│       │               │   ├── ArticleListViewResponse.class
│       │               │   ├── ArticleResponse.class
│       │               │   ├── ArticleViewResponse.class
│       │               │   └── UpdateArticleRequest.class
│       │               ├── repository
│       │               │   └── BlogRepository.class
│       │               └── service
│       │                   └── BlogService.class
│       └── resources
│           ├── application.yml
│           ├── data.sql
│           └── templates
│               ├── article.html
│               ├── articleList.html
│               └── example.html
├── settings.gradle
└── src
    ├── main
    │   ├── generated
    │   ├── java
    │   │   └── com
    │   │       └── example
    │   │           └── msblog
    │   │               ├── MsblogApplication.java
    │   │               ├── config
    │   │               │   ├── TokenAuthenticationFilter.java
    │   │               │   ├── WebOAuthSecurityConfig.java
    │   │               │   ├── WebSecurityConfig.java
    │   │               │   ├── jwt
    │   │               │   │   ├── JwtProperties.java
    │   │               │   │   └── TokenProvider.java
    │   │               │   └── oauth2
    │   │               │       ├── OAuth2AuthorizationRequestBasedOnCookieRepository.java
    │   │               │       ├── OAuth2SuccessHandler.java
    │   │               │       └── OAuth2UserCustomService.java
    │   │               ├── controller
    │   │               │   ├── BlogApiController.java
    │   │               │   ├── BlogViewController.java
    │   │               │   ├── ExampleController.java
    │   │               │   ├── TokenApiController.java
    │   │               │   ├── UserApiController.java
    │   │               │   └── UserViewController.java
    │   │               ├── domain
    │   │               │   ├── Article.java
    │   │               │   ├── RefreshToken.java
    │   │               │   └── User.java
    │   │               ├── dto
    │   │               │   ├── AddArticleRequest.java
    │   │               │   ├── AddUserRequest.java
    │   │               │   ├── ArticleListViewResponse.java
    │   │               │   ├── ArticleResponse.java
    │   │               │   ├── ArticleViewResponse.java
    │   │               │   ├── CreateAccessTokenRequest.java
    │   │               │   ├── CreateAccessTokenResponse.java
    │   │               │   └── UpdateArticleRequest.java
    │   │               ├── repository
    │   │               │   ├── BlogRepository.java
    │   │               │   ├── RefreshTokenRepository.java
    │   │               │   └── UserRepository.java
    │   │               ├── service
    │   │               │   ├── BlogService.java
    │   │               │   ├── RefreshTokenService.java
    │   │               │   ├── TokenService.java
    │   │               │   ├── UserDetailService.java
    │   │               │   └── UserService.java
    │   │               └── util
    │   │                   └── CookieUtil.java
    │   └── resources
    │       ├── application.yml
    │       ├── data.sql
    │       ├── static
    │       │   ├── img
    │       │   │   └── google.png
    │       │   └── js
    │       │       ├── article.js
    │       │       └── token.js
    │       └── templates
    │           ├── article.html
    │           ├── articleList.html
    │           ├── example.html
    │           ├── login.html
    │           ├── newArticle.html
    │           ├── oauthLogin.html
    │           └── signup.html
    └── test
        └── java
            └── com
                └── example
                    └── msblog
                        ├── MsblogApplicationTests.java
                        ├── config
                        │   └── jwt
                        │       ├── JwtFactory.java
                        │       └── TokenProviderTest.java
                        └── controller
                            ├── BlogApiControllerTest.java
                            └── TokenApiControllerTest.java

```