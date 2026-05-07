# 코드 스타일 가이드

## 1. 네이밍 컨벤션

### 클래스명

- Controller: `UserController`, `OrderController`
- Service: `UserService`, `OrderService`
- Repository: `UserRepository`, `OrderRepository`
- DTO: `UserRequest`, `UserResponse`
- Entity: `User`, `Order`

### 메서드명

- 조회: `getUser()`, `findUserById()`, `findUserList()`
- 생성: `createUser()`, `saveUser()`
- 수정: `updateUser()`, `modifyUser()`
- 삭제: `deleteUser()`, `removeUser()`
- 검증: `validateUser()`, `checkUserExists()`

### 변수명

- 카멜케이스 사용: `userId`, `userName`
- boolean 타입: `isActive`, `hasPermission`
- Collection: 복수형 사용: `users`

---

## 2. 코드 스타일 가이드

초기에는 IDE 포맷팅과 리뷰를 기준으로 코드 스타일을 맞춥니다.
IDE 자동 포맷은 프로젝트 루트의 `.editorconfig` 기준을 따릅니다.

IntelliJ IDEA 기준:

- Java 파일은 `Option + Command + L`로 포맷팅합니다.
- import 정리가 필요한 경우 `Optimize Imports`를 함께 실행합니다.

`.editorconfig`로 맞추는 범위:

- Java 들여쓰기 4칸
- Gradle 들여쓰기 4칸
- YAML 들여쓰기 2칸
- LF 줄바꿈
- 파일 끝 개행
- trailing whitespace 제거
- Java 최대 줄 길이 120자

자동 포맷으로 강제되지 않는 규칙은 코드 리뷰에서 확인합니다.

### 크기 제한

아래 기준에 해당하면 코드 분리를 검토합니다.

- 파일이 지나치게 길어져 한눈에 파악하기 어려운 경우
- 메서드가 여러 책임을 동시에 처리하는 경우
- 파라미터가 많아 호출 의도를 알기 어려운 경우
- 한 줄이 길어 리뷰에서 읽기 어려운 경우

### Import 규칙

```java
// 나쁜 예: 와일드카드 import 금지
import java.util.*;
import org.sopt.domain.category.domain.*;

// 좋은 예: 명시적 import
import java.util.List;
import java.util.ArrayList;
import org.sopt.domain.category.domain.Category;
```

와일드카드 import는 어떤 클래스를 사용하는지 불명확하고, 네임스페이스 충돌 가능성이 있으므로 사용하지 않습니다.

### 중괄호 규칙

모든 제어문에 중괄호를 사용합니다.

```java
// 나쁜 예
if (condition)
    doSomething();

// 좋은 예
if (condition) {
    doSomething();
}
```

### 로거 사용 규칙

- 로거는 Lombok `@Slf4j` 사용을 기본으로 합니다.
- 로그 메시지에는 문자열 연결 대신 `{}` placeholder를 사용합니다.
- 민감 정보는 로그에 남기지 않습니다.

| 로그 레벨 | 사용 기준 |
| --- | --- |
| `error` | 시스템 오류, 예외 상황 |
| `warn` | 경고, 비정상적이지만 처리 가능한 상황 |
| `info` | 주요 비즈니스 로직 흐름 |
| `debug` | 개발 시 디버깅 정보 |

### 공백 및 포맷팅

연산자 주변에는 공백을 둡니다.

```java
// 좋은 예
int sum = a + b;
boolean result = (x > 0) && (y < 10);

// 나쁜 예
int sum=a+b;
boolean result=(x>0)&&(y<10);
```

괄호 안쪽에는 불필요한 공백을 넣지 않습니다.

```java
// 좋은 예
if (condition) {
    method(param1, param2);
}

// 나쁜 예
if ( condition ) {
    method( param1, param2 );
}
```

### Lombok 사용 기준

- 반복적인 생성자, getter, logger 코드는 Lombok 사용을 허용합니다.
- 권장: `@Getter`, `@RequiredArgsConstructor`, `@NoArgsConstructor(access = AccessLevel.PROTECTED)`, `@Builder`, `@Slf4j`
- 지양: `@Data`, 무분별한 `@Setter`
- `equals/hashCode`가 필요하다면 직접 구현하거나 `@EqualsAndHashCode` 사용 범위를 명확히 지정합니다.
- Entity에서는 연관관계 필드가 `equals/hashCode`에 포함되지 않도록 주의합니다.

### 기타 코딩 규칙

switch문에는 `default`를 작성합니다.

```java
switch (status) {
    case ACTIVE:
        handleActive();
        break;
    case INACTIVE:
        handleInactive();
        break;
    default:
        throw new IllegalArgumentException("Unknown status: " + status);
}
```

boolean 표현식은 단순화합니다.

```java
// 나쁜 예
if (isActive == true) {
}
return isValid == false;

// 좋은 예
if (isActive) {
}
return !isValid;
```

배열 선언은 Java 스타일을 사용합니다.

```java
// 좋은 예
String[] names;
int[] numbers;

// 나쁜 예
String names[];
int numbers[];
```
