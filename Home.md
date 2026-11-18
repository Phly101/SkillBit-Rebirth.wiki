# SkillBit-Rebirth Wiki

Welcome to the engineering wiki for **SkillBit-Rebirth**—a gamified, competitive learning platform built as a monorepo with a **Spring Boot** backend and a **Flutter** mobile client.

> **Source of Truth:** While this wiki gives practical guides, flows, and cross-cutting context, the canonical specifications live in `Docs/` (`openapi.yaml`, `events.md`, `schema.md`, and `.graphqls` schemas) and each stack's README.

---

## Quick Navigation

- **[Architecture & System Design](Architecture-and-System-Design)** — Three-transport model (REST, GraphQL, WebSocket), backend modular monolith & ArchUnit rules, Flutter clean/feature layers, and shared conventions.
- **[Gameplay, Scoring & Progression](Gameplay-Scoring-and-Progression)** — Levels, mandatory vs. optional courses, quiz passing rules, contest scoring/modifiers/bonuses, badge ladder & demotion buffer, growth graph, weak-point detector, and cosmetics/purchases.
- **[API & Real-Time Events](API-and-Real-Time-Events)** — REST command patterns, error code rules, question/attempt lifecycles, and WebSocket envelope, reconnection, and emission rules.
- **[Database & Flyway Migrations](Database-and-Flyway-Migrations)** — PostgreSQL conventions, Flyway migration order (`V1`–`V16`), derived vs. stored state, and application-enforced invariants.
- **[Development & Contributing](Development-and-Contributing)** — Local setup, profiles & environment variables, feature build loop, testing/verification checks, branching, commit prefixes, and PR standards.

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

1. **Setting up locally?** Read [Development & Contributing](Development-and-Contributing) first.
2. **Implementing a backend or mobile feature?** Check [Architecture & System Design](Architecture-and-System-Design) and [Gameplay, Scoring & Progression](Gameplay-Scoring-and-Progression) to make sure your business rules and module boundaries line up.
3. **Working on endpoints, sockets, or schema?** Review [API & Real-Time Events](API-and-Real-Time-Events) and [Database & Flyway Migrations](Database-and-Flyway-Migrations).