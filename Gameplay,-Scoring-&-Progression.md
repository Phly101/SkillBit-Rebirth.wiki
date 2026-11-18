# Gameplay, Scoring & Progression

This page summarizes how learning progress, quizzes, contests, friendly matches, badges, achievements, and cosmetics/purchases work across SkillBit-Rebirth.

---

## 1. Levels, Courses, Lessons & Quizzes

- **Levels:** Three levels, each containing **mandatory** and **optional** courses.
  - Completing every **mandatory** course in a level (100%) unlocks the next level.
  - **Optional** courses never block progression or unlock levels, award higher points, and support achievements.
- **Course hierarchy:** `Course` $\rightarrow$ `Sections` $\rightarrow$ `Lessons` + one `Quiz` per section (drawn from that section's lessons).
- **Course locking:** Within a level, mandatory courses unlock sequentially by `sequence_order` once the level is unlocked and prior mandatory courses are finished (`finished_at` set). Enrolling in a locked course returns `403` (`COURSE_LOCKED`). Optional courses are not locked by this sequential rule.
- **Lessons:** Contain description plus external resources (`VIDEO` or `ARTICLE` in `AR` or `EN`). Lessons are marked complete explicitly via `POST /lessons/{id}/complete` (idempotent). Every lesson must have at least one resource.
- **Course progress & auto-completion:**
  - Progress counts both **lessons** and **section quizzes** as items (`completed items / total items`).
  - A section quiz counts as completed once an attempt achieves **at least 75% correct** (`correct * 4 >= total * 3`). Once passed, it stays passed (best attempt percentage is kept; before passing, the latest attempt counts).
  - Reaching **100%** finishes the course automatically (no finish button), awards course points, emits `course.finished`, and unlocks the next level if all mandatory courses of the current level are done.

---

## 2. Points & Scoring Rules

In SkillBit-Rebirth, **points** are the score driving badge tiers and only come from **finishing courses** and **contests**. Quizzes and friendly matches award **0 points**.

### Course Points (Flat Amounts)
| Level | Mandatory Course | Optional Course (2.5x) |
|---|---|---|
| Level 1 | `100` | `250` |
| Level 2 | `200` | `500` |
| Level 3 | `350` | `875` |

No badge tier modifiers apply to course points.

### Contest Points & Modifiers
- **Base question difficulty:** `EASY` = `1`, `MEDIUM` = `3`, `HARD` = `5`.
- **Badge tier modifiers:** Applied in contests using the user's badge tier **when the attempt starts** (`1` to `5`):
  - **Tier 1:** `1.0x` on correct, `0%` penalty on wrong
  - **Tier 2:** `1.2x` on correct, `-10%` of base on wrong
  - **Tier 3:** `1.4x` on correct, `-20%` of base on wrong
  - **Tier 4:** `1.6x` on correct, `-30%` of base on wrong
  - **Tier 5:** `1.8x` on correct, `-40%` of base on wrong
  - Skipped questions score `0`.
- **Top-3 placement bonus:** Applied to total contest points on finalization: **1st: +50%**, **2nd: +40%**, **3rd: +30%**.
- **Rounding & floor:** Contest points are computed accurately, rounded half-up per attempt and once more after the top-3 bonus. User total points never drop below `0` (the points ledger records the actual delta applied after clamping).

### Quizzes & Friendly Matches
- **Quizzes:** Each question is worth `1` if correct, `0` otherwise. Passing requires $\ge 75\%$ in a single attempt. No points awarded.
- **Friendly matches:** 1v1 async challenge (highest score wins). Host picks topics (within server limits), question count, and time limit from the contest question pool. No points awarded; tie sets `winnerId` to `null`.

---

## 3. Badges, Growth Graph & Weak-Point Detector

- **Badge ladder:** Five tiers (`1` to `5`, e.g., Bronze through Diamond).
  - **Promotion** occurs when points reach the next badge's `minPoints`.
  - **Demotion** occurs only when points drop below the current badge's `demoteBelowPoints` buffer threshold (backend-only), preventing threshold oscillation.
  - Every transition emits `badge.changed` (`PROMOTED` or `DEMOTED`).
- **Growth graph:** Plots one point per **finished contest** (not courses or quizzes), recording contest, date, placement (`rank`), contest `delta`, resulting total `points`, badge held afterward, and `badgeChange` when differing from the prior graph point.
- **Weak-point detector:** Groups attempt answers by question topic tag on submission, flags low-accuracy topics, and maps them to suggested lessons (exposed in submit results and `me { weakTopics }`). Every question must have at least one topic tag.

---

## 4. Achievements, Cosmetics & Purchases

- **Achievements:** Defined by condition data (`metric`, positive `threshold`, optional `scope`) and evaluated against user progress after relevant events (`course.finished`, contest finalization, `badge.changed`). Each achievement unlocks once and may grant a cosmetic (`inventory.updated` with reason `ACHIEVEMENTS`).
- **Cosmetics & Purchases:**
  - Slots (`CosmeticType`): `AVATAR_FRAME`, `PROFILE_THEME`, `BADGE_SKIN`, `TITLE`.
  - Unlock sources: `PURCHASE`, `DONATION` (tip jar), `ALL_ACHIEVEMENTS`.
  - Flow: Catalog & `storeProductId` $\rightarrow$ Google Play Billing via RevenueCat SDK $\rightarrow$ `POST /payments/revenuecat-webhook` (authenticated via shared secret, idempotent by event/transaction ID) $\rightarrow$ backend commits grant/revocation and emits `inventory.updated` (and `profile.updated` if a refunded item was equipped).
  - The client never unlocks items locally and calls RevenueCat `logIn` with the SkillBit user ID right after login. `isSupporter` is derived from qualifying entitlements rather than blindly toggled.