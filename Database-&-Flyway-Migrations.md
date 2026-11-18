# Database & Flyway Migrations

SkillBit-Rebirth targets **PostgreSQL 13+** with schema changes managed exclusively by **Flyway** (`ddl-auto=validate` in Hibernate).

---

## Schema Conventions

- **Primary / entity IDs:** `uuid` for API-exposed entities; `bigint` identity for internal append-only logs that never leave the backend (such as the points ledger and payment events).
- **Enums:** `VARCHAR(50)` with explicit `CHECK` constraints (`chk_*`) rather than native PostgreSQL enum types, simplifying migrations and ORM mapping.
- **Timestamps:** `timestamptz` stored in UTC.
- **Naming prefixes:**
  - `chk_` — check constraints
  - `uk_` — unique constraints and partial unique indexes
  - `idx_` — non-unique indexes
- **Slugs & ordering:** `slug` values are used by the content importer for upserts (globally unique for levels, courses, and roadmaps; scoped within parent for sections, lessons, and examples). `sequence_order` is unique within its parent scope.
- **Delete behavior:**
  - `RESTRICT` on content and shared history (courses, lessons, questions, contests, attempts, contest entries, points ledger) so referenced records cannot be accidentally deleted.
  - `CASCADE` for purely user-owned/ephemeral rows (tokens, OTPs, enrollments, friendships) and child rows belonging strictly to a parent (options, blocks, link tables, match questions).
- **Relative asset paths:** Store relative paths (e.g., `icons/badges/bronze.svg`) rather than machine-specific or hardcoded host paths.

---

## Flyway Migration Sequence (`V1`–`V16`)

Migrations live in `backend/skillbit_Backend/src/main/resources/db/migration/` as `V<number>__<description>.sql` (UTF-8 without BOM, LF line endings):

| Version | Migration Name | Purpose |
|---|---|---|
| `V1` | `extensions` | Enable trigram extension early to catch privilege errors immediately |
| `V2` | `badges` | Badge configuration table |
| `V3` | `users_and_auth` | Users, social identities, refresh tokens, OTP codes, reset tokens |
| `V4` | `seed_badges` | Seed the five badge rows (only non-content reference data required at startup) |
| `V5` | `learning_content` | Levels, courses, sections, lessons, topics, lesson-topics, roadmaps, course-roadmaps, quizzes |
| `V6` | `learner_progress` | Course enrollments and lesson completions |
| `V7` | `questions_and_quizzes` | Questions, question topics, options, Parsons blocks, quiz questions |
| `V8` | `contests` | Contests, contest entries, contest questions |
| `V9` | `social` | Friendships, friend requests, friendly matches, match topics, match questions (placed before attempts) |
| `V10` | `attempts_and_points` | Quiz/contest/match attempts, per-kind question snapshots, multiple-choice & Parsons answer tables, points ledger |
| `V11` | `achievements` | Achievements and user achievements |
| `V12` | `store_and_payments` | Payment events, cosmetic items, donation products, user cosmetics, equipped cosmetics |
| `V13` | `interactive_examples` | Lesson examples, code variants, visualization steps |
| `V14` | `admins` | Admin user role table (`user_id` PK + FK to `users`) |
| `V15` | `refresh_token_replacement` | Refresh token rotation chain (`replaced_by_id`) for theft detection |
| `V16` | `unique_user_name` | Case-insensitive unique index `uk_users_name_lower` on `lower(name)` |

> **Rule:** Never edit an already-applied migration on shared/production environments—create a new migration to fix forward. Do not use `IF NOT EXISTS` (except extensions) so schema drift is never masked.

---

## Derived State vs. Stored State

To avoid stale or conflicting columns, several values are **derived** rather than stored:
- Contest status (`UPCOMING`, `LIVE`, `ENDED`) from timestamps
- Lesson counts, course progress percentage, level unlock status, and course lock status
- Section quiz completion/best score (computed from quiz attempts)
- User `Relationship` and friendly match question count
- Growth point `badgeChange` compared to the previous contest result

---

## Invariants Enforced by Application & Importer

Some rules cannot be fully expressed by SQL constraints alone and must be upheld in service code, seed/importer validators, and tests:
- Cached user points match the points ledger sum and never go below `0`; ledger entries record the actual applied delta.
- Badge promotion and demotion respect `minPoints` and `demoteBelowPoints`.
- Multiple-choice questions have **exactly one** correct option; Parsons positions run `0..N-1` without gaps; options belong only to multiple-choice questions and blocks only to Parsons questions; every question has difficulty and at least one topic.
- Every lesson has at least one resource (`lesson_resources`); interactive example outputs match recorded runs and visualization step schemas match their renderer.
- Unique default names on signup/social login handle concurrent `uk_users_name_lower` conflicts safely.