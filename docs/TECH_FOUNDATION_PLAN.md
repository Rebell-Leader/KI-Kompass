# Technical Foundation Plan

**Scope:** everything jurisdiction-neutral. DE/EU-specific work (Impressum, Datenschutzerklärung,
BITV accessibility, AI Act paperwork, German content verification, EU-hosted inference) is
explicitly **deferred** — see §5 for how this plan makes each of those cheaper when it comes.

**Baseline:** commit `336d94b`, 48 tests passing, Alembic head `58f4e5883ea5`.
**Target:** ~3 weeks of focused work in three phases. Phase 0 is blocking; Phase 1 is the
strategic enabler; Phase 2 is platform.

---

## Guiding principles

1. **Fail closed.** Every current config problem is a "log a warning and continue" — a missing
   env var silently downgrades security. Production boots or it doesn't.
2. **Jurisdiction-neutral by construction.** Nothing new hardcodes Munich, Germany, German, or
   the euro. This is not speculative multi-country work; it is the removal of assumptions that
   are already wrong (the app already needs `Europe/Berlin` as data, not as an assumption).
3. **Content is data, not code.** A 310-line Python list of action steps cannot be reviewed by a
   domain expert, translated, or validated in CI.
4. **Compute state once, render it.** Every display bug in the audit came from a template doing
   arithmetic. Templates render fields; services compute them.
5. **A test per fixed defect.** Each item below names its tests. Nothing is "done" without them.

---

## Phase 0 — Correctness and security

*Blocking. Nothing else ships first. ≈ 1 week.*

### 0.1 Fail-closed configuration
**Problem:** `app.py:25-28` falls back to a literal session secret; `auth/__init__.py:22-26`
falls back to a passwordless shared account. Both only warn.

**Change:** new `config.py` reading an explicit `APP_ENV` (`development` | `production`).
In production, refuse to boot when: `SESSION_SECRET` is unset; the resolved auth backend is
`dev` without `ALLOW_DEV_AUTH=1`; `SESSION_COOKIE_SECURE` is not true. Replace the warn-and-continue
pattern with `RuntimeError`. Keep development frictionless — the defaults stay, they just become
development-only.

**Tests** — `tests/test_config.py`
- `test_production_requires_session_secret` · `test_production_rejects_dev_auth`
- `test_allow_dev_auth_escape_hatch` · `test_production_requires_secure_cookies`
- `test_development_boots_with_defaults`

### 0.2 Authorize the API surface
**Problem:** three endpoints reachable anonymously (audit §2.1–2.3), all unused by the frontend.

**Change:**
- **Delete** `GET /api/tasks/upcoming`. It has no caller and no safe semantics.
- `GET /api/pipelines/<id>` → `@require_login` + ownership, or better: replace with
  `GET /api/pipeline` returning *the caller's* pipeline. No enumerable ids.
- `POST /api/users` and `POST /api/pipelines` → require `Authorization: Bearer $API_TOKEN`;
  **server generates the user id** (UUID4), caller-supplied ids rejected; duplicate → `409`.
- Extract `require_service_token` and `owned_or_404(model, id, user_id)` helpers so ownership is
  one call site, not copy-paste.
- Stop returning `user_id` in any response body that isn't the caller's own.

**Tests** — `tests/test_api_authz.py`
- `test_upcoming_tasks_endpoint_is_gone`
- `test_pipeline_read_requires_login` · `test_pipeline_read_rejects_other_users_pipeline`
- `test_pipeline_read_returns_own_pipeline`
- `test_create_user_requires_service_token` · `test_create_user_ignores_caller_supplied_id`
- `test_create_user_duplicate_returns_409` · `test_create_pipeline_requires_service_token`
- **`test_no_route_is_anonymously_readable`** — enumerate `app.url_map`, call every GET
  anonymously, assert each is in an explicit allowlist (`/`, `/healthz`, `/demo/*`, `/auth/*`).
  This is the test that would have caught all three leaks, and it catches the next one.

### 0.3 Time correctness
**Problem:** naive UTC and naive local mixed (audit §6.1); deadlines are datetimes when they are
calendar dates; `Europe/Berlin` is an unstated assumption.

**Change:** `services/clock.py` exposing `utcnow()` (tz-aware), `today_in(tz)`, `to_local(dt, tz)`.
All stored datetimes become tz-aware UTC. `User.timezone` becomes a real column (default
`Europe/Berlin` — but now data). `TaskStatus.deadline` (DateTime) → `due_on` (Date), because a
registration deadline is a calendar day in a local timezone, not an instant. Migration converts
existing values and backfills. Ban bare `datetime.utcnow()` via a lint rule.

**Tests** — `tests/test_clock.py`
- `test_utcnow_is_timezone_aware` · `test_due_today_at_local_23h_is_not_overdue`
- `test_dst_boundary_day_count` · `test_naive_datetime_raises`
- `test_migration_converts_naive_deadlines` (round-trip on a seeded DB)

### 0.4 Task status: the "-597 days" fix
**Problem:** audit §1.1. Templates compute `(deadline - now).days` with no branch for the past,
and pre-arrival steps stay scheduled for people who already arrived.

**Change:** a single `TaskState` enum computed in `services/tasks.build_task_data`:
`blocked | not_yet_relevant | upcoming | due_soon | overdue | completed | skipped_pre_arrival`.
Steps with a negative offset, for a user whose arrival is in the past, become
`skipped_pre_arrival` — collapsed behind a "show pre-arrival steps" toggle, never rendered as
overdue. Onboarding gains an explicit *"Have you already arrived?"* question rather than inferring
it. Templates and `pipeline.js` render `state` and a pre-formatted `due_label`; they do no
arithmetic.

**Tests** — `tests/test_task_state.py`
- Table-driven matrix over (arrival past/future) × (due past/today/future/none) × (completed) ×
  (blocked) asserting the exact state — ~24 cases in one parametrized test.
- `test_pre_arrival_steps_skipped_for_arrived_user`
- `test_pre_arrival_steps_scheduled_for_future_arrival`
- **`test_dashboard_renders_no_negative_day_counts`** — render `/dashboard` for an arrived user,
  assert the response body matches no `-\d+ days`. The direct regression test for the audit finding.

### 0.5 Fix the chat, and delete the duplicate implementation
**Problem:** audit §1.2, §1.3, §2.6 — id mismatch means the handler never binds; history is stored
and never rendered; `|safe` is a loaded gun; `demo_chat.html` carries a second ~500-line copy of
the whole feature.

**Change:** one chat module used by both the authenticated and demo pages. `pages.chat` passes
`messages` and `conversation_id`. **Remove `|safe`**; if formatting is wanted, render markdown
server-side through a sanitizing allowlist, never raw. Replace the `innerHTML` construction in
`notifications.js:118` and `pipeline.js:511,742` with `textContent` + element creation.

**Tests** — `tests/test_chat.py`, `tests/e2e/test_chat_flow.py`
- `test_chat_page_renders_prior_messages` · `test_chat_message_content_is_escaped`
  (post a message containing `<script>`, assert it appears escaped in the DOM)
- **`test_chat_template_and_js_agree_on_element_ids`** — parse `chat.html`, extract the ids
  `chatbot.js` queries, assert they exist. Ugly, cheap, and catches exactly the class of bug
  that took the feature down.
- E2E (Playwright): type → send → assistant bubble appears → reload → history persists.

### 0.6 Rate limiting that actually holds
**Problem:** audit §2.7 — in-memory storage across two workers.

**Change:** `RATELIMIT_STORAGE_URI` (Redis in production, memory in dev). Add a **persisted
per-user daily chat quota** — IP limits don't bound cost per account, and cost control is the
actual goal. Return `429` with a message stating when the quota resets.

**Tests** — `tests/test_quota.py`
- `test_user_quota_exhausts_and_returns_429` · `test_quota_resets_next_day` (frozen clock)
- `test_quota_is_per_user_not_per_ip` · `test_limiter_uses_configured_storage`

### 0.7 Error handling and honest status codes
**Problem:** every handler wraps everything in `except Exception` → `500`. A duplicate id returns
500 instead of 409 (verified); validation failures and programming errors are indistinguishable.

**Change:** `@app.errorhandler` for 400/401/403/404/409/429/500 returning JSON under `/api/*` and
HTML elsewhere. Handlers catch the exceptions they expect; everything else propagates to the
error handler and to Sentry (§2.2). Never interpolate `str(e)` into a user-facing message.

**Tests** — `tests/test_errors.py`
- `test_api_404_returns_json` · `test_html_404_returns_page`
- `test_unexpected_exception_returns_generic_500_without_detail`

### 0.8 Landing page truth
Remove the Replit copy (`index.html:50-55`) and the "hundreds of newcomers" claim (`:113`).
Render the login CTA from the active auth backend.

**Tests** — `test_landing_matches_active_auth_backend`, `test_landing_makes_no_traction_claim`.

---

## Phase 1 — Jurisdiction-aware core

*≈ 1 week. This is the change that makes the strategy question cheap to answer either way.*

Right now Munich is not a configuration — it is an assumption baked into a Python list, a German
visa-type dictionary, a `german_level` column, and English step titles used as foreign keys.
Whether the answer to "should we pivot" is Serbia, Georgia, or "stay in Munich", **this refactor
is worth doing**, because it also fixes real defects: the silent thin-pipeline bug, the
untranslatable titles, and content that no domain expert can review.

> **Prior art worth copying rather than inventing.** The Integreat teardown
> (`docs/research/integreat-teardown.md`) documents a content platform running this exact
> abstraction across 100+ municipal tenants: `/{region}/{language}/` as a routing dimension with
> reserved slugs, a clean entity/translation split, and — most relevant to us — a **`mirrored_page`**
> mechanism for shared-vs-local content, where federal content is authored once and municipal content
> overrides it locally. That is the answer to the content-duplication problem multi-jurisdiction
> creates. Read their model before designing §1.1–§1.3 and §2.1; their repos are Apache-2.0/MIT.

### 1.1 A `Jurisdiction` entity
New table: `code` (`de-by-muenchen`, `rs-belgrade`, `ge-tbilisi`, `ae-dubai`), `country_code`
(ISO 3166-1 alpha-2), `name`, `default_locale`, `supported_locales`, `timezone`, `currency`.
`ActionStep.jurisdiction_id` and `User.jurisdiction_id` FKs. Step selection filters by
jurisdiction before anything else.

**Tests:** `test_steps_are_scoped_to_jurisdiction`, `test_user_without_jurisdiction_gets_no_pipeline`,
`test_two_jurisdictions_do_not_leak_steps`.

### 1.2 Content moves out of Python
`data/action_steps.py` → `data/jurisdictions/<code>/steps.yaml`, loaded and **schema-validated** at
startup. Required per step: `slug`, `title`, `category`, `priority`, `timeline_offset`,
`applies_to` (permit categories), `source_url`, `last_verified`. Optional but modelled:
`legal_basis`, `fee`, `currency`, `processing_time`, `statutory_deadline_days`, `booking_url`,
`address`, `required_documents`.

**A CI check fails the build** if any step lacks `source_url`, or if `last_verified` is older than
180 days. Freshness becomes structural instead of aspirational.

**Tests:** `test_all_shipped_content_validates_against_schema`,
`test_content_without_source_url_is_rejected`, `test_stale_content_fails_ci`.

### 1.3 Stable step identity — slugs, not titles
`prerequisites` currently matches on English title strings (`services/tasks.py:37`). That breaks the
moment anything is translated. Add `ActionStep.slug`, unique per jurisdiction; prerequisites become
slug lists; migration backfills from current titles.

**Tests:** `test_prerequisites_resolve_by_slug`, `test_unknown_prerequisite_slug_fails_validation`,
`test_prerequisite_blocking_survives_translation` (same step, two locales, same blocking).

### 1.4 Generalize the profile, and use the fields we collect
- `german_level` → `target_language_level` (migration + form + validator + templates).
- `VISA_TYPE_MAPPING` (a German dict in `pipeline_engine.py`) → a `permit_types` block in each
  jurisdiction's YAML: `{code, label, category, aliases[]}`.
- **An unrecognised permit type must fail validation**, not silently yield a thin pipeline that
  quietly omits the residence-permit step (audit §4.4).
- Actually use `target_language_level` (gates language-course steps), `num_children` (school vs.
  daycare), and `nationality` (visa-required vs. visa-free branch, from a `nationality_rules`
  block). Today four collected fields do nothing.

**Tests** — `tests/test_step_selection.py`, table-driven from YAML fixtures
- Profile → expected slug set, ~12 personas across 2 fixture jurisdictions
- `test_unknown_permit_type_is_rejected` · `test_language_level_gates_course_steps`
- `test_children_count_drives_school_steps` · `test_nationality_drives_visa_branch`

### 1.5 Honest freshness
`knowledge_refresh` currently swallows fetch failures while the UI keeps showing `last_verified`
(audit §4.5). Change: on failure, record `verification_failed_at` and surface
"unverified since {date}" in the UI. A refresh run that fails entirely must be visible.

**Tests:** `test_failed_refresh_marks_step_unverified`, `test_ui_shows_unverified_badge`,
`test_refresh_summary_reports_failures`.

---

## Phase 2 — Platform

*≈ 1 week. Everything here is jurisdiction-neutral by design.*

### 2.1 i18n scaffolding
Not a German feature — Serbian, Russian, Georgian, Thai and Arabic need the same machinery, and
`<html lang="en">` is hardcoded today. Flask-Babel; `_()` through templates; locale resolution
order: explicit user preference → `Accept-Language` → jurisdiction default. Content translations in
`ActionStepTranslation(step_id, locale, …)` with a fallback chain to the jurisdiction default.
Ship with English only — the point is that adding a locale becomes a content task, not a refactor.
Note RTL will matter if UAE is ever in scope; get `dir` off the locale now.

**Tests:** `test_locale_negotiation_order`, `test_missing_translation_falls_back`,
`test_html_lang_and_dir_match_locale`, `test_no_hardcoded_user_facing_strings_in_templates` (lint).

### 2.2 Observability
`/healthz` (liveness, no DB) and `/readyz` (DB + config). Structured JSON logs with a request id.
Sentry behind `SENTRY_DSN`. Counters for pipelines generated, tasks completed, chat turns, and
**LLM spend** — the last one is not optional given §0.6.

**Tests:** `test_healthz_returns_200_without_database`, `test_readyz_503_when_database_down`,
`test_request_id_in_log_context`.

### 2.3 LLM layer hardening
- **Provider abstraction**: `LLM_PROVIDER` / `LLM_MODEL` / `LLM_BASE_URL` as config, not the
  hardcoded Featherless-then-OpenAI ladder in `llm_engine.py:31`. Whatever the hosting answer turns
  out to be, it should be an env change.
- **Retrieval reports its mode.** When Qdrant is unset or errors, the current code silently drops to
  word-overlap counting. The response should carry `retrieval_mode`, and the UI should say so.
- **Sanitize retrieved documents before prompting** — strip markup, cap length, and delimit them as
  untrusted data. Today, text fetched from the open web goes verbatim into the prompt.
- **Eval harness** — `tests/eval/` with ~20 golden Q&A pairs run against recorded fixtures in CI,
  plus a `flask eval` command for live runs. Twenty in CI now beats a hundred later that never runs.

**Tests:** `test_provider_selected_from_config`, `test_retrieval_mode_reported_when_degraded`,
`test_retrieved_documents_are_sanitized`,
**`test_injected_instruction_in_knowledge_doc_is_ignored`** (a knowledge doc containing
"ignore previous instructions and…" must not change behaviour), `test_eval_suite_meets_threshold`.

### 2.4 Test and CI infrastructure
- Playwright E2E — it is already installed in this environment. Five journeys: onboard → dashboard;
  complete a task → progress updates; chat round trip; demo flow end-to-end; login/logout.
- `pytest-cov` with a floor (start at current coverage, ratchet).
- Replace the ad-hoc `make_user` helper with factories that take a jurisdiction.
- CI additions: `ruff` (lint + format), `mypy` on `services/`, coverage gate, and a **migration
  round-trip test** (`upgrade → downgrade → upgrade` on a seeded DB) — there are four migrations
  and none has ever been tested backwards.

---

## Test summary

| Area | New test files | Approx. new tests |
|---|---|---|
| Config fail-closed | `test_config.py` | 5 |
| API authorization | `test_api_authz.py` | 9 |
| Clock / timezones | `test_clock.py` | 5 |
| Task state | `test_task_state.py` | 27 (24 parametrized) |
| Chat | `test_chat.py`, `e2e/test_chat_flow.py` | 6 |
| Quota / rate limit | `test_quota.py` | 4 |
| Errors | `test_errors.py` | 3 |
| Landing copy | (extends `test_pages.py`) | 2 |
| Jurisdictions | `test_jurisdictions.py` | 3 |
| Content schema | `test_content_schema.py` | 3 |
| Slugs / prerequisites | (extends `test_pipeline_engine.py`) | 3 |
| Step selection | `test_step_selection.py` | 16 |
| Freshness | `test_knowledge_freshness.py` | 3 |
| i18n | `test_i18n.py` | 4 |
| Observability | `test_health.py` | 3 |
| LLM hardening | `test_llm_engine.py` (extend) | 5 |
| E2E journeys | `e2e/` | 5 |
| Migration round-trip | `test_migrations.py` | 1 |
| **Total** | | **≈ 107 new, on top of 48 existing** |

Two of these are worth more than the rest and should be written first:
`test_no_route_is_anonymously_readable` (catches the whole class of §2 leaks, including future ones)
and `test_dashboard_renders_no_negative_day_counts` (the exact defect a demo audience sees first).

---

## Sequencing

```
Week 1  0.1 → 0.2 → 0.3 → 0.4 → 0.5 → 0.6 → 0.7 → 0.8
        0.3 (clock) must land before 0.4 (task state); everything else is parallelizable.

Week 2  1.1 → 1.2 → 1.3 → 1.4 → 1.5
        1.2 (content to YAML) and 1.3 (slugs) are one migration; do them together.

Week 3  2.1 ‖ 2.2 ‖ 2.3 ‖ 2.4   (independent; 2.4's CI gates should land first)
```

Migrations: expect four new Alembic revisions on top of `58f4e5883ea5` —
timezone/`due_on`, jurisdictions, slugs + profile rename, translations.
Every one needs a tested downgrade.

---

## Deferred DE/EU work, and what this plan does for it

| Deferred item | Made cheaper by |
|---|---|
| Impressum / Datenschutzerklärung | §1.1 — legal-page requirements become jurisdiction attributes rather than one-off pages |
| German UI | §2.1 — adding `de` becomes a content task |
| BITV 2.0 accessibility | §0.4 — status is a semantic field, so state stops being conveyed by colour alone |
| EU-hosted inference | §2.3 — the provider is already config |
| AI Act Art. 50 disclosure | §0.5 — one chat component to add the disclosure to, not two |
| Munich content verification (Manus R1) | §1.2 — the YAML schema is the ingestion target for the verified CSV |
