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
[Feature] 작업 제목
[Bug] 작업 제목
[Refactor] 작업 제목
[Chore] 작업 제목
[Docs] 작업 제목
```

### Issue Type

| Issue Type | 의미 |
| --- | --- |
| `Feature` | 새로운 기능 개발 |
| `Bug` | 버그 수정 |
| `Refactor` | 기능 변경 없는 코드 구조 개선 |
| `Chore` | 환경 세팅, CI/CD, 의존성 업데이트 등 비기능 작업 |
| `Docs` | 문서 작성 및 수정 |

이슈 제목 prefix는 GitHub Actions 라벨 자동화와 동일한 값을 사용합니다.

## 4. PR 컨벤션

PR 제목에는 해당하는 Issue Type을 명시하는 것을 권장합니다.

```text
[Feature] 카테고리 생성 API 구현
[Bug] 카테고리 조회 시 404 응답 누락 수정
[Refactor] 카테고리 응답 필드 정리
[Chore] Swagger 의존성 추가
[Docs] API 명세 업데이트
```

- PR은 최소 1명에게 리뷰 요청을 보냅니다.
- 단기 프로젝트 특성상 리뷰 승인 전 머지를 물리적으로 막지는 않습니다.
- PR 제목 형식은 워크플로우에서 실패 처리하지 않습니다.
- 머지 전 작성자는 변경 범위, 테스트 여부, 공유가 필요한 내용을 PR 본문에 남깁니다.

## 5. 코드 리뷰 컨벤션

- 리뷰어는 단순히 `LGTM`만 남기는 리뷰를 금지합니다.
- 승인 의견을 남길 때도 확인한 범위나 판단 근거를 짧게 작성합니다.

```text
좋은 예: API 응답 포맷과 예외 처리 흐름 확인했습니다. 머지해도 괜찮습니다.
나쁜 예: LGTM
```

## 6. 머지 커밋 컨벤션

머지 커밋 메시지에는 PR 제목을 명시합니다.

```text
Merge pull request #12 from SOPT-all/15-feat/create-category

[Feature] 카테고리 생성 API 구현
```

- GitHub 기본 머지 커밋 메시지를 수정하는 경우에도 PR 제목이 빠지지 않도록 합니다.
