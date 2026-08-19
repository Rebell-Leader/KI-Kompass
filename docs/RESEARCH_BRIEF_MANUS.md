# External Research Brief — for the Manus web agent

**Requester:** KI Kompass team · **Date:** 2026-08-19
**Companion document:** `docs/MVP_GAP_ANALYSIS.md` (findings this brief is meant to close)

## Why this brief exists

The gap analysis was produced in a sandbox whose network egress to `muenchen.de`, `bamf.de`,
`mvg.de` and similar is blocked. Three classes of question could therefore not be answered
first-hand:

- **Is our content true and current?** (15 curated action steps, their URLs, addresses, fees,
  deadlines, required documents)
- **What does Munich already run, and who owns it?** (Integreat, Welcome Center, KVR digital services)
- **How would the city actually buy or fund this?** (procurement route, funding programmes, contacts)

Everything below is scoped so a web agent can execute it without further clarification, and so the
output lands in formats we can ingest directly.

## Ground rules for all tasks

1. **Primary sources only for facts.** A fact is acceptable only if it appears on the responsible
   authority's own domain (`stadt.muenchen.de`, `muenchen.de`, `bamf.de`, `auswaertiges-amt.de`,
   `finanzamt.bayern.de`, `mvg.de`, `mvv-muenchen.de`, `swm.de`, `gesetze-im-internet.de`,
   `bayern.de`, `europa.eu`). Blogs, relocation agencies and Reddit may be used **only** to locate a
   primary source, never as the source itself.
2. **Record retrieval metadata for every fact:** exact URL, page title, HTTP status,
   date-of-retrieval, and the verbatim quoted sentence (German original) that supports it.
3. **Never infer.** If a page does not state a fee or a deadline, record `NOT_STATED` — do not
   estimate, and do not carry a number over from another city.
4. **German first, English second.** Where a page has an English version, capture both URLs; note
   when the English version is stale relative to the German one (this is common and is itself a finding).
5. **Flag contradictions** between sources rather than picking a winner.
6. Save a **PDF or MHTML snapshot** of every page a fact comes from, named by its artifact id.

---

## R1 — Verify and repair the 15 curated action steps  *(highest priority)*

**Problem.** `data/action_steps.py` cites URLs under the retired `www.muenchen.de/rathaus/home_en/…`
scheme, an Ausländerbehörde postcode that appears to be wrong (`80466` vs `80337`), and no fees,
processing times or legal citations at all.

**Steps to verify** (titles exactly as they appear in our data):

| # | Step title | Responsible body |
|---|---|---|
| 1 | Research Visa Requirements | Auswärtiges Amt |
| 2 | Apply for Visa | German mission abroad |
| 3 | Find Temporary Accommodation | — (informational) |
| 4 | Arrange Health Insurance | GKV / private insurers |
| 5 | Address Registration (Anmeldung) | KVR Bürgerbüro |
| 6 | Open a Bank Account | — (informational) |
| 7 | Get a German SIM Card | — (informational) |
| 8 | Apply for Residence Permit | KVR Ausländerbehörde |
| 9 | Register with Tax Office | Finanzamt München / BZSt |
| 10 | Find Permanent Housing | — (informational) |
| 11 | Register Children in School/Daycare | RBS München |
| 12 | Register for German Language Course | MVHS |
| 13 | Get Public Transportation Pass | MVG / MVV |
| 14 | Register for Integration Course | BAMF |
| 15 | Set Up Utilities and Internet | SWM + providers |

**For each step, collect:**

- `canonical_url_de` and `canonical_url_en` — the *current* official page (follow all redirects;
  record the final URL and status)
- `old_url_status` — status code our current URL returns, and where it redirects
- `official_address` — street, postcode, city, exactly as the authority writes it
- `booking_url` — official Terminvereinbarung link, if the step needs an appointment
- `legal_basis` — statute and section (e.g. `§17 BMG`, `§5 SGB V`, `§18b AufenthG`), with a
  `gesetze-im-internet.de` link
- `statutory_deadline_days` — the legally binding deadline, or `NOT_STATED`
- `fee_eur` — official fee, or `NOT_STATED`
- `processing_time` — as stated officially, or `NOT_STATED`
- `required_documents` — verbatim list from the official page (German), plus English if published
- `opening_hours` and `appointment_required` (true/false/`NOT_STATED`)

**Two specific questions to settle explicitly** — these are open defects in our product:

- **R1-a (Anmeldung from temporary accommodation).** Our pipeline tells users to register on day 7
  with a Wohnungsgeberbestätigung, having only booked a hotel. Under §29 BMG, hotel guests without a
  German residence appear to become registration-liable only after three months, and hotels do not
  normally issue a Wohnungsgeberbestätigung. **Determine what the KVR itself instructs a newcomer in
  temporary accommodation to do**, quoting the official page. If the correct answer is "you cannot
  register until you have a Wohnung", say so plainly — we need to redesign the step chain.
- **R1-b (Ausländerbehörde identity and address).** Confirm the current name (is it now
  *Servicestelle für Zuwanderung und Einbürgerung*?), the correct street address and postcode, the
  appointment portal URL, and whether different residence-permit types use different portals.

**Artifacts**
- `A1_action_steps_verified.csv` — one row per step, columns exactly as the field list above plus
  `retrieved_at`, `source_quote_de`. **Column names must match that list verbatim** so it can be
  loaded straight into `data/action_steps.py`.
- `A2_url_status_report.csv` — `old_url, http_status, final_url, verdict(OK|REDIRECT|DEAD)` for all
  15 current URLs plus the 2 booking URLs.
- `A3_page_snapshots/` — PDF or MHTML per source page, named `<step_number>_<body>_<lang>.pdf`.
- `A4_open_questions.md` — anything contradictory or unresolved, especially R1-a.

---

## R2 — Coverage gaps: what steps are we missing?

**Question.** Our 15 steps cover a generic non-EU professional. What does an official Munich
checklist actually contain, and for which groups do we have nothing?

**Collect, from official sources:**
- The city's own newcomer checklists (Welcome Center, KVR, `muenchen.de/int`)
- BAMF's *Willkommen in Deutschland* material and integration-course rules
- Group-specific paths we currently do not model at all:
  **EU citizens** (Freizügigkeit — no residence permit, but what *is* required?),
  **students**, **researchers** (§18d, Hosting Agreement),
  **Ukrainian beneficiaries (§24 AufenthG)**, **asylum seekers**,
  **family reunification**, **freelancers/self-employed (§21)**, **job seekers (§20)**
- Steps our data omits that appear on official checklists — candidates to check for:
  Rundfunkbeitrag, Steuer-ID vs. Steuernummer, Lohnsteuerklasse/tax-class election,
  Kindergeld/Elterngeld, Kita-Anmeldung and the München *kita-finder*,
  driving-licence conversion (Führerschein-Umschreibung), Wohnberechtigungsschein,
  Schufa, Haftpflichtversicherung, GEZ, and Einbürgerung timelines.

**Artifacts**
- `A5_step_coverage_matrix.csv` — `step_name, applies_to_group, mandatory(yes/no/conditional),
  legal_basis, official_url, currently_in_KI_Kompass(yes/no)`
- `A6_persona_journeys.md` — for six personas (EU citizen, non-EU Blue Card employee,
  international student, researcher on Hosting Agreement, Ukrainian §24 beneficiary,
  family reunification spouse): the ordered official step list with deadlines, ≤1 page each.

---

## R3 — Competitive and institutional landscape (Munich)

**Question.** What does the city already run, who owns it, and where is the genuine white space?

**Must cover:**
- **Integreat / integreat.app/muenchen** — content scope, languages, offline behaviour, who
  maintains the Munich instance, contract type (SaaS since ~Feb 2020), the Munich Innovation Award
  2024 citation, and — critically — **whether it offers any per-user state**: accounts, checklists,
  progress tracking, deadline reminders. Capture screenshots.
- **Integreat's public API** (`digitalfabrik.github.io/integreat-cms/api-docs.html`): endpoints,
  auth requirements, licence, rate limits, whether Munich's region content is publicly retrievable,
  and the content licence for reuse. **This determines whether we can integrate rather than compete.**
- **Welcome Center München** — services, staffing, physical vs digital, budget line if public.
- **KVR digital services** — what is already online (appointment booking, digital Anmeldung,
  the Bayern/BayernID stack), and whether digital Anmeldung is live in Munich.
- **Other players**: Make it in Munich, Make it in Germany (BMWK), Handbook Germany, Expatrio,
  Localyze, Jobbatical, Sirelo, city-partnered relocation services.
- **Comparable municipal projects** in other German cities that reached procurement.

**Artifacts**
- `A7_competitive_landscape.md` — one section per player: what it does, who funds it, languages,
  whether it has per-user state, and an explicit line **"what KI Kompass would add over this"**.
- `A8_integreat_api_assessment.md` — can we consume Munich content programmatically? Endpoints,
  licence, example response, and a go/no-go recommendation.
- `A9_screenshots/` — Integreat Munich (home, a content page, language switcher), Welcome Center,
  KVR appointment booking.

---

## R4 — Procurement, funding and the route in

**Question.** If the city wanted this, what is the actual mechanism — and who do we talk to first?

**Collect:**
- Munich IT procurement: `vergabe.muenchen.de`, it@M's role, thresholds for direct award
  (Direktauftrag) vs. tender, and any innovation-partnership or civic-tech route.
- The **2026–2032 coalition agreement** clauses on open source and "Public Money? Public Code!" —
  quote the operative text, with source.
- What the open-source default implies for a supplier: licence expectations, publication to
  `gitlab.opencode.de` / `opensource.muenchen.de`, and any code-handover requirement.
- Funding programmes plausibly applicable: EU AMIF, Bayern *Digitalbonus* / *Gemeinsam.Digital*,
  BMI/BAMF integration-innovation funding, Munich's own innovation prizes and civic-tech grants —
  with eligibility, deadlines and typical grant size.
- **Named entry points** (role, department, public contact — public information only):
  Sozialreferat / Stelle für interkulturelle Arbeit, KVR, IT-Referat / it@M, Referat für
  Arbeit und Wirtschaft, the city's OSPO, and the Welcome Center lead.

**Artifacts**
- `A10_procurement_routes.md` — each route: what it is, threshold, timeline, what we'd need to submit.
- `A11_funding_opportunities.csv` — `programme, funder, eligibility, grant_size, deadline, url, fit(high/med/low)`
- `A12_stakeholder_map.md` — department, role, remit, public contact, why they'd care, cold-open angle.

---

## R5 — Compliance reference pack

**Question.** What exactly must we build to be deployable by a German public body?

**Collect (documents, not opinions — we will take these to counsel):**
- **GDPR/BDSG**: requirements for Impressum (§5 DDG), Datenschutzerklärung content, the
  Verzeichnis von Verarbeitungstätigkeiten template used by Bavarian public bodies, and the
  Bayerisches Landesamt für Datenschutzaufsicht's guidance on AI/LLM processing.
- **EU AI Act**: the authoritative text of **Annex III(7)** (migration/asylum/border management) and
  **Art. 50** (transparency), the current applicability dates, and any Commission or AI Act Service
  Desk guidance on whether an *informational assistant for migrants deployed by a municipality*
  falls in high-risk scope. Also Art. 27 FRIA requirements for public-authority deployers.
  **Report what the sources say, including any ambiguity — do not resolve it.**
- **Accessibility**: BITV 2.0 current version, the EU Directive 2016/2102 obligations, the required
  structure of an *Erklärung zur Barrierefreiheit*, and the BITV-Test procedure/cost.
- **LLM hosting in the EU**: which providers offer contractual EU-only processing with an AVV
  suitable for German public sector (Azure OpenAI EU, AWS Bedrock EU, Mistral, Aleph Alpha,
  IONOS AI Model Hub, T-Systems/Open Telekom Cloud, Schwarz Digits) — region, AVV availability,
  models offered, indicative pricing.

**Artifacts**
- `A13_compliance_requirements.md` — one section per regime: obligation, source, what it means for us.
- `A14_ai_act_position.md` — the Annex III(7) / Art. 50 / Art. 27 texts verbatim with sources, plus
  the arguments on both sides of the high-risk question. Explicitly labelled *not legal advice*.
- `A15_eu_llm_hosting_comparison.csv` — `provider, region, models, avv_available, indicative_price_per_1M_tokens, url, notes`
- `A16_bitv_checklist.md` — the BITV/WCAG 2.1 AA checklist we will test against, plus the
  accessibility-statement template.

---

## R6 — Evaluation set for the AI assistant

**Question.** We have no accuracy number. Build the benchmark that lets us produce one.

**Build a 100-question evaluation set** covering: Anmeldung, residence permits by type, health
insurance, tax ID and tax class, housing, schooling and Kita, language and integration courses,
transport, banking, family reunification, recognition of qualifications, and **10 deliberately
out-of-scope questions** (individual legal advice, case-specific decisions, medical questions) where
the correct behaviour is a documented refusal + referral to the responsible authority.

For each: the question (EN + DE), the correct answer grounded in a primary source, the source URL,
the quoted supporting sentence, and a difficulty label.

**Artifacts**
- `A17_eval_set.csv` — `id, question_en, question_de, expected_answer, source_url, source_quote,
  category, difficulty, is_out_of_scope`
- `A18_eval_methodology.md` — proposed grading rubric (correct / partially correct / wrong /
  hallucinated / correctly refused) and how to report the headline number.

---

## Artifact manifest

| ID | File | Task | Format |
|---|---|---|---|
| A1 | `action_steps_verified.csv` | R1 | CSV, columns per R1 field list |
| A2 | `url_status_report.csv` | R1 | CSV |
| A3 | `page_snapshots/` | R1 | PDF/MHTML |
| A4 | `open_questions.md` | R1 | Markdown |
| A5 | `step_coverage_matrix.csv` | R2 | CSV |
| A6 | `persona_journeys.md` | R2 | Markdown, 6 × ≤1pp |
| A7 | `competitive_landscape.md` | R3 | Markdown |
| A8 | `integreat_api_assessment.md` | R3 | Markdown + go/no-go |
| A9 | `screenshots/` | R3 | PNG |
| A10 | `procurement_routes.md` | R4 | Markdown |
| A11 | `funding_opportunities.csv` | R4 | CSV |
| A12 | `stakeholder_map.md` | R4 | Markdown |
| A13 | `compliance_requirements.md` | R5 | Markdown |
| A14 | `ai_act_position.md` | R5 | Markdown |
| A15 | `eu_llm_hosting_comparison.csv` | R5 | CSV |
| A16 | `bitv_checklist.md` | R5 | Markdown |
| A17 | `eval_set.csv` | R6 | CSV, 100 rows |
| A18 | `eval_methodology.md` | R6 | Markdown |

## Priority and sequencing

**Do R1 first and return it before starting anything else** — it unblocks Sprint 1 of the
remediation plan and is the cheapest way to stop shipping wrong information to users.
Then **R3** (it may change what we build), then **R5**, **R2**, **R4**, **R6**.

## Acceptance criteria

A task is complete when:
1. Every fact carries a primary-source URL, retrieval date, and a verbatim supporting quote.
2. Every unavailable fact is explicitly `NOT_STATED` rather than omitted or estimated.
3. CSV column names match this brief exactly (they are consumed by code).
4. Contradictions between sources are reported, not silently resolved.
5. Each task ships a ≤10-line summary of the **three findings that most change our plan**.

---

# Part II — Strategy research (added 2026-08-19)

These tasks follow the four internal research passes recorded in `docs/research/`. **All four ran
behind an allow-listed egress proxy and worked from search-index extracts rather than fetched
primary sources.** The findings are directionally consistent across independent sources, but no
figure in those reports has been read at its issuing authority. R7 exists to fix that; R8–R10 close
the gaps those passes could not reach at all.

The ground rules in Part I apply unchanged — primary sources only, retrieval metadata for every
fact, `NOT_STATED` rather than inference, contradictions reported rather than resolved.

---

## R7 — Re-verify the market figures at source  *(do first; everything else depends on it)*

Take each figure below to the authority that issued it, confirm or correct it, and record the exact
URL, page title, retrieval date and the verbatim supporting sentence. Where a figure cannot be
confirmed at source, mark it `UNVERIFIED` — do not substitute a different number from a secondary
outlet.

**Georgia / Kazakhstan / Armenia / Serbia** (source: `docs/research/market-cis-balkans.md`)
- Georgia 2025 migration balance: 20,139 Russian immigrants vs 19,226 emigrants (net +913) —
  Geostat. Also the 2024 census stock figures (~37,715 Russians; 133,857 foreigners).
- Kazakhstan temporary-residence permits issued to Russian citizens, 2022 vs 2025 (138,259 → 69,894)
  and the three-year decline in permanent residence — Ministry of Internal Affairs / Bureau of
  National Statistics.
- Armenia: the **5,924 foreign IT employees** figure, plus sector employment −5.4% and taxpayers
  −12.4% — Statistical Committee of Armenia and/or the Ministry of High-Tech Industry. This one
  contradicts widely repeated press claims of "50,000 Russian programmers"; establish which is right
  and what each is actually counting.
- Serbia: residence-permit application series (20,270 → 24,704 → 28,223) and the ~48,000 Russians
  holding valid residence in Jan 2025 — MUP Serbia.
- **Regulatory deadlines, which matter most:** Georgia's 1 Mar 2026 labour-migration reform
  (right-to-work requirement for self-employed 1%-tax individuals, 2,000 GEL fine, 1 Jan 2027
  deadline) and Armenia's replacement Law on Foreigners effective 1 Nov 2026 **including its annual
  quota**. Get the actual legal instruments, their numbers, and their operative text.

**UAE / Thailand / Vietnam** (source: `docs/research/market-uae-sea.md`)
- GDRFA Dubai: 1.05M new residency permits and 66,000 Golden Visas in H1 2026; the 100%-digital and
  four-minute-average-transaction claims; UAE Pass 11M users.
- The **ICP statement of July 2025** that no commercial or consultancy entity is a recognised
  authorised intermediary — find the original statement and quote it exactly. This is load-bearing
  for the UAE recommendation.
- Thailand BOI: LTR approvals (~7,000 in three years) and DTV applications (~35,000 in year one).
- Thailand rule-change log: confirm the ~6 material changes in 13 months, with instrument dates —
  the 17→7 visa category consolidation (Aug 2025), visa-free 60→30 days (May 2026), land-border
  caps (Jan 2026).
- Vietnam: total foreign workers (~135–162k); confirm that the 10-year Golden Visa still has no
  decree number and no National Assembly schedule.

**Category consolidation** (source: `docs/research/product-landscape.md`)
- Boundless' acquisition of Localyze (1 Oct 2025) and the layoffs six days prior — press release or
  filing, not aggregator.
- SimpleCitizen's status as "a Fragomen company".
- **Handbook Germany's ~€9.94M 2023–2025 funding and the Dec 2025 grant lapse** — this figure
  underwrites the "content maintenance doesn't amortise" argument, so it needs a real source
  (BMI/BAMF funding records, Bundeshaushalt, or the operator's own reporting).
- **Deel's in-house UAE immigration licence and UAE government partnership.**

**Artifacts**
- `A19_figure_verification.csv` — `claim, source_report, original_figure, verified_figure,
  authority, url, retrieved_at, quote, status(CONFIRMED|CORRECTED|UNVERIFIED)`
- `A20_regulatory_instruments/` — PDF of each legal instrument named above
- `A21_corrections.md` — every figure that came back different, and whether the correction changes
  the conclusion it supported

---

## R8 — The Telegram layer in CIS/Balkans markets  *(largest single evidence gap)*

**Why this matters.** In Russian-speaking relocation markets Telegram is not a channel, it *is* the
competitive landscape — and it is the one thing the internal research could not survey at all. A
recommendation to build a Telegram bot cannot be made responsibly without knowing what already runs
there.

**Survey, for Georgia, Serbia, Armenia and Kazakhstan:**
- **Relocation bots**: what exists, what each does (appointment slots, document checklists, tax
  reminders, bank-account guidance, legal Q&A), subscriber counts where visible, whether paid,
  whether maintained (last update), and whether any offers *stateful per-user tracking* as opposed
  to broadcast content.
- **Communities**: the major channels and chats per city (Tbilisi, Belgrade, Yerevan, Almaty/Astana),
  membership numbers, activity level, moderation model, and whether they monetise.
- **Paid concierge services operating through Telegram** — what they charge, for what.
- **Government presence**: any official Telegram channel or bot run by a state body in these four
  countries (Georgia's PSDA/my.gov.ge, Serbia's eUprava, Kazakhstan's eGov all worth checking).
- **The Termin/appointment-notification bot pattern in Germany** — how these work, how many users,
  how they source slot data, whether any have been blocked or sued. This is the pattern named as the
  most promising wedge, so establish whether it is legally and technically durable.

**Also establish:** whether any of these bots handle document uploads, and if so how they present
that to users — and whether any have been removed, banned or breached.

**Artifacts**
- `A22_telegram_landscape.csv` — `country, name, type(bot|channel|chat), url, subscribers,
  paid(yes/no), stateful(yes/no), last_active, what_it_does, notes`
- `A23_telegram_assessment.md` — is the Telegram space in these markets crowded, thin or empty?
  Does a stateful product have room, or is broadcast content already sufficient for users?
- `A24_termin_bot_pattern.md` — how German appointment-notification bots work, their scale, and
  their legal exposure

---

## R9 — State encroachment: what governments are about to do for free

**Why this matters.** The strongest structural argument against the product is that governments are
absorbing the valuable layer themselves. Every market surveyed showed it. We need to know how far
along this is where we actually operate.

**Establish, for Germany first:**
- **Auslandsportal / digital.diplo.de** — sources conflict on a claimed **nationwide February 2026
  rollout** of application status tracking, Ausländerbehörde appointment booking and online
  renewals. Determine exactly what shipped, where, and for which permit types. If status tracking
  and appointment booking are live nationwide, say so plainly — it removes a meaningful slice of
  the value proposition.
- Bavaria and Munich specifically: BayernID / BundID coverage, digital Anmeldung availability, KVR
  online services, and the Ausländerbehörde's own digital roadmap.
- The **OZG** (Onlinezugangsgesetz) successor programme status and what it commits to for
  migration-related services, with dates.

**Then, briefly, for comparison:** Serbia's `welcometoserbia.gov.rs` (confirm the electronic-only,
15-day single-permit claim), Portugal's AIMA renewal portal, Estonia's e-Residency, and UAE Pass /
GDRFA self-service.

**The question to answer explicitly:** in 24 months, which parts of the current KI Kompass value
proposition will the German state provide for free — and which parts (specifically the cross-agency
dependency graph that spans ministries) will it structurally still not provide?

**Artifacts**
- `A25_state_services_roadmap.md` — per service: what exists now, what is committed, with dates and
  sources
- `A26_encroachment_analysis.md` — a two-column table of "state will cover this" vs "state
  structurally cannot cover this", with the reasoning for each

---

## R10 — B2B2C buyers: who already pays

**Why this matters.** The recommendation is to pivot the payer rather than the place. That is only
actionable with named buyers, budget lines and prices.

**Munich and Bavaria — identify and profile:**
- **Employers relocating international engineers**: the large Munich tech employers and their
  relocation-support model (in-house mobility team, agency, or nothing). Who is big enough to have a
  budget and small enough not to have built it themselves.
- **Universities and research institutes** — TUM, LMU, Max Planck, Fraunhofer, Helmholtz. These have
  Welcome Centres, international-office staff, incoming-researcher volumes, and a compliance motive.
  Find: incoming international researcher/student numbers, existing welcome services, whether they
  procure software, and what they currently use.
- **Relocation agencies** serving Munich — would they buy a client-facing layer, or is that their
  product?
- **Chambers and public bodies**: IHK München, Agentur für Arbeit international placement, the city's
  own Welcome Center.

**For each: what do they pay today, to whom, for what?** Concrete price points matter more than
counts. Where public procurement records exist (TED, vergabe.muenchen.de, university procurement
portals), find actual awarded contracts for relocation or welcome services.

**Also research the licensing constraint properly:** Germany's **Rechtsdienstleistungsgesetz** as it
applies to (a) an AI assistant giving preliminary guidance on residence matters and (b) the same tool
sold to an employer rather than to the migrant. Find the actual commentary and any case law on legal
chatbots and *Migrationsberatung*. Report what the sources say including the disagreement — this is
for counsel, not a conclusion.

**Artifacts**
- `A27_b2b2c_buyers.csv` — `organisation, type, segment_size, existing_provision, likely_budget_line,
  procurement_route, contact_url, fit(high/med/low)`
- `A28_procurement_evidence.md` — actual awarded contracts found, with values
- `A29_rdg_analysis.md` — the RDG position on both sale models, sources quoted verbatim, labelled
  *not legal advice*

---

## R11 — Integreat: the questions the source code could not answer

The teardown in `docs/research/integreat-teardown.md` was done by reading the repositories, because
every Integreat-owned domain was unreachable from the research environment. That settled the
technical questions well. Four commercial and institutional questions remain open, and each one
changes how we approach Munich.

**R11-a — The Munich contract.** Integreat has been Munich's SaaS Digital Welcome Center since
Feb 2020. Find the actual contract value, term, renewal date and procuring department. Start at
**`risi.muenchen.de`** (the council information system — Stadtratsbeschlüsse and Beschlussvorlagen
naming the award), then `vergabe.muenchen.de` and TED. Secondary sources suggest Integreat prices at
€4–15k/year tiered by population; confirm or correct for Munich specifically. **Why it matters:**
it sets the price ceiling for anything we propose, and tells us which department holds the budget.

**R11-b — The Welcome Center conflict.** Two contradictory findings are on record: that Munich's
council **declined a physical Welcome Center** and designated Integreat the Digital Welcome Center by
policy; and that `stadt.muenchen.de` publishes pages for a "Welcome Center München". Resolve this.
There may be two distinct bodies — one for skilled workers (possibly IHK- or Referat für Arbeit und
Wirtschaft-linked) and one for newcomers generally. Establish what exists today, who runs it, who
funds it, and find the council decision itself. **Why it matters:** a proposal that argues against a
standing council decision loses in the room.

**R11-c — Content licensing.** Integreat's Munich content carries no licence declaration and is
authored by the City of Munich. Establish: who formally holds the rights; whether any municipal open-data
policy already covers it (Munich has an open-data portal and a "Public Money? Public Code!"
commitment — check whether either extends to *content* as opposed to code); whether other
municipalities using Integreat have licensed their content openly (**DL-DE/BY-2.0** or CC BY are the
German public-sector norms); and who in the city administration would decide. **Why it matters:**
whether we may ingest their prose, and a licensing request is a good-faith opening move.

**R11-d — Digitalfabrik as partner or blocker.** Tür an Tür – Digitalfabrik gGmbH is a non-profit
built with TU München. Establish their funding model, whether they partner with or resell to third
parties, whether anyone has integrated against their API commercially, and whether they have an
adjacent stateful/checklist product on their own roadmap (check repo issues, milestones, and public
grant applications — Apache-2.0/MIT repos make roadmaps unusually visible). **Why it matters:** if a
per-user checklist is already on their roadmap, our entire differentiation has a clock on it.

**Artifacts**
- `A30_integreat_contract.md` — award, value, term, renewal, department, with council-document links
- `A31_welcome_center_resolution.md` — what exists, who runs it, the council decision, both readings reconciled
- `A32_content_licensing_path.md` — rights holder, applicable policies, precedents from other municipalities, decision-maker
- `A33_digitalfabrik_profile.md` — funding, partnership posture, roadmap evidence

---

## Part II artifact manifest

| ID | File | Task |
|---|---|---|
| A19 | `figure_verification.csv` | R7 |
| A20 | `regulatory_instruments/` | R7 |
| A21 | `corrections.md` | R7 |
| A22 | `telegram_landscape.csv` | R8 |
| A23 | `telegram_assessment.md` | R8 |
| A24 | `termin_bot_pattern.md` | R8 |
| A25 | `state_services_roadmap.md` | R9 |
| A26 | `encroachment_analysis.md` | R9 |
| A27 | `b2b2c_buyers.csv` | R10 |
| A28 | `procurement_evidence.md` | R10 |
| A29 | `rdg_analysis.md` | R10 |
| A30 | `integreat_contract.md` | R11 |
| A31 | `welcome_center_resolution.md` | R11 |
| A32 | `content_licensing_path.md` | R11 |
| A33 | `digitalfabrik_profile.md` | R11 |

**Sequencing:** R7 first — it can invalidate conclusions the other tasks build on. Then **R11**
(cheapest, highest leverage: four questions that reshape the Munich approach, and R11-b is a
contradiction we are currently carrying in two documents). Then R9 and R10 in parallel — both bear on
the recommended direction. R8 last, and only if a Telegram bot or a CIS market is actually pursued.

**Not desk research:** willingness-to-pay cannot be established this way. R10 finds the buyers;
someone then has to talk to them.
