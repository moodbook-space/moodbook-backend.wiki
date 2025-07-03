### EC2 연결 (front-back 프로젝트 구성 완료 후)

```bash
Host my-server
    HostName EC2 IP 주소
    User ubuntu
    IdentityFile ~/.ssh/my-key.pem (키 경로 설정)
```

- 해당 경로에 pem 파일이 있어야 하며 권한을 400으로 해줘야 정상 연결 됨
    - Visual Studio Code의 터미널에서 진행 가능

<img width="732" alt="image" src="https://github.com/user-attachments/assets/e82388e0-43d5-40e8-9a28-18aa45613162">

### Docker 설치

* Docker 홈페이지의 Ubuntu 설정 쪽 들어가서 확인 가능
(docker 주소:
https://docs.docker.com/engine/install/ubuntu/)

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

ubuntu@ip-172-31-34-164:~$ sudo usermod -aG docker $USER
ubuntu@ip-172-31-34-164:~$ newgrp docker
ubuntu@ip-172-31-34-164:~$ docker info
```

### Route53

- Route53 접속
<img width="728" alt="image" src="https://github.com/user-attachments/assets/b5f5df76-75c9-46bb-9b0d-c2d1875f2b6b">


- 호스팅 영역 > 호스팅 영역 생성
    - name: dodream.store

- 가비아 > 네임서버 설정
```
ns-727.awsdns-26.net
ns-1292.awsdns-33.org
ns-382.awsdns-47.com
ns-1848.awsdns-39.co.uk
```

- 가비아 인증 진행
![image](https://github.com/user-attachments/assets/96201f98-78d6-464c-86ba-da8c405729d8)

- 레코드 생성
<img width="733" alt="image" src="https://github.com/user-attachments/assets/a0fc1776-274f-4b66-9e46-361b727d90ce">

<img width="726" alt="image" src="https://github.com/user-attachments/assets/37ed6f93-7473-4d29-a090-588bb89bfc44">

<img width="731" alt="image" src="https://github.com/user-attachments/assets/ce66c262-949d-4ec7-9a5a-884d1e20ca2b">

![image](https://github.com/user-attachments/assets/1685af70-b7c2-43c8-aab9-51d87f541872)


## Front

### Organization 생성 후 Front Repository 생성

<img width="788" alt="image" src="https://github.com/user-attachments/assets/6a6c57f6-7dee-469e-9016-03f832d2a624">


### 배포할 Project 세팅

- 다음과 같이 세팅

![image](https://github.com/user-attachments/assets/0057745c-cbde-4e99-88a4-6553d7cfbf28)

- env파일 gitignore 설정

```bash
# misc
.env
.DS_Store
.env.local
.env.development.local
.env.test.local
.env.production.local

npm-debug.log*
yarn-debug.log*
yarn-error.log*
```

- docker-compose.yml

```
version: '3'
services:
  front:
    build: 
      context: .
    container_name: front-container
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
      - /etc/letsencrypt/archive/dodream.store/fullchain1.pem:/etc/ssl/certs/fullchain.pem:ro
      - /etc/letsencrypt/archive/dodream.store/privkey1.pem:/etc/ssl/private/privkey.pem:ro
```

- Dockerfile

```bash
FROM node:20 AS build
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install
COPY . .
RUN yarn run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/build/ /usr/share/nginx/html
EXPOSE 80
EXPOSE 443

CMD ["nginx", "-g", "daemon off;"]

```

- git init 선언 이후에 Front Repository에 커밋한 다음 푸시

```bash
haminsung@codesche-ui-MacBookPro docker-action-front $ git init
Initialized empty Git repository in /Users/haminsung/Desktop/test/docker-action-front/.git/
haminsung@codesche-ui-MacBookPro docker-action-front $ git add .
haminsung@codesche-ui-MacBookPro docker-action-front $ git commit -m "front-project setting"
[main (root-commit) 5844ac2] front-project setting
 51 files changed, 12588 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 Dockerfile
 create mode 100644 README.md
 create mode 100644 docker-compose.yml
 create mode 100644 nginx.conf
 create mode 100644 package.json
 create mode 100644 public/favicon.ico
 create mode 100644 public/index.html
 create mode 100644 public/logo192.png
 create mode 100644 public/logo512.png
 create mode 100644 public/manifest.json
 create mode 100644 public/robots.txt
 create mode 100644 src/App.css
 create mode 100644 src/App.js
 create mode 100644 src/App.test.js
 create mode 100644 src/api/api.js
 create mode 100644 src/api/services/favorite.js
 create mode 100644 src/api/services/oauth.js
 create mode 100644 src/api/services/post.js
 create mode 100644 src/api/services/user.js
 create mode 100644 src/assets/google.png
 create mode 100644 src/assets/kakao.png
 create mode 100644 src/components/auth/Login.jsx
 create mode 100644 src/components/auth/OAuthLogin.jsx
 create mode 100644 src/components/auth/SignUp.jsx
 create mode 100644 src/components/common/AccessControl.jsx
 create mode 100644 src/components/common/Error.jsx
 create mode 100644 src/components/common/Home.jsx
 create mode 100644 src/components/common/NotFound.jsx
 create mode 100644 src/components/favorite/FavAccordion.jsx
 create mode 100644 src/components/favorite/FavForm.jsx
 create mode 100644 src/components/favorite/FavList.jsx
 create mode 100644 src/components/layouts/Drawer.jsx
 create mode 100644 src/components/layouts/Header.jsx
 create mode 100644 src/components/layouts/Layout.jsx
 create mode 100644 src/components/layouts/Main.jsx
 create mode 100644 src/components/posts/Post.jsx
 create mode 100644 src/components/posts/PostCard.jsx
 create mode 100644 src/components/posts/PostDetail.jsx
 create mode 100644 src/components/posts/PostForm.jsx
 create mode 100644 src/components/users/User.jsx
 create mode 100644 src/contexts/LoginContext.jsx
 create mode 100644 src/hooks/useAuth.jsx
 create mode 100644 src/hooks/useProvideAuth.jsx
 create mode 100644 src/index.css
 create mode 100644 src/index.js
 create mode 100644 src/logo.svg
 create mode 100644 src/reportWebVitals.js
 create mode 100644 src/setupTests.js
 create mode 100644 src/utils/cookieUtil.js
 create mode 100644 yarn.lock
haminsung@codesche-ui-MacBookPro docker-action-front (main) $ git branch -M main
haminsung@codesche-ui-MacBookPro docker-action-front (main) $ git remote add origin https://github.com/docker-action-test-organization/front.git
haminsung@codesche-ui-MacBookPro docker-action-front (main) $ git push -u origin main
Enumerating objects: 68, done.
Counting objects: 100% (68/68), done.
Delta compression using up to 10 threads
Compressing objects: 100% (65/65), done.
Writing objects: 100% (68/68), 236.93 KiB | 15.79 MiB/s, done.
Total 68 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/docker-action-test-organization/front.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
haminsung@codesche-ui-MacBookPro docker-action-front (main) $ 
```

### Github Actions 에서 “set up a workflow yourself” 클릭

![image](https://github.com/user-attachments/assets/8831f3aa-ff6a-4864-a788-b54b3eb9251a)


- ubuntu에 git clone

```bash
ubuntu@ip-172-31-2-73:~$ git clone https://github.com/docker-action-test-organization/front.git
Cloning into 'front'...
remote: Enumerating objects: 82, done.
remote: Counting objects: 100% (82/82), done.
remote: Compressing objects: 100% (65/65), done.
remote: Total 82 (delta 10), reused 82 (delta 10), pack-reused 0 (from 0)
Receiving objects: 100% (82/82), 71.16 KiB | 7.91 MiB/s, done.
Resolving deltas: 100% (10/10), done.
```

### front-workflow.yml 생성

```yaml
name: FRONT-WORKFLOW
on:
  push:
    branches: [ "dev" ]
jobs:
  front-job:
    runs-on: ubuntu-latest
    steps:
      - name: SSH
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.KEY }}
          script: |
            set -e
            cd /home/ubuntu/Frontend
            
            echo "SSH 접속"
            echo "환경 설정 파일 생성"
            echo -e "VITE_REST_SERVER=${{ secrets.REST_SERVER }}" >> .env
            echo -e "VITE_GOOGLE_ID=${{ secrets.GOOGLE_ID }}" >> .env
            echo -e "VITE_GOOGLE_REDIRECT_URI=${{ secrets.GOOGLE_REDIRECT_URI }}" >> .env
            echo -e "VITE_KAKAO_ID=${{ secrets.KAKAO_ID }}" >> .env
            echo -e "VITE_KAKAO_REDIRECT_URI=${{ secrets.KAKAO_REDIRECT_URI }}" >> .env
            echo -e "VITE_NAVER_ID=${{ secrets.NAVER_ID }}" >> .env
            echo -e "VITE_NAVER_REDIRECT_URI=${{ secrets.NAVER_REDIRECT_URI }}" >> .env
            echo "Checking Git repository..."
            git_output=$(sudo git pull origin dev 2>&1) || { echo "Git pull failed"; echo "$git_output"; exit 1; }
            echo "$git_output"
            
            docker compose up -d --build
      - name: slack-notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          author_name: ${{ steps.get_author_name.outputs.author_name }}
          fields: repo,commit,message,author # action,eventName,ref,workflow,job,took 추가할 수 있음
          mention: here
          if_mention: failure,cancelled
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }} # required
        if: always() # Pick up events even if the job fails or is canceled.
```

### Setting 메뉴에서 Secrets and variables > Actions 클릭하여 “New repository secret” 클릭

- 각각의 환경변수에 매칭되는 비밀값 넣어주기

<img width="719" alt="image" src="https://github.com/user-attachments/assets/599a9f95-9524-417b-9e67-2567e42d29e4">


```bash
docker 주소:
https://docs.docker.com/engine/install/ubuntu/

HOST=
USERNAME=ubuntu
KEY=my-blog
JWT_KEY=
REST_SERVER=
GOOGLE_ID=
GOOGLE_KEY=
GOOGLE_REDIRECT_URI=
KAKAO_ID=
KAKAO_KEY=
KAKAO_REDIRECT_URI=

```

## Back

- 다음과 같이 세팅

![image](https://github.com/user-attachments/assets/9caa10df-a9ac-481f-8867-f1fefbbd1ee8)


- .env, application.yml gitignore 설정

```bash
HELP.md
.gradle
build/
!gradle/wrapper/gradle-wrapper.jar
!**/src/main/**/build/
!**/src/test/**/build/

### STS ###
**/application.yml
.env
.apt_generated
.classpath
.factorypath
.project
.settings
.springBeans
.sts4-cache
bin/
!**/src/main/**/bin/
!**/src/test/**/bin/

### IntelliJ IDEA ###
.idea
*.iws
*.iml
*.ipr
out/
!**/src/main/**/out/
!**/src/test/**/out/

### NetBeans ###
/nbproject/private/
/nbbuild/
/dist/
/nbdist/
/.nb-gradle/

### VS Code ###
.vscode/
```

- Dockerfile

```bash
FROM gradle:8-jdk17-alpine As build
WORKDIR /app
COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
COPY . .
RUN chmod +x gradlew
RUN ./gradlew clean build -x test

FROM openjdk:17-jdk-alpine
WORKDIR /app
COPY --from=build /app/build/libs/*.jar /app/app.jar
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "/app/app.jar" ]
```

- docker-compose.yml

```bash
version: '3'
services:
  mysql:
    image: mysql:8
    container_name: mysql-container
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - TZ=${TZ}
    ports:
      - "3306:3306"
    networks:
      - server-net
    volumes:
      - mysql-data:/var/lib/mysql
  back:
    build: 
      context: .
    container_name: back-container
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=${SPRING_DATASOURCE_URL}
      - SPRING_DATASOURCE_USERNAME=${MYSQL_USER}
      - SPRING_DATASOURCE_PASSWORD=${MYSQL_PASSWORD}
    networks:
      - server-net
    depends_on:
      - mysql
    restart: always
networks:
  server-net:
    driver: bridge 
volumes:
  mysql-data:

```

- build.gradle

```
plugins {
	id 'java'
	id 'org.springframework.boot' version '3.3.3'
	id 'io.spring.dependency-management' version '1.1.6'
}

group = 'com.kosta'
version = '0.0.1-SNAPSHOT'

// executable jar 파일만 생성 (핵심)
jar {
	enabled = false
}

java {
	toolchain {
		languageVersion = JavaLanguageVersion.of(17)
	}
}

configurations {
	compileOnly {
		extendsFrom annotationProcessor
	}
}

repositories {
	mavenCentral()
}

dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-web'
	compileOnly 'org.projectlombok:lombok'

	// 스프링 시큐리티 추가
	implementation 'org.springframework.boot:spring-boot-starter-security'
	testImplementation 'org.springframework.security:spring-security-test'

	// JWT 의존성 추가
	implementation 'io.jsonwebtoken:jjwt-api:0.12.6'
	runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.12.6'
	runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.12.6'

	developmentOnly 'org.springframework.boot:spring-boot-devtools'
	runtimeOnly 'com.mysql:mysql-connector-j'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
	useJUnitPlatform()
}

```

- HTTPS 인증 위한 작업

```bash
sudo apt-get install -y certbot python3-certbot-nginx'

ubuntu@ip-172-31-2-73:~$ sudo certbot --nginx -d dodream.store -d www.dodream.store

ubuntu@ip-172-31-2-73:~$ sudo certbot --nginx -d dodream.store -d www.dodream.store
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Enter email address (used for urgent renewal and security notices)
 (Enter 'c' to cancel): codesche@gmail.com

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.4-April-3-2024.pdf. You must agree in
order to register with the ACME server. Do you agree?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: y

Would you be willing, once your first certificate is successfully issued, to
share your email address with the Electronic Frontier Foundation, a founding
partner of the Let's Encrypt project and the non-profit organization that
develops Certbot? We'd like to send you email about our work encrypting the web,
EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: y
```

- 관련 절차 마무리한 이후에 진행

```bash
ubuntu@ip-172-31-2-73:/etc/letsencrypt$ sudo certbot --nginx -d dodream.store -d www.dodream.store
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Requesting a certificate for dodream.store and www.dodream.store

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/dodream.store/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/dodream.store/privkey.pem
This certificate expires on 2024-12-29.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Successfully deployed certificate for dodream.store to /etc/nginx/sites-enabled/default
Successfully deployed certificate for www.dodream.store to /etc/nginx/sites-enabled/default
Congratulations! You have successfully enabled HTTPS on https://dodream.store and https://www.dodream.store

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
If you like Certbot, please consider supporting our work by:
 * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
 * Donating to EFF:                    https://eff.org/donate-le
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

ubuntu@ip-172-31-2-73:/etc/letsencrypt$ ls
accounts  archive  cli.ini  live  options-ssl-nginx.conf  renewal  renewal-hooks  ssl-dhparams.pem
ubuntu@ip-172-31-2-73:/etc/letsencrypt$ cd live
bash: cd: live: Permission denied
ubuntu@ip-172-31-2-73:/etc/letsencrypt$ sudo chown -R $USER:$USER /etc/letsencrypt
ubuntu@ip-172-31-2-73:/etc/letsencrypt$ sudo chmod -R 755 /etc/letsencrypt

ubuntu@ip-172-31-2-73:/etc/letsencrypt$ cd live
ubuntu@ip-172-31-2-73:/etc/letsencrypt/live$ ls
README  dodream.store
ubuntu@ip-172-31-2-73:/etc/letsencrypt/live$ cd dodream.store/
ubuntu@ip-172-31-2-73:/etc/letsencrypt/live/dodream.store$ ls
README  cert.pem  chain.pem  fullchain.pem  privkey.pem

ubuntu@ip-172-31-2-73:/etc/letsencrypt/live/dodream.store$ sudo chmod 644 /etc/letsencrypt/live/dodream.store/fullchain.pem
ubuntu@ip-172-31-2-73:/etc/letsencrypt/live/dodream.store$ sudo chmod 644 /etc/letsencrypt/live/dodream.store/privkey.pem
```

- HTTPS 인증 위한 nginx.conf 수정

```bash
server {
    # HTTP 요청이 들어오면 
    listen 80;
    server_name dodream.store www.dodream.store;
    location / {
        # 모든 요청을 HTTPS로 리디렉션 
        return 301 https://$host$request_uri;
    }
}

server {
    # 443 포트에서 SSL(HTTPS) 요청을 처리
    listen 443 ssl;
    server_name dodream.store www.dodream.store;

    # SSL 인증서 경로 설정
    ssl_certificate /etc/ssl/certs/fullchain.pem;
    ssl_certificate /etc/ssl/certs/privkey.pem;

    # SSL 설정
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $ruri/ /index.html;
    }
}
```



- git init 선언 이후에 Back Repository에 커밋한 다음 푸시

![image](https://github.com/user-attachments/assets/1c9b24d6-2e36-4876-b775-157dc0ef674e)


- ubuntu에 git clone

```bash
ubuntu@ip-172-31-2-73:~$ git clone https://github.com/docker-action-test-organization/back-docker.git
Cloning into 'back-docker'...
remote: Enumerating objects: 82, done.
remote: Counting objects: 100% (82/82), done.
remote: Compressing objects: 100% (65/65), done.
remote: Total 82 (delta 10), reused 82 (delta 10), pack-reused 0 (from 0)
Receiving objects: 100% (82/82), 71.16 KiB | 7.91 MiB/s, done.
Resolving deltas: 100% (10/10), done.
```

- Front와 동일하게 Action 들어가서 back-workflow.yml 파일 작성

```yaml
name: BACK-WORKFLOW
on:
  push:
    branches: [ "dev" ]
jobs:
  back-job:
    runs-on: ubuntu-latest
    steps:
      - name: SSH
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.KEY }}
          script: |
            set -e
            cd /home/ubuntu/Backend
            mkdir -p src/main/resources
            cat <<EOF > src/main/resources/application.yml
            spring:
              application:
                name: backend
              datasource:
                driver-class-name: com.mysql.cj.jdbc.Driver
                url: ${{ secrets.SPRING_DATASOURCE_URL }}
                username: ${{ secrets.SPRING_DATASOURCE_USERNAME }}
                password: ${{ secrets.SPRING_DATASOURCE_PASSWORD }}
              jpa:
                open-in-view: false
                hibernate:
                  ddl-auto: none
                  jdbc:
                    time_zone: Asia/Seoul
                properties:
                  hibernate:
                    show_sql: true
                    format_sql: true
                  dialect: org.hibernate.dialect.MySQL8InnoDBDialect
                defer-datasource-initialization: true
                generate-ddl: true
                show-sql: true
            
              sql:
                init:
                  mode: never
              cache:
                type: redis
              data:
                jpa:
                  repositories:
                    bootstrap-mode: deferred
                redis:
                  repositories:
                    enabled: false
                  host: ${{ secrets.REDIS_HOST }}
                  port: ${{ secrets.REDIS_PORT }}
                  timeout: 6
            
            cloud:
              aws:
                s3:
                  bucket: ${{ secrets.S3_BUCKET }}
                credentials:
                  access-Key: ${{ secrets.ACCESS_KEY }}
                  secret-Key: ${{ secrets.SECRET_KEY }}
                region:
                  static: ap-northeast-2
                stack:
                  auto: false
            
            jwt:
              issuer: ${{ secrets.JWT_ISSUER }}
              secret_key: ${{ secrets.JWT_KEY }}
              access_duration: 1800000 # 1800000  # 30분 (30 * 60 * 1000)
              refresh_duration: 86400000 # 86400000 # 24시간 (24 * 60 * 60 * 1000)
            
            oauth2:
              clients:
                google:
                  client-id: ${{ secrets.GOOGLE_ID }}
                  client-secret: ${{ secrets.GOOGLE_KEY }}
                  redirect-uri: ${{ secrets.GOOGLE_REDIRECT_URI }}
                  token-uri: https://oauth2.googleapis.com/token
                  user-info-request-uri: https://www.googleapis.com/oauth2/v3/userinfo
                kakao:
                  client-id: ${{ secrets.KAKAO_ID }}
                  client-secret: ${{ secrets.KAKAO_KEY }}
                  redirect-uri: ${{ secrets.KAKAO_REDIRECT_URI }}
                  token-uri: https://kauth.kakao.com/oauth/token
                  user-info-request-uri: https://kapi.kakao.com/v2/user/me
                naver:
                  client-id: ${{ secrets.NAVER_ID }}
                  client-secret: ${{ secrets.NAVER_KEY }}
                  redirect-uri: ${{ secrets.NAVER_REDIRECT_URI }}
                  token-uri: https://nid.naver.com/oauth2.0/token
                  user-info-request-uri: https://openapi.naver.com/v1/nid/me
            EOF
            
            echo -e "SPRING_DATASOURCE_URL=${{ secrets.SPRING_DATASOURCE_URL }}" >> .env
            echo -e "SPRING_DATASOURCE_USERNAME=${{ secrets.SPRING_DATASOURCE_USERNAME }}" >> .env
            echo -e "SPRING_DATASOURCE_PASSWORD=${{ secrets.SPRING_DATASOURCE_PASSWORD }}" >> .env
            
            git_output=$(sudo git pull origin dev 2>&1)
            docker compose up -d --build
      - name: slack-notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          author_name: ${{ steps.get_author_name.outputs.author_name }}
          fields: repo,commit,message,author # action,eventName,ref,workflow,job,took 추가할 수 있음
          mention: here
          if_mention: failure,cancelled
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }} # required
        if: always() # Pick up events even if the job fails or is canceled.
```

### Setting 메뉴에서 Secrets and variables > Actions 클릭하여 “New repository secret” 클릭

- 각각의 환경변수에 매칭되는 비밀값 넣어주기

![image](https://github.com/user-attachments/assets/232859fe-c35b-4af6-8c24-0c804bbd34f6)


- 환경변수

```bash

HOST=
USERNAME=
KEY=my-blog
JWT_KEY=
REST_SERVER="입력"
GOOGLE_ID=
GOOGLE_KEY=
GOOGLE_REDIRECT_URI=
KAKAO_ID=  // 앱 키 - REST API 키
KAKAO_KEY=  // 보안 메뉴
KAKAO_REDIRECT_URI=

MYSQL_USER=
MYSQL_PASSWORD=
MYSQL_DATABASE=
TZ=
SPRING_DATASOURCE_URL=
SPRING_DATASOURCE_USERNAME=
```

## Slack 알림
![image](https://github.com/user-attachments/assets/11e3c4fd-1466-49d8-bda3-ff863b1f4850)

- 배포 후 성공 여부 확인을 위해 Slack Webhook을 활용하여 알림 기능을 구현
- 프론트앤드 / 백엔드 프로젝트 배포 시 특정 Slack 채널을 통해 배포 결과 확인 가능
