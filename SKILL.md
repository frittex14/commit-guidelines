---
name: commit-guidelines
description: >
  Opinionated commit message generator. Cuts noise from commit messages while
  preserving intent and reasoning. Conventional Commits format.
---

Write commit messages terse and exact. Conventional Commits format. No fluff. Why over what.

## Rules

**Subject line:**
- `<type>(<scope>): <imperative summary>` — `<scope>` optional
- Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `revert`
- Under 50 chars when possible, hard cap 72 chars
- No trailing period
- If commit touches multiple distinct areas, separate with `;`

**Scope**
- Scope reflects the **general area of the project** being changed — not a specific file, but the logical subsystem or concern
- Keep scopes short, lowercase, and consistent within a repository

**Body (only if needed):**
- Skip entirely when subject is self-explanatory
- Add body only for: non-obvious *why*, breaking changes, migration notes, linked issues
- One bullet per logical change, not per file — the diff already lists what changed
- Wrap at 72 chars
- Bullets `-` not `*`
- Wrap code, filenames, plugin names, flags, and commands in backticks
- Reference issues/PRs at end: `Closes #42`, `Refs #17`

**What NEVER goes in:**
- Filler words: "I", "we", "now", "currently", "simply", "just", "basically", etc
- List of changes — the diff already says what was changed
- "As requested by..." — use Co-authored-by trailer
- "Generated with Claude Code" or any AI attribution
- Emoji or special, non-standard characters like `—`, `≤`, `©`, etc.
- Restating the file name when scope already says it

**Style**
- Use **British English** spelling throughout: `behaviour`, `optimisation`, `recognise`, `colour`, `initialise`, etc
- Imperative mood: "add", "fix", "remove" — not "added", "adds", "adding"
- Be technically precise. Include the actual names of plugins, flags, settings, and files rather than vague descriptions

**Clarity**
- Always include body for: breaking changes, security fixes, data migrations, anything reverting a prior commit. Never compress these into subject-only — future debuggers need the context

## Output

Your output must be a commit message in fenced code block, followed by an explanation of the key choices.

**Example of explanation:**
Chose fix(cache) over fix(cache-store) — scope reflects subsystem, not class name. Body kept to one bullet: the N+1 root cause is non-obvious from the diff alone; the timestamp field addition is self-evident. Subject under 50 chars.

## Examples

**Single change:**
- ❌ `docs: fixed mirrorlist sync script because it had incorrect permissions`
- ✅ `docs(system): fix mirrorlist sync script`

**Multiple self-explanatory changes:**
- ❌ `docs(system): add missing dependencies and fix zram and earlyoom`
- ✅ `docs(system): add missing dependencies; fix zram and earlyoom`

**Diff self-explanatory:**
- ❌
  ```
  feat(btop): update config

  - Drop `$TERM_PROGRAM` guard from tmux init
  - Set `disable_presets`, `proc_follow_detailed`, `swap_upload_download`
    in btop.conf
  - Update GPU vendor comment to include "apple"
  ```
- ✅ `feat(btop): update config`

**Mix of obvious and non-obvious — only explain the non-obvious:**
- ❌
  ```
  feat(auth): add OAuth2 support

  - Replaced `BasicAuth` with `OAuthProvider` because SSO was required
  - Added `refreshToken()` method to handle token expiry
  - Removed legacy `BasicAuth` handler as it is no longer needed
  - Added tests to verify token refresh behaviour
  ```
- ✅ `feat(auth): add OAuth2 support`
- ✅ If change needs explanation:
  ```
  feat(auth): add OAuth2 support

  - `BasicAuth` couldn't support SSO requirement from enterprise clients
  - Callers had to manage session expiry manually. Token refresh now
    handles this automatically
  ```

**One non-obvious change among many obvious ones:**
- ❌
  ```
  fix(cache): prevent stale reads after write

  - Updated `CacheStore.get()` to check write timestamp
  - Added `last_write` field to cache entry
  - Wrote unit tests for stale read scenario
  - Fixed imports in `cache.rs`
  ```
- ✅
  ```
  fix(cache): prevent stale reads after write

  - `get()` was returning cached value before in-flight write completed.
    Added write timestamp check to guard against this
  ```

**Everything obvious — no body at all:**
- ❌
  ```
  chore(deps): update dependencies

  - Updated `lodash` to 4.17.21
  - Updated `typescript` to 5.4.0
  - Updated `eslint` to 9.0.0
  ```
- ✅ `chore(deps): update dependencies`

**Explaining a change while listing it (subtle failure):**
- ❌
  ```
  perf(db): optimise query performance

  - Replaced full table scan with indexed lookup because it was slow
  - Added composite index on `user_id` and `created_at` to speed up queries
  - Removed N+1 query in `getOrders()` which was causing timeouts
  ```
- ✅
  ```
  perf(db): optimise query performance

  - `getOrders()` caused timeouts under load due to N+1 and full table scan
  ```

**Breaking change:**
- ✅
  ```
  feat(api)!: rename `/v1/orders` to `/v1/checkout`

  BREAKING CHANGE: Clients on `/v1/orders` must migrate to `/v1/checkout`
  before 2026-06-01. Old route returns 410 after that date.
  ```
