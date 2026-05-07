# 38 합세 프로젝트 문서

## 문서 목차

이 프로젝트의 협업 규칙, 개발 가이드, API 명세는 주제별 문서로 분리되어 있습니다.
필요한 문서를 클릭하여 확인하세요.

---

## 팀 협업

### [Ground Rule](process-Ground-Rule)

팀의 협업을 위한 기본 규칙입니다.

- 커뮤니케이션 규칙
- 문서화 규칙
- 코드 관리 규칙
- 기술 스택 선정 규칙

---

## 아키텍처

### [아키텍처 가이드](architecture-Architecture)

프로젝트의 패키지 구조와 역할별 책임에 대한 가이드입니다.

- 도메인 중심 패키지 구조
- Controller, Service, Repository, Domain 책임
- 도메인별 code/exception 관리 기준

### [AWS 인프라 아키텍처](infra-AWS-Architecture)

AWS 인프라 구성 다이어그램입니다.

---

## 기술 스택

### [29CM 기술 스택](tech-stack-Tech-Stack)

프로젝트에서 사용하는 기술 스택과 도입 예정 인프라입니다.

- Java 17, Spring Boot 3.5.x, Gradle
- Spring Web, JPA, Validation, Actuator
- MySQL, AWS, S3
- SpringDoc OpenAPI, Lombok

---

## 컨벤션

### [코드 스타일 가이드](conventions-CODE-STYLE)

코드 작성 스타일과 네이밍 규칙입니다.

- 네이밍 컨벤션
- import, 중괄호, 포맷팅 규칙
- 로거 및 Lombok 사용 기준

### [코딩 가이드](conventions-Coding-Guide)

실제 코드 작성 시 따라야 할 구체적인 규칙입니다.

- DTO 작성 규칙
- Entity 작성 규칙
- Configuration 작성 규칙

### [API 컨벤션](conventions-API-Convention)

REST API 설계 및 문서화 규칙입니다.

- 공통 응답 컨벤션
- 예외 처리 컨벤션
- Swagger 컨벤션

### [Git 워크플로우](conventions-Git-Workflow)

협업을 위한 Git 사용 규칙입니다.

- Commit 컨벤션
- Branch 컨벤션
- Issue/PR 작성 기준

---

## API 명세

### [API 명세서 템플릿](api-Specification-Template)

FE/BE 협업을 위한 API 문서 작성 템플릿입니다.

### [공통 규격 및 에러코드](api-Common-Spec)

공통 응답, 성공/에러 코드, HTTP status, 날짜/시간, validation 규칙입니다.

### [API 작성 예시](api-API-Example)

API 데이터베이스 필드와 API 상세 작성 예시입니다.

---

## 기여 가이드

문서 개선이 필요하다면 관련 이슈를 생성하고 팀원들과 논의한 뒤 합의된 내용을 wiki에 반영합니다.
