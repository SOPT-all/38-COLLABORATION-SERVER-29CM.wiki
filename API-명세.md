# API 명세

FE/BE 협업을 위한 API 명세와 공통 규격입니다.

## API 명세서 템플릿

### 개요

`[서비스명]`은 웹 기반 서비스로, 사용자가 브라우저에서 `[핵심 기능]`을 이용할 수 있도록 제공합니다.
본 API 문서는 `[서비스명]`의 REST API 엔드포인트와 공통 규격을 설명합니다.

### 기본 정보

- Base URL: `https://<base-url>/api/`
- API Version: `v0.1.0`
- Content-Type: `application/json`
- Character Encoding: `UTF-8`

### 인증

- 현재 프로젝트에서는 인증/인가를 구현하지 않습니다.
- 별도의 `Authorization` 헤더를 사용하지 않습니다.

### CORS

- Allowed Origins: `https://[web-domain]`
- Allowed Methods: `GET`, `POST`, `PATCH`, `PUT`, `DELETE`
- Allow Credentials: `false`

### Swagger / OpenAPI

- Swagger UI: `https://api.[domain]/swagger-ui/index.html`
- OpenAPI Spec: `https://api.[domain]/v3/api-docs`

## 공통 응답 규격

모든 API는 다음 공통 응답 형식을 사용합니다.

```json
{
  "code": "GLB-S001",
  "success": true,
  "message": "요청 성공",
  "data": {},
  "details": null
}
```

| 필드 | 타입 | 설명 | 예시 |
| --- | --- | --- | --- |
| `code` | String | 응답 코드 | `GLB-S001`, `CATEGORY-E001` |
| `success` | Boolean | 요청 성공 여부 | `true`, `false` |
| `message` | String | 응답 메시지 | `요청 성공`, `잘못된 요청입니다.` |
| `data` | T 또는 null | 성공 시 응답 데이터, 실패 시 null | `{...}` |
| `details` | Object 또는 null | 실패 시 부가 상세 정보 | `{"name":"필수 값입니다"}` |

### 성공 응답 예시

```json
{
  "code": "GLB-S001",
  "success": true,
  "message": "요청 성공",
  "data": {
    "categoryId": 1,
    "name": "공지사항"
  },
  "details": null
}
```

### 에러 응답 예시

```json
{
  "code": "CATEGORY-E001",
  "success": false,
  "message": "카테고리를 찾을 수 없습니다.",
  "data": null,
  "details": null
}
```

## 성공 코드

| 코드 | 메시지 | HTTP Status | 설명 |
| --- | --- | --- | --- |
| `GLB-S001` | 요청 성공 | 200 | 공통 성공 응답 |

## 에러 코드

### 공통 에러 코드

| 코드 | 메시지 | HTTP Status | 설명 |
| --- | --- | --- | --- |
| `GLB-E001` | 잘못된 요청입니다. | 400 | Validation 실패, JSON 파싱 실패 등 잘못된 요청 |
| `GLB-E002` | 서버 내부 오류가 발생했습니다. | 500 | 예상하지 못한 서버 오류 |

### 도메인 에러 코드

도메인별 에러 코드는 `{DOMAIN}-E001` 형식으로 작성합니다.

| 코드 | 메시지 | HTTP Status | 설명 |
| --- | --- | --- | --- |
| `CATEGORY-E001` | 카테고리를 찾을 수 없습니다. | 404 | 카테고리 리소스가 존재하지 않음 |

## HTTP Status Code

### 성공 응답

| Status Code | 설명 | 사용 예 |
| --- | --- | --- |
| 200 | OK | 요청 성공 |

### 클라이언트 에러

| Status Code | 설명 | 사용 예 |
| --- | --- | --- |
| 400 | Bad Request | 잘못된 요청, Validation 실패, 잘못된 파라미터 |
| 401 | Unauthorized | 현재 프로젝트에서는 인증/인가를 구현하지 않으므로 기본적으로 사용하지 않음 |
| 403 | Forbidden | 현재 프로젝트에서는 인증/인가를 구현하지 않으므로 기본적으로 사용하지 않음 |
| 404 | Not Found | 리소스를 찾을 수 없음 |
| 409 | Conflict | 리소스 충돌, 중복, 동시성 충돌 |
| 429 | Too Many Requests | 요청 한도 초과 |

### 서버 에러

| Status Code | 설명 | 사용 예 |
| --- | --- | --- |
| 500 | Internal Server Error | 서버 내부 오류 |
| 503 | Service Unavailable | 서비스 일시 중단 |
| 504 | Gateway Timeout | 게이트웨이 타임아웃 |

## 날짜/시간 형식

| 타입 | 형식 | 예시 |
| --- | --- | --- |
| LocalDate | `YYYY-MM-DD` | `2025-01-10` |
| LocalDateTime | `YYYY-MM-DDTHH:mm:ss` | `2025-01-10T10:30:00` |

## Validation 규칙

### 기본 제약 조건

| 어노테이션 | 설명 | 예시 |
| --- | --- | --- |
| `@NotNull` | null 불가 | 필수 값 |
| `@NotBlank` | null, 공백 불가 | 필수 문자열 |
| `@NotEmpty` | null, 빈 컬렉션 불가 | 필수 리스트 |

### 크기 제약

| 어노테이션 | 설명 | 예시 |
| --- | --- | --- |
| `@Size(min, max)` | 문자열 또는 컬렉션 크기 제한 | `@Size(max = 100)` |
| `@Min(value)` | 숫자 최소값 | `@Min(1)` |
| `@Max(value)` | 숫자 최대값 | `@Max(150)` |

### 기타 제약

| 어노테이션 | 설명 | 예시 |
| --- | --- | --- |
| `@Positive` | 0보다 큰 양수 | `@Positive` |
| `@Pattern(regex)` | 정규식 패턴 매칭 | `@Pattern("[가-힣a-zA-Z0-9]+")` |

### 도메인별 제약 조건 예시

| 도메인 | 필드 | 제약 조건 |
| --- | --- | --- |
| Category | name | max=30, not blank |
| Category | description | max=200 |
| Item | name | max=50, not blank |

## API 데이터베이스 템플릿

Notion의 inline API 데이터베이스는 다음 필드를 기준으로 API 명세를 관리합니다.

| 필드 | 타입 | 값 |
| --- | --- | --- |
| API 이름 | title | API 이름 |
| URL | text | API URL |
| method | select | `POST`, `GET`, `PUT`, `PATCH`, `DELETE` |
| 탭 | select | `홈` |
| BE 담당자 | person | BE 담당자 |
| FE 담당자 | person | FE 담당자 |
| 서버 구현 현황 | status | `시작 전`, `진행 중`, `완료` |
| 웹 구현 현황 | select | `시작 전`, `진행 중`, `완료` |

### API 작성 예시

기본 정보:

- API 이름: 예시
- URL: `/main`
- Method: `GET`
- 탭: 홈
- 서버 구현 현황: 시작 전
- 웹 구현 현황: 시작 전

API 상세 템플릿:

```text
한 줄 설명(무엇을 하는 API인지)

기본 정보
- URL: /<path>
- Method: GET | POST | PUT | PATCH | DELETE
- Auth: Required/Optional
```

Request Header:

| Name | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `[Header-Name]` | `[Type]` | Yes/No | `[설명]` | `[예시]` |

Query Params:

| Name | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `[param]` | `[Type]` | Yes/No | `[설명]` | `[예시]` |

Request Body:

```json
{
  "example": "..."
}
```

Response 200 OK:

```json
{
  "code": "S200",
  "message": "성공",
  "data": {
    "...": "..."
  }
}
```

Response field:

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `[data.field]` | `[Type]` | `[설명]` |

Error Responses:

| HTTP Status | Error Code | Description |
| --- | --- | --- |
| `[400/401/403/404/500]` | `[Code]` | `[설명]` |

사용 예시:

```text
<Method> /api/<path>
[Header-Name]: [value]
```

## 변경 이력

| 버전 | 날짜 | 변경 내용 | 작성자 |
| --- | --- | --- | --- |
| v0.1.0 | YYYY-MM-DD | 초기 버전 작성 | `[작성자]` |

## 문의

- FE 담당자:
- BE 담당자: 김규일

