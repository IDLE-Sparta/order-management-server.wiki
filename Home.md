Welcome to the order-management-server wiki!

## API Document

## 프로젝트 패키지 구조
```
/main/java/com/sparta/ordermanagement
│
├── application/# 비즈니스 로직 관련 클래스들을 모은 패키지
│   ├── admin/ # 프로젝트에 필요한 다양한 enumType들을 정의
│   ├── domain/ # 환경변수 (DB, JWT) 등을 프로젝트에 import
│   ├── exception/ # 프로젝트에서 발생하는 예외 처리 관련 Class 정의
│   ├── output/ # ffmpeg 라이브러리 사용을 위한 Class 정의
│   └── service/ # JWTProvider 등 Security 관련 클래스 정의
│   
│
├── bootstrap/
│   ├── admin/ # 프로젝트에 필요한 다양한 enumType들을 정의
│   ├── auth/ # 환경변수 (DB, JWT) 등을 프로젝트에 import
│   ├── config/ # 프로젝트에서 발생하는 예외 처리 관련 Class 정의
│   ├── filter/ # ffmpeg 라이브러리 사용을 위한 Class 정의
│   ├── rest/ # JWTProvider 등 Security 관련 클래스 정의
│   └── util/ # JWTProvider 등 Security 관련 클래스 정의
│
│
└── framework/
   ├── dao/ # Entity, Repository를 통해 DB 작업 관련 Class 정의
   ├── dto/ # FE Req를 받아들이기 위한 Data Transfer Object
   ├── entity/ # DB와의 작업을 위한 데이터 Class 정의
   ├── model/ # NoSQL DB와의 작업을 위한 Model Class 정의
   ├── oauth/ # OAuth 구현 관련 데이터 Class 정의
   └── repository/ # JPA를 통해 Query를 실행하는 Class 정의


```

## Entitiy-Relationship-Diagram
![image](https://github.com/user-attachments/assets/9f5b7d43-2c31-444d-bd72-578293aa8edc)

## 시작하기
### 필수 요구사항
- Java OpenJDK 21.0.2
- Gradle
- MariaDB, MongoDB
- ffmpeg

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
