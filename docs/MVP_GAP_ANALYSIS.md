# KI Kompass — MVP Gap Analysis

**Audience:** the KI Kompass team, ahead of (a) first contact with real users and
(b) a proposal to the Landeshauptstadt München.
**Date:** 2026-08-19 · **Commit reviewed:** `336d94b` · **Branch:** `claude/mvp-gaps-analysis-xry1v3`

**Method.** Full read of the ~4.2k-line Flask codebase, the 48-test suite (all pass),
templates, static JS, migrations, CI and deploy config; plus live probing of the running
app for auth/authorisation boundaries and rendered-output defects; plus web research on
the Munich institutional landscape. Every claim below is either reproduced against the
running app (marked **verified**) or cites a file and line.

---

## 0. The headline

The engineering foundation is better than the product. Auth is pluggable, the schema is
migration-managed, CI is green, secrets are externalised, chat answers are grounded with
citations, and there is a working demo mode. That is a real MVP skeleton.

But three things stand between this repo and either audience:

1. **The five-minute demo breaks.** A user who has already arrived in Munich — i.e. almost
   every real user — sees *"Due in -597 days"* on all 14 tasks, and the AI chat on the
   logged-in `/chat` page does nothing at all when you press send. Both **verified**.
2. **The API leaks other people's data to anonymous callers.** Two endpoints return
   personal relocation data with no authentication, one of them across all users. **Verified.**
3. **Munich already has this product.** The city has run **Integreat** as its official
   "Digitales Welcome Center" since February 2020 — open source, multilingual, offline —
   and gave it the Munich Innovation Award 2024. A proposal that doesn't lead with an
   explicit answer to *"how is this different from Integreat"* will not survive the first
   meeting.

Fixing #1 and #2 is roughly two weeks of work. #3 is a positioning decision that should be
made **before** any further feature work, because it determines what to build next.

---

## 1. Showstoppers for a live demo

### 1.1 Every task reads "Due in -597 days" — verified

`templates/dashboard.html:124-125` renders `Due in {{ (task.deadline - now).days }} days`
with no branch for past deadlines. Deadlines are `arrival_date + timeline_offset`, and four
seeded steps have negative offsets (visa research at −60, visa application at −90).

Reproduced end to end: onboarded a user with `arrival_date=2025-03-01`, loaded `/dashboard`
→ **28 occurrences** of `Due in -N days` across the task list and the timeline widget, with
values from −507 to −627. The word "Overdue" appears **nowhere** on the page, even though
`NotificationService` computes overdue state correctly — the dashboard simply doesn't use it.

Two separate defects behind it:

- **No overdue rendering.** Needs `Overdue by N days` / `Due today` / `Due in N days` branches
  in `dashboard.html:124`, `:314-321`, and `static/js/pipeline.js:742`.
- **No notion of "I already arrived."** The pipeline schedules everything from `arrival_date`
  unconditionally (`services/pipeline_engine.py:32`). A person who moved six months ago is
  told their visa application was due 90 days before they arrived. Pre-arrival steps should be
  auto-suppressed or auto-completed when `arrival_date` is in the past, and onboarding should
  ask "have you already arrived?".

### 1.2 The logged-in AI chat is dead — verified by static trace

`static/js/chatbot.js:14` binds to `document.getElementById('message-input')` and returns
early if it is null. `templates/chat.html:34` gives the field `id="chat-input"`. The submit
handler is therefore **never attached** on `/chat`; the flagship AI feature does nothing.

The demo chat works only because `templates/demo_chat.html` carries its own ~500-line inline
implementation using the correct id. So the demo path is fine and the *real product* path is
broken — the worst possible split, because officials will want to log in.

### 1.3 Chat history is stored but never shown

`blueprints/pages.py:136` renders `chat.html` with only `user`. The template's `{% if messages %}`
(line 15) and `value="{{ conversation_id }}"` (line 33) are always undefined. Every message is
faithfully persisted to `chat_messages` and then never displayed — the assistant appears to
have amnesia on every page load.

### 1.4 The landing page advertises the wrong login

`templates/index.html:50-55` hardcodes *"Sign in securely with your Replit account"* and
*"Secure authentication powered by Replit"*, while `render.yaml` provisions Supabase auth.
A visitor is told to use an account they don't have, for a platform that isn't in play.

### 1.5 False traction claim

`templates/index.html:113`: *"Join hundreds of newcomers who made their move to Munich smoother
with KI Kompass."* There are no users. With a public body this is not puffery — it is the kind
of thing that ends a conversation. Delete it.

---

## 2. Security and data protection defects

All four of the following were **reproduced against the running app** with an anonymous test client.

### 2.1 `GET /api/tasks/upcoming` — mass disclosure, no auth

`blueprints/api.py:355`. Returns up to 50 task rows **across all users**, each including
`user_id`, task title, category and deadline. An anonymous client received 14 tasks with the
owner's id attached. This is a cross-tenant data leak on an endpoint the frontend never calls.

### 2.2 `GET /api/pipelines/<int:id>` — IDOR, no auth

`blueprints/api.py:315`. Sequential integer ids, no ownership check. Anonymous `GET /api/pipelines/1`
returned HTTP 200 with `user_id`, the full task list, and `description` — which
`services/pipeline_engine.py:24` populates as *"Personalized relocation plan for {full_name}…"*.
So enumeration yields **name + visa-derived task set + deadlines** for every user. Also unused by
the frontend.

### 2.3 `POST /api/users` — unauthenticated write with caller-chosen primary key

`blueprints/api.py:236`, `@csrf.exempt`, rate-limited only per IP. Anyone can insert rows into
the production `users` table with an arbitrary `user_id`. Two consequences:

- **Row pre-registration.** `auth/supabase.py:_login_local_user` logs in via
  `db.session.merge(User(id=<supabase uuid>, email=...))`. A row planted under a known or
  guessed UUID is silently adopted at that user's first login, carrying attacker-set
  `full_name`, `nationality`, `visa_type`.
- **Unbounded junk / cost.** No cap, no auth, no captcha.

A duplicate id currently returns **HTTP 500** (verified), not 409 — the integrity error escapes
as a generic failure.

### 2.4 Auth fails *open* to a shared account

`auth/__init__.py:22-26` selects the backend by env var and falls through to the **dev backend**
when neither `REPL_ID` nor `SUPABASE_URL` is set. The dev backend (`auth/dev.py:15`) logs any
visitor in as the shared `dev_user` with no credentials. Verified: with those vars absent,
`AUTH_BACKEND == "dev"` and `GET /auth/login` returns 302 **authenticated**.

A single typo'd or dropped env var on Render therefore turns the production deployment into a
public shared account. This must hard-fail at boot unless an explicit `ALLOW_DEV_AUTH=1` is set.

### 2.5 Session secret falls back to a literal

`app.py:25-28` logs a warning and uses `"dev-secret-key-change-in-production"` when
`SESSION_SECRET` is unset — forgeable session cookies. Same fix: refuse to boot in production.

### 2.6 Latent stored XSS in the chat

`templates/chat.html:19` renders `{{ message.content|safe }}`. It is unreachable today **only
because of defect 1.3** — the moment history is wired up, any content the model can be induced
to emit (and the model is fed web pages fetched by `knowledge_refresh`) renders as live HTML.
Fix 1.3 and this bug together, not separately.

Related: `static/js/notifications.js:118` and `static/js/pipeline.js:511,742` assemble `innerHTML`
from server-supplied strings including task titles and **user-authored notes**.

### 2.7 Rate limiting doesn't hold

`app.py:70` uses `storage_uri="memory://"` while `render.yaml` starts `--workers 2`. Limits are
per-process — real limits are 2× the configured value and reset on every restart and free-tier
sleep. The `20/min; 300/day` chat limit is the only thing between the deployment and an
unbounded LLM bill. Needs shared storage (Redis) or a per-user DB counter.

### 2.8 Demo mode is an unauthenticated write path

`blueprints/demo.py:100` inserts a real `users` row — with a name the visitor typed — for every
anonymous demo. Cleanup is opportunistic, only when the *next* demo starts
(`cleanup_stale_demo_users`, 24h). No notice is shown that data is stored.

---

## 3. Compliance — the actual gate for a Munich proposal

This section is the difference between "nice prototype" and "something a Referat can consider".
None of it is built. Treat the AI Act reading as a prompt for counsel, not as legal advice.

### 3.1 No legal pages at all
A grep across `templates/` returns zero matches for Impressum, Datenschutz, privacy, cookies or
terms. Required before *any* public launch in Germany: **Impressum** (§5 DDG), **Datenschutzerklärung**
(Art. 13/14 GDPR), cookie/consent handling, ToS, and — see 3.3 — an AI disclosure.

### 3.2 No data-subject rights
No export (Art. 15/20), no deletion (Art. 17), no retention policy. `chat_messages` — which will
contain visa status, family situation, nationality and, in practice, health and legal problems —
is retained forever with no route to erase it. Only demo users are ever deleted.

### 3.3 Third-country transfer of exactly the wrong data
`services/llm_engine.py:31` makes **Featherless AI** the primary provider serving
**DeepSeek-V3**, with OpenAI as fallback and Qdrant Cloud for retrieval. Every chat turn ships
the user's profile (`services/ai_assistant.py:64-70`) plus their free-text question to it.
There is no DPA/AVV, no transfer impact assessment, no documented processing region.

For a municipal proposal this specific stack is a hard problem — a Chinese-origin model served by
a US startup, processing migrants' personal data. An EU-hosted inference option (Azure OpenAI EU,
Mistral, Aleph Alpha, or a Bavarian/T-Systems-hosted model) needs to exist before the pitch, even
if Featherless stays the default for the public MVP.

### 3.4 EU AI Act
The Act has applied since 27 July 2026, and Art. 50 transparency obligations — **tell the user they
are talking to an AI** — since 2 August 2026. The app never discloses this in the UI.

More significant: Annex III(7) designates AI systems in migration/asylum/border management as
**high-risk when used by or on behalf of a public authority**. If Munich deploys or commissions
this, a plausible reading puts it in scope, triggering an Art. 27 **Fundamental Rights Impact
Assessment** among other duties. Get a written legal position on this *before* the meeting — being
asked and having no answer is worse than the obligation itself.

### 3.5 Accessibility
German public bodies are bound by **BITV 2.0** (implementing EU Directive 2016/2102) and Bavarian
accessibility law. There is no accessibility statement, no WCAG 2.1 AA audit, and the markup is
not close: 12 total `aria-*` / `role` / `<label>` occurrences across a 435-line dashboard, urgency
conveyed by colour alone (`.urgent`, `text-danger`), no skip link, no keyboard-navigation testing,
`<html lang="en">` hardcoded in `base.html:2`.

### 3.6 No LICENSE file
Munich's 2026–2032 coalition agreement makes open source the **default** for municipal software
procurement, the city is a "Public Money? Public Code!" signatory, and it publishes to
`gitlab.opencode.de`. An unlicensed repository is a procurement dead end. Pick a licence (EUPL-1.2
is the natural choice for EU public sector; AGPL-3.0 or MIT are defensible) and add `SECURITY.md`
and `CONTRIBUTING.md`.

---

## 4. Content credibility — what an official will actually check

An official will not read the Python. They will click three links and check two facts.

### 4.1 The official links are stale
`data/action_steps.py` cites `www.muenchen.de/rathaus/home_en/Department-of-Public-Order/…` for
both Anmeldung and the Ausländerbehörde. That URL scheme was retired when the city relaunched onto
**stadt.muenchen.de**; the live Anmeldung page is
`https://stadt.muenchen.de/service/info/wohnsitzanmeldung/1063475/n0/`.

Direct egress to `muenchen.de` is blocked from this environment, so I could not status-check every
URL — that is research task **R1** in the companion brief. Assume most of the 15 need replacing.

### 4.2 Wrong address data
`data/action_steps.py` lists *"Ausländerbehörde, Ruppertstraße 19, 80466 München"*. Sources give
**80337** for the street address (80466 is not the street postcode), and the unit is now the
*Servicestelle für Zuwanderung und Einbürgerung*. Needs verification on the official page — task **R1**.

### 4.3 The Anmeldung step chain is not executable as written
"Address Registration (Anmeldung)" has `prerequisites: ["Find Temporary Accommodation"]` and
`timeline_offset: 7`, and requires a *Wohnungsgeberbestätigung*. But under §29 BMG a hotel guest
without a German residence is only registration-liable after **three months**, and a hotel will not
normally issue a Wohnungsgeberbestätigung for a short stay. The app therefore sends a newcomer to the
Bürgerbüro on day 7 for an appointment that will fail at the counter. This is precisely the class of
error that destroys trust with both users and the city.

The 14-day statutory deadline (§17 BMG) also appears nowhere in the data — the app just says "day 7".

### 4.4 "Personalized" overpromises
Onboarding collects nine fields. Step selection (`services/pipeline_engine.py:98-160`) uses exactly
three: mapped visa category, `has_family`, and `employment_status`. **`german_level`, `num_children`,
`nationality` and `spouse_nationality` are collected and never used.** An A1 speaker and a C2 speaker
get identical plans; an Indian Blue Card holder and a Ukrainian §24 beneficiary get near-identical
plans. With 15 steps total and no fees, no processing times, no opening hours and no legal citations,
the plan is thinner than the free PDFs the city already publishes.

Also: an unrecognised `visa_type` (validation permits `"other"`) silently maps to nothing, so the
user receives only the `"all"` steps — quietly dropping the residence-permit step.

### 4.5 Freshness is claimed, not established
`services/knowledge_refresh.py` fetches source pages with `trafilatura.fetch_url` — official German
sites routinely block datacentre IPs. Failures are logged and swallowed (`:60-63`), yet
`last_verified` is what the dashboard displays as a freshness badge. A run in which *every* source
fails leaves the UI asserting freshness it doesn't have. The scheduled job is also gated on
`vars.ENABLE_SCHEDULED_JOBS == 'true'` (`.github/workflows/scheduled-jobs.yml`), which is almost
certainly not set — so it has likely never run.

Worse, fetched web text is injected verbatim into the LLM prompt (`llm_engine.py:generate_answer`) —
an indirect prompt-injection path from any compromised or hostile source page.

### 4.6 AI quality is entirely unmeasured
No eval set, no accuracy or hallucination metric, no citation-coverage check, no red-teaming. When
Qdrant is unset or errors, retrieval silently degrades to **word-overlap counting**
(`llm_engine.py:_keyword_retrieve`) with no user-visible signal. For a public-sector pitch you need a
number: *"on a 100-question benchmark reviewed by a Munich advisor, N% correct, M% correctly refused."*

### 4.7 No German UI
The entire product is English-only. The audience is people whose German is A1 — but also Ukrainian,
Turkish, Arabic and Romanian speakers. Munich's own tool ships 30+ languages and works offline. No
i18n framework is wired up (Babel is present only as a transitive dependency).

---

## 5. Positioning — the biggest gap, and it isn't code

### 5.1 Integreat already occupies this space
The Landeshauptstadt München has used **Integreat** (Tür an Tür – Digitalfabrik gGmbH, built with
TU München) as SaaS since **February 2020**. It is the city's *Digitales Welcome Center*: open
source, multilingual, offline-capable, listed on `opensource.muenchen.de`, live at
`integreat.app/muenchen/`, and winner of the **Munich Innovation Award 2024**. There is also a
physical **Welcome Center** the city already funds.

Nothing in the repo or the readme acknowledges any of this. That is the single most likely reason
a proposal gets declined.

### 5.2 There *is* a defensible wedge — name it
Integreat is, architecturally, a multilingual content CMS: excellent curated pages, same content
for everyone. KI Kompass's actual differentiator is the thing Integreat does not do — a **stateful,
per-person case plan**: your visa type, your arrival date, your deadlines, your progress,
prerequisite ordering, and reminders when a statutory clock is running.

The strategically strong move is **complement, not compete**: consume Integreat's content through
its public REST API (`digitalfabrik.github.io/integreat-cms/api-docs.html`, region/language slugs)
instead of re-curating Munich content by hand — which simultaneously fixes §4.1, §4.2 and §4.7, and
turns the incumbent into a distribution partner rather than the reason you lose.

> **Update (2026-08-19), from the source teardown in `docs/research/integreat-teardown.md`:**
> The stateful-case-plan differentiation above is **confirmed** — Integreat has no per-user state of
> any kind (no accounts, no saved progress, no deadlines, no documents; settings are device-local and
> the chat is keyed to an expiring `device_id`). But one assumption in this section is now wrong:
> **Integreat shipped an AI assistant in Munich in November 2025** ("Frag Integreat", branded MIA),
> in 24 languages, on a **self-hosted** model stack with a fact-check pass and human handover — so
> its privacy posture is better than ours (§3.3), not worse. "We have AI, they don't" is dead; the
> line is stateless Q&A versus stateful pipeline. Their read API also turns out to require no auth at
> all, while the **content licence is undetermined and the counterparty is the City of Munich, not
> Digitalfabrik**. See `docs/STRATEGY_ASSESSMENT.md` §5 for what follows from this.

### 5.3 Nothing a Referat needs in order to start
Missing entirely: cost model, EU-hosting story, operations/SLA, Datenschutzkonzept,
Verzeichnis von Verarbeitungstätigkeiten, accessibility statement (BITV), exit and data-portability
plan, and a named funding or procurement route.

### 5.4 The README is a liability
`readme.md` is 928 lines of raw AI planning notes describing **FastAPI, React/Next.js and a Telegram
bot** — none of which exist; the app is Flask with Jinja templates. It also advertises "government
service integration", "document verification flow" and "multi-channel sync" that were never built.
It is the first file anyone opens. Replace it with a real README and move the vision doc to
`docs/vision.md` clearly marked as aspirational.

---

## 6. Engineering hygiene

| # | Finding | Location |
|---|---|---|
| 6.1 | Naive-UTC and naive-local datetimes mixed; Berlin is UTC+2 in summer, so deadline maths is off by hours and wrong across DST | `notification_service.py:48` (`datetime.now()`) vs `:74,79,112` (`utcnow()`); `pages.py:56` passes `datetime.now()` as template `now` |
| 6.2 | `datetime.utcnow()` deprecated (3.12+); ~15 call sites | `services/`, `models.py` |
| 6.3 | No `/healthz`; Render health-checks `/`, which 302s | `render.yaml`, `blueprints/pages.py:20` |
| 6.4 | No error tracking (Sentry), no structured logs, no metrics | — |
| 6.5 | No admin/analytics view — the city *will* ask for completion funnels and there is no way to answer | — |
| 6.6 | "Try the AI Assistant" nudge shows forever: `hasattr(user, 'has_used_chat')` is always False | `notification_service.py:186` |
| 6.7 | 48 tests, all unit/integration. No E2E (Playwright is available in this environment), no a11y test, no load test. **No test asserts the §2.1/§2.2 endpoints are protected** — because they aren't | `tests/` |
| 6.8 | Dead API surface that is also the leakiest: `/api/pipelines/<id>`, `/api/tasks/upcoming`, `/api/tasks/<id>/update` are unused by the frontend | `blueprints/api.py` |
| 6.9 | Flask-Migrate `get_engine()` deprecation warning on every run | `migrations/env.py:21` |

---

## 7. Recommended order of work

**Sprint 0 — before you show anyone (≈1 week)**
1. Overdue rendering + suppress pre-arrival steps for already-arrived users (§1.1)
2. Fix the `/chat` element-id mismatch; wire history; **remove `|safe`** (§1.2, §1.3, §2.6)
3. Authenticate or delete `/api/tasks/upcoming` and `/api/pipelines/<id>`; authenticate `/api/users` (§2.1–2.3)
4. Hard-fail on dev-auth and default `SESSION_SECRET` in production (§2.4, §2.5)
5. Delete the Replit login copy and the "hundreds of newcomers" claim (§1.4, §1.5)
6. Add regression tests for 1–4

**Sprint 1 — before you show a real user (≈2 weeks)**
7. Re-verify all 15 steps against live official sources; fix URLs, addresses, the Anmeldung chain; add fees, processing times and legal citations (§4.1–4.3) — *depends on research brief R1/R2*
8. Impressum, Datenschutzerklärung, AI disclosure, account deletion + export (§3.1, §3.2, §3.4)
9. German UI via Flask-Babel; `lang` from user locale (§4.7, §3.5)
10. Shared-storage rate limiting + per-user chat quota (§2.7)

**Sprint 2 — before you approach the city (≈3–4 weeks)**
11. Written Integreat positioning + integration spike against its public API (§5.1, §5.2)
12. EU-hosted LLM option and a data-flow diagram (§3.3)
13. BITV 2.0 self-assessment + accessibility statement (§3.5)
14. LICENSE, SECURITY.md, real README (§3.6, §5.4)
15. A 100-question evaluation set with a measured accuracy number (§4.6)
16. Procurement pack: cost model, SLA, Datenschutzkonzept, VVT (§5.3)

---

## 8. What I could not determine from this environment

Direct network egress to `muenchen.de`, `bamf.de` and similar is blocked here, so the accuracy of
the curated content, the live state of Munich's own offerings, and the procurement/funding routes
could not be established first-hand. Those are specified as an external research brief in
**`docs/RESEARCH_BRIEF_MANUS.md`**, with per-task queries, source lists, artifact formats and
acceptance criteria — including a CSV schema that maps field-for-field onto `data/action_steps.py`
so results are directly ingestible.
