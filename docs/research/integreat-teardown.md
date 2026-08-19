# Integreat — Product & Platform Teardown

**Prepared for:** KI Kompass (personalized, stateful relocation task-pipeline + AI assistant)
**Date:** 19 August 2026
**Subject:** Integreat / Tür an Tür – Digitalfabrik gGmbH — the City of Munich's "Digital Welcome Center"

---

## 0. Method and access limitations — read this first

This teardown is built almost entirely from **primary source code**, read from full clones of the three
production repositories taken on 19 August 2026:

| Repo | Branch | HEAD commit at time of reading | Latest commit date |
|---|---|---|---|
| `digitalfabrik/integreat-cms` | `develop` | `04df80c8f24bfa4a0534ef63ca775b9ae4a9221e` ("Merge PR #4466 … feature/api-user-tokens") | 2026-08-19 |
| `digitalfabrik/integreat-app` | `main` | `bcd5fa41c36609251b9ae47841c719cebb6516a3` ("Move release notes to 2026.8.0") | 2026-08-19 |
| `digitalfabrik/integreat-chat` | `main` | `8ead152240c3aa967650cf0ca5758de966126b0b` ("Add Oromo as supported language") | 2026-08-12 |

**What I could NOT fetch (blocked by this session's egress policy — hard 403 at the proxy, not a soft failure):**

- `https://integreat.app/muenchen/en/` and every other page on `integreat.app` — **BLOCKED**
- `https://cms.integreat-app.de/*` (the live API host) — **BLOCKED**
- `https://api.integreat-app.de/*` — **BLOCKED**
- `https://integreat-app.de/*` (the marketing/pricing site) — **BLOCKED**
- `https://digitalfabrik.github.io/integreat-cms/api-docs.html` — **BLOCKED** (but the *source* of that exact
  page, `docs/src/api-docs.rst`, is in the repo and I read it in full — it is the authoritative source that
  generates the published API docs)
- `wiki.integreat-app.de`, `opensource.muenchen.de`, `en.wikipedia.org`, `web.archive.org` — all **BLOCKED**

Consequences, stated plainly:

1. **I could not walk the Munich English instance in a browser.** Everything in §1 about Munich's *actual*
   information architecture is reconstructed from (a) the CMS content model, (b) the app code that renders it,
   (c) the repo's own end-to-end tests which assert against real Integreat content, and (d) web-search-derived
   secondary sources. Where a claim is secondary rather than code-verified I mark it **[secondary]**.
2. **I could not execute a live API call** against `cms.integreat-app.de/api/v3/muenchen/en/pages/`. The
   endpoint's existence, URL shape, auth behaviour and response schema are verified from source; the *live*
   response is not.
3. Exact per-municipality pricing is **[secondary]** and approximate. Nobody publishes a rate card.

Everything not marked **[secondary]** is verified against source code I read directly.

---

## 1. Product surface

### 1.1 What Integreat actually is, structurally

Integreat is a **headless multilingual CMS** (Django) plus **three client apps** (React web, React Native
Android/iOS) built from one monorepo with white-label build configs. Munich (`muenchen`) is one *region*
(tenant) inside a single shared CMS instance at `cms.integreat-app.de`
([`build-configs/src/integreat/index.ts`](https://github.com/digitalfabrik/integreat-app/blob/main/build-configs/src/integreat/index.ts)
sets `cmsUrl: 'https://cms.integreat-app.de'`, `hostName: 'integreat.app'`).

The whole product is, at its core, **a tree of translated HTML documents with a good multilingual pipeline
around it.** That is the single most important sentence in this document.

### 1.2 Top-level information architecture

Client routes (the entire navigable surface), from
[`web/src/routes/`](https://github.com/digitalfabrik/integreat-app/tree/main/web/src/routes) and
[`native/src/routes/`](https://github.com/digitalfabrik/integreat-app/tree/main/native/src/routes):

| Route | Purpose |
|---|---|
| `RegionsPage` | Pick your city/district (the tenant selector) |
| `CategoriesPage` | **The main content tree** — "Local information" |
| `EventsPage` | Local events (with recurrence rules) |
| `NewsPage` / `NewsDetailPage` | Push news, tünews, Amal News |
| `PlacesPage` | POIs on a map |
| `SearchPage` | Client-side full-text search |
| `ImprintPage` / `MainImprintPage` | Legal |
| `ConsentPage` | External-source (iframe) consent |
| `LicensesPage` | Open-source licences |
| `Settings`, `LanguageSelection`, `Intro`, `Chat` (native only) | Shell |

Nav labels confirmed from
[`translations/src/translations.json`](https://github.com/digitalfabrik/integreat-app/blob/main/translations/src/translations.json)
(`layout.en`): *Local information · Events · News · Map · Search · Change location · Change language · Settings
· Imprint · Data protection · Accessibility · Read aloud · Share · Feedback*.

**There are exactly six content surfaces: pages, events, POIs, news, offers, imprint.** Nothing else.

### 1.3 Depth of hierarchy and how content is chunked

Pages are a **materialised tree** — `Page` extends `AbstractTreeNode`, which extends django-treebeard's
`NS_Node` (nested sets), giving unlimited depth
([`cms/models/abstract_tree_node.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/abstract_tree_node.py)).
The API exposes `order` derived from the MPTT/nested-set left edge, and a `parent` object
([`api/v3/pages.py:transform_page`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/api/v3/pages.py)).

The repo's own e2e test
([`e2e-tests/src/web/test/specs/navigateToCategories.e2e.ts`](https://github.com/digitalfabrik/integreat-app/blob/main/e2e-tests/src/web/test/specs/navigateToCategories.e2e.ts))
asserts against real Integreat content and shows the canonical shape:

```
Welcome                                (level 1)
└── Welcome to [Stadt]                 (level 2)
    └── Community life in Germany      (level 3, leaf, has body text)
Welcome
└── Community life in Germany          (also reachable at level 2)
```

The CMS release note *"Fix broken redirect for third level pages"* (2026.5.0) confirms **three levels is the
working norm**; the data model permits more. A leaf page's body is a single `content` HTML blob; there is a
`children/?depth=N` endpoint for partial tree fetches.

**[secondary]** Munich publishes *"over 500 pages in 10 categories"* covering everyday life, school/Kita,
training, work, health, housing, leisure
([integreat-app.de/integreat-muenchen-als-digitaler-wegweiser-fuer-neuzugewanderte/](https://integreat-app.de/integreat-muenchen-als-digitaler-wegweiser-fuer-neuzugewanderte/)).

### 1.4 What a page actually contains

A `PageTranslation` is, field for field
([`cms/models/abstract_content_translation.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/abstract_content_translation.py),
[`cms/models/pages/page_translation.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/pages/page_translation.py)):

```
title, slug, content (TextField, HTML), status, language (FK),
version, minor_edit, last_updated, published_at, creator,
currently_in_translation, machine_translated, automatic_translation,
hix_score (FloatField), hix_feedback (JSONField)
```

And `Page` itself:

```
region (FK), parent (tree), icon, mirrored_page (+ mirrored_page_first),
organization, authors[], editors[], api_token, hix_ignore,
embedded_offers[], explicitly_archived, do_not_translate_title, created_date
```

**Critical negative finding for us:** there is **no structured field for anything task-shaped**. No
`documents_required`, no `fee`, no `deadline`, no `prerequisite`, no `duration`, no `authority`. A page that
tells you what to bring to the Bürgerbüro says so **inside free-form HTML in `content`**, indistinguishable
from prose. There are no "what you need to bring" lists as data — only as `<ul>` markup that a human wrote.

The only escape hatch is **shortcodes**, expanded server-side in the API response
([`cms/utils/shortcodes/`](https://github.com/digitalfabrik/integreat-cms/tree/develop/integreat_cms/cms/utils/shortcodes)):

- `[contact 42]` → renders a contact card (address / email / phone / mobile / website, selectable)
- `[page 1 "this page"]` → renders an internal link resolved to the reader's current language

`expand_shortcodes()` is called in `transform_page()` for both `content` and `excerpt`, so **API consumers get
fully-expanded HTML, not raw shortcodes.**

Page metadata returned by the API (exact keys, from `transform_page`):
`id, url, path, title, modified_gmt (deprecated), last_updated, published_at, excerpt, content, parent{id,url,path},
order, available_languages{}, thumbnail, organization{}, hash (always null), embedded_offers[], slug_history[]`.

### 1.5 Where the structured data actually lives: POIs and Contacts

This is the part worth stealing. Addresses, opening hours and appointment links are **not** on pages — they are
on **POIs** (`Location`/`Place` in the app) and **Contacts**.

`POI` ([`cms/models/pois/poi.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/pois/poi.py)):
```
address, postcode, city, country, latitude, longitude, location_on_map,
icon, archived, category (FK POICategory), temporarily_closed,
appointment_url, opening_hours (JSONField), organization, barrier_free
```

`Contact` ([`cms/models/contact/contact.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/contact/contact.py)):
```
name, location (FK POI), email, phone_number, mobile_phone_number,
website, opening_hours (JSONField), appointment_url, archived,
area_of_responsibility, last_updated, created_date
```

The `opening_hours` JSON schema is well-designed and worth copying verbatim
([`docs/src/api-docs.rst`](https://github.com/digitalfabrik/integreat-cms/blob/develop/docs/src/api-docs.rst)):

```jsonc
[ // index 0 = Monday
  { "allDay": false, "closed": false, "appointmentOnly": true,
    "timeSlots": [ { "start": "09:00", "end": "12:00", "timezone": "Europe/Berlin" } ] },
  ...
]
```

**Fees are nowhere.** No price/fee/cost field exists on any model. Fees, if mentioned, are prose.

### 1.6 Search

**Entirely client-side.** [`shared/src/hooks/useSearch.ts`](https://github.com/digitalfabrik/integreat-app/blob/main/shared/src/hooks/useSearch.ts)
builds a **MiniSearch** index in the browser/app over the already-downloaded categories + events + places:

```ts
new MiniSearch({
  idField: 'path',
  fields: ['title', 'content'],
  storeFields: ['availableLanguages'],
  searchOptions: { boost: { title: 2 }, fuzzy: 0.25, combineWith: 'AND', prefix: true },
})
```

HTML is stripped and strings normalised before indexing. There is **no server-side search endpoint** in the
public API. (The `integreat-chat` service has an OpenSearch hybrid index — see §3 — but that is the chatbot's
retrieval layer, not the app's search box.)

### 1.7 Offline mechanism

**Native only. The web app has no service worker at all** — this is explicit in
[`web/src/index.tsx`](https://github.com/digitalfabrik/integreat-app/blob/main/web/src/index.tsx):

```ts
// Currently we do not have service workers. Unregister all previous ones:
if ('serviceWorker' in navigator) { /* unregister all */ }
```

The native offline stack ([`native/src/utils/`](https://github.com/digitalfabrik/integreat-app/tree/main/native/src/utils)):

- **`DatabaseConnector.ts`** — serialises the *entire region+language snapshot* (categories tree, events,
  places, contacts, opening hours, organizations, offers) to JSON files on the device filesystem via
  `react-native-blob-util`. `MAX_STORED_REGIONS = 3`; a `lastUsage` timestamp per region drives LRU eviction in
  `deleteOldFiles()`.
- **`constants/database.ts`** — versioned cache directories: `CONTENT_VERSION = 'v13'`,
  `RESOURCE_CACHE_VERSION = 'v4'`. Bumping the constant invalidates every device's cache in one move. Simple
  and effective.
- **`ResourceURLFinder.ts`** — parses the fetched HTML with `htmlparser2`, harvests every `src`/`href` ending
  in `png|jpg|jpeg|pdf|svg` **restricted to `allowedHostNames`**, hashes each URL (sha256) and builds a fetch
  map so images and PDFs referenced inside page content are also available offline.
- **`loadResourceCache.ts`** — **refuses to download resources on a cellular connection**
  (`netInfo.type === NetInfoStateType.cellular → return`). A deliberate, migrant-appropriate design decision.
- **`hooks/useLoadWithCache.ts`** — the refresh policy:

```ts
const shouldUpdate = forceUpdate || !lastUpdate || lastUpdate < DateTime.utc().startOf('day')
// cache hit and fresh → return cache, no network
// network error but cache exists → return cache, show snackbar (never a hard error)
```

i.e. **cache-first, refresh at most once per calendar day, degrade to stale silently.**

### 1.8 PDF export

`GET /api/v3/{region}/{language}/pdf/?url={page_url}` (plus two legacy WordPress-shaped aliases)
([`api/v3/pdf_export.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/api/v3/pdf_export.py)).

- With `?url=` → exports **that page and its whole subtree** (`Page.get_tree(page)`).
- Without `?url=` → exports **the entire region** in that language.
- Rendering is `xhtml2pdf` (`pisa`)
  ([`cms/utils/pdf_utils.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/utils/pdf_utils.py)).
- Caching is content-addressed: a sha256 over `region.slug + region.last_updated + [(translation.id,
  translation.last_updated) …]`, truncated to 10 hex chars, used as the storage directory. Same content → same
  file, never regenerated. **Copy this pattern.**
- The response is a **redirect** to the stored PDF, not the bytes.
- The UI exposes it as "Create a PDF" (`categories.createPdf`) with a "PDF export is currently not possible in
  this language" fallback (`categories.disabledPdf`) — RTL/script coverage is imperfect.
- The repo even ships a sample: `Integreat - Deutsch - Augsburg.pdf` at the CMS repo root.

### 1.9 Languages and the language switcher

Languages are modelled as a **per-region tree**, not a flat list — this is one of their better ideas.

- `Language` ([`cms/models/languages/language.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/languages/language.py)):
  `slug, bcp47_tag, native_name, english_name, text_direction, primary_country_code, secondary_country_code,
  language_color, table_of_contents, social_media_webapp_title/description, message_content_not_available,
  message_partial_live_content_not_available`
- `LanguageTreeNode` ([`.../language_tree_node.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/models/languages/language_tree_node.py)):
  `language (FK), parent (tree), visible, active, machine_translation_enabled, preferred_mt_provider`

The **tree structure defines the translation source chain**: the root node is the region's default language
(German for Munich); a child node's parent is its machine-translation *source* language. So you can configure
DE → EN → (some other language) rather than translating everything from German.

The switcher is served by `GET /api/v3/{region}/languages/` returning
`[{ id, code, bcp47_tag, native_name, dir }]`. The region object also embeds `languages[]` plus per-language
`available_languages` on every page, so the client can grey out languages a specific page lacks.

App **UI** chrome ships in 43 locales (keys in `translations.json`: `am, ar, bg, ckb, cs, da, de, el, en, es,
fi, fr, hi, hr, hu, id, it, ka, kmr, mk, nl, orm, pes, pl, prs, ps, pt, ro, rom, ru, sk, so, sq, sr-Cyrl,
sr-Latn, sw, th, ti, tr, uk, ur, vi, zh-CN`). **Content** languages are per-region and set by the municipality.

**[secondary] Munich publishes 24 content languages**: Arabic, Bulgarian, Sorani, German, Greek, English,
Spanish, Farsi, French, Croatian, Hungarian, Italian, Kurmanji, Polish, Portuguese, Romanian, Russian, Somali,
Albanian, Swahili, Turkish, Ukrainian, Vietnamese, Chinese
([ru.muenchen.de, 17 Nov 2025](https://ru.muenchen.de/2025/219/Wegweiser-Integreat-jetzt-mit-Chatbot-Funktion-in-24-Sprachen-121388);
[integreat-app.de](https://integreat-app.de/integreat-muenchen-als-digitaler-wegweiser-fuer-neuzugewanderte/)).
Code corroboration: `integreat-chat` ships a Munich-specific language remap
(`REGION_LANGUAGE_MAP = {"muenchen": {"ku": "kmr"}}` in
[`core/static/region_language_map.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/core/static/region_language_map.py)),
confirming Munich publishes Kurmanji.

### 1.10 Accessibility / reading-level tooling

- **HIX readability scoring** via the Textlab API (`hix_score`, `hix_feedback` on every page translation;
  `region.hix_enabled`, `page.hix_ignore`)
  ([`textlab_api/textlab_api_client.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/textlab_api/textlab_api_client.py)).
  Editors see a live "how hard is this text to read" score. Genuinely good.
- **Text-to-speech** ("Read aloud") in the clients.
- **High-contrast theme** (`ThemeType = 'light' | 'contrast'`).
- **SUMM AI (Easy German) has been removed** — migration `0157_remove_summ_ai.py`.

---

## 2. What Integreat deliberately does NOT do — **per-user state: CONFIRMED ABSENT**

This is the crux, so I checked it four independent ways. **The finding is unambiguous: Integreat has no user
accounts and no server-side per-user state of any kind, for end users.**

### 2.1 Evidence 1 — no auth surface in the client

Grepping the entire `web/src`, `native/src` and `shared/` trees for `favorite`, `bookmark`, `login`, `log in`,
`signup`, `sign up`, `checklist`, `reminder`, `deadline`, `profile` returns **zero hits** for every term.
`account` returns 3 hits, all unrelated (a "back to region" button, the Malte help form, a search hook).

There is no login route, no auth context, no token storage, no registration screen.

### 2.2 Evidence 2 — the complete device-local state, enumerated

[`native/src/utils/AppSettings.ts`](https://github.com/digitalfabrik/integreat-app/blob/main/native/src/utils/AppSettings.ts)
defines `SettingsType` in full. **This is 100% of the user state that exists:**

```ts
type SettingsType = {
  storageVersion, contentLanguage, selectedCity, introShown,
  errorTracking, allowPushNotifications, apiUrlOverride,
  externalSourcePermissions, selectedTheme,
  chat: Record<regionCode, { id, seenMessages }>,
  chatHighlightPopupDismissed,
}
```

All of it lives in `AsyncStorage` on the device. It never leaves the device. It is preferences, not progress.

The Settings screen strings confirm it (`settings.en`): App stability, Push notifications, About Us, Data
protection policy, Version, Open source licences, External Sources. **No account section.**

### 2.3 Evidence 3 — the server has no user-owned content

The CMS `User` model exists solely for **editors** (municipal staff), with an RBAC role system
(`cms/models/users/{user,role,organization,api_token,user_fido_key}.py`). App readers are never users.

The **only** three ways an end user writes anything to the server:

1. **Feedback** — `POST …/feedback/{page,poi,event,search,offers,…}`. Payload is
   `{comment, rating: 'up'|'down'|null, category}`. Anonymous, fire-and-forget, no identity
   ([`api/decorators.py:feedback_handler`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/api/decorators.py)).
2. **Chat** — keyed by a **`device_id`**, a client-generated UUID, not an account
   ([`api/v3/chat/user_chat.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/api/v3/chat/user_chat.py)).
   The `UserChat` model stores `device_id, zammad_id, region, language, total_words_generated,
   created_timestamp, last_message_timestamp` — and **expires**: `is_expired` exists because "Zammad's ticket
   retention is shorter than ours", after which a fresh chat is silently started for the same device.
3. **`ABTester`** — `{device_id, region, is_tester}`, a coin-flip record for chat rollout percentage. Not user
   state in any product sense.

**No document storage. No uploads by end users** (the Media Library is editor-only, 4 MB limit).

### 2.4 Evidence 4 — notifications are broadcast topics, not personal

[`native/src/utils/PushNotificationsManager.ts`](https://github.com/digitalfabrik/integreat-app/blob/main/native/src/utils/PushNotificationsManager.ts)
subscribes the device to a **Firebase topic** named `newsTopic(region, language)`. Everyone in
`muenchen`+`en` gets the identical message. There is no per-user targeting, no scheduling against a user's
situation, no deadline logic anywhere in either repo.

### 2.5 The scoreboard

| Capability | Integreat | Evidence |
|---|---|---|
| User accounts / login | **No** | zero auth code in clients |
| Saved progress / checklists | **No** | zero grep hits; `SettingsType` is exhaustive |
| Favourites / bookmarks | **No** | zero grep hits |
| Personalized filtering by visa type / situation | **No** | no user-profile model exists |
| Deadlines | **No** | no field, no logic, anywhere |
| Reminders | **No** | — |
| Notifications | **Broadcast only** | FCM topic per region+language |
| Document storage | **No** | media library is editor-only |
| Cross-device continuity | **No** | all state is device-local AsyncStorage |
| Anonymous chat thread | **Yes, ephemeral** | keyed by `device_id`, expires |

**Verdict: CONFIRMED.** Integreat is a **stateless multilingual encyclopaedia**. It answers *"what is true about
Munich?"*. It cannot answer *"where am I in my process, and what do I do next?"* — and it has no data model
that could be extended to do so without a schema change.

That gap is exactly the KI Kompass thesis, and it is intact.

**One caveat before we get comfortable:** they have privacy-as-identity ("no data is collected about you"),
which is a *stated value*, publicly marketed
([integreat-app.de/datenschutz/](https://integreat-app.de/datenschutz/)). That is a real moat *for them* and a
real objection *for us*: any municipality that adopted Integreat partly for its no-tracking posture will
scrutinise our accounts, our stored profile, and our retention policy hard. Plan the privacy story as a
first-class feature, not an afterthought.

---

## 3. The AI chat — **live, grounded, open source, and in Munich since November 2025**

This materially changes the differentiation story. Read this section carefully.

### 3.1 What exists

Two components:

1. **`digitalfabrik/integreat-chat`** — a standalone Django service, MIT licensed (pyproject says "Apache 2.0
   License"; the `LICENSE` file is MIT — an inconsistency in their own repo), version `2026.2.0`. Description:
   *"RAG/LLM supported online migration counseling service & improved Integreat search engine… The solution
   aims to be privacy friendly by not using any third party LLM services."*
2. **CMS-side plumbing** in `integreat-cms`: the public chat API, Zammad ticketing integration, Celery
   translation tasks, and an A/B rollout gate.

### 3.2 Is it live in Munich?

**Yes.** Multiple lines of evidence:

- **[secondary, strong]** City of Munich press release, 17 Nov 2025: *"Wegweiser Integreat jetzt mit
  Chatbot-Funktion in 24 Sprachen"* — users can ask questions in 24 languages and get AI-supported answers in
  their own language, with **seamless handover to human advisors** for complex cases and real-time translation
  between advisor and user
  ([ru.muenchen.de/2025/219](https://ru.muenchen.de/2025/219/Wegweiser-Integreat-jetzt-mit-Chatbot-Funktion-in-24-Sprachen-121388)).
- **[secondary]** Piloted May 2025 in the waiting area of the IBZ *Sprache und Beruf* advisory centre with 12
  participants: translations rated 4.9/5, answers 4/5, linked content 4.8/5. Delivered as part of **Munich's
  first Open Source Sabbatical**.
- **[code]** `integreat-chat` hard-codes a Munich-specific language mapping
  (`REGION_LANGUAGE_MAP = {"muenchen": {"ku": "kmr"}}`) — Munich is a configured production region.
- **[code]** Native apps shipped chat in release **2026.7.2**: *"Get answers to your questions in Frag
  Integreat"* / *"Bekomme Antworten auf deine Fragen in Frag Integreat"*
  ([`release-notes/2026.7.2/4209-chat-native.yml`](https://github.com/digitalfabrik/integreat-app/tree/main/release-notes/2026.7.2)).
  Web had it earlier. 2026.8.0 adds *"Frag Integreat is now hidden in maps"* — i.e. it is a persistent FAB
  across the app.
- **[secondary]** Rollout to **all** Integreat municipalities is planned across 2026
  ([integreat-app.de/dialogforum2025/](https://integreat-app.de/dialogforum2025/)).

Branding: **"Frag Integreat"** — generated as `getChatName(appName) => \`Frag ${appName}\`` in
[`shared/src/constants/index.ts`](https://github.com/digitalfabrik/integreat-app/blob/main/shared/src/constants/index.ts),
so the white-labels get "Frag Malte" etc. UI copy: *"I'm **Frag Integreat**, your digital search assistant."*
Munich's local name for it is **[secondary]** "MIA".

### 3.3 Architecture — this is a real, competent RAG system

From [`integreat_chat/core/settings.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/core/settings.py)
and the services:

**Models (all self-hosted behind a LiteLLM gateway — `LLM_SERVER`, `LLM_API_KEY`):**
```
RAG_MODEL                     = "gpt-oss:120b"
RAG_RELEVANCE_CHECK_MODEL     = "gpt-oss:120b"
RAG_QUERY_OPTIMIZATION_MODEL  = "gpt-oss:120b"
LANGUAGE_CLASSIFICATION_MODEL = "gpt-oss:120b"
TRANSLATION_MODEL             = "gemma3:27b"     (85 supported language codes)
```
Ollama-style tags → self-hosted inference. **No OpenAI, no Anthropic, no Google.** `INTEGREAT_COUNTRY =
"Germany"` is a settings constant, i.e. the service is single-country per deployment today.

**Retrieval:**
- OpenSearch (`VDB_HOST/PORT` 9200) with **hybrid dense+sparse search**, `SEARCH_DENSE_WEIGHT = 0.7`
- Embeddings: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (48 supported languages)
- One index **per `{region_slug}_{language_slug}`** — tenant and language isolation at the index level
- `SEARCH_MAX_DOCUMENTS = 15`, `SEARCH_SCORE_THRESHOLD = 0.1`, `SEARCH_MAX_PAGES = 10`;
  RAG uses `RAG_MAX_PAGES = 3`, `RAG_CONTEXT_MAX_LENGTH = 60000`

**Chunking** ([`search/services/opensearch.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/search/services/opensearch.py)):
LangChain `HTMLHeaderTextSplitter` splitting on `h1`/`h2`. Each chunk document is:
```json
{ "chunk_text": …, "id": <cms page id>, "title": …,
  "parent_titles": "<breadcrumb of ancestor page titles>",
  "url": "https://<app domain><page path>", "md5sum": "<chunk hash>" }
```
The `md5sum` gives **differential re-indexing** — unchanged chunks are skipped. `parent_titles` injects the
breadcrumb into the chunk for context. Both are cheap, high-value tricks.

**Answer pipeline** ([`chatanswers/services/answer.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/chatanswers/services/answer.py),
[`chatanswers/static/prompts.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/chatanswers/static/prompts.py)):

1. Detect language; translate the user message into the RAG language (`RAG_SUPPORTED_LANGUAGES = ["en","de"]`,
   fallback `en`)
2. `CONTEXT_CHECK` — does the last message need conversation history? (if yes, use last `RAG_CONTEXT_LENGTH = 2`)
3. Three checks **in parallel** (`asyncio.gather`): `HUMAN_REQUEST_CHECK` (is the user asking for a human?),
   `SUMMARIZE_MESSAGE` (rewrite into a search query), `CHECK_QUESTION` (is this even answerable? — explicitly
   accepts *"indicates a psychological or medical emergency (e.g. thoughts of suicide)"*)
4. Hybrid retrieve → `CHECK_DOCUMENT` per document, a **deliberately strict** relevance filter (*"Generally
   assume that documents are not relevant… General relevance is not enough — it must contain specific and
   authoritative information"*)
5. `RAG` generation, constrained: *max three sentences; HTML not Markdown; answer in BCP-47 tag `{lang}`; if
   the answer isn't in the linked pages, say only that; you cannot make appointments*
6. `FACT_CHECK` — a second LLM pass validating every fact in the answer against the sources, replying
   `"valid, because…"` / `"not valid, because…"`
7. Translate the answer back to the user's language
8. Show links to all retrieved pages **below** the answer

**Human escalation:** per-region `human_counseling` flag (`with-humans` / `no-humans` in
`integreat-chat.ini`). If a human is requested and the region has counsellors, the conversation goes to a
**Zammad** ticket queue. Region fields `zammad_url`, `zammad_access_token`, `zammad_webhook_token`,
`zammad_privacy_policy` wire this up per tenant, and a webhook
(`POST /api/v3/webhook/zammad/`) triggers **automatic translation of the counsellor's reply** back into the
user's language via Celery. There is a QR code flow so an advisor can open the user's chat in person
(`chat.consultationQrCodeDescription`).

**Rollout gate:** `is_chat_enabled_for_user` requires `region.zammad_url && region.zammad_access_token &&
random() < 0.01 * region.chat_beta_tester_percentage`, with the coin flip persisted per `device_id` in
`ABTester`. So chat availability is a per-region percentage dial.

**Rate limiting:** `@rate_limit` — 100 requests / 10 minutes per client IP
(`API_RATE_LIMIT_WINDOW = 100`, `API_RATE_LIMIT_WINDOW_MINUTES = 10`). **It is applied only to the chat
endpoints.** Content endpoints are unlimited.

### 3.4 What this means for our differentiation

**Be honest internally: "we have an AI assistant, they don't" is dead.** They ship a grounded, multilingual,
fact-checked, human-escalating RAG assistant, self-hosted for data protection, in Munich, today, in 24
languages — and it is materially better engineered than most municipal chatbots.

What their chatbot **structurally cannot do**, because the substrate has no per-user state (§2):

- It cannot remember you between sessions. `UserChat` expires; there is no profile.
- It cannot know your visa type, your arrival date, whether you've done your Anmeldung, or that your residence
  permit expires in 40 days.
- It is explicitly forbidden from acting: *"If asked about appointments, clarify that you cannot facilitate
  them."*
- It answers **three sentences max** from **at most 3 pages** — it is a *search assistant*, by their own UI
  copy. It is not a case manager.
- Its grounding corpus is Integreat's own page tree only.

**So the differentiation moves from "AI vs. no AI" to "stateful pipeline vs. stateless Q&A."** Our pitch is
*"knows where you are in the process, tells you what's next, tracks the deadline, remembers what you've done"*
— not *"can answer questions in your language."* Assume any demo we give will be compared against Frag
Integreat side by side. Budget for that.

---

## 4. Technical architecture worth inheriting

### 4.1 The public REST API

**Base:** `https://cms.integreat-app.de` (verified as the production `cmsUrl` in the app build config).
All routes from [`integreat_cms/api/urls.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/api/urls.py).

| Endpoint | Notes |
|---|---|
| `GET /api/v3/regions/` | All tenants |
| `GET /api/v3/regions/{region_slug}/` | One tenant |
| `GET /api/v3/{region}/languages/` | Content languages for a region |
| `GET /api/v3/{region}/offers/` (`/extras/`) | Third-party offers (jobs, etc.) |
| `GET /api/v3/{region}/{lang}/pages/` | **Whole page tree, one request** |
| `GET /api/v3/{region}/{lang}/page/?id=` or `?url=` | Single page |
| `GET /api/v3/{region}/{lang}/children/?url=&depth=N` | Subtree |
| `GET /api/v3/{region}/{lang}/parents/?url=` | Breadcrumb ancestors |
| `GET /api/v3/{region}/{lang}/locations/` | POIs with addresses + opening hours |
| `GET /api/v3/{region}/{lang}/location-categories/` | POI taxonomy |
| `GET /api/v3/{region}/{lang}/events/` | Events with recurrence |
| `GET /api/v3/{region}/{lang}/news/`, `/news/{id}/`, `/fcm/` | News + sent push notifications |
| `GET /api/v3/{region}/{lang}/imprint/` (`/disclaimer/`) | Legal page |
| `GET /api/v3/{region}/{lang}/pdf/?url=` | PDF export (302 redirect) |
| `GET /api/v3/raw-content/{region}/{lang}/{path}/` | **"Raw content API endpoint for LLM agents"** |
| `GET /api/v3/social/{path}/` | OG/social-card header fragments |
| `GET /api/v3/{region}/{device_id}/is_chat_enabled/` | Chat gate |
| `GET|POST /api/v3/{region}/{lang}/chat/{device_id}/` | Chat |
| `POST /api/v3/{region}/{lang}/feedback/{…}` | Anonymous feedback |
| `POST /api/v3/{region}/{lang}/pushpage/` | **Write**, needs per-page `api_token` |
| `POST /api/v3/webhook/zammad/` | Zammad → CMS |

Every content route also exists under a legacy WordPress-shaped alias
`/{region}/{lang}/wp-json/extensions/v3/…` (Integreat began life as a WordPress plugin). Use the `/api/v3/`
form.

**Note the `raw-content` endpoint** — the module docstring literally says *"views of the raw content API
endpoint for LLM agents"*. They are actively courting machine consumption.

**Auth: none, for all read endpoints.** Verified two ways:

1. No auth decorator is applied to any content view — `pages`, `locations`, `events`, `regions`, `languages`,
   `imprint`, `children`, `parents`, `pdf` carry only `@matomo_tracking` and `@json_response`.
2. `integreat-chat`, their *own* production RAG backend, consumes the public API **anonymously** — every call
   in [`core/utils/integreat_cms.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/core/utils/integreat_cms.py)
   is a plain `requests.get(url, headers={"X-Integreat-Development": "true"})`. No key, no token.

A new `ApiToken` model (`user, name, prefix, token_hash, created_at, last_usage`) and an
`@api_token_required(permission)` decorator landed in the commit at HEAD (PR #4466), but **the decorator is not
yet applied to a single endpoint**. It is scaffolding for future *write*/admin APIs, not a lock on reads.

**Rate limits:** the `@rate_limit` decorator (100 req / 10 min / IP) is applied **only** to the two chat views.
Content endpoints are unlimited in code. Assume operational limits exist regardless and behave well.

**CORS:** `CORS_ORIGIN_ALLOW_ALL = True` in
[`core/settings.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/core/settings.py)
— browser-side fetches work cross-origin.

**Courtesy header:** `X-Integreat-Development: true` suppresses Matomo tracking of your calls. Their own
services set it. **We should always set it during development** — it is documented at the top of their API
docs and it keeps our crawling out of the municipality's analytics.

**Is Munich content publicly retrievable without a key? Yes** — architecturally certain, though I could not
execute the call from this session. The exact call is:

```
GET https://cms.integreat-app.de/api/v3/muenchen/en/pages/
Header: X-Integreat-Development: true
```

### 4.2 The content model, in their names

```
Region (tenant)
 ├─ LanguageTreeNode (tree)  ─ FK ─> Language
 ├─ Page (treebeard NS_Node)
 │   └─ PageTranslation  (per Language; versioned)
 ├─ POI ──> POITranslation      + Contact (opening_hours, appointment_url)
 ├─ Event ──> EventTranslation  + RecurrenceRule + ExternalCalendar
 ├─ PushNotification ──> PushNotificationTranslation
 ├─ ImprintPage ──> ImprintPageTranslation
 ├─ OfferTemplate (m2m)
 ├─ MediaFile / Directory
 ├─ Organization, User, Role, ApiToken
 └─ UserChat / ABTester / ChatMessage / Feedback*
```

Design principles worth naming:

- **`AbstractContentModel` + `AbstractContentTranslation`.** The *entity* (Page, POI, Event) is
  language-neutral and holds structure and relationships; the *translation* holds title/slug/content/status.
  One tree, N languages — the tree shape is identical in every language.
- **Translations are append-only versions.** `version: PositiveIntegerField`, `all_versions`, `slug_history`.
  Slug history is exposed in the API so old URLs keep resolving.
- **`minor_edit`** — a typo fix that must *not* invalidate downstream translations.
- **`machine_translated` / `automatic_translation` / `currently_in_translation`** — provenance flags on every
  translation row.
- **`mirrored_page`** — a page can *embed live content from a page in another region*, positioned before or
  after its own content (`mirrored_page_first`). This is how nationally-true content ("how German health
  insurance works") is authored once and reused across 100+ tenants while each municipality keeps its local
  paragraphs. **This is the single best idea in their data model.**
- **`fallback_translations_enabled`** (region) — show default-language content when a translation is missing,
  rather than a 404, plus per-language `message_content_not_available` copy.
- **Region feature flags as columns** — `events_enabled, locations_enabled, contacts_enabled,
  push_notifications_enabled, term_explanations_enabled, statistics_enabled, seo_enabled,
  short_urls_enabled, external_news_enabled, hix_enabled, integreat_chat_enabled, page_permissions_enabled`.
  Crude but extremely effective for municipal onboarding.

**Translation status vocabulary**
([`cms/constants/translation_status.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/constants/translation_status.py)):
`UP_TO_DATE, IN_TRANSLATION, OUTDATED, FALLBACK, MISSING, MACHINE_TRANSLATED`, each with a colour for the
"translation coverage" dashboard. Copy this enum verbatim.

### 4.3 Offline-first / caching

Covered in §1.7. The reusable pattern in three lines:

1. **Whole-tenant snapshot** as the unit of sync (not per-page) — one request, one file, atomic.
2. **Versioned cache directory constant** (`CONTENT_VERSION = 'v13'`) as the global invalidation lever.
3. **Cache-first with a once-per-day refresh, network errors demoted to a snackbar**, plus **no resource
   downloads on cellular**.

### 4.4 Content licence — **the answer is: unresolved, and it is not a software-licence question**

This is the most commercially important finding in §4, so I want to be precise about what I know and don't.

**What is definitively established (code, read directly):**

| Artefact | Licence | Source |
|---|---|---|
| `integreat-cms` (server) | **Apache-2.0** | `LICENSE`, `NOTICE.md`, `publiccode.yml` `legal.license: Apache-2.0` |
| `integreat-app` (clients) | **MIT** | `LICENSE.txt`, © 2020 Integreat – Tür an Tür – Digital Factory gGmbH |
| `integreat-chat` (RAG service) | **MIT** (file) / "Apache 2.0" (pyproject) — inconsistent | `LICENSE`, `pyproject.toml` |
| Integreat **logos** in `static/src/logos/` | **All rights reserved** — explicitly carved out | `NOTICE.md` |

**What is NOT established: the licence of the editorial content.** I searched both repos for `creative
commons`, `CC BY`, `CC-BY`, `Urheberrecht`, "copyright of the content" — **zero hits**. There is no
`LICENSE-CONTENT`, no `robots.txt` policy, no API terms-of-use document anywhere in the source.

**What we can infer, and it is not comforting:**

1. The software being Apache-2.0/MIT says **nothing** about the content. Different rights, different owners.
2. **The content is authored and owned by each municipality**, not by Digitalfabrik. Munich's Sozialreferat
   writes and maintains Munich's ~500 pages. **[secondary]** the vendor's own description: the municipality
   "fills the provided basic structure with its specific data" and thereafter "maintains and updates local
   content itself" ([integreat-app.de](https://integreat-app.de/unsere-loesung/)). So the licensor for Munich
   content is **the City of Munich**, and the counterparty for any reuse agreement is the City, not
   Digitalfabrik.
3. Under German law, absent an explicit grant, municipal web content is **© the municipality, all rights
   reserved** by default. Note also that *individual* short factual statements ("bring your passport") are
   generally not copyrightable — the protectable thing is the *selection, arrangement and expression*. Copying
   their tree structure and prose is infringement; extracting the underlying facts and re-expressing them is
   generally not.
4. Munich does publish some of its software under open-source terms (it maintains an Open Source portal and
   Integreat is listed there — **[secondary]**, page blocked), which is a *promising cultural signal* but is
   about code, not content.
5. Positive signals that they *want* machine consumption: an endpoint whose docstring is literally *"raw
   content API endpoint for **LLM agents**"*; a public, unauthenticated, CORS-open API; a documented
   development header; and a release note adding *"a note to the statistics page that access numbers are
   increasingly influenced by AI-powered search results"* (2026.7.1) — i.e. they know LLMs are reading them
   and are tracking it rather than blocking it.

**Recommendation — do not consume Munich page content into a KI Kompass corpus on the assumption it is free.**
Three tiers, in order of preference:

- **Tier 1 (safe, do this now):** link out and cite. Deep-link to `integreat.app/muenchen/{lang}/{path}` as the
  authoritative source at the end of each of our task steps. Zero licence exposure, and it is *good product* —
  it borrows their authority. Use the public API only for **URL discovery and freshness detection**
  (`last_updated`, `slug_history`), storing titles/paths/timestamps, not bodies.
- **Tier 2 (safe, cheap):** consume the **structured, factual, low-creativity** fields — POI addresses, geo
  coordinates, opening-hours JSON, appointment URLs, phone numbers, POI categories. These are facts, thinly
  arranged; reuse risk is materially lower than for prose. Still attribute.
- **Tier 3 (requires paper):** ingesting page `content` HTML into our RAG index or task-step bodies. **Get an
  explicit written grant first.** Ask the City of Munich's Sozialreferat (content owner) for a reuse permission
  or, better, ask them to publish Integreat Munich content under **CC BY 4.0** or **DL-DE/BY-2.0** (Datenlizenz
  Deutschland — the standard German public-sector open-data licence). Framed as an open-data ask to a city that
  already runs an open-source programme, this is a plausible "yes" and costs us nothing to ask. Cc
  `info@integreat-app.de` / `tech@tuerantuer.org` so the vendor is not blindsided.

**Owner + deadline:** this needs a named person and a written answer before any ingestion work starts. Treat it
as a gate on the roadmap, not a footnote.

### 4.5 Translation workflow

The best-executed part of the whole platform. Copy the workflow, not necessarily the vendors.

**Providers**, behind a clean abstraction
([`core/utils/machine_translation_provider.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/core/utils/machine_translation_provider.py)):
`MachineTranslationProvider` base class with `name, api_client, enabled, region_enabled_attr,
supported_source_languages, supported_target_languages, is_enabled(region, language)`. Concrete:
**DeepL** (`deepl_api/`) and **Google Translate** (`google_translate_api/`). **SUMM AI (Easy German) was
removed** (migration `0157_remove_summ_ai.py`).

**Provider selection is per region *and* per language**, via `LanguageTreeNode.preferred_mt_provider` and
`machine_translation_enabled`. `is_enabled()` refuses when: the language isn't in the region's tree, the node is
inactive, the node is the **root** (you don't machine-translate the source language), MT is off for that node,
the provider is globally off, the provider is off for the region, or the source language isn't supported.

**Budget as a first-class concept** — on `Region`:
```
mt_budget_booked, mt_budget_used, mt_renewal_month, mt_midyear_start_month,
machine_translate_pages, machine_translate_events,
machine_translate_pois, machine_translate_pushnotifications
```
Word budgets, an annual renewal month, mid-year pro-rating, and per-content-type policies.
**[secondary]** a cooperation contract includes **50,000 words/year of translation budget free**
([integreat-app.de/kosten-fuer-den-integreat-betrieb/](https://integreat-app.de/kosten-fuer-den-integreat-betrieb/)).
Even the chatbot debits it: `UserChat.total_words_generated` → `update_mt_budget(words_generated)`.

**Human review** is the CMS editorial workflow, not a separate system: `status` (draft/review/public),
`currently_in_translation`, `machine_translated`, `minor_edit`, plus full version history and a per-region
**translation coverage** dashboard coloured by the `translation_status` enum. Municipal editors and translators
work in the same tool.

**External translator handoff:** **XLIFF 1.2 and 2.0** import/export
([`integreat_cms/xliff/`](https://github.com/digitalfabrik/integreat-cms/tree/develop/integreat_cms/xliff)) —
professional translation agencies can be handed a standards-compliant file and the result re-imported.

**Efficiency detail worth stealing** (2026.4.0): *"Skip machine translation for fields that have not changed
since the last translation."* And several 2026.5.x/7.x fixes tightening when a translation is correctly marked
`OUTDATED` vs `UP_TO_DATE` — the hard part of this domain is invalidation, and they have iterated on it for
years. Learn from their bug list.

### 4.6 Multi-tenancy / multi-region — direct prior art for our multi-country plan

- **`Region` is the tenant.** URLs are `/{region_slug}/{language_slug}/…` everywhere — API, web, deep links,
  OpenSearch index names (`{region}_{language}`), FCM topics (`{region}_{language}`), PDF cache keys.
  One dimension, applied consistently. **Adopt this.**
- **`RegionMiddleware`** resolves `request.region` once per request; views never re-derive it.
- **Reserved slugs** guard the namespace: `RESERVED_REGION_SLUGS = [landing, regions, recommend, licenses,
  main-disclaimer, jpal, not-found, consent]` and `RESERVED_REGION_PAGE_PATTERNS = [imprint, news, events,
  locations, places, offers, search]`. Define these on day one — retrofitting is painful.
- **Region lifecycle as a state machine**: `ACTIVE, HIDDEN, ARCHIVED, IN_CLONING, CLONING_ERROR`
  ([`cms/constants/region_status.py`](https://github.com/digitalfabrik/integreat-cms/blob/develop/integreat_cms/cms/constants/region_status.py)).
  Cloning is a *first-class, potentially-failing async state*, not a script.
- **Tenant creation = clone a template region.** `RegionForm` takes a `duplicated_region` and runs
  `duplicate_language_tree`, `duplicate_pages`, `duplicate_imprint`, `duplicate_media`, with a
  `duplicate_pbo_behaviors` policy for page-based offers. This is how they onboard a municipality in days: copy
  the *Musterinhalte* (template content), then localise. **This is the operational heart of their 100+
  municipality business, and it is ~200 lines of form code.**
- **`aliases` (JSONField)** — smaller municipalities inside a region, each with its own lat/lon, so a village
  resident finds the district's instance. Nice touch for coverage without new tenants.
- **Geography per tenant**: `latitude/longitude`, a bounding box (`*_min`/`*_max`), `postal_code`,
  `administrative_division` + `administrative_division_included`, `common_id` (official municipality key),
  `custom_prefix`, and **`timezone`** per region — the country-expansion hooks are already there.
- **Per-tenant Matomo** (`matomo_id`, `matomo_token`): analytics data stays with the municipality.
- **White-labelling at the app layer**: `build-configs/` produces Integreat, **Malte** (Malteser Werke),
  Aschaffenburg and Obdach from one codebase — different app IDs, themes, fonts, imprints, CMS URLs, feature
  flags, and even override translation bundles. **This is how you sell the same product to a second country or
  a second sponsor without forking.**

---

## 5. Organisational model, and are they partner or blocker?

**Who they are.** Tür an Tür – Digitalfabrik **gGmbH** — a *gemeinnützige* (non-profit) GmbH, founded June 2016
by the Tür an Tür association together with the Chair of Information Systems at **TU München**
([tuerantuer.de/digitalfabrik/](https://tuerantuer.de/digitalfabrik/), **[secondary]**). Copyright holder on
the code since 2018; maintainer contact `sven.seeberg@tuerantuer.org`; tech contact `tech@tuerantuer.org`
(`publiccode.yml`, `NOTICE.md`). Winner, Google Impact Challenge Germany 2018 (declared in `publiccode.yml`).
They also build Lunes (vocabulary app) and other civic software.

**Funding and revenue.** A mixed model: philanthropic/grant funding (Google Impact Challenge; the IQ /
MigraNet programme — **[secondary]**) plus **recurring municipal cooperation contracts**, which is the durable
revenue line.

**How municipalities procure.** Not a licence purchase — a **cooperation contract (*Kooperationsvertrag*)**
under which the municipality contributes a share of total platform development and operating costs and receives
GDPR-compliant hosting, ongoing development, support hours, onboarding workshops and a translation budget.
Being a non-profit, they price **below market** and describe it as cost-sharing rather than a vendor margin
([integreat-app.de/kosten-fuer-den-integreat-betrieb/](https://integreat-app.de/kosten-fuer-den-integreat-betrieb/),
**[secondary]**).

**What a municipality pays.** **[secondary]** **€4,000–€15,000 gross per year**, tiered by population, plus
translation costs beyond the included allowance (**[secondary]** 50,000 words/year included). Munich, as
Germany's third-largest city, sits at or above the top of that band — call it **~€15k/year plus translation**,
but I want to be explicit: **I could not verify Munich's actual contract value.** It was not obtainable without
access to the blocked sites, and a *Ratsinformationssystem* (risi.muenchen.de) search would be the right next
step for a firm number.

Self-hosting is explicitly permitted and free — all components are open source and a municipality with IT
capacity can run its own instance without any contract. That is a real constraint on their pricing power and a
real signal about their values.

**Relationship to Munich — deep, political, and recently deepened.** Munich is:

- Named in `publiccode.yml` under `usedBy: [Germany - City of Munich, Germany - City of Dortmund]` — one of two
  reference customers **in the source code**.
- The **[secondary]** subject of a City Council decision that **declined to build a physical Welcome Center**
  and instead continued the *"Münchner Weg"* by further developing the Integreat app. Integreat *is* Munich's
  Digital Welcome Center by council decision — not a pilot, a policy.
- Host of Munich's **first Open Source Sabbatical**, which delivered the chatbot (**[secondary]**).
- Listed on Munich's own open-source software portal (**[secondary]**, page blocked).
- Marked celebrating an Integreat anniversary on the city's own news page in 2025 (**[secondary]**).

**Partner or blocker? Both, and the sequence matters.**

They are a **structural blocker on positioning**: we cannot win Munich by proposing to replace the Digital
Welcome Center. That is a council decision with political ownership, an incumbent non-profit with a
below-market price and a privacy halo, and — since November 2025 — an AI assistant of its own. A displacement
pitch loses.

They are a **plausible partner on substance**, because our product is genuinely complementary and they have
gone out of their way to be consumable: Apache/MIT code, an unauthenticated public API, an endpoint built *for
LLM agents*, published API docs, `publiccode.yml`, and a non-profit mission that is served — not threatened —
by more people successfully completing their Anmeldung. A stateful task pipeline sitting *on top of* their
content is additive to their mission and costs them nothing.

The risk to manage is **look-alike risk**: if we present as "Integreat but with AI", we get compared on their
terms and lose. If we present as "the layer Integreat deliberately doesn't build — personal progress, deadlines
and reminders — that *links back to* Integreat as the authoritative content source", we are a partner they have
no reason to fight.

Recommended posture, in order:
1. **Do not fork or clone their content.** §4.4.
2. **Approach as an integrator, early**, before we have anything to defend. `tech@tuerantuer.org` is a real,
   published address, and the CMS repo has a public issue tracker and a code of conduct — they behave like an
   open community.
3. **Ask for exactly one thing at first**: written clarity on content reuse terms (§4.4 Tier 3), ideally
   CC BY 4.0 or DL-DE/BY-2.0. It's a low-cost, high-signal request.
4. **Sell the city on the gap, not the overlap.** The council already decided the *information* problem is
   solved. Our story is completion rates and case-load reduction at the Bürgerbüro/IBZ — which is a different
   budget line and a different department's KPI.

---

## 6. "Inherit this" — prioritized, specific, with effort

Effort is engineer-weeks for one competent full-stack engineer on our existing Flask/SQLAlchemy stack.

### P0 — do these before the MVP hardens (schema decisions we cannot cheaply reverse)

**1. The entity/translation split.** Effort: **1–1.5 weeks.**
Split every content object into a language-neutral entity plus N translation rows, exactly as
`AbstractContentModel` / `AbstractContentTranslation` do. For us: `ActionStep` (order, dependencies,
conditions, authority, region) vs `ActionStepTranslation` (title, body, language, status, version,
`machine_translated`, `last_updated`). Retrofitting i18n after launch is the classic 3-month tax; this is the
single highest-leverage thing in this document. Steal the field names — they're battle-tested.

**2. Region/tenant as a URL-level dimension, applied everywhere.** Effort: **1 week.**
`/{region}/{language}/…` in every route; a `RegionMiddleware`-equivalent resolving `request.region` once;
tenant baked into cache keys, index names and notification topics. Add `RESERVED_SLUGS` on day one. This is
the prerequisite for multi-country, and it is far cheaper now than later.

**3. The translation status enum + `minor_edit`.** Effort: **3 days.**
`UP_TO_DATE / IN_TRANSLATION / OUTDATED / FALLBACK / MISSING / MACHINE_TRANSLATED` on every translation row,
plus a `minor_edit` boolean that suppresses downstream invalidation. Their 2026 bug list shows invalidation is
where this domain hurts; adopt their vocabulary and skip a year of learning.

**4. Decide the content-licence question — do not build on an assumption.** Effort: **0 engineering, 1 week of
someone's calendar.** Named owner, written answer, before any ingestion. §4.4. Ship Tier 1 (deep-link + cite)
immediately; it is free, it works, and it makes us look well-connected rather than derivative.

### P1 — high value, near-term

**5. `mirrored_page` — shared vs. local content.** Effort: **1 week.**
Let an `ActionStep` in Munich embed live content from a canonical national/EU step, positioned before or after
its local text. This is how they serve 100+ municipalities without 100× the editorial cost, and it is *exactly*
our multi-country problem: "how to register your address" is 80% federal and 20% local. Model it now while the
step table is small.

**6. Structured contact/location objects with their `opening_hours` JSON schema.** Effort: **1 week.**
Copy the schema verbatim (`allDay`, `closed`, `appointmentOnly`, `timeSlots[{start,end,timezone}]`, index 0 =
Monday) plus `appointment_url`, `barrier_free`, `temporarily_closed`, geo, category. Verbatim compatibility
means we can ingest their `/locations/` payload with an identity mapping the moment §4.4 is resolved — and it
is a better schema than we would design in an afternoon. **This is also our most defensible immediate
integration**: addresses and opening hours are facts (§4.4 Tier 2), and "the Bürgerbüro nearest you, open
Thursday, book here" attached to a task step is worth more than a paragraph.

**7. Content-addressed PDF export.** Effort: **4 days.**
Hash `(tenant, updated_at, [step_id, step_updated_at…])` → cache path → 302 redirect. Regenerate only on
change. For us the artefact is far more compelling than theirs: **"my personal relocation checklist, as a PDF,
in my language"** — printable, shareable with a caseworker, works with zero connectivity. Integreat can only
export a generic encyclopaedia; we can export *your* plan. Cheap feature, strong demo, real utility at a
Bürgerbüro counter.

**8. Client-side MiniSearch over the user's own pipeline.** Effort: **3 days.**
`fields: ['title','content']`, `boost: {title: 2}`, `fuzzy: 0.25`, `prefix: true`, `combineWith: 'AND'`, HTML
stripped and strings normalised before indexing. No search infrastructure, instant results, works offline. Take
their exact config — it is tuned for non-native speakers making typos in a second language.

**9. Set `X-Integreat-Development: true` on every call we make to them.** Effort: **10 minutes.**
Keeps our traffic out of Munich's Matomo. Basic courtesy that will matter in a partnership conversation.

### P2 — when we have real content volume

**10. MT provider abstraction + per-language routing + word budgets.** Effort: **1.5 weeks.**
A `MachineTranslationProvider` base class (DeepL first), a language *tree* rather than a flat list so each
target language declares its source, and `mt_budget_booked/used/renewal_month` on the tenant. The budget model
is what makes multilingual costs predictable to a municipal buyer — and municipal buyers need predictable.
Include their optimisation: skip re-translation of unchanged fields.

**11. Their RAG shape, for our assistant.** Effort: **2 weeks** (assuming a vector store already exists).
Specifically: (a) `HTMLHeaderTextSplitter` on `h1`/`h2` rather than fixed-size chunks; (b) **prepend the
breadcrumb** (`parent_titles`) into each chunk; (c) **md5 per chunk** for differential re-indexing; (d) a
**strict** per-document relevance gate before generation (their `CHECK_DOCUMENT` prompt is a good starting
text); (e) a **fact-check pass** validating the answer against sources; (f) hard constraints in the generation
prompt — answer only from sources, say so when the answer isn't there, answer in the user's BCP-47 tag.
Their prompts in [`chatanswers/static/prompts.py`](https://github.com/digitalfabrik/integreat-chat/blob/main/integreat_chat/chatanswers/static/prompts.py)
are MIT-licensed and directly readable. **Our differentiator is what we add to the context that they cannot:
the user's profile and pipeline state** — visa type, arrival date, completed steps, upcoming deadlines.

**12. Offline: whole-tenant snapshot, versioned cache dir, day-granularity refresh, no cellular downloads.**
Effort: **1.5 weeks** (native) / **1 week** (PWA + service worker).
Note they *don't* have a web service worker — if we ship offline on the **web**, that is a genuine capability
Integreat lacks on the surface most users touch first. For us the snapshot must include **user pipeline
state**, which introduces write-conflict handling they never had to solve; keep it simple (last-write-wins per
step, server timestamp authoritative).

**13. Tenant creation by cloning a template tenant, as an async state machine.** Effort: **1 week.**
`ACTIVE / HIDDEN / ARCHIVED / IN_CLONING / CLONING_ERROR` + `duplicate_*` routines over the pipeline template,
language tree and media. This is the operational unlock for city #2 and country #2 — days, not weeks, per
launch — and it is remarkably little code.

**14. Region feature flags as columns.** Effort: **2 days.**
`events_enabled`-style booleans per tenant. Unglamorous; it is what lets a city say yes to a narrow pilot.

### P3 — deliberately do NOT inherit

- **Their statelessness.** It is our entire reason to exist.
- **The WordPress-legacy URL aliases.** Dead weight; we have no legacy.
- **`hash: null` and other permanently-null API fields.** Don't ship placeholders.
- **HIX/Textlab readability scoring** — excellent idea, proprietary vendor. Revisit later with an open metric;
  not MVP.
- **Zammad.** A full ticketing system for human handover is a large operational commitment (staffed
  counsellors). Design the *escalation seam* now (a "talk to a human" intent and a handoff payload), implement
  the queue only when a partner brings the humans.

---

## 7. Summary judgement

Integreat is a **very well-built stateless multilingual encyclopaedia with a strong translation supply chain, a
mature multi-tenant model, and — since November 2025 — a competent self-hosted RAG assistant on top.** It has
no user accounts, no saved progress, no checklists, no deadlines, no reminders, no personalization, and no data
model that could support them without a schema change. That gap is real, it is deliberate (privacy is their
brand), and it is exactly the KI Kompass thesis.

Two things must change in how we talk about ourselves:

1. **"We have AI, they don't" is no longer true** and repeating it will cost us credibility with anyone in
   Munich who has seen Frag Integreat. The line is **stateless Q&A vs. stateful pipeline**: they answer *"what
   is true about Munich?"*; we answer *"where am I, what's next, and when is it due?"*
2. **Content reuse is an unresolved legal question owned by the City of Munich, not by Digitalfabrik**, and it
   gates any ingestion work. Link-and-cite today; get paper before Tier 3.

And one thing should not change: the technical plan gets meaningfully better if we spend the next two weeks
inheriting their entity/translation split, their tenant dimension, their translation-status vocabulary, their
`opening_hours` schema and their `mirrored_page` idea — before our schema sets.

---

## Appendix — sources

**Primary (source code, read directly at the commits in §0):**
- https://github.com/digitalfabrik/integreat-cms — `develop` @ `04df80c`
- https://github.com/digitalfabrik/integreat-app — `main` @ `bcd5fa4`
- https://github.com/digitalfabrik/integreat-chat — `main` @ `8ead152`

Specific files cited: `integreat_cms/api/urls.py`, `api/decorators.py`, `api/v3/{pages,pdf_export,raw_content,chat/user_chat}.py`,
`cms/models/{abstract_content_model,abstract_content_translation,abstract_tree_node}.py`,
`cms/models/pages/{page,page_translation}.py`, `cms/models/pois/poi.py`, `cms/models/contact/contact.py`,
`cms/models/regions/region.py`, `cms/models/languages/{language,language_tree_node}.py`,
`cms/models/chat/user_chat.py`, `cms/models/users/api_token.py`, `cms/constants/{translation_status,region_status}.py`,
`cms/utils/{pdf_utils,shortcodes/}`, `cms/forms/regions/region_form.py`, `core/settings.py`,
`core/utils/machine_translation_provider.py`, `textlab_api/textlab_api_client.py`, `xliff/`, `docs/src/api-docs.rst`,
`publiccode.yml`, `NOTICE.md`, `LICENSE`;
`web/src/index.tsx`, `web/src/routes/`, `web/src/components/ChatContainer.tsx`, `native/src/routes/`,
`native/src/utils/{AppSettings,DatabaseConnector,ResourceURLFinder,loadResourceCache,PushNotificationsManager}.ts`,
`native/src/constants/database.ts`, `native/src/hooks/useLoadWithCache.ts`,
`shared/src/hooks/useSearch.ts`, `shared/src/constants/index.ts`, `shared/src/api/endpoints/`,
`build-configs/src/integreat/index.ts`, `translations/src/translations.json`,
`e2e-tests/src/web/test/specs/navigateToCategories.e2e.ts`, `release-notes/2026*`;
`integreat_chat/core/{settings.py,static/region_language_map.py,utils/integreat_cms.py}`,
`integreat_chat/chatanswers/{services/answer.py,static/prompts.py}`,
`integreat_chat/search/services/opensearch.py`, `integreat-chat.ini`, `README.md`.

**Secondary (via web search; the pages themselves were egress-blocked and could not be fetched):**
- https://ru.muenchen.de/2025/219/Wegweiser-Integreat-jetzt-mit-Chatbot-Funktion-in-24-Sprachen-121388 — Munich chatbot launch, 24 languages, 17 Nov 2025
- https://integreat-app.de/kosten-fuer-den-integreat-betrieb/ — €4,000–15,000/yr tiered; 50,000 words translation included
- https://integreat-app.de/unsere-loesung/ — municipality owns/maintains its content
- https://integreat-app.de/integreat-muenchen-als-digitaler-wegweiser-fuer-neuzugewanderte/ — Munich: 500+ pages, 10 categories, 24 languages
- https://integreat-app.de/en/pilot-phase-the-integreat-chatbot/ — chatbot pilot
- https://integreat-app.de/dialogforum2025/ — rollout to all municipalities in 2026
- https://integreat-app.de/datenschutz/ — privacy posture, German servers, no third-party sharing
- https://tuerantuer.de/digitalfabrik/ — org history, TUM co-founding
- https://stadt.muenchen.de/infos/integreat.html , https://stadt.muenchen.de/news/integreat-jubilaeum-2025.html — Munich's own framing
- https://opensource.muenchen.de/software/integreat.html — Munich open-source portal listing (**blocked, listing seen in search results only**)
- https://www.kommune21.de/k21-meldungen/integreat-erweitert/ — Munich expansion coverage

**Explicitly NOT verified:** live Munich page rendering and its exact category labels; a live API response;
Munich's actual contract value; the definitive content licence.
