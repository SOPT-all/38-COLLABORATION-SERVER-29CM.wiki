# API 작성 예시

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

## API 작성 예시

기본 정보:

- API 이름: 예시
- URL: `/main`
- Method: `GET`
- 탭: 홈
- 서버 구현 현황: 시작 전
- 웹 구현 현황: 시작 전

### 상세 템플릿

```text
한 줄 설명(무엇을 하는 API인지)

기본 정보
- URL: /<path>
- Method: GET | POST | PUT | PATCH | DELETE
- Auth: Required/Optional
```

### Request

#### Header

| Name | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `[Header-Name]` | `[Type]` | Yes/No | `[설명]` | `[예시]` |

#### Query Params

| Name | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `[param]` | `[Type]` | Yes/No | `[설명]` | `[예시]` |

#### Body

```json
{
  "example": "..."
}
```

### Response

#### 200 OK

```json
{
  "code": "GLB-S001",
  "success": true,
  "message": "요청이 성공했습니다.",
  "data": {
    "...": "..."
  }
}
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `[data.field]` | `[Type]` | `[설명]` |

#### Error Responses

| HTTP Status | Error Code | Description |
| --- | --- | --- |
| `[400/401/403/404/500]` | `[Code]` | `[설명]` |

### 사용 예시

```text
<Method> /api/<path>
[Header-Name]: [value]
```

### 참고사항

- 정렬, 페이징, 캐싱, 제약사항 등 필요한 내용을 작성합니다.
