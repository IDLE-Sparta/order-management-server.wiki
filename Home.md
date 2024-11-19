Welcome to the order-management-server wiki!

## API Document
https://www.notion.so/teamsparta/API-3bc9469612954c23a09eaad935f7a4ab

## 프로젝트 패키지 구조
```
/main/java/com/sparta/ordermanagement
│
├── application/# 주요 비즈니스 로직과 흐름을 관리
│   ├── admin/ # 관리자 기능과 관련된 애플리케이션 서비스 정의
│   ├── domain/ # 핵심 비즈니스 로직에서 사용될 벨류 객체
│   ├── exception/ # 프로젝트에서 발생하는 예외 처리 관련 클래스
│   ├── output/ # 외부와의 통신(DB 등)을 위한 어뎁터 인터페이스 
│   └── service/ # 주요 비즈니스 로직을 실행하는 서비스 클래스
│   
│
├── bootstrap/ # 애플리케이션의 주요 진입점으로 초기화, 설정, 컨트롤러 로직 등을 포함
│   ├── admin/ # 관리자 기능 관련 컨트롤러와 DTO 
│   ├── auth/ # 인증 및 인가 관련 클래스 
│   ├── config/ # 글로벌 설정 및 애플리케이션 환경 구성 클래스
│   ├── filter/ # 요청 및 응답 필터링 관련 클래스 (ex: 인증 필터)
│   ├── rest/ 
│   │   ├── controller/ # REST API 컨트롤러와 요청 핸들링 클래스
│   │   ├── dto/ # 데이터 전송 객체(Data Transfer Object)를 모아두는 계층
│   │   ├── exception/ # 예외 처리와 관련된 클래스
│   │   └── pagination/ # 페이징 처리와 관련된 클래스
│   │
│   └── util/ # 공통 유틸리티 클래스
│
│
└── framework/
   ├── admin/ # 관리자 기능 관련 클래스
   ├── config/ # 글로벌 설정 및 애플리케이션 환경 구성 클래스
   └── persistence/ # 데이터 접근 계층 및 영속성과 관련 클래스 
       ├── adapter/ # application 계층과 framework 계층을 연결하는 클래스
       ├── entity/ # 데이터베이스와 매핑되는 엔티티 클래스
       ├── repository/ # 데이터베이스 접근을 위한 Repository 인터페이스 및 구현체
       ├── scheduler/ # 정기 작업(Scheduler) 관련 클래스
       └── vo/ # Value Object, 불변 데이터 객체 

```
## Application Architecture
* Admin 기능은 MVC 아키텍처를 적용하여 구현했습니다.
![image](https://github.com/user-attachments/assets/b336f839-7067-41fa-b723-26d070c161fe)
![image](https://github.com/user-attachments/assets/974c95a6-a668-4631-9a08-b3161fc4e009)

## 시작하기
### 필수 요구사항
- Java OpenJDK 17
- Gradle
- PostgreSQL

### 🔍 How To Start

1. git clone 
    ```
   git clone https://github.com/IDLE-Sparta/order-management-server.git
   ```

2. docker 설치 
    ```
   sudo apt-get update
   sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   sudo apt-get update
   sudo apt-get install docker-ce
   sudo docker --version
   ```

3. docker-compose 설치
    ```
   sudo curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   sudo chmod +x /usr/local/bin/docker-compose
   docker-compose --version
   ```

    > +) docker 관련 오류가 발생할 시
    > docker 그룹에 사용자 추가하기 
    > ```
    > sudo usermod -aG docker $USER
    > ```
    > 
    > 변경사항을 저장하기 위해 docker 로그아웃 후 다시 로그인

<br>

4. .env, schema.sql, swagger.yml 파일 만들기

- 보안과 유지보수를 용이하게 하기 위해 .env 파일을 생성했습니다. 
- database에 테이블을 생성하기 위한 schema.sql을 생성합니다. 
- Swagger를 위한 swagger.yml을 생성합니다. 
- 프로젝트의 루트 디렉토리에 생성합니다.
    ```
    /order-management-server
    │
    ├── .env
    ├── schema.sql
    ├── swagger.yml
    ```

    ```
    DB_NAME=         # DB 명 
    DB_USER=         # 사용자 명 
    DB_PW=           # 비밀번호
    JWT_KEY=         # JWT Key
    AI_KEY=          # AI Key
    PG_ADMIN_EMAIL=  #이메일
    PG_ADMIN_PW=     #비밀번호
    ```
- .env 파일의 template은 위와 같습니다. 

<br>

5. docker-compose를 실행합니다.
    ```
    docker-compose up -d --build
    ```
    - Dockerfile이 빌드되고 SpringBoot Web Application과 PostgreSQL, pgAdmin 3개의 docker container가 생성되고 실행됩니다.