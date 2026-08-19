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
