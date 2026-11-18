# Development & Contributing

This guide covers local setup, environment configuration, the feature workflow, testing gates, and Git/PR standards for **SkillBit-Rebirth**.

---

## Local Setup & Configuration

### Prerequisites
- **Git**
- **JDK 25**
- **PostgreSQL** & **Docker / Docker Compose**
- **Flutter SDK** (check `mobile/pubspec.yaml` for exact constraints)

### Environment Variables
Copy `.env.example` from the repository root to `backend/skillbit_Backend/.env` (git-ignored) and populate values for each profile set:
- `*_DEV` (`DB_HOST_DEV`, `DB_PORT_DEV`, `DB_NAME_DEV`, `DB_USER_DEV`, `DB_PASSWORD_DEV`)
- `*_TEST` (`DB_HOST_TEST`, `DB_PORT_TEST`, `DB_NAME_TEST`, `DB_USER_TEST`, `DB_PASSWORD_TEST`)
- `*_PROD` (`DB_HOST_PROD`, `DB_PORT_PROD`, `DB_NAME_PROD`, `DB_USER_PROD`, `DB_PASSWORD_PROD`)

Spring profiles: `dev` (shared dev settings) and `local` (local overrides/DB). Never commit `.env` or secrets.

### Running Backend & Mobile
1. Start PostgreSQL (via Docker Compose in `backend/skillbit_Backend/compose.yaml` or local service).
2. Run the backend with `dev,local` profiles active so Flyway runs migrations on startup.
3. In `mobile/`:
   ```bash
   flutter pub get
   dart run build_runner build
   flutter run --flavor development
   ```

---

## Feature Delivery Loop

Features are built and verified in the **backend first**, then implemented and tested in **Flutter**:

1. Read the relevant contract (`openapi.yaml`, GraphQL schema, `events.md`, `errors.md`, `schema.md`).
2. Create/update entities and repositories aligned with Flyway tables.
3. Implement service-layer business rules and invariants.
4. Add web layer (controllers/resolvers) and DTOs.
5. Write unit, slice, and integration tests.
6. Update docs/contracts if anything changed.
7. Open a PR, get it merged, then build the corresponding Flutter feature.

---

## Verification & Quality Gates

### Backend
```bash
./mvnw verify
```
Must pass unit/integration tests and **ArchUnit** rules before merging.

### Mobile
Run all three before opening a PR:
```bash
dart format --set-exit-if-changed .
flutter analyze
flutter test
```

Additional Flutter standards:
- No `// ignore:` lint suppressions without a reason on the same line.
- **No widget-returning helper functions/methods**—create `Widget` classes instead.
- Responsive layouts across phone/tablet sizes, portrait/landscape, large text scale, and **LTR + RTL** (`ar` / `en`).

---

## Git Workflow, Commits & PRs

### Branches
Never push directly to `main`. Use short-lived branches:
- Backend: `backend/feature/<name>`, `backend/fix/<name>`, `backend/setup/<name>`
- Mobile: `mobile/feature/<name>`, `mobile/fix/<name>`, `mobile/setup/<name>`
- Shared/docs/CI/repo: `docs/<setup|fix>/<name>`, `ci/<setup|fix>/<name>`, `repo/<setup|fix>/<name>`

### Commit Prefixes
Prefix commits with the scope and present-tense summary:
- `backend: ...`
- `mobile: ...`
- `docs: ...`
- `ci: ...`
- `repo: ...`

### Pull Request Checklist
A PR is ready to merge when:
1. It is small, focused on one change, and passes CI checks.
2. Required verification commands pass and new logic has tests.
3. Any AI-assisted code includes a clear disclosure comment (`// AI-GENERATED (<tool name>): reviewed by <your name>` directly above the code).
4. UI changes include screenshots (small phone and tablet).
5. Another contributor has reviewed the PR and comments are resolved.