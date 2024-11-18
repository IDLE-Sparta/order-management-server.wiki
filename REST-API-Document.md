## 1. Introduction
다음은 IDLE팀 order-management-server 프로젝트의 API 문서입니다. 이 문서에서는 API 엔드포인트와 API 사용 방법에 대한 세부 사항을 확인할 수 있습니다.

## 2. Endpoints Overview

각 엔드포인트에 대한 간단한 리스트를 제공합니다.

- **User Endpoints**: `/api/v1/users`
- **Shop Endpoints**: `/api/v1/shops`
- **Order Endpoints**: `/api/v1/orders`
- **Ai Endpoints**: `/api/v1/ai`
- **Admin Endpoints**: `/admin/v1`


## 3. Error Handling

Hearus Spring Backend 에서 사용하는 공통적인 에러 코드들을 설명합니다.

- **400 Bad Request**: 클라이언트 요청 오류. (필수 파라미터 누락 등)
- **401 Unauthorized**: 인증 오류. (Bearer 토큰 인증 실패, 토큰 누락 등)
- **404 Not Found**: 리소스 미발견.
- **409 Conflict**: 서버의 현재 상태와 클라이언트 요청이 충돌 (중복 회원 가입 등)
- **500 Internal Server Error**: 서버 오류.

## 4. Basic Response
API 요청에 따른 기본적인 응답 구조는 다음과 같습니다.
| 이름       | 타입      | 설명                            | 필수         |
|------------|-----------|---------------------------------|--------------|
| status     | String    | HTTP 상태 메시지                | O            |
| msg        | String    | 요청에 대한 상세 메시지          | O            |
| obj    | Object   | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음                 | O    |
| success    | Boolean   | 요청의 성공 여부                 | O            |

### 응답 예시
```json
{
  "status": "200 OK",
  "msg": "요청이 성공적으로 처리되었습니다.",
  "obj":{
      "id": 1,
      "name": "Sample Object 1"
   },
  "success": true
}
```
```json
{
  "status": "404 NOT FOUND",
  "msg": "요청에 대한 자원이 없습니다.",
  "obj": null,
  "success": false
}
```

## 5. Detailed API Documentation

각 API 엔드포인트는 특정 기능을 수행하며, 사용자는 이를 통해 서버와 상호작용할 수 있습니다. 모든 API는 HTTP 메서드를 통해 접근되며, 요청과 응답은 JSON 형식으로 이루어집니다. 아래는 각 API 엔드포인트에 대한 상세한 설명입니다.

이 문서는 클라이언트와 서버 간의 원활한 통신을 돕기 위한 가이드로, 각 엔드포인트의 역할, 필요한 요청 매개변수, 그리고 응답 형식을 포함합니다. 이를 통해 개발자는 보다 쉽게 API를 이해하고 사용할 수 있으며, 유지 보수 및 확장이 용이한 구조로 관리됩니다.

## Auth API
### 1. 회원가입
#### - 기본정보
| HTTP Method | Endpoint           |
|-------------|--------------------|
| POST         | `/api/v1/auth/signup`           | 

#### - 요청
##### 본문
| 이름   | 타입             | 설명                | 필수  |
|--------|------------------|---------------------|-------|
| userName    | String         | 회원가입할 사용자 이름    | O      |
| userEmail   | String         | 회원가입할 사용자 이메일 (이메일 형식)      | O      |
| userPassword    | String    | 회원가입할 사용자 비밀번호 (8자 이상)   | O      |
| userIsOAuth    | String    | OAuth 사용 여부    | X      |

#### - 응답
##### 본문
| 이름 | 타입           | 설명                     | 필수         |
|-------------|--------------------|---------------------------------|----------|
| status         | String           | Http 상태 메시지                | O         |
| msg         | String           | 요청 특이사항에 대한 메시지                | O         |
| obj    | Object   | 요청에 대한 적절한 데이터를 가짐. 때에 따라 null을 가질 수 있음                 | O    |
| success         | Boolean           | 요청 성공 여부                | O         |

#### - 예제
##### 요청
```bash
curl -X 'POST' \
  'https://www.hearus-spring-be.shop:8080/api/v1/auth/signup' \
  -H 'accept: application/hal+json' \
  -H 'Content-Type: application/json' \
  -d '{
  "userEmail": "hear@naver.com",
  "userPassword": "testtest123@",
  "userIsOAuth": false,
  "userName": "김히얼"
}'
```
##### 응답
```json
{
  "status": "CREATED",
  "msg": "Signup Success",
  "object": null,
  "success": true
}
```