# Architecture & System Design

SkillBit-Rebirth is organized as a **monorepo** split across a Spring Boot modular monolith and a feature-first Flutter client, communicating over three complementary transports.

---

## The Three-Transport Rule

> **GraphQL asks, REST commands, the socket pushes.**

| Transport | Endpoint / Auth | Role | Examples |
|---|---|---|---|
| **GraphQL** | `/graphql` (`Authorization: Bearer <token>`) | Screen-shaped reads & initial snapshots | `me`, `levels`, `course(id)`, `contest(id)`, `badgeLadder`, `storeItems(type)` |
| **REST** | `/api/v1` (`Authorization: Bearer <token>`, except webhook) | Explicit state changes & actions | Auth, enroll, complete lesson, start/autosave/submit attempt, friend/match actions, equip cosmetics |
| **WebSocket** | `/ws` (JWT validated on handshake) | Real-time delta updates so UI stays fresh without reload | `profile.updated`, `score.changed`, `badge.changed`, `leaderboard.updated`, `contest.results_ready` |

### Shared Conventions
- **Timestamps:** ISO-8601 UTC (`timestamptz` in PostgreSQL).
- **IDs:** Opaque strings in API payloads even when stored as UUIDs or numeric/identity keys internally.
- **Pagination:** Cursor-based in GraphQL (`first`, `after`); `?limit=&cursor=` in REST.
- **Auth exception:** The RevenueCat webhook (`/api/v1/payments/revenuecat-webhook`) authenticates via a shared secret in the `Authorization` header (constant-time comparison), not a user JWT.

---

## Backend Architecture (Spring Boot)

- **Stack:** Java 25, Spring Boot 4.1.x, Maven, PostgreSQL, Flyway, Caffeine cache, Spring Security + OAuth2 (Google, GitHub).
- **Base package:** `phly101.example.skillbit_backend`
- **Feature modules:**
  `achievement`, `admin`, `auth`, `common`, `contest`, `examples`, `friendly_matches`, `learning`, `question`, `quiz`, `realtime`, `social`, `user`
- **Standard sub-packages per module:**
  `domain`, `dto`, `event`, `repository`, `service`, `web`

### ArchUnit Boundary Rules
Architecture tests enforce strict boundaries on every build:
1. **No dependency cycles** between modules.
2. **`common` depends on no other module.**
3. **Controllers and resolvers never access repositories directly.**
4. **Entities never leave the service layer**—the API exposes DTOs.
5. **Cross-module communication goes through services or events**, never another module's repository.

---

## Mobile Architecture (Flutter)

- **Stack:** Flutter, Cubit/BLoC, `get_it` (DI), `go_router`, `freezed` + `json_serializable`, decoupled Material UI package, `Plus Jakarta Sans` via `google_fonts`, `fl_chart` for growth charts.
- **Top-level layout (`lib/`):**
  - `app/` — router, theme, localization (`l10n`), global BLoC/observers
  - `core/` — shared errors, network, services (DI, storage), use cases, utils, shared widgets
  - `features/` — `achievement`, `auth`, `contest`, `examples`, `friendly_match`, `leaderboard`, `learning`, `onboarding`, `profile`, `quiz`, `settings`, `social`

### Feature Layer Rules
Each feature uses `data` (REST/GraphQL/WebSocket datasources, models, repository implementations), `domain` (pure Dart entities, repository interfaces, use cases), and `presentation` (BLoC/Cubit, pages, widgets).

1. ** inward dependencies:** `presentation` $\rightarrow$ `domain` and `data` $\rightarrow$ `domain`. `domain` stays pure Dart (no Flutter, Dio, or JSON packages).
2. **Models vs. Entities:** Data models map to domain entities; UI components only consume entities.
3. **Feature isolation:** Never import another feature's `data` or `presentation`. Share common UI via `core/widgets` or cross-feature contracts via `domain`.
4. **Pragmatic layering:** Avoid boilerplate layers where they add no value (for example, a simple settings toggle does not require a dedicated use case).
5. **Server authority:** The client displays server-computed points, ranks, and badges—it never calculates scores, ranks, or unlocks locally.