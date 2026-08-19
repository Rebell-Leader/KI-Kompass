# Strategy Assessment — pivot, features, and what to inherit

**Question asked:** should KI Kompass pivot to countries popular with skilled, well-paid IT workers
(Serbia, Kazakhstan, Armenia, Georgia, UAE, Vietnam, Thailand)? Is there a niche, real demand, and
an absence of existing solutions? What should we build fastest? What should we take from Integreat?

**Evidence base:** four parallel research passes, full reports in `docs/research/`.
**A caveat that applies to every number below:** all four passes ran behind an allow-listed egress
proxy, so figures come from search-index extracts rather than fetched primary sources. Directionally
these are consistent across independent sources and I'd act on the direction — but re-verify any
number before it goes in front of an investor or an official. That re-verification is the first
task in the Manus brief (§6).

---

## 1. The answer

**No — not geographically.** Every one of the seven candidates fails a decisive gate, and each fails
a *different* one, which is itself the finding: there is no country on this list where the current
product works better than it does in Munich.

**But there is a pivot indicated, and it is on the payer, not the place.** The single most
consistent result across all three market passes is that **nobody, anywhere, has made
individual-paid relocation software work.** That is not a Munich problem you can escape by moving.

---

## 2. What the research actually found

### 2.1 The CIS/Balkans wave is over

The decisive number: **Georgia in 2025 — 20,139 Russians immigrated, 19,226 emigrated. Net +913**
on ~39,000 gross movements. The stock is flat; the flow is pure churn. Kazakhstan's temporary-residence
issuance to Russians **halved** from its peak (138,259 → 69,894, 2022→2025), with permanent residence
falling three years running.

Armenia is worth singling out because it shows how bad the public numbers are: the press repeats
"50,000 Russian programmers", while official data shows **5,924 foreign IT employees in total**,
with sector employment down 5.4% and taxpayers down 12.4%. Do not enter Armenia.

**Serbia is the genuine exception** — residence-permit applications rose every year
(20,270 → 24,704 → 28,223), ~48,000 Russians held valid residence in Jan 2025, and survey work shows
the cohort shifting from "transit" to "anchoring". But Serbia's incumbent is **the state**:
`welcometoserbia.gov.rs` already delivers an electronic-only, 15-day, single-permit pipeline for free.

Two cross-cutting killers for the whole region: **bureaucratic pain is rising fast** (Georgia's
1 Mar 2026 labour reform newly requires a right-to-work for self-employed 1%-tax freelancers with a
hard 1 Jan 2027 deadline; Armenia replaces its Law on Foreigners on 1 Nov 2026 *with an annual quota* —
a statutory cap on your own market) — and **the payment rail is broken**. Stripe doesn't serve
Georgia, Mir/UnionPay are failing abroad, and the EC's 3 Dec 2025 high-risk AML listing of Russia
hits your customers, your value proposition (banking is pain #1) and your ability to collect money,
simultaneously.

### 2.2 UAE has the money but not the job

The demand is unarguable: GDRFA Dubai issued **1.05M new residency permits and 66,000 Golden Visas
in H1 2026 alone**; ~250k new UAE companies in 2025; people routinely pay AED 5,000–25,000 per setup
plus AED 1,500–5,000/month PRO retainers. It is the only market on the list with proven, large-scale,
individual-paid demand.

Two findings kill a straight port:
- **The state already won the form-filling layer.** GDRFA reports 100% digital, a four-minute average
  transaction, 11M UAE Pass users. A checklist app cannot beat that.
- **The individual usually isn't the actor.** Employment visas are employer-sponsored by law, Dubai
  residence filings run through authorised AMER centres, and in July 2025 the ICP publicly stated
  that **no commercial or consultancy entity is a recognised authorised intermediary.**

And it is the most crowded market of the seven: hundreds of setup consultancies, plus **Deel now
holds an in-house UAE immigration licence and a UAE government partnership.**

### 2.3 Thailand is the best mechanical fit and the worst business

This is the interesting one. TM30-within-24h plus TM47-every-90-days (22-day window, THB 2,000 fine),
plus extensions, re-entry permits and 180-day tax-residency tracking, is **literally a stateful,
personalised, deadline-driven pipeline** — the machine already built. The most common online-filing
failure is a TM30/TM47 *address mismatch*: a state-consistency bug that software fixes and a PDF
checklist cannot. Nobody is shipping compliance software here; the incumbent is a web forum.

Against that: **7,000 LTR approvals in three years** and 35k DTV applications in year one — two orders
of magnitude smaller than UAE. **~6 material rule changes in 13 months.** The recurring layer is
currently priced at zero. And Foreign Business Act penalties reach THB 1M plus prison, with documented
2025–26 raids on visa agencies — so you could never incorporate or file there.

### 2.4 Vietnam: skip

~135–162k foreign workers *in total* — smaller than Dubai's monthly residency issuance. No digital
nomad visa and none coming. The core use case sits in a legal grey zone. The employer owns the
process, so a self-serve pipeline has no job to do. Sources are Vietnamese-first with authority
devolved to 30+ provincial committees.

### 2.5 The category consolidated in 2025

This is the finding that reframes everything. **Localyze** (YC, $47.3M raised, $35M Series B led by
General Catalyst) was **acquired by Boundless on 1 Oct 2025 — six days after Boundless laid off
staff.** **SimpleCitizen**, the best-known consumer DIY filing product, is now "a Fragomen company."
Envoy is a PE roll-up. That is not a category compounding; that is a category being absorbed.

Four structural reasons the individual-paid gap is empty:

1. **Nobody has found a way to charge the migrant.** Consumer relocation monetises via regulated
   financial products (Expatrio: €119 + €9/mo riding an €11,904 blocked account), lead-gen, events
   (InterNations, $21M), or human hours — never software subscriptions.
2. **The user churns by construction.** Relocation is an event, not a habit.
3. **Content maintenance doesn't amortise.** Handbook Germany spent **~€9.94M over 2023–2025** for
   160 topic pages in 9 languages for *one country* — and that grant lapsed in Dec 2025. This is the
   number that should end any multi-country ambition for a small team.
4. **Governments are eating the valuable slice** — Germany's Auslandsportal, Portugal's AIMA renewal
   portal, Ukraine's Diia. Exactly as Integreat, `welcometoserbia.gov.rs` and UAE Pass do in their
   markets.

Two near-misses worth knowing about: **Jobbatical** ships almost exactly the intended feature set
("residence permit renewal tracking, visa expiry alerts, document storage, proactive deadline
alerts") — but sells to the HR manager. And **SettleIn** is already live on iOS with an AI immigration
coach, personalised checklists and a document vault across 31+ countries, sold as a **one-time
purchase with explicitly no subscription** — which tells you what its founders concluded about
consumer willingness to pay.

---

## 3. What I'd actually do

### 3.1 Don't add a country. Add a payer.

A second country doubles a content-maintenance burden that isn't funded for the first one, in a
language the team may not read, against a state portal that is free. Every geographic candidate
either has no market (Armenia, Vietnam), a collapsed market (Georgia, Kazakhstan), a free state
incumbent (Serbia), a licensing wall plus Deel (UAE), or a market too small to fund the treadmill
(Thailand).

The **payer** pivot is B2B2C: sell to whoever already pays for this outcome — employers relocating
engineers, universities, research institutes (Munich has TUM, LMU, Max Planck, Fraunhofer — this is
a genuinely underserved segment with budget and a compliance motive), relocation agencies who want a
client-facing layer, or the city itself. The end user still gets the product free; someone with a
budget line pays for it.

This also resolves the licensing problem that appears in every jurisdiction — Germany's RDG (German
commentary is explicit that a legal chatbot giving preliminary assessment, not operated by a lawyer,
is hard to reconcile with the Rechtsdienstleistungsgesetz, which explicitly covers
*Migrationsberatung*), the UAE's ICP statement, Thailand's FBA. **A tool sold to an employer is
software. The same tool sold to a migrant looks like advice.** Note also that every surviving
AI-native immigration company — Alma, Casium, SimpleCitizen — independently attached itself to a
licensed lawyer.

### 3.2 Defend the one asset that is actually defensible

Named independently by the landscape research: the **cross-agency dependency graph.** Anmeldung
unlocks the tax ID which unlocks salary payment; Kita registration windows open relative to arrival;
health insurance must precede the residence permit appointment. **No state portal can build this,
because it crosses ministries** — and that is structural, not a matter of them not having got round
to it.

KI Kompass already has this in embryo: `prerequisites` and `timeline_offset` on every step. It is
also the thing the current code models *worst* — prerequisites match on English title strings, and
the deadline engine renders "Due in −597 days". Phase 0.4 and Phase 1.3 of the technical plan are
therefore not hygiene work; they are the core asset.

**Depth, not breadth.** The dependency graph compounds with depth in one jurisdiction and is
destroyed by breadth across many.

### 3.3 The one geographic experiment worth running — cheaply

If the team wants a consumer product regardless, **Thailand is the only candidate worth a
time-boxed validation**, because TM30/TM47 is the only recurring statutory deadline burden found
anywhere that maps 1:1 onto the engine that already exists. Recurring beats one-shot, and recurring
is the answer to the churn problem in §2.5(2).

But **validate willingness to pay before building anything.** Put a landing page and a €40–80/year
price in front of DTV/LTR holders and count cards, not signups. If that fails, the geographic
question is closed and the answer is B2B2C in Munich. Budget: two weeks and no engineering.

---

## 4. Feature verdicts

### 4.1 Telegram bot — **build, but as a channel, not as the interface**

The precedent is strong: Ukraine's Diia runs government services through a Telegram bot; the
Russian-speaking relocation world lives on Telegram at 27k–200k-member scale; and in Germany
specifically, **Termin-notification bots are the most-loved relocation tool there is, and they are
Telegram-native.** That last point is the wedge — notify-only, never auto-book.

The codebase makes this cheaper than it looks. Two things I verified:
- **The service layer is already ~95% headless.** Only `services/tasks.py` touches Flask/flask_login,
  and only in `current_task_owner_id()` (3 lines). Everything else runs from a separate process.
- **The reminder pipeline is already channel-shaped.** `services/reminders.py` couples to email in
  one import and two call sites. A `Notifier` protocol with `EmailNotifier`/`TelegramNotifier` plus
  `User.telegram_chat_id` is a small, contained change.

So split it:
- **Phase A — outbound notifier (days).** Send the existing deadline digest to Telegram. Reuses
  `NotificationService.get_user_notifications` unchanged. Highest value, lowest cost.
- **Phase B — inbound conversational surface (weeks).** Onboarding, task completion, chat via bot.
  Needs the `current_task_owner_id` refactor and a fourth auth backend (`auth/telegram.py`) — the
  pattern is established, so this is tractable. **If it's built, use Telegram Mini Apps** so it
  reuses the web UI rather than reimplementing it; reimplementing is exactly the trap that produced
  two chat implementations (audit §1.2).

**Hard constraints:** no document uploads over the bot — chats aren't E2E-encrypted, Telegram offers
no DPA and hasn't disclosed sub-processors, and residence documents are Art. 9 data. No Telegram
Stars payments (~32% effective fee on mobile plus a 21-day hold). 20 MB download cap, 30 msg/s
broadcast, no native scheduling. Auth is solved but unforgiving: validate `initData` with
HMAC-SHA256 under the `WebAppData` key **and** check `auth_date`, or anyone can impersonate anyone.

### 4.2 Document knowledge graph — **don't build it. Build expiry tracking instead.**

On the graph: with 10–40 documents per user and 1–2 hop queries, Postgres with typed edges is
sufficient. Neo4j would be a second datastore bought for traversal performance you will never need.
More importantly, the graph's value depends on server-side content extraction — which is precisely
the thing you shouldn't do.

On storage, the recommendation is stronger than "encrypt it": **don't store the scan at all.**
Extract type, country and expiry date on-device; store the fields; discard the image. You get every
deadline feature and never hold a passport. If images must be stored, client-side encryption is the
only defensible design — and it costs you server-side OCR, search and support visibility.

The codebase confirms this is a from-scratch build: **no upload surface exists anywhere** (no
`request.files`, no object storage, no MIME handling) and **no crypto helpers exist at all**.
`ActionStep.required_documents` is a JSON list of free-text English strings, so it can't key
documents to requirements until Phase 1.3 makes it typed.

**Expiry tracking is the best value-per-euro feature in the whole research set.** One new table; it
reuses the deadline machinery, notification service and reminder digest that already exist; it costs
days; a date is not special-category data; it's already a standalone app category (Lawfully's 2.5M
users are fundamentally a notification business); Jobbatical sells it to enterprises — **and it is
the only feature with a reason to exist after month 12**, which attacks the churn problem in
§2.5(2) directly. It has no moat. Its job is retention, not defensibility.

**Dependency:** this rests entirely on the deadline engine that currently renders "−597 days". Fix
Phase 0.4 first, or you are building a retention feature on the defect that loses users.

---

## 5. What to inherit from Integreat

*(Teardown still running — this section is completed in the follow-up commit.)*

---

## 6. What still needs external research

See `docs/RESEARCH_BRIEF_MANUS.md` §R7–R10, added alongside this document. In priority order:

- **Re-verification of every figure in `docs/research/`** against issuing authorities. All four
  passes were proxy-blocked and worked from search extracts. Nothing here should reach an investor
  or an official until it has been checked at source.
- **The Telegram layer in CIS/Balkans markets** — flagged as the single largest evidence gap in the
  regional research. Channel and bot ecosystems could not be surveyed from the sandbox, and in these
  markets Telegram *is* the competitive landscape.
- **Germany's Auslandsportal / digital.diplo.de** — sources conflict on the claimed nationwide
  February 2026 rollout of status tracking, appointment booking and online renewals. If it is real
  and nationwide, it removes a meaningful slice of the value proposition and must be known.
- **Willingness-to-pay validation** — primary research, not desk research: Munich B2B2C buyers
  (employers, universities, institutes) and, if §3.3 is pursued, Thai DTV/LTR holders.
