# 공통 규격 및 에러코드

## 공통 응답 규격

모든 API는 다음과 같은 공통 응답 형식을 사용합니다.

### 응답 구조

```json
{
  "code": "GLB-S001",
  "success": true,
  "message": "요청이 성공했습니다.",
  "data": {}
}
```

### 필드 설명

| 필드 | 타입 | 설명 | 예시 |
| --- | --- | --- | --- |
| `code` | String | 응답 코드 | `GLB-S001`, `CATEGORY-E001` |
| `success` | Boolean | 요청 성공 여부 | `true`, `false` |
| `message` | String | 응답 메시지 | `요청이 성공했습니다.`, `잘못된 요청입니다.` |
| `data` | T 또는 Object | 성공 시 응답 데이터, 실패 시 필요한 오류 데이터 | `{...}` |

응답 데이터가 없는 경우 `data` 필드는 응답에서 생략될 수 있습니다.

### 성공 응답 예시

```json
{
  "code": "GLB-S001",
  "success": true,
  "message": "요청이 성공했습니다.",
  "data": {
    "categoryId": 1,
    "name": "공지사항"
  }
}
```

### 에러 응답 예시

```json
{
  "code": "CATEGORY-E001",
  "success": false,
  "message": "카테고리를 찾을 수 없습니다."
}
```

### Validation 실패 응답 예시

```json
{
  "code": "GLB-E001",
  "success": false,
  "message": "잘못된 요청입니다.",
  "data": {
    "email": "올바른 이메일 형식이 아닙니다",
    "name": "이름은 필수입니다"
  }
}
```

---

## 성공 코드

| 코드 | 메시지 | HTTP Status | 설명 |
| --- | --- | --- | --- |
| `GLB-S001` | 요청이 성공했습니다. | 200 | 공통 성공 응답 |
| `GLB-S002` | 리소스가 생성되었습니다. | 201 | 리소스 생성 성공 |
| `GLB-S003` | 요청이 성공적으로 처리되었습니다. | 204 | 응답 본문 없는 성공 |

---

## 에러 코드

### 공통 에러 코드

| 코드 | 메시지 | HTTP Status | 설명 |
| --- | --- | --- | --- |
| `GLB-E001` | 잘못된 요청입니다. | 400 | Validation 실패, JSON 파싱 실패 등 잘못된 요청 |
| `GLB-E002` | 인증이 필요합니다. | 401 | 인증이 필요한 요청 |
| `GLB-E003` | 접근 권한이 없습니다. | 403 | 권한이 없는 요청 |
| `GLB-E004` | 요청한 리소스를 찾을 수 없습니다. | 404 | 존재하지 않는 리소스 또는 경로 요청 |
| `GLB-E005` | 서버 내부 오류가 발생했습니다. | 500 | 예상하지 못한 서버 오류 |

### 도메인 에러 코드

도메인별 에러 코드는 `{DOMAIN}-E001` 형식으로 작성합니다.

| 코드 | 메시지 | HTTP Status | 설명 |
| --- | --- | --- | --- |
| `CATEGORY-E001` | 카테고리를 찾을 수 없습니다. | 404 | 카테고리 리소스가 존재하지 않음 |

---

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

---

## 날짜/시간 형식

| 타입 | 형식 | 예시 |
| --- | --- | --- |
| LocalDate | `YYYY-MM-DD` | `2025-01-10` |
| LocalDateTime | `YYYY-MM-DDTHH:mm:ss` | `2025-01-10T10:30:00` |

---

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
