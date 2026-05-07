# 아키텍처 가이드

## 기본 방향

이번 프로젝트는 짧은 개발 기간과 작은 BE 인원을 고려하여 단순한 도메인 중심 패키지 구조를 사용합니다.
초기에는 `controller`, `service`, `repository`, `domain` 네 가지 역할을 명확히 나누고, 구조가 필요 이상으로 복잡해지지 않도록 합니다.

---

## 패키지 구조

현재 서버 코드는 `global` 공통 구조를 먼저 갖춘 상태이며, 실제 도메인이 추가되면 아래 예시처럼 `domain/{도메인}` 하위에 역할별 패키지를 둡니다.

```text
src/main/java/org/sopt/
├── global/
│   ├── config/
│   ├── entity/
│   ├── exception/
│   ├── response/
│   └── code/
└── domain/
    └── category/
        ├── controller/
        │   └── CategoryController.java
        ├── dto/
        │   ├── request/
        │   │   └── CreateCategoryRequest.java
        │   └── response/
        │       └── CategoryResponse.java
        ├── service/
        │   └── CategoryService.java
        ├── repository/
        │   └── CategoryRepository.java
        ├── domain/
        │   └── Category.java
        ├── exception/
        │   └── CategoryErrorCode.java
        └── code/
            └── CategorySuccessCode.java
```

---

## 역할별 책임

### Controller

- HTTP 요청과 응답을 처리합니다.
- 요청 DTO를 검증합니다.
- Service를 호출하고 공통 응답 형식으로 반환합니다.
- 비즈니스 로직은 작성하지 않습니다.

### Service

- 주요 비즈니스 로직을 처리합니다.
- 트랜잭션 경계를 관리합니다.
- Repository를 호출합니다.
- Entity와 DTO 변환 흐름을 조율합니다.

### Repository

- 데이터 접근을 담당합니다.
- Spring Data JPA Repository를 기본으로 사용합니다.
- 복잡한 쿼리는 필요할 때만 별도 구현을 검토합니다.

### Domain

- Entity, Enum, VO 등 도메인 모델을 둡니다.
- 도메인 상태 변경 메서드는 가능한 Entity 내부에 작성합니다.
- `@Setter` 사용은 지양하고, 필요한 상태 변경 메서드를 명시적으로 작성합니다.

### Code

- 도메인별 성공 코드를 둡니다.
- 공통 성공/에러 코드는 `global/code`에서 관리합니다.

---

## 기본 예시

### Controller

```java
@RestController
@RequestMapping("/api/categories")
@RequiredArgsConstructor
@Tag(name = "Category", description = "카테고리 API")
public class CategoryController {

    private final CategoryService categoryService;

    @GetMapping("/{categoryId}")
    public ResponseEntity<CommonApiResponse<CategoryResponse>> getCategory(
            @PathVariable Long categoryId
    ) {
        CategoryResponse response = categoryService.getCategory(categoryId);
        return CommonApiResponse.successResponse(GlobalSuccessCode.OK, response);
    }
}
```

### Service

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

### Repository

```java
public interface CategoryRepository extends JpaRepository<Category, Long> {
}
```

### Domain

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

    @Builder
    private Category(String name, String description) {
        this.name = name;
        this.description = description;
    }

    public void update(String name, String description) {
        this.name = name;
        this.description = description;
    }
}
```

---

## 원칙

- YAGNI 원칙에 따라 지금 필요하지 않은 구조, 패키지, 추상화는 만들지 않습니다.
- DRY 원칙에 따라 같은 의도가 반복되는 코드는 공통화하되, 성급한 추상화는 피합니다.
- 단순 CRUD나 짧은 흐름은 현재 구조 안에서 해결합니다.
- 구조보다 읽기 쉬운 코드와 빠른 협업을 우선합니다.
