## 1. Introduction
다음은 order-management-server 프로젝트의 API 문서입니다. 이 문서에서는 API 엔드포인트와 API 사용 방법에 대한 세부 사항을 확인할 수 있습니다.

## 2. Endpoints Overview

각 엔드포인트에 대한 간단한 리스트와 설명을 제공합니다.

- **User Endpoints**: `/users`, `/login`
- **Product Endpoints**: `/products`, `/products/{id}`
- **Order Endpoints**: `/orders`, `/orders/{id}`

각 엔드포인트에 대한 간단한 설명과 HTTP 메서드(GET, POST 등)를 포함합니다.

## 3. Error Handling

Hearus Spring Backend 에서 사용하는 공통적인 에러 코드들을 설명합니다.

- **400 Bad Request**: 클라이언트 요청 오류. (필수 파라미터 누락 등)
- **401 Unauthorized**: 인증 오류. (Bearer 토큰 인증 실패, 토큰 누락 등)
- **404 Not Found**: 리소스 미발견.
- **409 Conflict**: 서버의 현재 상태와 클라이언트 요청이 충돌 (중복 회원 가입 등)
- **500 Internal Server Error**: 서버 오류.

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

# User API
## 1. **Sign In API**
### **Request Header**

| **파라미터** | **타입** | **필수여부** | **설명** |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

### **Request Elements**

| **파라미터** | **타입** | **필수여부** | **설명** |
| --- | --- | --- | --- |
| userId | String | 필수 | 아이디 |
| password | String | 필수 | 비밀번호 |

```json
 #ID, PASSWORD 제약조건
  	@Pattern(
            regexp = "^[a-z0-9]{4,10}$",
            message = "아이디는 4자 이상 10자 이하의 알파벳 소문자와 숫자로 구성되어야 합니다."
    )
    private String userStringId;

    @Pattern(
            regexp = "^(?=.*[a-zA-Z])(?=.*[0-9])(?=.*[!@#$%^&*()_+~`|}{\\[\\]:;?><,./-]).{8,15}$",
            message = "비밀번호는 8자 이상 15자 이하의 알파벳, 숫자, 특수문자를 포함해야 합니다."
    )
    private String password;
  
```

### **요청 예시**

```json
POST /api/v1/signin

{
  "userId": "anc12",
  "password": "abc1234!"
}
```

### **Response Elements**

| **필드** | **타입** | **필수여부** | **설명** |
| --- | --- | --- | --- |
| - | - | - | - |

### **응답 예시**

``` json
HTTP/1.1 200 OK
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VySWQiLCJpYXQiOjE2NzkwODAwMDAsImV4cCI6MTY3OTA4MzYwMH0.L6XLjT_vbgvCFehLJXE_NvhTLOaN3ICxVsmU4D2qKPg

user signin successfully
```

### 오류 응답 예시

```json
{
    "message": "유효하지 않은 ID",
    "statusCode": 400
}
```

```json
{
    "message": "유효하지 않은 비밀번호",
    "statusCode": 400
}
```
### **Request Header**

| **파라미터** | **타입** | **필수여부** | **설명** |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

### **Request Elements**

| **파라미터** | **타입** | **필수여부** | **설명** |
| --- | --- | --- | --- |
| userId | String | 필수 | 아이디 |
| password | String | 필수 | 비밀번호 |
| role | String | 필수 | 권한
`CUSTOMER: 고객` 
`OWNER: 점주` |

```json
  	# ID, PASSWORD 제약 조건
  	@Pattern(
            regexp = "^[a-z0-9]{4,10}$",
            message = "아이디는 4자 이상 10자 이하의 알파벳 소문자와 숫자로 구성되어야 합니다."
    )
    private String userStringId;

    @Pattern(
            regexp = "^(?=.*[a-zA-Z])(?=.*[0-9])(?=.*[!@#$%^&*()_+~`|}{\\[\\]:;?><,./-]).{8,15}$",
            message = "비밀번호는 8자 이상 15자 이하의 알파벳, 숫자, 특수문자를 포함해야 합니다."
    )
    private String password;
  
```

### **요청 예시**

```json
POST /api/v1/users/signup

{
  "userId": "anc12",
  "password": "abc1234!",
  "role": "user"
}
```

### **Response Elements**

| **필드** | **설명** |
| --- | --- |
| userStringId | 유저 식별값 |

### **응답 예시**

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
		"userStringId": "123e4567-e89b-12d3-a456-426614174000"
}
```

### 오류 응답 예시

```json
{
    "message": "동일한 Id를 가진 유저가 이미 존재합니다.",
    "statusCode": 400
}
```

```json
{
    "message": "관리자 계정은 등록할 수 없습니다.",
    "statusCode": 400
}
```

```json
{
    "message": "아이디는 4자 이상 10자 이하의 알파벳 소문자와 숫자로 구성되어야 합니다.",
    "statusCode": 400
}
```

```json
{
    "message": "비밀번호는 8자 이상 15자 이하의 알파벳, 숫자, 특수문자를 포함해야 합니다.",
    "statusCode": 400
}
```