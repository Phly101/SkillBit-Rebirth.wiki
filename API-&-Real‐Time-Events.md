# API & Real-Time Events

SkillBit-Rebirth separates commands (**REST**), screen-shaped queries (**GraphQL**), and live notifications (**WebSocket**).

---

## REST Error Contract & Rules

Every REST error follows the shared `Error` schema:

```json
{
  "status": 409,
  "code": "EMAIL_TAKEN",
  "message": "An account with this email already exists.",
  "timestamp": "2026-11-13T10:15:30Z",
  "path": "/api/v1/auth/signup",
  "traceId": "9f3c1b7e"
}
```

Validation errors (`400` with `VALIDATION_FAILED`) additionally include `details: [{ "field", "message" }]`.

### Key Error Handling Rules
- **Decide by `code`, never `message` or HTTP status alone** (multiple error cases can share `400`, `401`, `403`, `409`, or `429`).
- **Codes are stable; messages may change.**
- **`PASSWORD_INCORRECT` is `400`, not `401`:** Clients often treat `401` as an expired access token and trigger a refresh flow; a wrong confirmation password is not a token expiry error.
- **Account enumeration protection:** Login returns `INVALID_CREDENTIALS` (`401`) for either wrong email or wrong password; forgot-password always responds `202`.

---

## Question Types & Attempt Lifecycle

### Question Types
- **`MULTIPLE_CHOICE`:** Served with `text` and `options`; answered with `selectedOptionId` (`null` if skipped).
- **`PARSONS`:** Code-block ordering problem served with `text`, `language`, and server-shuffled `blocks` (`id`, `code`, `indent`). Answered with `orderedBlockIds` (blocks left out are unused; distractors may be present). Correct order is never exposed before review.

### Contest Attempt Flow
1. **Enroll:** `POST /contests/{contestId}/enroll` (requires level 1 mandatory courses finished).
2. **Start / Resume:** `POST /contests/{contestId}/attempts` (`201` on start, `200` if resuming an in-progress attempt with `savedAnswers` and same question order; `409` if already submitted). `expiresAt` is the earlier of time limit or contest end.
3. **Autosave:** `PUT /attempts/{attemptId}/answers/{questionId}` saves answers incrementally without grading.
4. **Submit:** `POST /attempts/{attemptId}/submit` is **idempotent** on retry and returns a `PENDING` contest result while the contest is still running (`score` and `maxScore` known; `points`, `pointsAwarded`, `rank`, and `weakTopics` null until contest ends).
5. **Auto-close on expiry:** If the timer expires before submission, the server closes the attempt at `expiresAt` using saved answers, emits `attempt.closed` (`TIME_UP`), and rejects later submits with `409` (`ATTEMPT_CLOSED`). Server clock is authoritative.
6. **Finalization & Review:** When the contest ends, the server finalizes ranks/points/badges/growth in one transaction, emits `score.changed`, `badge.changed` (if applicable), `rank.changed`, and `contest.results_ready`. Results (`FINAL`) and review (`GET /attempts/{attemptId}/review`) become available once the contest ends.

---

## WebSocket Protocol (`/ws`)

### Envelope
Every message in either direction uses:

```json
{
  "id": "evt_01HZ...",
  "type": "profile.updated",
  "ts": "2026-10-01T16:42:10Z",
  "payload": {}
}
```

- Deduplicate by `id` across reconnects.
- Event `type` uses lowercase `domain.action`.
- Payloads contain partial deltas to merge into client state.

### Client Reconnect & Subscription Rules
1. Reconnect with exponential backoff (e.g., `1s`, `2s`, `4s`, capped at `30s`).
2. After reconnecting, refetch `me` (and active screen state such as `contest { myStatus myAttemptId }` if on a question screen) via GraphQL to catch missed events.
3. Re-send any active `leaderboard.subscribe` messages (`{ contestId }`; send `leaderboard.unsubscribe` when leaving the leaderboard screen; use `ping` / `pong` for keep-alive).

### Server Emission Rules
- Emit events **only after the database transaction commits**—never before.
- Finalize contest state changes in one transaction and emit `contest.results_ready` **last** so state is ready before the client navigates to results.
- Never include sensitive data (emails, tokens, correct answers) in events.