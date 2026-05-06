# Git 워크플로우

## 1. Git Commit 컨벤션

| 커밋 유형 | 의미 |
| --- | --- |
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 수정 |
| `style` | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 |
| `refactor` | 코드 리팩토링 |
| `test` | 테스트 코드, 리팩토링 테스트 코드 추가 |
| `chore` | 패키지 매니저 수정, 그 외 기타 수정 |
| `rename` | 파일 또는 폴더명을 수정하거나 옮기는 작업만인 경우 |
| `remove` | 파일을 삭제하는 작업만 수행한 경우 |
| `!HOTFIX` | 급하게 치명적인 버그를 고쳐야 하는 경우 |

```text
feat (domain): 새로운 기능 추가
fix (domain): 버그 수정
refactor (domain): 코드 리팩토링
style (domain): 코드 포맷팅, 세미콜론 누락 등
docs: 문서 수정
test: 테스트 코드 추가/수정
chore: 빌드 업무, 패키지 매니저 수정
```

예시:

```text
feat (Category): 카테고리 생성 API 구현
```

## 2. Git Branch 컨벤션

```text
<이슈번호>-<타입>/<작업-내용>

main       배포 버전 코드
develop    개발 단계 코드

15-feat/create-category
23-fix/category-not-found
```

브랜치 타입은 커밋 타입과 맞춰 `feat`, `fix`, `docs`, `refactor`, `chore` 정도만 사용합니다.
커밋 타입은 전체 타입을 사용할 수 있지만, 브랜치 타입은 자주 쓰는 타입 위주로 제한합니다.

## 3. Issue 컨벤션

```text
[Title] - [Issue Tag: {담당자}{도메인}{우선순위}]
[Issue Type]
```

### Issue Type

| Issue Type | 의미 |
| --- | --- |
| `Feature` | 새로운 기능 개발 |
| `Enhancement` | 기존 기능 개선, 리팩토링, 성능 개선 |
| `Task` | Feature/Enhancement의 하위 작업 |
| `Chore` | 환경 세팅, CI/CD, 의존성 업데이트 등 비기능 작업 |
| `Bug` | 버그 수정 |

### Issue Tag

우선순위 라벨은 필요할 때만 사용합니다.

| 우선순위 | 의미 |
| --- | --- |
| `p0` | 당일 해결이 필요한 장애 또는 핵심 기능 이슈 |
| `p1` | 이번 개발 기간 안에 반드시 처리할 이슈 |
| `p2` | 여유가 있을 때 처리할 이슈 |

## 4. PR 컨벤션

PR 제목에는 해당하는 Issue Type을 명시합니다.

```text
[Feature] 카테고리 생성 API 구현
[Enhancement] 카테고리 응답 필드 정리
[Bug] 카테고리 조회 시 404 응답 누락 수정
[Chore] Swagger 의존성 추가
```

- PR은 최소 1명에게 리뷰 요청을 보냅니다.
- 단기 프로젝트 특성상 리뷰 승인 전 머지를 물리적으로 막지는 않습니다.
- 머지 전 작성자는 변경 범위, 테스트 여부, 공유가 필요한 내용을 PR 본문에 남깁니다.

