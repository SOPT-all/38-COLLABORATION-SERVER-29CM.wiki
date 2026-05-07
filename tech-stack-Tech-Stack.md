# 기술 스택

## 언어 및 런타임

### Java 17

- JDK: Java 17
- 빌드 도구: Gradle Wrapper

#### 선택 이유

- Java 17은 장기간 운영으로 호환성이 좋고 과제를 Java 17로 진행했기에 Java 17을 사용합니다.
- `record` 등 최신 Java 문법을 DTO와 공통 응답 객체에 활용할 수 있습니다.
- Spring Boot 3.5.x와 호환성이 좋고, 향후 버전 업그레이드에도 대응하기 쉽습니다.

---

## 백엔드 프레임워크

### Spring Boot 3.5.14

주요 스타터 모듈:

- `spring-boot-starter-web`: REST API 개발
- `spring-boot-starter-data-jpa`: ORM 및 데이터 영속성
- `spring-boot-starter-validation`: 요청 DTO 검증
- `spring-boot-starter-actuator`: 헬스 체크 및 운영용 엔드포인트

#### 선택 이유

- Spring 생태계의 표준적인 웹 애플리케이션 개발 방식을 사용할 수 있습니다.
- JPA, Validation, Actuator 등 서버 개발에 필요한 기능을 일관된 방식으로 구성할 수 있습니다.
- 현재 프로젝트는 Spring Boot 3.5.x 라인을 기준으로 설정합니다.

---

## 데이터베이스

### MySQL

운영 및 로컬 개발 환경의 메인 데이터베이스로 사용합니다.

관련 의존성:

- `com.mysql:mysql-connector-j`

#### 선택 이유

- 팀 프로젝트에서 관계형 데이터 모델을 안정적으로 다루기 적합합니다.
- Spring Data JPA와 함께 사용하기 좋습니다.
- 로컬 개발과 배포 환경을 같은 DB 계열로 맞추기 쉽습니다.

---

## ORM 및 데이터 접근

### Spring Data JPA

기본적인 CRUD와 Repository 추상화를 위해 사용합니다.

#### 사용 기준

- Repository는 Spring Data JPA Repository를 기본으로 사용합니다.
- 복잡한 쿼리는 필요할 때만 별도 구현을 검토합니다.
- 현재 프로젝트에서는 Querydsl을 사용하지 않습니다.

---

## API 문서화

### SpringDoc OpenAPI 2.8.14

Swagger UI 기반 API 문서를 자동 생성합니다.

관련 의존성:

- `org.springdoc:springdoc-openapi-starter-webmvc-ui`

#### 사용 기준

- Controller에는 `@Tag`, `@Operation`, `@Parameter`를 사용합니다.
- DTO에는 `@Schema`를 사용합니다.
- 에러 응답 예시는 필요하다고 판단되면 팀 논의 후 추가합니다.

---

## 인프라

### AWS

배포 및 운영 인프라 후보로 사용합니다.

예상 사용 영역:

| 서비스 | 용도 |
| --- | --- |
| EC2 | Spring Boot 애플리케이션 서버 실행 |
| RDS | MySQL 운영 데이터베이스 |
| S3 | 이미지 등 정적 파일 저장 |
| IAM | 서비스 접근 권한 관리 |

### S3

이미지나 파일 업로드 기능이 필요해질 경우 정적 파일 저장소로 사용합니다.

#### 현재 상태

- 현재 서버 코드에는 S3 의존성을 추가하지 않았습니다.
- 파일 업로드 요구사항이 확정되면 AWS SDK 또는 Spring Cloud AWS 도입을 검토합니다.

---

## 운영 및 모니터링

### Spring Boot Actuator

운영 상태 확인과 헬스 체크를 위해 사용합니다.

현재 health endpoint:

```text
GET /api/v1/health
```

---

## 주요 라이브러리

### Lombok

반복적인 getter, 생성자, logger 코드를 줄이기 위해 사용합니다.

주요 사용 어노테이션:

- `@Getter`
- `@RequiredArgsConstructor`
- `@NoArgsConstructor`
- `@Builder`
- `@Slf4j`

### Spring Boot Configuration Processor

`@ConfigurationProperties` 기반 설정 클래스 작성 시 IDE 자동완성과 설정 메타데이터 생성을 지원합니다.

---

## 현재 사용하지 않는 기술

다음 기술은 초기 설정에서 제외합니다.

- Querydsl
- 테스트 환경 및 테스트 의존성
- S3 관련 서버 의존성

필요한 시점에 팀 논의 후 추가합니다.

