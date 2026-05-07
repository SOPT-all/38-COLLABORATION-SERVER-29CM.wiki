# 코딩 가이드

## 1. DTO 작성 규칙

Request/Response DTO는 Java `record` 사용을 기본으로 합니다.

다음 경우에는 class DTO 사용을 허용합니다.

- 기본 생성자가 필요한 경우
- Jackson/JPA/외부 라이브러리와의 호환이 필요한 경우
- 필드 기본값, 복잡한 생성 로직, 명확한 빌더가 필요한 경우

### Request DTO

```java
@Schema(description = "카테고리 생성 요청")
public record CreateCategoryRequest(
        @Schema(description = "카테고리 이름", example = "공지사항", requiredMode = RequiredMode.REQUIRED)
        @NotBlank(message = "카테고리 이름은 필수입니다")
        @Size(max = 30, message = "카테고리 이름은 30자를 초과할 수 없습니다")
        String name,

        @Schema(description = "카테고리 설명", example = "팀 공지와 안내를 모아두는 카테고리")
        @Size(max = 200, message = "카테고리 설명은 200자를 초과할 수 없습니다")
        String description,

        @Schema(description = "노출 순서", example = "1", requiredMode = RequiredMode.REQUIRED)
        @NotNull(message = "노출 순서는 필수입니다")
        @Positive(message = "노출 순서는 1 이상이어야 합니다")
        Integer displayOrder
) {
}
```

Request DTO 규칙:

- Java `record` 사용
- `@Schema`로 Swagger 문서화
- `@NotBlank`, `@NotNull`, `@Size` 등 Validation 어노테이션 사용
- 컬렉션 요소 검증은 `List<@NotBlank String>` 형태로 작성

### Response DTO

```java
@Schema(description = "카테고리 응답")
public record CategoryResponse(
        @Schema(description = "카테고리 ID", example = "1")
        Long categoryId,

        @Schema(description = "카테고리 이름", example = "공지사항")
        String name,

        @Schema(description = "카테고리 설명", example = "팀 공지와 안내를 모아두는 카테고리")
        String description,

        @Schema(description = "노출 순서", example = "1")
        Integer displayOrder,

        @Schema(description = "활성화 여부", example = "true")
        Boolean isActive
) {
}
```

Response DTO 규칙:

- Java `record` 사용
- `@Schema`로 Swagger 문서화
- 단순한 DTO 생성은 record/class 생성자를 사용합니다.
- 정적 팩토리 메서드는 이름으로 생성 의도를 드러내거나 생성 로직을 캡슐화할 이점이 있을 때만 사용합니다.

### 중첩 Response DTO 예시

```java
@Schema(description = "항목 요약 응답")
public record ItemSummaryResponse(
        @Schema(description = "항목 ID", example = "1")
        Long itemId,

        @Schema(description = "항목 이름", example = "서비스 소개")
        String name
) {
}

@Schema(description = "카테고리 상세 응답")
public record CategoryDetailResponse(
        @Schema(description = "카테고리 ID", example = "1")
        Long categoryId,

        @Schema(description = "카테고리 이름", example = "공지사항")
        String name,

        @Schema(description = "카테고리 설명", example = "팀 공지와 안내를 모아두는 카테고리")
        String description,

        @Schema(description = "카테고리에 포함된 항목 목록")
        List<ItemSummaryResponse> items
) {
}
```

### 정적 팩토리 메서드 사용 기준

- 단순 필드 매핑만 하는 경우에는 생성자 사용을 기본으로 합니다.
- `from`, `of` 같은 정적 팩토리 메서드는 생성 의미를 이름으로 드러내거나 생성 로직을 숨길 이점이 있을 때 사용합니다.
- 여러 도메인 객체를 조합하거나 계산/분기 로직이 커지면 별도 Mapper 분리를 검토합니다.
- DTO가 Entity 내부 구조를 과하게 알게 되는 형태는 지양합니다.

### DTO 네이밍 규칙

| 종류 | 네이밍 패턴 | 예시 |
| --- | --- | --- |
| Request | `{기능}Request` | `CreatePostRequest`, `UpdateUserRequest` |
| Response | `{기능}Response` | `PostResponse`, `UserResponse` |

### DTO 패키지 구조

```text
domain/{도메인}/dto/
├── request/
│   └── {기능}Request.java
└── response/
    └── {기능}Response.java
```

## 2. Entity 작성 규칙

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Category extends BaseTimeEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 30)
    private String name;

    @Column(length = 200)
    private String description;

    @Column(nullable = false)
    private Integer displayOrder;

    @Builder
    private Category(String name, String description, Integer displayOrder) {
        this.name = name;
        this.description = description;
        this.displayOrder = displayOrder;
    }

    public void update(String name, String description, Integer displayOrder) {
        this.name = name;
        this.description = description;
        this.displayOrder = displayOrder;
    }
}
```

Entity 규칙:

- `@Setter` 사용은 지양합니다.
- `@Getter`는 Entity 상태를 외부에서 읽어야 할 때 사용합니다.
- 생성자, 정적 팩토리 메서드, `@Builder`는 생성 의도와 필드 수에 따라 선택합니다.
- 비즈니스 로직은 가능한 Entity 내부에 작성합니다.

## 3. Configuration 작성

현재 프로젝트에는 `SwaggerConfig`, `JpaAuditConfig`가 있으며, CORS 설정은 아직 추가하지 않았습니다.
브라우저 클라이언트 연동에서 CORS가 필요해지면 다음과 같이 별도 설정 클래스를 추가합니다.

```java
@Configuration
public class CorsConfig {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**")
                        .allowedOrigins("https://[web-domain]")
                        .allowedMethods("GET", "POST", "PATCH", "PUT", "DELETE")
                        .allowCredentials(false);
            }
        };
    }
}
```

- `@Configuration` 클래스는 `global/config` 패키지에 위치합니다.
- 각 설정은 목적별로 분리합니다. 예: Swagger, JPA, CORS
- 현재 프로젝트에서는 인증/인가를 구현하지 않으므로 Security 설정은 필요해질 때 추가합니다.
