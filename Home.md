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
│   │   └── pagination/ # ???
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
![image](https://github.com/user-attachments/assets/b336f839-7067-41fa-b723-26d070c161fe)
![image](https://github.com/user-attachments/assets/974c95a6-a668-4631-9a08-b3161fc4e009)

## 시작하기
### 필수 요구사항
- Java OpenJDK 17
- Gradle
- PostgreSQL

### 설치 및 실행
1. 레포지토리 clone
   ```
   git clone https://github.com/IDLE-Sparta/order-management-server.git
   ```

2. 프로젝트 디렉터리로 이동
   ```
   cd order-management-server
   ```

3. Gradle을 사용하여 프로젝트 빌드
   ```
   ./gradlew build
   ```

4. 애플리케이션 실행
   ```
   java -jar build/libs/order-management-server-0.0.1-SNAPSHOT.jar
   ```
