### 기술적 도전
Docker와 GitHub Actions를 활용해 CI/CD를 구성하였습니다. <br> 이 과정에서 서버 구성을 위해 배운 내용을 정리하겠습니다.

### CI/CD
CI/CD는 지속적 통합(Continuous Integration) 및 지속적 제공/배포(Continuous Delivery/Deployment)를 의미하며, <br>
소프트웨어 개발 라이프사이클을 간소화하고 가속화하는 것을 목표로 합니다. <br><br>

작성한 코드를 push하고, 리모트 서버에서 pull하고 build하고 run하는 일련의 과정들을 자동화한다면, <br>
개발자는 개발에만 집중할 수 있게 된다. <br>
push -> pull -> build -> run 하는 과정들을 하나의 파이프라인으로 구축하여 자동화하는 것을 생각하면 된다.<br><br>

CI는 코드 변경사항을 공유 소스 코드 리포지토리에 통합하는 것(`업데이트 된 코드를 서버에 통합하는 과정`),  <br>
CD는 코드 변경사항의 통합민 제공, 배포를 나타내는 프로세스다. (`통합된 코드를 배포하는 과정`) <br><br>

CI/CD 방법으로 Git Action을 사용했다. <br>
Docker를 사용하여 프로젝트의 이미지를 빌드하고, 컨테이너를 띄우는 방식으로 프로젝트를 배포했습니다. 

# ✅ 환경설정
다음과 같이 구성하여 운영하였습니다. <br> 
+ JAVA 21
> Java 17을 사용하다가 IntelliJ IDEA 2024.3 버전으로 업그레이드하면서 Java 21을 사용하기로 했습니다. Java 21로 전환한 특별한 이유는 없습니다.

+ Gradle
+ SpringBoot 3.3.1
+ AWS
  + EC2: Ubuntu Server t2.micro 프리티어 선택
  + RDS: MySQL Community(엔진), db.t4g.micro(클래스)
+ Docker Hub
+ Google Cloud Platform
  + 웹 서비스에서 회원 프로필과 상품 이미지를 등록 및 관리하고 있습니다.

## ✔️ 프로젝트 yml 파일
application.yml 파일에서 보안적으로 문제가 될 수 있는 항목은 데이터베이스 비밀번호, JWT 비밀 키, GCP 인증 파일 경로입니다. <br>
이러한 값들은 github에 공개되지 않도록 주의해야 합니다. <br><br>
보안에 문제되는 부분으로 DB 설정, JWT 키, GCP 인증파일을 .gitignore에 등록했습니다. <br><br>

### application.yml 
```
# jpa
spring:
  profiles:
    include: secret  # 민감정보 secret 파일

  application:
    name: demoshop

  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
        format_sql: true
        dialect: org.hibernate.dialect.MySQLDialect
    hibernate:
      ddl-auto: update
    show-sql: true


  # swagger
  swagger-ui:
    groups-order: DESC
    tags-sorter: alpha
    operations-sorter: method
    disable-swagger-default-url: true
    display-request-duration: true
    defaultModelsExpandDepth: 2
    defaultModelExpandDepth: 2

  api-docs:
    path: /api-docs

  show-actuator: true
  writer-with-default-pretty-printer: true
  model-and-view-allowed: true
  paths-to-match:
    - /api/**

# log
logging:
  level:
    org.springframework.security: DEBUG
```

application.yml에 민감한 부분을 secret 파일 `application-secret.yml`으로 불러오도록 했습니다.


# ✅ AWS - EC2, RDS
## ✔️ EC2 인스턴스 생성
아래 블로그를 참고하여, 1-8까지 과정을 진행하여 인스턴스를 생성하였다.
> [블로그 - EC2 생성](https://velog.io/@jonghyun3668/SpringBoot-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-EC2-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0#1-8-%EB%B3%B4%EC%95%88-%EA%B7%B8%EB%A3%B9-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

+ 인스턴스: Ubuntu Server t2.micro 프리티어 선택
+ 스토리지 구성: 30 GIB (프리티어 최대 지원)
+ 탄력적 IP 설정
+ 보안그룹
+ VPC

### 보안그룹
EC2에 접속하여 서버를 띄우기 위해, 보안그룹을 설정합니다. 
> 인바운드: 외부에서 EC2/RDS 접속할 때 방화벽 설정 <br>
> 아웃바운드: EC2/RDS에서 외부로 접근할 때 방화벽 설정

+ 인바운드
  + 사용자 지정 TCP
    + springboot 기반 서버를 열어줄 것이기 때문에 사용자 지정 8080 포트로 설정한다.
    + url을 누구나 접속 가능하도록 AnyWhere IPv4로 지정한다.
  + SSH
    + 원격 EC2 인스턴스에 접속할 때 사용되는 SSH 관련 방화벽이다.
    + 우리집 고정 IP뿐만아니라 외부에서 접속할 수 있도록 AnyWhere Ipv4로 설정한다.
    + ssh는 기본 포트 22번 연결이다.
  + HTTP, HTTPS
    + 모두 0.0.0.0으로 접속 열어둔다.
  + MYSQL/Aurora
    + RDS 연결을 위한 설정으로, 3306 포트로 연결된다.
    + RDS에서 EC2 접속 허용을 위한 규칙이다.
    + RDS 인바운드 규칙에 EC2 보안 그룹 ID를 입력한다.

<br><br>

## ✔️ RDS 생성
아래 블로그를 참고하여 RDS를 생성하였고 EC2와 연결했습니다. 
> [참고 블로그 - EC2와 RDS MySQL 연](https://velog.io/@wonizizi99/Web-AWS-EC2-RDS-MySQL%EC%97%B0%EA%B2%B0#1-aws-ec2-rds-mysql%EC%83%9D%EC%84%B1)
+ 엔진: MySQL Community 
+ 클래스: db.t4g.micro

### 보안그룹 수정
`EC2 인스턴스가 해당 RDS에 접속할 수 있도록 하고, 내 PC로도 접속할 수 있도록 해야 합니다.` <br>
RDS 보안그룹을 다음과 같이 설정해야 합니다.
> RDS의 보안 그룹의 인바운드 규칙에 두가지를 추가한다.

+ 내 IP
+ 복사한 EC2 보안그룹 id

# ✅ Docker를 활용해 AWS EC2에 배포해보기
최종 방식은 action이지만, 이 방법으로 먼저 시도했었습니다.

> [참고 블로그 - Docker 활용 EC2 배포](https://velog.io/@zosungwoo/Docker-Docker%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%B4-AWS-EC2%EC%97%90-%EB%B0%B0%ED%8F%AC%ED%95%B4%EB%B3%B4%EA%B8%B0-usol0ebm)

## ✔️ 도커파일 생성
도커 파일 위치는 아래와 같이 상위 디렉터리로 파일을 생성합니다. <br>
<img src="https://github.com/user-attachments/assets/01e2cd0e-8302-4bc9-91d0-f889e6ac805a" width="20%" /> <br>

Dockerfile은 도커 이미지를 build할 때 필요한 command를 가지고 있습니다.
```
# JDK Image Start
FROM openjdk:21

# 인자 설정 - JAR_File
ARG JAR_FILE=build/libs/*.jar

# jar 파일 복제
COPY ${JAR_FILE} app.jar

# 실행 명령어
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## ✔️ 인텔리 터미널 실행
```
./gradlew build
```
> chmod +x gradlew 

<br>

```
dokcer login  # 로그인
```
> docker login 명령어를 통해 로그인을 한 뒤 다시 push하면 정상적으로 push가 되고, <br>
> docker hub의 Repository에 새로운 TAG(latest)가 생성된 걸 확인할 수 있습니다.

<br>

<br>

```
docker build --build-arg DEPENDENCY=build/dependency -t 도커허브 ID/Repository --platform linux/amd64 .   # Docker Image 생성
```
> docker build --build-arg DEPENDENCY=build/dependency -t thumper2030/sanrio_server --platform linux/amd64 .

<br>

```
docker image  #docker images 명령어를 통해 생성된 이미지를 확인
```  

<br>

```
docker push 도커허브 ID/Repository    #docker image를 Docker Hub에 push.
```

## ✔️EC2 우분투에서 Docker 설정
### 우분투 접속
우분투에 접속합니다. <br>
```
ssh -i {키페어 이름}.pem ec2-user@{퍼블릭 IPv4 DNS}"
```
```
#이렇게 로그인 위한 명령어를 파일을 불러와서 실행한다.
vim /C/deploy/live_server_ssh.sh
```

### 도커 설치
> [참고자료](https://www.youtube.com/@code1218)

<br>

### Docker를 활용해 AWS EC2에 배포
```
docker pull [dockerHub Id]/[이미지명]   # Docker Image 다운로드
```

```
docker run -d -p 8080:8080 [dockerHub Id]/[이미지명]
```
> docker run -d -p [호스트 port]:[컨테이너 port] [DockerHub ID]/[이미지명] <br>
> ocker Image를 실행한 형태인 컨테이너로 만드는 명령어


## ✔️ 도커를 활용한 EC2 배포 과정에서 발생한 문제점들과 해결 방법
### 1. git bash 멈춤 현상 (EC2 접속오류)
#### 현상
git bash로 ssh 접속을 시도했으나 접속이 되지 않았고, aws에서 직접 인스턴스를 연결하려 했더니 해당 오류가 발생했습니다.
```
EC2 Instance Connect is unable to connect to your instance. Ensure your instance network settings are configured correctly for EC2 Instance Connect. ....
```
#### 해결 :인스턴스 사용자 데이터 편집하기
> [참고 사이트](https://velog.io/@fo_rdang/ec2-%EB%B0%B0%ED%8F%AC-Failed-to-connect-to-your-instance#%EC%8B%9C%EB%8F%848-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%8E%B8%EC%A7%91%ED%95%98%EA%B8%B0)

인스턴스 사용자 데이터를 아래와 같이 저장합니다. <br>
```
Content-Type: multipart/mixed; boundary="//"
MIME-Version: 1.0
--//
Content-Type: text/cloud-config; charset="us-ascii"
MIME-Version: 1.0
Content-Transfer-Encoding: 7bit
Content-Disposition: attachment; filename="cloud-config.txt"
#cloud-config
cloud_final_modules:
- [scripts-user, always]
--//
Content-Type: text/x-shellscript; charset="us-ascii"
MIME-Version: 1.0
Content-Transfer-Encoding: 7bit
Content-Disposition: attachment; filename="userdata.txt"
#!/bin/bash
sudo ufw allow ssh
sudo ufw allow 22
sudo ufw allow 443
sudo ufw allow 8080
sudo ufw allow 80
sudo ufw status 
sudo ufw enable

--//
```

<br><br>

### 2. ec2 접속 했을 때 멈춤 현상
#### 현상
사용자 편집을 통해 EC2 접속에 성공했으나, <br>
Git Bash에서 명령어를 입력하여 우분투에 접속할 때 접속이 막히거나, 이미 접속된 상태에서 명령어를 입력하면 멈추는 현상이 발생했습니다.

#### 해결 :메모리 스왑
```
sudo fallocate -l 1G /swapfile
```
> 스왑 파일 생성: 1GB 크기의 스왑 파일을 생성한다.

<br>

```
sudo chmod 600 /swapfile # 스왑 파일 권한 변경


sudo mkswap /swapfile # 스왑 파일 설정:생성한 스왑 파일을 스왑 공간으로 설정한다.


sudo swapon /swapfile # 스왑 파일 활성화

free -h   # 스왑 확인
```

<br>

```
sudo nano /etc/fstab 

swapfile none swap sw 0 0 # 추가입력
```
> 시스템 재부팅 후에도 스왑 파일이 자동으로 활성화되도록 /etc/fstab 파일에 설정을 추가해야 한다.

<br>

```
Ctrl + O (문서 저장)
Enter (저장 확인)
Ctrl + X (에디터 종료)
```
> 위와 같은 명령어로 저장하고 나간다.


# ✅ GIT Actions을 이용한 CI/CD 적용
[블로그 - Spring boot 프로젝트 Github Actions + Docker를 활용하여 EC2에 배포하기](https://hsuzzang.tistory.com/entry/CICD-Spring-boot-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-Github-Actions-Docker%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-EC2%EC%97%90-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0#google_vignette)를 참고하여 배포를 성공하였습니다.

## ✔️ 1. Workflows 작성
[CI&CD 스크립트 보러가기](https://github.com/Kim-Gyuri/SanrioShop/blob/develop/.github/workflows/ActionGradle.yml)

## ✔️ 2. secrets 작성
스크립트에서 찾는 환경변수를 설정합니다. <br>
### application-secret.yml에 대한 secret 설정
$OCCUPY_SECRET 환경 변수에 담긴 Base64로 인코딩된 비밀 값을 디코딩하고, <br>
`디코딩`된 내용을 src/main/resources/application-secret.yml 파일로 저장합니다. <br>
동일한 비밀 값을 디코딩한 내용을 src/test/resources/application-secret.yml 파일로 저장합니다.
#### 디코딩
> [Github Secrets에 secret파일 등록](https://mumomu.tistory.com/132) 블로그를 참고했다. secret 파일을 인코딩하여 secret에 등록하면 된다.

<br>

### GCP 인증파일에 대한 secret 설정
secret에 GCP_CREDENTIALS으로 json 파일을 등록한다.
> [참고 블로그 - secret에 json 넣고 싶을 때](https://velog.io/@godkimchichi/Github-Actions-secret%EC%97%90-json-%EB%84%A3%EA%B3%A0-%EC%8B%B6%EC%9D%84-%EB%95%8C)

<br>

### AWS에 대한 secret 설정
```
secrets.EC2_HOST :EC2 인스턴스 퍼블릭 DNS
secrets.EC2_PRIVATE_KEY :# pem 키
```
> `.pem 키`는 '-----BEGIN RSA PRIVATE KEY-----' 와 '-----END RSA PRIVATE KEY-----' 부분까지 포함해서 넣으면 된다.

<br>

### Docker에 대한 secret 설정
```
secrets.DOCKERHUB_TOKEN :도커 토큰
secrets.DOCKERHUB_USERNAME :사용자 이름
```

## ✔️ 3. 스크립트 실행
EC2 배포에 대한 스크립트를 정리해보자. <br>
```
    # EC2 배포
    - name: Docker image pull & Deploy to EC2
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.EC2_HOST }} # EC2 인스턴스 퍼블릭 DNS
        username: ubuntu
        key: ${{ secrets.EC2_PRIVATE_KEY }} # pem 키
        # 도커 작업
        script: |
            sudo docker login -u "${{ secrets.DOCKERHUB_USERNAME }}" --password "${{ secrets.DOCKERHUB_TOKEN }}"
            sudo docker pull ${{ secrets.DOCKERHUB_USERNAME }}/sanrio_server:latest
            sudo docker stop $(sudo docker ps -q) || true
            sudo docker rm $(sudo docker ps -a -q) || true
            sudo docker run -d --log-driver=syslog --name sanrio_server -p 8080:8080 ${{ secrets.DOCKERHUB_USERNAME }}/sanrio_server:latest
            sudo docker image prune -a -f
```

#### `uses:` <br>
appleboy/ssh-action은 SSH를 통해 원격 서버(여기서는 EC2 인스턴스)에 명령을 실행할 수 있는 GitHub Actions 플러그인이다.

#### docker 로그인 : <br>
> GitHub Secrets에서 제공된 사용자 이름(DOCKERHUB_USERNAME)과 토큰(DOCKERHUB_TOKEN)을 사용합니다.

#### docker 이미지 가져오기 : <br>
> Docker Hub에서 sanrio_server의 최신(latest) 이미지를 가져옵니다

#### 실행 중인 Docker 컨테이너 중지 및 삭제 : <br>
> 현재 실행 중인 모든 컨테이너를 중지(stop)하고, 삭제(rm)한다. <br>
|| true는 컨테이너가 없더라도 에러를 무시하도록 설정. <br>

#### 새로운 컨테이너 실행 : <br>
> Docker 컨테이너를 `백그라운드(-d)`에서 실행한다. <br>
컨테이너 이름은 sanrio_server로 지정했다. <br>
호스트의 8080 포트를 컨테이너의 8080 포트와 연결(-p 8080:8080). <br>
로그 드라이버를 syslog로 설정하여 시스템 로그에 기록. <br>

#### 사용하지 않는 Docker 이미지 정리 : <br>
> docker image prune -a -f
