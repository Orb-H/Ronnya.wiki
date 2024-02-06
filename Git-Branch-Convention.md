Common conventions about git branches. Contents based on ChatGPT.

If there is no explicit description about **branch from** and **merge to** with arrow sign, this means that this branch is both **created from and merged to `dev`**.

명시적인 언급이 없을 시 브랜치는 **`dev`로부터 생성되고 `dev`로 merge**합니다.

## Main Stream

### Main Branch

> `main` or `master`

The main branch representing the stable, production-ready code.

---

### Development Branch

> `dev` or `develop`

The branch where ongoing development and integration work takes place.

---

## Side Stream

### Feature Branches

> `feature/<feature-name>`

Branches for developing new features. ex) `feature/user-authentication`

---

### Bugfix Branches

> `bugfix/<issue-number>`

Branches for fixing bugs. ex) `bugfix/123-fix-login-issue`

---

### Hotfix Branches

> `hotfix/<version>`

Branches for urgent fixes in the production environment. ex) `hotfix/v1.2.1`

- `main` → hotfix OR `dev` → hotfix
- hotfix → `main` AND hotfix → `dev`

---

### Release Branches

> `release/<version>`

Branches for preparing a new release. ex) `release/v1.3.0`

- release → `main`, (optional) release → `dev`

---

### Task Branches

> `task/<task-name>`

Branches for general tasks or work items. ex) `task/update-readme`

---

### Refactoring Branches

> `refactor/<description>`

Branches for refactoring efforts. ex) `refactor/cleanup-database-code`

---

### Experimental Branches

> `experimental/<feature-name>`

Branches for experimental or prototype features. ex) `experimental/new-dashboard-ui`

---

### Environment-specific Branches

> `env/<environment-name>`

Branches for changes related to specific environments (e.g. staging, production). ex) `env/staging-setup`

---

### Documentation Branches

> `docs/<documentation-change>`

Branches for documentation-related changes. ex) `docs/update-installation-guide`

---

### Dependency Update Branches

> `deps/<dependency-name>-update`

Branches for updating dependencies. ex) `deps/reset-update`

---