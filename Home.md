# SkillBit-Rebirth Wiki

Welcome to the engineering wiki for **SkillBit-Rebirth**—a gamified, competitive learning platform built as a monorepo with a **Spring Boot** backend and a **Flutter** mobile client.

> **Source of Truth:** While this wiki gives practical guides, flows, and cross-cutting context, the canonical specifications live in `Docs/` (`openapi.yaml`, `events.md`, `schema.md`, and `.graphqls` schemas) and each stack's README.

---

## Quick Navigation

- **[Architecture & System Design](https://github.com/Phly101/SkillBit-Rebirth/wiki/Architecture-&-System-Design)** — Three-transport model (REST, GraphQL, WebSocket), backend modular monolith & ArchUnit rules, Flutter clean/feature layers, and shared conventions.
- **[Gameplay, Scoring & Progression](https://github.com/Phly101/SkillBit-Rebirth/wiki/Gameplay,-Scoring-&-Progression)** — Levels, mandatory vs. optional courses, quiz passing rules, contest scoring/modifiers/bonuses, badge ladder & demotion buffer, growth graph, weak-point detector, and cosmetics/purchases.
- **[API & Real-Time Events](https://github.com/Phly101/SkillBit-Rebirth/wiki/API-&-Real%E2%80%90Time-Events)** — REST command patterns, error code rules, question/attempt lifecycles, and WebSocket envelope, reconnection, and emission rules.
- **[Database & Flyway Migrations](https://github.com/Phly101/SkillBit-Rebirth/wiki/Database-&-Flyway-Migrations)** — PostgreSQL conventions, Flyway migration order (`V1`–`V16`), derived vs. stored state, and application-enforced invariants.
- **[Development & Contributing](https://github.com/Phly101/SkillBit-Rebirth/wiki/Development-&-Contributing)** — Local setup, profiles & environment variables, feature build loop, testing/verification checks, branching, commit prefixes, and PR standards.

---

## System Snapshot

| Aspect | Summary |
|---|---|
| **Architecture** | Monorepo: Java 25 + Spring Boot 4.1.x modular monolith + Flutter mobile app (Android flavors: `development`, `production`) |
| **Transports** | **GraphQL** (`/graphql`) for screen-shaped reads; **REST** (`/api/v1`) for commands/actions; **WebSocket** (`/ws`) for delta pushes |
| **Database** | PostgreSQL 13+ with Flyway migrations (`V<n>__<description>.sql`) and `ddl-auto=validate` |
| **Localization** | UI localized in **Arabic** and **English** (including RTL); technical questions/answers/explanations are **English only** |
| **License** | GNU Affero General Public License v3.0 (AGPL-3.0) |

---

## Where to Start

1. **Setting up locally?** Read [Development & Contributing](https://github.com/Phly101/SkillBit-Rebirth/wiki/Development-&-Contributing) first.
2. **Implementing a backend or mobile feature?** Check [Architecture & System Design](https://github.com/Phly101/SkillBit-Rebirth/wiki/Architecture-&-System-Design) and [Gameplay, Scoring & Progression](https://github.com/Phly101/SkillBit-Rebirth/wiki/Gameplay,-Scoring-&-Progression) to make sure your business rules and module boundaries line up.
3. **Working on endpoints, sockets, or schema?** Review [API & Real-Time Events](https://github.com/Phly101/SkillBit-Rebirth/wiki/API-&-Real%E2%80%90Time-Events) and [Database & Flyway Migrations](https://github.com/Phly101/SkillBit-Rebirth/wiki/Database-&-Flyway-Migrations).