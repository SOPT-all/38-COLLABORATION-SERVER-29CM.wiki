# API 명세서 템플릿

## 개요

`[서비스명]`은 웹 기반 서비스로, 사용자가 브라우저에서 `[핵심 기능]`을 이용할 수 있도록 제공합니다.
본 API 문서는 `[서비스명]`의 REST API 엔드포인트와 공통 규격을 설명합니다.

## 기본 정보

- Base URL: `https://<base-url>/api/`
- API Version: `v0.1.0`
- Content-Type: `application/json`
- Character Encoding: `UTF-8`

## 인증

- 현재 프로젝트에서는 인증/인가를 구현하지 않습니다.
- 별도의 `Authorization` 헤더를 사용하지 않습니다.

## CORS

브라우저 클라이언트에서 호출되므로 CORS 정책을 명확히 정의합니다.

- Allowed Origins: `https://[web-domain]`
- Allowed Methods: `GET`, `POST`, `PATCH`, `PUT`, `DELETE`
- Allow Credentials: `false`

## Swagger / OpenAPI

- Swagger UI: `https://api.[domain]/swagger-ui/index.html`
- OpenAPI 스펙: `https://api.[domain]/v3/api-docs`

## 공통 문서

- [공통 규격 및 에러코드](api-Common-Spec)
- [API 작성 예시](api-API-Example)

## 변경 이력

| 버전 | 날짜 | 변경 내용 | 작성자 |
| --- | --- | --- | --- |
| v0.1.0 | YYYY-MM-DD | 초기 버전 작성 | `[작성자]` |

## 문의

- FE 담당자:
- BE 담당자: 김규일

