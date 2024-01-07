This page describes *Git Commit Message Convention* for this repository. Content from [https://doublesprogramming.tistory.com/256](https://doublesprogramming.tistory.com/256) and ChatGPT.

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

Module or component affect by the commit(DB, client, ws, ...)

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