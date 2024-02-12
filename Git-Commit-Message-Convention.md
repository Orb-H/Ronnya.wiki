이 페이지는 본 repo의 *Git Commit Message Convention*를 다룹니다. [https://doublesprogramming.tistory.com/256](https://doublesprogramming.tistory.com/256)와 ChatGPT를 참조했습니다. ([영어 버전](https://github.com/Orb-H/Ronnya/wiki/Git-Commit-Message-Convention#english-version))

## 기본 구조

```
종류(요소[optional]) : 제목

본문[optional]

꼬리말[optional]
```

## `종류`

- `feat`: 사용자에게 새로운 기능을 제공합니다.
- `fix`: 사용자의 버그를 수정합니다.
- `docs`: 문서를 수정합니다.
- `style`: 코드의 의미를 바꾸지 않는 코드 수정입니다. (포맷, 스타일링 등)
- `refactor`: 기능 또는 버그와 관련없는 코드 수정입니다.
- `test`: 누락된 테스트나 기존 테스트를 수정합니다.
- `chore`: 소스 코드나 테스트 파일과 관련없는 수정입니다.

## `요소` (Optional)

커밋에 의해 영향을 받는 모듈이나 요소를 기재합니다. (DB, client, auth, ...)

## `제목`

간단하고 명확한 수정 내역을 기재합니다.

### 규칙

- 주어 없이 현재형 동사를 사용합니다.(명령문)
- 길이는 50을 넘지 않습니다.
- 첫 글자는 대문자를 사용합니다.
- 제목의 끝에 마침표를 사용하지 않습니다.

## `본문` (Optional)

수정하게 된 동기와 같은 세부적인 사항을 기재합니다.

### 규칙

- 각 줄은 72자를 넘지 않습니다.
- 제목과 2줄 이상 개행을 통해 구분합니다.

## `꼬리말` (Optional)

관련 issue, 크게 변화한 내용, 또는 다른 메타데이터를 기재합니다.

## 예시

```
feat(user-auth): add new user authentication feature

Added user authentication with OAuth 2.0
Updated login and registration pages
Improved error handling for authentication failures

Closes #123
BREAKING CHANGE: The authentication API endpoint has changed.
```

---

---

# English version

This page describes *Git Commit Message Convention* for this repository. Referenced [https://doublesprogramming.tistory.com/256](https://doublesprogramming.tistory.com/256) and ChatGPT.

## Default structure

```
type(scope[optional]) : subject

body[optional]

footer[optional]
```

## `type`

- `feat`: A new feature for the user.
- `fix`: A bug fix for the user.
- `docs`: Documentation changes.
- `style`: Changes that do not affect the meaning of the code (formatting, etc.).
- `refactor`: Code changes that neither fix a bug nor add a feature.
- `test`: Adding missing tests or correcting existing tests.
- `chore`: Other changes that don't modify src or test files.

## `scope` (Optional)

Module or component affect by the commit(DB, client, auth, ...)

## `subject`

Concise and clear description of the changes

### Rule

- Use **present** verb without (grammar) subject
- Length should not exceed 50
- The first letter should be capital
- Do not use period(.) at the end of subject

## `body` (Optional)

Additional information explaining the motivation for the change and any other relevant details.

### Rule

- Length of each line should not exceed 72
- Add 2 or more new lines to separate with the subject of commit message

## `footer` (Optional)

Used for referencing issues, breaking changes, or other metadata.

## Example

```
feat(user-auth): add new user authentication feature

Added user authentication with OAuth 2.0
Updated login and registration pages
Improved error handling for authentication failures

Closes #123
BREAKING CHANGE: The authentication API endpoint has changed.
```