# API 컨벤션

## 목차

- [1. 공통 응답 컨벤션](#1-공통-응답-컨벤션)
- [2. 예외 처리 컨벤션](#2-예외-처리-컨벤션)
- [3. Swagger 컨벤션](#3-swagger-컨벤션)

## 1. 공통 응답 컨벤션

모든 API는 `CommonApiResponse`로 통일된 응답 형식을 사용합니다.

### 응답 구조

```json
{
  "code": "GLB-S001",
  "success": true,
  "message": "요청이 성공했습니다.",
  "data": {}
}
```

### Success Code 추가 방법

SuccessCode는 global 또는 각 도메인의 `code` 패키지에서 관리합니다.

```java
@Getter
@RequiredArgsConstructor
public enum GlobalSuccessCode implements SuccessCode {

    OK("GLB-S001", HttpStatus.OK, "요청이 성공했습니다.");

    private final String code;
    private final HttpStatus httpStatus;
    private final String message;
}
```

Controller에서 사용:

```java
@GetMapping("/{categoryId}")
public ResponseEntity<CommonApiResponse<CategoryResponse>> getCategory(@PathVariable Long categoryId) {
    CategoryResponse response = categoryService.getCategory(categoryId);
    return CommonApiResponse.successResponse(GlobalSuccessCode.OK, response);
}
```

### 코드 네이밍 규칙

- Global Success: `GLB-S001`
- Global Error: `GLB-E001`
- User Success: `USER-S001`
- User Error: `USER-E001`
- Category Success: `CATEGORY-S001`
- Category Error: `CATEGORY-E001`
- 각 도메인별로 001부터 순차적으로 할당합니다.

## 2. 예외 처리 컨벤션

초기에는 `BaseException`과 도메인별 `ErrorCode`를 사용하여 관리합니다.

### 예외 처리 구조

```text
GlobalExceptionHandler
    ├── BaseException
    ├── MethodArgumentNotValidException
    ├── HandlerMethodValidationException
    ├── HttpMessageNotReadableException
    ├── IllegalArgumentException
    ├── DataIntegrityViolationException
    ├── JpaSystemException / TransactionSystemException
    ├── NoResourceFoundException
    └── Exception
```

### Error Code 추가 방법

공통 에러 코드:

```java
@Getter
@RequiredArgsConstructor
public enum GlobalErrorCode implements ErrorCode {

    INVALID_REQUEST("GLB-E001", HttpStatus.BAD_REQUEST, "잘못된 요청입니다."),
    UNAUTHORIZED("GLB-E002", HttpStatus.UNAUTHORIZED, "인증이 필요합니다."),
    FORBIDDEN("GLB-E003", HttpStatus.FORBIDDEN, "접근 권한이 없습니다."),
    RESOURCE_NOT_FOUND("GLB-E004", HttpStatus.NOT_FOUND, "요청한 리소스를 찾을 수 없습니다."),
    INTERNAL_SERVER_ERROR("GLB-E005", HttpStatus.INTERNAL_SERVER_ERROR, "서버 내부 오류가 발생했습니다.");

    private final String code;
    private final HttpStatus httpStatus;
    private final String message;
}
```

도메인별 에러 코드:

```java
@Getter
@RequiredArgsConstructor
public enum CategoryErrorCode implements ErrorCode {

    CATEGORY_NOT_FOUND("CATEGORY-E001", HttpStatus.NOT_FOUND, "카테고리를 찾을 수 없습니다.");

    private final String code;
    private final HttpStatus httpStatus;
    private final String message;
}
```

Service에서 예외 발생:

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class CategoryService {

    private final CategoryRepository categoryRepository;

    public CategoryResponse getCategory(Long categoryId) {
        Category category = categoryRepository.findById(categoryId)
                .orElseThrow(() -> new BaseException(CategoryErrorCode.CATEGORY_NOT_FOUND));

        return new CategoryResponse(
                category.getId(),
                category.getName(),
                category.getDescription(),
                category.getCreatedAt()
        );
    }
}
```

새로운 도메인 에러 추가 절차:

1. 도메인 패키지 내에 `exception` 패키지를 생성합니다.
2. `XxxErrorCode` enum을 생성합니다.
3. 초기에는 `BaseException` + 도메인별 `XxxErrorCode` 조합을 기본으로 사용합니다.
4. 도메인별 Exception 클래스는 예외 타입 자체를 구분해야 할 필요가 있을 때만 추가합니다.

### 에러 응답 형식

도메인별 에러 응답:

```json
{
  "code": "CATEGORY-E001",
  "success": false,
  "message": "카테고리를 찾을 수 없습니다.",
  "data": null
}
```

Validation 실패:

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

## 3. Swagger 컨벤션

Swagger를 통해 자동으로 API 문서가 생성됩니다.

### Swagger 접속

- 개발 환경: `http://localhost:8080/swagger-ui/index.html`
- 배포 환경: `${SWAGGER_BASE_URL}/swagger-ui/index.html`

### Controller에 Swagger 어노테이션 추가

```java
@RestController
@RequestMapping("/api/categories")
@RequiredArgsConstructor
@Tag(name = "Category", description = "카테고리 API")
public class CategoryController {

    private final CategoryService categoryService;

    @Operation(
        summary = "카테고리 조회",
        description = "카테고리 ID로 카테고리 정보를 조회합니다."
    )
    @GetMapping("/{categoryId}")
    public ResponseEntity<CommonApiResponse<CategoryResponse>> getCategory(
        @Parameter(description = "카테고리 ID", required = true, example = "1")
        @PathVariable Long categoryId
    ) {
        CategoryResponse response = categoryService.getCategory(categoryId);
        return CommonApiResponse.successResponse(GlobalSuccessCode.OK, response);
    }
}
```

Swagger 문서화 기준:

- 초기에는 `@Tag`, `@Operation`, `@Parameter`, `@Schema`를 중심으로 문서화합니다.
- 에러 응답 예시는 필요하다고 판단되면 팀 논의 후 추가합니다.

| 어노테이션 | 사용 위치 | 설명 |
| --- | --- | --- |
| `@Tag` | Controller 클래스 | API 그룹 정의 |
| `@Operation` | Controller 메서드 | API 설명 |
| `@Parameter` | 메서드 파라미터 | 파라미터 설명 |
| `@Schema` | DTO 클래스/필드 | 스키마 설명 |
