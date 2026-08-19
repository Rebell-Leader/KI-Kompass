# Product & Competitive Landscape — relocation / immigration assistants

**For:** KI Kompass team
**Date:** 2026-08-19
**Scope:** Q1 — global product landscape and white-space verdict. Q2 — feasibility and prior art for
(a) a Telegram bot as primary interface, (b) a document store organised as a tagged knowledge graph.
**Companion docs:** `docs/MVP_GAP_ANALYSIS.md`, `docs/RESEARCH_BRIEF_MANUS.md`

---

## 0. Method, and how much to trust this

This was researched from a sandbox whose HTTPS egress is **allow-listed**. Direct fetches to
`localyze.com`, `core.telegram.org`, `integreat.app`, `get.localyze.com` and most vendor domains were
refused by the proxy (`403` on CONNECT). Everything below therefore comes from **web-search result
summaries and secondary sources**, not from first-hand reads of primary pages.

Consequences you must hold onto:

- **Pricing for every B2B immigration platform in this report is unverified.** None of Localyze,
  Jobbatical, Envoy, Fragomen, Deel or Velocity Global publish list prices. Numbers below marked
  *[secondary]* come from comparison-site aggregators (Vendr, whichpayroll, hireinsouth, eorHQ
  quoted at second hand) which have a commercial incentive to invent plausible numbers. Treat them
  as order-of-magnitude only.
- **Anything marked *[inference]* is my reasoning, not a sourced fact.**
- Where a status is genuinely unclear I have written **UNCLEAR** rather than guessing.

Confidence labels used: **[hard]** = stated by a primary or a reputable news source;
**[secondary]** = aggregator/vendor-adjacent; **[inference]** = mine.

---

# Q1 — Is there white space, or is this solved?

## 1.1 B2B / employer-side immigration platforms

The single most important structural fact in this segment is that **it consolidated in 2025**.

### The Boundless / Localyze merger

- Localyze: founded Hamburg 2018 (Hanna Asmussen, Lisa Dahlke, Franzi Löw), Y Combinator 2019,
  **$47.3M raised** across four rounds, including a **$35M Series B in Sept 2022 led by General
  Catalyst**. **[hard]**
  https://www.businesswire.com/news/home/20251001762153/en/Boundless-Acquires-European-Mobility-Leader-Localyze-Creating-a-Unified-Solution-to-Navigate-Global-Workforce-Challenges
- **Boundless Immigration (Seattle) acquired Localyze on 1 October 2025** — creating a combined
  Americas + Europe + APAC mobility platform. **[hard]**
  https://www.boundless.com/press/boundless-acquires-european-mobility-leader-localyze-creating-a-unified-solution-to-navigate-global-workforce-challenges
- **Boundless laid off an undisclosed number of staff on 25 September 2025 — six days before
  announcing the acquisition** — leaving roughly 500 employees. **[hard]**
  https://www.geekwire.com/2025/boundless-immigration-cut-staff-days-before-it-announced-acquisition-of-european-competitor/
- Boundless had earlier acquired **Bridge** (employer work visas). **[hard]**
  https://www.boundless.com/press/boundless-acquires-bridge-work-visas

**Read this correctly.** A YC-backed, General-Catalyst-funded, $47M European employer-immigration
platform did not IPO and did not become a category king. It was absorbed, and the acquirer cut staff
in the same week. That is what a hard, service-heavy, low-margin category looks like from the
inside. **[inference]**

Boundless is also the rare player with a **real consumer price point**: a **Premium Marriage Green
Card package at $1,349** including a dedicated attorney. **[hard]**
https://www.boundless.com/immigration-resources/marriage-green-card-fees-total-cost

### Jobbatical (Tallinn)

The closest thing in Europe to "the thing KI Kompass wants to be", except sold to HR departments.
Claims 3,000+ companies (own marketing, unverified). Product modules, per their own site:

- **Case Management** — one global platform for tracking employee relocations.
- **Expense Management** — mobility spend per employee / country / entity.
- **Renewals & Compliance** — *"centralized residence permit renewal tracking, visa expiry alerts,
  GDPR-compliant document storage, and HR dashboards"*, plus *"automated permit renewal tracking and
  proactive deadline alerts"*. **[hard, vendor-stated]**
  https://www.jobbatical.com/platform/immigration-case-management
  https://www.jobbatical.com/platform

Pricing: **per-case, custom quote, no published rate card**; no minimum headcount. **[hard,
vendor-stated]** https://www.jobbatical.com/solutions/small-businesses-start-ups

**This matters a great deal for Q1.** Jobbatical already ships, in production, the exact feature set
KI Kompass treats as its differentiator — stateful per-person case tracking, permit-expiry deadline
alerts, and a document store. It just points the UI at an HR manager rather than at the migrant.

### Envoy Global

- **383 employees, 2,000+ clients across 180+ countries, 30,000+ cases managed.** **[secondary]**
  https://www.cbinsights.com/company/envoy-global · https://www.envoyglobal.com/about-us/
- PE-owned and consolidating: investors include Palladium Equity Partners, Monroe Capital, Edmond de
  Rothschild PE, True Wind; **bought IBN Immigration Solutions Feb 2025**. **[secondary]**
  https://pitchbook.com/profiles/company/53746-48
- Pricing: **custom quote only, nothing published.** Competitors selling against them make this a
  talking point (Alma publishes $3,000–$10,000 per case type; Envoy does not). **[secondary]**
  https://www.tryalma.com/learn/alma-vs-envoy-global

### Fragomen

The incumbent law firm, and it owns its own tech. **Fragomen Connect** is a client + foreign-national
portal: document upload, messaging with case managers, **real-time case status across 170+
jurisdictions**. **[hard, vendor-stated]**
https://www.fragomen.com/our-tech-and-innovation/fragomen-technologies.html

Critically: **SimpleCitizen — the best-known US consumer/SMB self-serve immigration filing product —
is now "a Fragomen company."** **[hard]** https://simplecitizen.com/
The consumer-facing DIY layer got bought by the law firm. **[inference]** That is the same
consolidation pattern as Boundless/Localyze.

### EOR / global-payroll platforms with an immigration bolt-on

These do not sell immigration as a product; they sell it as an attach to payroll.

| Platform | Immigration offer | Price *[all secondary]* |
|---|---|---|
| **Deel** | In-house immigration team, work permits in **70+ countries** | **$300–$500/month per sponsored employee** (third-party estimate, quoted at second hand — low confidence) — https://www.deel.com/blog/visa-sponsorship-explained-global-employer-guide/ |
| **Remote.com** | Visa support in **~20 countries**, priced per case | **$50–$2,000+ per employee** depending on complexity — https://whichpayroll.com/pricing/remote |
| **Velocity Global** (now **Pebl**) | In-house immigration team + partnership with **Vialto Partners** | **~$3,000 per employee** for sponsorship/permits — https://www.hireinsouth.com/post/velocity-global-pebl-pricing |
| **Multiplier** | EOR from ~$400/employee/month; immigration pricing **not published** | UNCLEAR — https://employborderless.com/review/multiplier-vs-velocity-global/ |
| **Plane** (ex-Pilot) | **UNCLEAR.** I could not confirm any current immigration product or the company's 2026 status. Do not cite it. | UNCLEAR |

### Does any of this serve individuals?

**No — with one edge case.** Every platform above is bought by an employer. The migrant is a
*subject* of the case, not the customer. They usually get a read-only or upload-only portal
(Fragomen Connect, Localyze, Jobbatical all give the employee a view). The employee cannot buy the
product, cannot take it with them when they change jobs, and it covers only the immigration case —
not Anmeldung, not Kita places, not the tax office, not the transport pass.

The edge case is Boundless, which runs both an employer business and a **direct-to-consumer US
filing business at ~$1,349/case**.

## 1.2 Consumer-side relocation tools

This segment is real but is **not a software market**. It monetises in three ways: lead-gen,
financial products, and human hours.

**Expatrio (Germany) — the archetype.** Sells the German blocked account + mandatory health
insurance + bank account as a "Value Package". Blocked-account requirement for 2026: **€992/month =
€11,904/year**. Expatrio's own fee: **€119 setup + €9/month (as of 7 July 2026)**. **[hard]**
https://www.expatrio.com/value-package · https://www.expatrio.com/about-germany/blocked-amount-2025

The lesson is sharp: Expatrio charges almost nothing for the software and makes its money by sitting
in front of a **regulated financial product the migrant is legally forced to buy**. **[inference]**
That is the only consumer relocation business model in this report with obviously healthy economics.

**Sirelo / Movinga — lead-gen.** Sirelo is a free comparison marketplace for international movers,
claiming 269,000 users; it is paid by the moving companies. **[secondary]** https://sirelo.com/about-us/
Movinga, once the best-funded European moving startup, has had **insolvency proceedings affecting the
company or branches and now trades under new ownership**. **[secondary]**
https://www.trustpilot.com/review/movinga.com — treat with caution, this is a review-site summary.

**InterNations (Munich).** 5.7M members, 420 cities, ~$21.1M revenue, freemium membership + events;
**acquired by Xing in 2017**. **[secondary]** https://www.cbinsights.com/company/internations
Community and events, not case tracking. It is the largest consumer expat business in Europe and its
product is *dinners*.

**Nomad List.** ~$5.3M revenue, ~29,000 customers, run by ~2 people. **[secondary, and the underlying
Latka figures are dated]** https://getlatka.com/companies/nomad-list
It is a **city-data and community product**. Its "visa" content is reference data, not a case
pipeline. It is not shut down.

**Relocate.me.** Job board for relocation-sponsored tech roles plus country reference content. An
aggregator quotes "$450–$1,750 one-time" — **that figure is almost certainly an employer job-posting
price, not a consumer price, and I would not repeat it.** **UNCLEAR.**
https://www.toptool.app/en/product/relocate-me

**Immigram.** UK Global Talent endorsement service for tech workers/founders; document templates plus
human review. **Pricing not published — UNCLEAR.** https://www.immigram.io/gtv
For context, the UK government fees alone are ~£1,818 minimum in 2026 (£561 endorsement + £259 visa +
£1,035/yr IHS). **[secondary]** https://ep-advisory.com/blog/uk-global-talent-visa-costs-explained/

**SafetyWing / Plumia.** Insurance company (Nomad Insurance; "Nomad Citizen" membership in beta).
Plumia is its policy/innovation lab, not a shipping product. Still active. **[secondary]**
https://safetywing.com/nomad-citizen/faq

**Handbook Germany.** Content platform + forum + local-services search. **160+ topic pages in nine
languages** (German, English, Arabic, Farsi/Dari, Pashto, Turkish, French, Ukrainian, Russian).
**90% co-financed by the EU AMIF fund plus BMI**, total **€9,943,423.23 for 01.01.2023–31.12.2025**.
**[hard]** https://handbookgermany.de/en/our-engagement

Two things follow. First, this is **static content, not a stateful pipeline** — the closest large
German-language competitor to KI Kompass's content layer, and it has zero per-user state. Second,
**~€10M over three years buys the content layer**, and its funding period ended December 2025 —
**2026 status UNCLEAR.** A grant-funded incumbent whose grant just lapsed is both a competitive
threat and, potentially, a partner or an acquisition of talent. **[inference]**

**Expath (Berlin), Get In Expat, and the long tail of relocation agencies.** Human coaches doing flat
finding, Anmeldung, Tax ID, childcare, insurance. **[hard]** https://www.expath.de/relocation/
These are the real competitor for the individual's wallet, and they are a services business with
services margins.

**SettleIn — Expat Assistant (iOS).** Read this one carefully; it is the closest thing to KI Kompass
that has actually shipped to consumers:
- **personalised moving checklists**, **24/7 AI immigration coach**, **document scanner with secure
  cloud storage**, expense tracker, scam detector for rental listings and job offers, buddy matching,
  directory of vetted gestors/lawyers, **31+ countries including Germany**;
- **no subscription — one-time purchase**, with premium quotas (50 AI conversations/day, 20 scam
  checks/day, **500 MB document storage**, 30 translations/day). **[hard, from the App Store listing]**
  https://apps.apple.com/us/app/settlein/id6758104988

That is: personalised task pipeline + grounded-ish AI assistant + document vault + 31 countries, sold
as a one-time IAP, already live. The concept is not novel and the moat is not the feature list.

## 1.3 Government / civic

*(Integreat deliberately skipped — covered separately. Noted only: it is deployed in roughly one in
four of Germany's ~400 municipalities. **[secondary]**
https://globalcompactrefugees.org/news-stories/integreat-using-technology-welcome-refugees-germany)*

**Germany — this is the biggest single threat in the report.**

- The Federal Foreign Office's **Consular Services Portal (Auslandsportal / `digital.diplo.de`)** is
  rolling residence-visa applications online across **167 German missions**, with online document
  upload, **digital status updates**, and a shortened biometrics appointment. Some posts (Norway,
  Sweden, Republic of Korea) are fully digital; others (e.g. Armenia, Australia) still run paper in
  parallel. **[secondary]**
  https://www.jobbatical.com/blog/german-residence-visa-consular-services-portal-hr-guide
- Multiple secondary sources state that **from February 2026 the portal is available nationwide**,
  covering local foreigners' authorities as well, with **real-time status tracking, Ausländerbehörde
  appointment booking, online renewals, and email notifications when documents are needed or the
  permit is ready for collection**, and a target of 4–6 weeks processing. **[secondary — I could not
  verify this on `diplo.de` itself because egress was blocked; the "nationwide, all local ABHs"
  framing conflicts slightly with the source above that says some regions still run parallel
  processes. VERIFY THIS BEFORE BUILDING ANYTHING THAT DEPENDS ON IT.]**
  https://www.visasupdate.com/post/germany-digital-visa-portal-2026-online-processing-skilled-workers
  https://www.expatrio.com/about-germany/visa-process-update
- Separately, the **German cabinet approved a bill permitting AI in processing asylum, visa and
  residence-permit applications**, letting BAMF, local immigration offices and the Foreign Office
  train models on application data; human officials retain final decisions. Criticised by human
  rights groups. **[hard]**
  https://www.yahoo.com/news/politics/articles/german-cabinet-backs-using-ai-103330171.html

**Portugal.** AIMA launched a **Residence Permit Renewal Portal on 11 July 2025** for fully online
renewals. **[secondary]** https://www.jobbatical.com/blog/portugal-residence-permit-renewal-online-portal
Note the counterweight: **D8 processing has stretched to 6–9 months as of June 2026** — the portal
exists, the queue is still awful. **[secondary]** https://immigrantinvest.com/portugal-digital-nomad/

**Estonia.** Digital Nomad Visa is a D-visa, up to 12 months, **online status tracking**, ~30 days,
<10% rejection with complete documents. **e-Residency is explicitly not a residence right** — a
persistent public misconception worth exploiting as content. **[secondary]**
https://www.stampednomad.com/guides/estonia

**Ukraine — the most instructive government case.** Diia is a fully digital state services platform;
Ukraine launched a **Telegram chatbot for government services authenticated via Diia**, and in 2025–26
**the world's first national government AI agent, Diia.AI**. **[hard]**
https://mezha.net/eng/bukvy/ukraine-launches-telegram-chatbot-for-digital-services-with-diia-authorization/
https://interoperable-europe.ec.europa.eu/collection/public-sector-tech-watch/diiaai-ukraines-national-ai-agent-government-services
https://govinsider.asia/intl-en/article/ukraine-launches-worlds-first-government-ai-agent

**Singapore MyICA / Spain's DNV portal:** I could not find reliable detail. **UNCLEAR — not researched
to a citable standard.**

**The structural point.** Governments are digitising the *status-tracking* layer themselves, for free,
with authoritative data. A private status tracker for a country that has just shipped an official one
is a dead product. What governments are conspicuously **not** doing is the *cross-agency life
pipeline*: no state portal tells you that your Anmeldung unblocks your Tax ID, which unblocks your
salary, and that your Kita application deadline was six months before you thought. **[inference]**

## 1.4 AI-native entrants, 2024–2026

| Product | What it is | Who pays | Price | Stateful? |
|---|---|---|---|---|
| **Lawfully** | US case tracker: USCIS/NVC/DOL/EOIR status, AI predictions of processing time / approval odds / RFE probability, **push notifications on status change**. **2.5M+ users.** [hard] https://www.lawfully.com/case-tracker | Individual, freemium | Free + paid tiers | **YES — the real one** |
| **Alma** (tryalma) | Founded 2023, Palo Alto; lawyer-in-the-loop O-1/EB-1 drafting platform. Angel/accelerator funded (~$500k disclosed; AWS GenAI & Cloud AI accelerators, Village Global). [secondary] https://www.crunchbase.com/organization/alma-edbb | Individual + employer | **Publishes $3,000–$10,000 per case type** [secondary] | Per-case workflow |
| **Casium** | AI2 Incubator spinout (Apr 2024), **$5M seed Oct 2025 led by Maverick Ventures**. Route assessment + autonomous document prep, attorneys in the loop. Free assessment, flat filing fee, subscription "in development". [hard] https://www.geekwire.com/2025/ai2-incubator-spinout-casium-raises-5m-to-simplify-work-visa-filings/ | **Employers** | Flat per filing | Per-case workflow |
| **SimpleCitizen** | 2015 DIY filing platform — **now a Fragomen company** [hard] https://simplecitizen.com/ | Individual/SMB | Package pricing | Per-case workflow |
| **SettleIn** | See §1.2 — AI coach + checklists + doc vault, 31+ countries, one-time IAP [hard] | Individual | One-time | Checklist state, local |
| **"Visa GPTs"** (UKVisaGPT, World Visa Expert, Immigration Assistant, etc.) | GPT-store wrappers | — | Free | **No** |

**On failures.** I looked specifically for AI-immigration shutdowns and **found no single named
casualty** — the honest answer is that the 2023–25 "AI wrapper boom" produced a large graveyard
generally (https://mixtpatrik.github.io/killedbyai/) but I cannot point to a specific dead immigration
assistant. What I *can* report is the observable market signal, which is stronger than any anecdote:
**every surviving AI-native immigration company has attached itself to a licensed lawyer and charges
per case.** Alma, Casium and SimpleCitizen all did this independently. **[inference from three
convergent data points]**

There is a reason, and it is regulatory:

- **Germany, RDG.** The Rechtsdienstleistungsgesetz defines a legal service as *"any activity in a
  concrete third-party matter that requires legal examination of the individual case" (§2(1) RDG)*,
  and it explicitly governs **Migrationsberatung**. German legal commentary is direct that **legal
  chatbots giving a preliminary legal assessment, if not operated by a lawyer, are hard to reconcile
  with the RDG**. Free assistance under the supervision of a legally qualified person is an exception.
  **[hard]** https://www.lto.de/recht/legal-tech/l/legal-tech-rechtsdienstleistungsgesetz-legal-chatbots-vertragsgeneratoren
  https://www.asyl.net/view/das-rechtsdienstleistungsgesetz/
- **UK.** OISC became the **Immigration Advice Authority on 16 January 2025**; providing immigration
  advice **for a fee** without authorisation is an offence the regulator can prosecute. **[hard]**
  https://en.wikipedia.org/wiki/Immigration_Advice_Authority

**This is the single most under-appreciated constraint on KI Kompass.** The moment the AI assistant
moves from *"the Bürgerbüro requires these documents"* (information) to *"in your situation you should
apply for §18b instead of §18a"* (individual legal assessment), and the moment you charge for it, you
are in RDG territory. **[inference, but the legal texts cited are unambiguous about the boundary]**

## 1.5 The one table that answers the question

Sorted by the criterion that actually matters: **per-user stateful case tracking with deadlines**.

| Player | Pays | Individual-facing | Multi-domain (beyond visa) | Multi-country | Stateful + deadlines |
|---|---|---|---|---|---|
| Jobbatical | Employer | Read-only | Partly (settling-in) | Yes | **Yes** |
| Localyze/Boundless | Employer | Read-only | Partly | Yes | **Yes** |
| Envoy Global | Employer | Read-only | No | Yes | **Yes** |
| Fragomen Connect | Employer | Read-only | No | 170+ | **Yes** |
| Deel / Remote / Pebl / Multiplier | Employer | No | No | Yes | Partial |
| **Lawfully** | **Individual** | **Yes** | No (USCIS only) | **US only** | **Yes** |
| Alma / Casium / SimpleCitizen | Individual+employer | Yes | No | US-centric | Per-case only |
| **SettleIn** | **Individual** | **Yes** | **Yes** | **31+** | **Checklist-level** |
| Expatrio | Individual | Yes | Finance/insurance only | DE | No |
| Handbook Germany | EU/BMI grant | Yes | **Yes** | DE | **No** |
| Integreat | Municipality | Yes | Yes | DE | **No** |
| InterNations / Nomad List / Just Landed / Sirelo | Individual/advertiser | Yes | No | Global | **No** |
| Govt portals (diplo.de, AIMA, Estonia) | Taxpayer | Yes | **No — single agency** | 1 | **Yes, authoritative** |

## 1.6 Verdict on Q1

**(b) served but badly — and the reason it is served badly is structural, not a failure of
imagination.** I do not think this is (a) real-and-unserved, and I want to be blunt about why.

**What is genuinely unoccupied.** No product combines all four of: individual is the paying customer;
covers the *whole* arrival life-pipeline across agencies (immigration + registration + tax + health +
schooling + transport) rather than one visa case; works across more than one country; and keeps real
per-user state with real deadlines. The nearest miss is SettleIn (individual, multi-domain, 31
countries, but checklist-level state and a one-time IAP), and Jobbatical (real state and deadlines,
but the employer is the customer). **That gap is real.**

**Why it is empty, which is the part that matters.** Six reasons, in descending order of how much
they should worry you:

1. **Nobody has found a way to charge the migrant enough.** Consumer relocation monetises through
   regulated financial products (Expatrio: €119 + €9/mo, riding an €11,904 blocked account),
   lead-gen (Sirelo), community/events (InterNations, $21M), or human hours (Expath, Boundless
   $1,349/case). The pure-software subscription is conspicuously missing from that list, and
   SettleIn — the most similar product to yours — chose a **one-time purchase, explicitly no
   subscription**. **[inference from the pattern, but the pattern is unanimous]**
2. **The customer churns by construction.** Relocation is an event, not a condition. You get 6–18
   months of engagement and then the user is simply a resident. Any subscription model is fighting
   an LTV ceiling set by biology. **[inference]**
3. **Content maintenance is the whole cost, and it does not amortise across countries.** Handbook
   Germany spent **~€10M over three years** to maintain 160 topic pages in 9 languages for **one
   country**. Every fee, address, form and deadline in your pipeline decays. Multi-country multiplies
   this cost linearly while the revenue per user stays flat. This is the reason the space is full of
   grant-funded and municipality-funded products rather than venture-funded ones. **[inference from
   hard funding figures]**
4. **Governments are eating the highest-value slice.** Germany's Auslandsportal, Portugal's AIMA
   renewal portal, Estonia's tracking, Ukraine's Diia.AI. Status tracking with authoritative data is
   becoming a state utility. Lawfully's 2.5M users exist *because* USCIS exposes machine-readable case
   status — **there is no European equivalent to scrape, which cuts both ways**: it protects you from
   a Lawfully clone, and it denies you Lawfully's core feature. **[inference]**
5. **Regulation caps how useful the AI is allowed to be.** RDG in Germany, IAA in the UK. The
   valuable answers are the individualised legal ones you are least able to give for a fee.
6. **The category consolidates rather than compounds.** $47M Localyze → absorbed. SimpleCitizen →
   Fragomen. Envoy → PE roll-up. Boundless → layoffs.

**So where is the defensible white space, if any?** Three narrow shapes survive the above:

- **The cross-agency dependency graph, not the status tracker.** The unique asset is knowing that
  Anmeldung gates the Tax ID which gates the salary; that health insurance must exist *before* the
  residence permit appointment; that Kita registration windows close a year early. No government
  portal spans agencies, and no B2B platform bothers with the non-immigration half. This is also the
  part governments are structurally *unable* to build, because it crosses ministries. **[inference]**
- **Deadline and expiry alerting as the retention hook** — the one feature with a reason to exist in
  year three, after the pipeline is done (see §3.6).
- **B2B2C, funded by whoever already pays.** Municipality (Integreat's model), employer (Jobbatical's
  model), university, or a financial partner (Expatrio's model). Given the MVP gap analysis already
  frames a Landeshauptstadt München proposal, this is the road you are on, and the landscape says it
  is the right one.

**My honest recommendation on positioning:** stop describing KI Kompass as an individual-facing
subscription product. The evidence says that specific business does not work. Describe it as the
**cross-agency arrival pipeline** — sold to an institution, used by an individual, with content
maintenance funded by the institution rather than by consumer subscriptions.

---

# Q2 — Feasibility of two specific bets

## 2. (a) Telegram bot as the primary interface

### 2.1 Prior art — does bureaucracy-over-Telegram work?

**Yes, demonstrably, and specifically in your target demographic.**

- **Ukraine's Diia** ships government services through a **Telegram chatbot authenticated by the Diia
  app**, and a second bot (`Diia | Secret Client`) for citizens to report institutions that refuse
  digital documents. **[hard]**
  https://mezha.net/eng/bukvy/ukraine-launches-telegram-chatbot-for-digital-services-with-diia-authorization/
  https://dev.ua/en/news/novyi-bot-v-dii-1787147106
  A national government chose Telegram as a service channel. That is the strongest possible
  precedent.
- **Russian-speaking relocation is organised on Telegram, at scale.** "2022 Relocation / Armenia" and
  "Relocation to Armenia | Mutual aid" together exceed **27,000 members**; the Russia↔Georgia ride
  group has **~23,700**; **Guide to the Free World** has roughly **200,000 members**. **[hard]**
  https://evnreport.com/politics/armenia-a-safe-haven-for-russians-and-ukrainians/
  https://en.wikipedia.org/wiki/Guide_to_the_Free_World
  The "ЭМИГРАНТЫ | 360°" network claims **900+ community groups across 130 countries**, with
  per-country chats (`@relokaciya_gruziya`, `@armeniya_ru`). Serbia has vertical bots — e.g.
  `@RSrealty_bot` for property search tied to residence-permit-by-property. **[secondary]**
  https://t.me/s/slavianskiy_forum · https://telegid.me/catalog/serbiya
- **Germany-specific: the Termin bot ecosystem already exists and is Telegram-native.** Multiple
  open-source Berlin Ausländerbehörde / Bürgeramt appointment bots poll the booking site and **push
  Telegram notifications when a slot appears**. Several authors deliberately refuse to auto-book,
  calling it antisocial and noting it produces unused reservations. **[hard]**
  https://github.com/capital-G/berlin-auslanderbehorde-termin-bot
  https://github.com/christau/buergeramtstermine_bot
  https://yilmaznaslan.github.io/berlin-auslaenderbehorde-termin-bot/

**Finding:** the highest-value, most-loved relocation bot in Germany is not an assistant — it is an
**appointment watcher**. If you want Telegram distribution, that is the wedge with proven demand.
**[inference, but the demand evidence is unambiguous]** Note carefully that *notifying* about a free
slot is a very different legal and ethical posture from *auto-booking* it, and the community norm —
set by the bot authors themselves — is notify-only. Auto-booking would (i) likely breach the site's
terms, (ii) generate exactly the unused-reservation externality that makes Termine scarce, and (iii)
be indefensible in a proposal to the Landeshauptstadt.

### 2.2 Platform constraints in 2026 — the hard numbers

| Constraint | Value | Source / confidence |
|---|---|---|
| Broadcast rate | **30 messages/sec default**; up to **1000/sec** with **Paid Broadcasts** enabled in @BotFather | [secondary] https://gramio.dev/rate-limits |
| Per-chat rate | ~1 msg/sec sustained per chat; bursts get 429 + `retry_after` | [secondary] https://botnamefinder.com/blog/telegram-bot-rate-limits-explained |
| **Bot file download** | **20 MB cap** (`getFile`); also counts against the rate bucket | [secondary] |
| **Bot file upload** | **50 MB** multipart; **10 MB** photos; 20 MB via URL | [secondary] https://tg-staff.com/en/blog/telegram-bot-file-upload-limits/ |
| Escape hatch | **Self-hosted local Bot API server** → 2 GB uploads, unrestricted downloads | [secondary] https://bigmike.help/en/devops/local-telegram-bot-api-advantages-limitations-of-the-standard-api-and-set-eb4a3b/ |
| Scheduled messages | **Not a Bot API feature** — you schedule server-side and call `sendMessage` at the right time | [inference; nothing in the changelog summaries suggests otherwise] |
| Mini Apps 2026 | Full-screen layouts, landscape, home-screen shortcuts, share flows, gyroscope, **Stars subscriptions**. **Cross-origin Mini App method calls disabled for all Mini Apps from 20 July 2026** | [secondary] https://core.telegram.org/bots/api-changelog |
| Rich Messages | Bots can send structured text and **stream AI-generated replies** with rich formatting | [secondary] https://core.telegram.org/bots/api-changelog |

**Payments — read this before you plan revenue.**

- **Telegram Stars are the only permitted currency for digital goods inside bots and Mini Apps**
  (since 6 June 2024). **[secondary]** https://telegram.org/blog/telegram-stars
- Telegram's own cut is near zero and creators receive 100% of Stars attached to an invoice, but
  **Apple and Google take 30% when users buy Stars inside the iOS/Android app**, dropping effective
  payout from ~$0.013 to ~$0.009 per Star. Effective total fee: **~3–4% on desktop/web, ~32% on
  mobile**, and community estimates put **~80% of Star purchases on mobile**. **[secondary]**
  https://grambase.ai/blog/telegram-stars-guide-2026 · https://exitbid.io/blog/telegram-bot-monetization-2026
- Stars have a **21-day holding period** before withdrawal (via Fragment/TON). **[secondary]**

**So: selling a KI Kompass subscription through the Telegram bot costs you ~30% and settles in
crypto rails with a 3-week lag.** Compared to Stripe at ~2.9% + €0.30 and T+2 settlement, that is a
bad deal. **[inference — the arithmetic is straightforward]** If you monetise at all, take payment on
the **web**, not in the bot.

### 2.3 Auth — tying a Telegram user to a web account

This is a solved problem with a **narrow correct implementation and a catastrophic wrong one.**

The Mini App / Login Widget flow:
1. Telegram hands the client `initData` — a query string of key/value pairs plus a `hash`.
2. Server-side: sort pairs, join with `\n`, compute `secret = HMAC_SHA256(key="WebAppData",
   msg=bot_token)`, then `HMAC_SHA256(key=secret, msg=data_check_string)`, hex-encode, and
   **constant-time compare** to `hash`.
3. **Check `auth_date` is within ~5 minutes** to block replay.
4. Only then mint your own session (JWT / HttpOnly cookie). **[hard]**
   https://docs.telegram-mini-apps.com/platform/init-data
   https://docs.telegram-mini-apps.com/packages/tma-js-init-data-node/validating

**Without HMAC validation, anyone can forge requests as any user.** That is the failure mode, and it
is trivially exploitable. **[hard]** https://crmchat.ai/blog/how-telegram-mini-apps-handle-user-authentication

Use a library rather than hand-rolling: `init-data-py` (Python — relevant to this Flask codebase) or
`@tma.js/init-data-node`. **[hard]** https://pypi.org/project/init-data-py/

Account-linking pattern *[inference, standard practice]*: treat Telegram as an **identity provider
that links to an existing account**, never as the account itself. Generate a short-lived nonce on the
web app, deep-link `t.me/yourbot?start=<nonce>`, validate the nonce server-side on `/start`, and bind
`telegram_id` to `user_id`. Never key your user table on `telegram_id` alone — users lose Telegram
accounts, and Telegram IDs are not verified identity.

### 2.4 Failure modes and moderation risk

**The privacy problem is disqualifying for documents, and I want to be unambiguous about it.**

- Bot chats are **not end-to-end encrypted**. Secret Chats are, but **bots cannot use Secret Chats**.
  Every scanned passport a user sends your bot transits and rests on **Telegram's** infrastructure in
  plaintext-to-Telegram form, in addition to yours. **[hard + inference]**
- **Telegram does not offer a Data Processing Agreement and has not publicly disclosed its
  sub-processors or server locations.** Under GDPR a controller must identify sub-processors and
  ensure they meet GDPR standards. Telegram is therefore "not recommended for business communications
  involving personal data or for platforms operating under EU jurisdiction." **[secondary, but this is
  the consistent view across GDPR-compliance commentary]**
  https://qualtir.com/blog/telegram-bot-privacy-what-data-is-stored
  https://www.simpleanalytics.com/is-gdpr-compliant/telegram
- A Telegram ID is itself personal data under GDPR. **[secondary]**
  https://dev.to/imthedeveloper/gdpr-and-telegram-bots-26j6

Combine that with **Art. 9 GDPR**: a residence permit or asylum document can reveal ethnic origin or
religion; a Duldung reveals a great deal. Routing special-category data through a processor with no
DPA is not a risk you can accept in a product you intend to pitch to a German city. **[inference, but
I am confident]**

**Ban / platform risk.** Telegram bans are opaque and appeals go through `@spambot` /
`spam@telegram.org`. Documented triggers: spam/flooding, fraud, impersonation, CSAM (immediate, no
appeal), DMCA. **[secondary]** https://tguard.pro/en/blog/can-telegram-channel-be-banned/
Your specific exposure *[inference]*: a bot in the immigration space that (i) mass-messages users,
(ii) is reported by users who mistake it for an official government service, or (iii) is
impersonation-adjacent because it discusses official procedures, is more report-prone than average.
**Never** brand the bot in a way that could read as official (no city coat of arms, no "Amt", no
"official"). Assume the bot can vanish overnight with no recourse and design so that losing it costs
you a channel, not your data.

### 2.5 Verdict on (a)

**BUILD IT — as a notification and light-interaction channel. DO NOT make it the primary interface,
and DO NOT accept documents through it.**

Concretely:
- **Yes:** deadline reminders, "your Anmeldung window closes in 3 days", appointment-slot alerts,
  short Q&A, inline-keyboard task completion, deep-links into the web app. This is where Telegram is
  genuinely better than email, especially for Russian-speaking and Balkan/Caucasus users where it is
  the default channel.
- **Yes:** a **Mini App** for anything with real UI (the pipeline view), with strict `initData`
  validation — the platform is mature enough in 2026 (full-screen, subscriptions, hardened
  cross-origin policy).
- **No:** document upload through the bot. Send users to the web/Mini App over HTTPS to your own
  storage. The delta in UX is small; the delta in GDPR exposure is enormous.
- **No:** payments via Stars (~32% effective on mobile, 21-day hold).
- **No:** auto-booking Termine.
- **Caveat:** "primary interface" also means you inherit a 20 MB download cap, a 30 msg/s broadcast
  ceiling without paid broadcast, no native scheduling, and a platform that can ban you without
  explanation. As a *channel*, all of that is survivable. As the *product*, none of it is.

## 3. (b) Documents as a tagged knowledge graph

### 3.1 Prior art

**Generic vaults.** 1Password (Documents/Identity items), Proton Drive, Tresorit, Internxt, Filen,
pCloud Crypto. Proton Drive encrypts client-side, **including file names and folder structure**, with
keys derived from the user's password and never transmitted; Swiss jurisdiction. **[hard]**
https://proton.me/drive/security · https://www.cloudwards.net/best-zero-knowledge-cloud-services/

**Immigration/travel-specific vaults — a crowded, cheap, unglamorous category:**
- **Travel Document Vault** — camera-scan a passport, auto-sets an expiry reminder; per-family-member
  profiles; **works fully offline**; **Pro = one-time $9.99**. **[hard]**
  https://apps.apple.com/us/app/travel-document-vault/id6757014877
- **Document Expiry Reminder** — passports, visas, residence permits, IDs, licences; **AES-256
  encrypted on-device**. **[hard]** https://apps.apple.com/us/app/document-expiry-reminder/id6756968613
- **RemindMe** — 30-day and 15-day alerts, **never stores sensitive information on any server**.
  **[hard]** https://apps.apple.com/us/app/remindme-document-date-tracker/id6478255369
- **Orbis / DueVisa / Visa Ease Pro** — Schengen day-counting and staged renewal reminders (30/14/7/3/1
  days). **[secondary]** https://www.professionvisa.com/the-best-travel-apps-for-visa-and-document-management/
- **SettleIn** bundles a document scanner with **500 MB** cloud storage into its relocation app.
  **[hard]**

**Note the unanimous design choice:** the successful small-team products in this category **store on
device and never on a server**, and they charge **~$10 once**. **[inference — but four independent
products converged on it]**

**B2B:** Jobbatical advertises "GDPR-compliant document storage" as part of its renewals module;
Fragomen Connect takes document uploads. Both are enterprise-grade, employer-paid, and lawyer-adjacent.

**Knowledge-graph-of-documents products.** The 2026 open-source stack (Cognee, Graphiti, LlamaIndex,
LangChain `LLMGraphTransformer`, Neo4j LLM Graph Builder) makes document→graph pipelines
straightforward: parse → NER/relation extraction → **entity resolution across documents** → graph
store. **[secondary]** https://www.opensourceaireview.com/blog/knowledge-graph-from-documents-2026
https://neo4j.com/blog/developer/knowledge-graph-extraction-challenges/
**But I found no product that does this for a migrant's personal documents.** That is either white
space or a signal that nobody wants it. See §3.7.

### 3.2 OCR — options and 2026 costs

**Hosted, per 1,000 pages:**

| Service | Plain OCR | Structured extraction |
|---|---|---|
| AWS Textract | **$1.50** | Tables ~$15; Forms ~$50; Forms+Tables+Queries ~$65–70 |
| Google Document AI | **$1.50** (→ $0.60 at >1M pages/mo) | Form Parser $30; Custom Extractor $30 |
| Azure Document Intelligence | **$1.50** (Read → $0.60 above 1M/mo) | Custom extraction $30; classification $3 |
| Mistral OCR | **$1** flat (OCR 4: **$4**, $2 batch) | — |

**[secondary]** https://soceton.com/blogs/document-ai-ocr-pricing-comparison ·
https://www.braincuber.com/blog/aws-textract-pricing-what-ocr-actually-costs ·
https://aiproductivity.ai/blog/document-ai-cost-comparison/

**Open source / self-hosted:** olmOCR reports **<$200 per 1M pages** (≈ **$0.0002/page**) on a single
H100; general self-hosted VLM OCR estimated **~$0.09 per 1,000 pages** on an A100 — roughly **16×
cheaper** than hosted. **[secondary]**
https://olmocr.allenai.org/papers/olmocr.pdf · https://www.spheron.network/blog/best-open-source-ocr-vlm-self-host-gpu-cloud-2026/

**Accuracy, 2026, on document parsing benchmarks (OmniDocBench / olmOCR-Bench):** open models land
around **75–83%**; PaddleOCR + MiniCPM-o-2.6 hit **87.27%** on long financial documents; frontier
VLMs lead. **[secondary]** https://github.com/opendatalab/OmniDocBench

**Identity documents specifically — this is the number that should govern your design.** For MRZ
(the two/three-line machine-readable zone on passports and many residence permits):
- **PassportEye (Tesseract-based) extracts the MRZ in ~80% of cases where the MRZ is clearly
  visible.** **[secondary]** https://github.com/konstantint/PassportEye
- PaddleOCR shows **78.7% precision but only 31.0% recall** in one comparison; Tesseract offers the
  best speed/accuracy balance. **[secondary]** https://www.e2enetworks.com/blog/complete-guide-open-source-ocr-models-2025
- Cyrillic / non-Latin ID performance: **UNCLEAR — I found no benchmark.** Given your Russian-speaking
  target demographic this is a real unknown, and the MRZ itself is transliterated to Latin (ICAO
  9303), which helps for the MRZ and not at all for the visual inspection zone. **[inference]**

**Cost is not the problem.** At $1.50/1,000 pages, ten documents per user costs **1.5 cents**. Even
Textract Forms+Tables is 65 cents per user. **OCR is free at your scale.** The problem is the ~80%
ceiling and what you do with the 20%. **[inference]**

### 3.3 The graph question

**A relational schema with typed edges is sufficient. Do not deploy Neo4j.**

The consensus in the sources is clean: graph databases earn their keep when *"relationships ARE the
data"* — fraud rings, social graphs, recommendations — and are **overkill when records mostly stand
alone or you mainly need lookups by ID**. For applications where graph queries are a *secondary*
feature, **PostgreSQL recursive CTEs are the practical answer without adding another database**.
**[secondary, but consistent across sources]**
https://www.osvaldorestrepo.dev/blog/graph-databases-neo4j-guide ·
https://www.puppygraph.com/learn/postgres-vs-neo4j · https://www.designgurus.io/blog/graph-database-neo4j

Apply that test honestly to KI Kompass **[inference]**:
- A user has maybe **10–40 documents**. Total graph size: tens of nodes.
- The queries are: "which documents does task X need?", "what expires next?", "what does this
  document unlock?". These are **1–2 hops**. Nothing here is a traversal problem.
- You already run PostgreSQL with Alembic migrations. A `documents` table, a `document_links` table
  with `(from_id, to_id, edge_type)`, and a `document_tags` join table gives you every query above,
  transactionally, with foreign keys, in the database you already back up.
- The genuinely graph-shaped object in your product is **the task dependency graph** (Anmeldung →
  Tax ID → salary), and that is a **static, authored, small DAG** — it belongs in code/seed data with
  a topological sort, not in a graph database.

Adding Neo4j to a small team's stack costs you a second datastore to operate, back up, secure,
migrate and keep consistent with Postgres, in exchange for traversal performance you will never need.
**[inference — but this is the standard, well-supported position]**

**Verdict: relational, typed edges, Postgres. Revisit only if you ever have a user with 10,000
documents, which will not happen.**

### 3.4 The liability — the part that should decide this

Storing scans of identity documents is the highest-risk thing this product could do, and it is worth
being precise about why.

**What the law says.** GDPR **Art. 32** does not mandate encryption; it requires measures
*appropriate to the risk*, listing pseudonymisation and encryption as examples. Regulators expect
encryption wherever unauthorised access could harm individuals, and **identity documents are squarely
in the "high risk" bucket**. Art. 32 breaches sit in the **lower fine tier — up to €10M or 2% of
global turnover** — and, more dangerous for a small company, **supervisory authorities can impose
temporary or permanent bans on processing**. **[hard]** https://gdpr-info.eu/art-32-gdpr/ ·
https://legalclarity.org/gdpr-article-32-requirements-safeguards-and-penalties/ ·
https://didit.me/blog/gdpr-article-32-ensuring-security-of-identity-data-processing/

Additional obligations that come with this data *[inference from the same framework]*: a **DPIA is
effectively mandatory** (large-scale processing of special-category data about vulnerable data
subjects); **Art. 33 breach notification within 72 hours**; **Art. 34 notification to every affected
data subject**; and if you ever store a **Duldung, asylum decision, or religious-affiliation-revealing
document, you are in Art. 9 special-category territory** and need an Art. 9(2) basis, in practice
explicit consent.

**Jurisdiction of storage.** Keep it in the EU. For a product pitched to a German municipality, that
is not a preference but a procurement precondition. **[inference — but this is how German public
procurement works.]** Note also that some of your target users are people who left an authoritarian
state; their threat model includes that state. Storing their passport in a jurisdiction they distrust
is a product failure even where it is a legal success.

**What comparable products actually do.** The four consumer document apps in §3.1 converge on:
**store on device, AES-256 locally, never on a server**. The one that does have a server (SettleIn)
caps it at 500 MB and pairs it with a one-time fee. The enterprise ones (Jobbatical, Fragomen) hold
data on servers — but they are backed by law firms and PE balance sheets and sell to companies with
DPAs and audits. **You are neither.** **[inference]**

**Should a small team hold this data at all?**

**No — not in a form you can read.** My recommendation is unequivocal:

> **Client-side encryption is the only defensible design for a small team storing identity-document
> scans.** Encrypt in the browser/app with a key derived from the user's passphrase (or a device
> key), upload ciphertext, and hold no plaintext and no key. This is Proton Drive's model and it is
> the reason Proton can operate at scale without being an existential breach risk.

The honest cost of that choice, which you must accept up front **[inference]**:
- **You cannot OCR server-side.** OCR must run client-side (WASM Tesseract, or on-device ML) or not
  at all. Your $1.50/1,000-page hosted OCR plan dies here.
- **You cannot build a server-side knowledge graph over document contents** — only over metadata the
  user chose to reveal in plaintext (document type, expiry date, issuing country).
- **You cannot do server-side search over document text.**
- **Password loss = data loss.** You need a recovery-key flow and users will still lose data.
- **You cannot inspect data to support users**, which raises support cost.

**This is the actual strategic fork in feature (b), and it is not a technical detail.** Either:
- **(A) E2EE vault**: minimal liability, minimal intelligence. The graph is over *user-entered
  metadata*, not extracted content.
- **(B) Server-side plaintext + OCR + graph**: rich features, and you have built a honeypot of
  migrants' passports that a two-person team must defend against a threat model that includes state
  actors, with a €10M/2% fine and a processing ban if you fail.

There is a **middle path I would actually recommend *[inference]*: don't store the scan at all.**
Let the user scan a document **on-device**, extract only the fields you need (type, number, issuing
country, expiry date), store **those fields** server-side (encrypted at rest, EU region), and
**discard the image**. You get every deadline feature, the entire useful part of the graph, and you
never hold a passport scan. If users want the image, it stays in their phone's own photo vault, where
it already is.

### 3.5 If you do store images anyway

Non-negotiables *[inference, standard practice]*: EU-region object storage; per-object envelope
encryption with keys in a managed KMS (never in the app database or environment); short-lived signed
URLs, never public buckets; strict tenant isolation with an authorisation test in the test suite —
note that **your MVP gap analysis already documents two endpoints leaking personal relocation data to
anonymous callers, one across all users**; documented retention with automatic deletion; access
logging; a DPIA on file; a signed DPA with every sub-processor; and a rehearsed breach-notification
runbook. If you cannot commit to all of these, choose (A) or the middle path.

### 3.6 Is expiry tracking alone a strong enough hook?

**Yes — and it is the strongest single feature in this entire report relative to its cost.**

The evidence:
- Expiry tracking is **already a viable standalone product category**: Travel Document Vault,
  Document Expiry Reminder, RemindMe, Orbis, DueVisa all exist and sell on that feature alone.
  **[hard]**
- **Jobbatical sells it to enterprises** as "visa expiry alerts / automated permit renewal tracking /
  proactive deadline alerts" — an entire product module. **[hard]**
- **Lawfully's 2.5M users are a notification business.** The AI predictions are garnish; the reason
  people install it is a push notification when something changes. **[inference from the product
  description]**
- It is the **only feature in the product with a reason to exist after month 12** — which directly
  attacks the churn-by-construction problem identified in §1.6. A permit expires in 1–4 years, and
  the renewal window opens months before. That is a legitimate reason to keep an account alive for
  years. **[inference]**
- Cost: a `documents` table with `expires_on`, a scheduler, and a notification channel. **Days of
  work.** You already have APScheduler/Celery in the plan and a Telegram channel from Q2(a).
- Risk: near zero. **A date is not a special-category document.**

The catch, stated honestly: **it is trivially cloneable and there is no moat in it.** Five apps
already do it for $9.99 once. Its value to you is retention and cheap proof of ongoing usefulness —
not defensibility. **[inference]**

### 3.7 Verdict on (b)

**DON'T BUILD the knowledge graph. DO BUILD expiry tracking. Build the vault only in
client-side-encrypted or no-image form, and build it last.**

Reasoning:
1. **The graph is unwarranted on its own terms.** 10–40 documents, 1–2 hop queries. Postgres with
   typed edges covers it. If you later want "which documents does this task need", that is a join,
   not a graph database.
2. **The graph's value depends on server-side content extraction, which is exactly the thing you
   should not be doing.** The interesting edges ("this Anmeldebestätigung is what your residence
   permit application cites") require reading the documents. Under an E2EE design you cannot; under a
   plaintext design you have built a honeypot.
3. **No product in this space does it, and the space is not short of well-funded attempts.** I take
   that as evidence of weak demand rather than of blindness. **[inference — a genuinely uncertain
   call, but the base rate favours this reading]**
4. **Expiry tracking is the 5% of the feature that carries 80% of the user value**, at a few days'
   cost and near-zero regulatory risk, and it is the one thing that survives the user finishing their
   relocation.

---

## 4. What I would do, in order

1. **Fix the two leaking endpoints and the negative-deadline bug** from the gap analysis before any of
   this. You cannot pitch a Landeshauptstadt a product that serves other users' relocation data to
   anonymous callers, and the "Due in -597 days" bug is precisely the deadline engine that feature
   (b) depends on.
2. **Ship document *expiry tracking* with no image storage.** Fields only: type, number (optional and
   maskable), issuing country, expiry date. Reminders at 90/60/30/7 days. This is the retention hook.
3. **Ship the Telegram bot as a notification + light-interaction channel**, with strict `initData`
   validation, deep-links to the web app, and **no document uploads and no Stars payments**.
4. **Consider an appointment-availability watcher** for Munich KVR as the Telegram wedge — proven
   demand, notify-only, never auto-book. Check the terms of the booking system first.
5. **Reposition away from consumer subscription.** The landscape says B2B2C — municipality, employer,
   or university pays; the individual uses it. That also solves the content-maintenance cost that
   killed everyone else.
6. **Defer the document vault.** If you ever build it: client-side encryption, EU storage, DPIA, and
   accept that you lose server-side OCR and search.
7. **Draw and document the RDG line now** — information vs. individual legal assessment — and put it
   in the system prompt, in the UI, and in the municipal proposal. It is a credibility asset with a
   German city, not just a legal shield.

---

## Appendix — all sources

**B2B / employer**
- https://www.businesswire.com/news/home/20251001762153/en/Boundless-Acquires-European-Mobility-Leader-Localyze-Creating-a-Unified-Solution-to-Navigate-Global-Workforce-Challenges
- https://www.boundless.com/press/boundless-acquires-european-mobility-leader-localyze-creating-a-unified-solution-to-navigate-global-workforce-challenges
- https://www.geekwire.com/2025/boundless-immigration-cut-staff-days-before-it-announced-acquisition-of-european-competitor/
- https://www.boundless.com/press/boundless-acquires-bridge-work-visas
- https://www.boundless.com/immigration-resources/marriage-green-card-fees-total-cost
- https://www.jobbatical.com/platform/immigration-case-management
- https://www.jobbatical.com/platform
- https://www.jobbatical.com/solutions/small-businesses-start-ups
- https://www.cbinsights.com/company/envoy-global
- https://www.envoyglobal.com/about-us/
- https://pitchbook.com/profiles/company/53746-48
- https://www.tryalma.com/learn/alma-vs-envoy-global
- https://www.fragomen.com/our-tech-and-innovation/fragomen-technologies.html
- https://simplecitizen.com/
- https://www.deel.com/blog/visa-sponsorship-explained-global-employer-guide/
- https://whichpayroll.com/pricing/remote
- https://www.hireinsouth.com/post/velocity-global-pebl-pricing
- https://employborderless.com/review/multiplier-vs-velocity-global/
- https://tracxn.com/d/companies/localyze/__T_eyGIlkbPwhLikp7CzK6Rqp2SIy9QFv5J32CGKF9Ss

**Consumer**
- https://www.expatrio.com/value-package
- https://www.expatrio.com/about-germany/blocked-amount-2025
- https://sirelo.com/about-us/
- https://www.trustpilot.com/review/movinga.com
- https://www.cbinsights.com/company/internations
- https://getlatka.com/companies/nomad-list
- https://www.toptool.app/en/product/relocate-me
- https://www.immigram.io/gtv
- https://ep-advisory.com/blog/uk-global-talent-visa-costs-explained/
- https://safetywing.com/nomad-citizen/faq
- https://handbookgermany.de/en/our-engagement
- https://www.expath.de/relocation/
- https://apps.apple.com/us/app/settlein/id6758104988

**Government / civic**
- https://www.jobbatical.com/blog/german-residence-visa-consular-services-portal-hr-guide
- https://www.visasupdate.com/post/germany-digital-visa-portal-2026-online-processing-skilled-workers
- https://www.expatrio.com/about-germany/visa-process-update
- https://www.yahoo.com/news/politics/articles/german-cabinet-backs-using-ai-103330171.html
- https://www.jobbatical.com/blog/portugal-residence-permit-renewal-online-portal
- https://immigrantinvest.com/portugal-digital-nomad/
- https://www.stampednomad.com/guides/estonia
- https://mezha.net/eng/bukvy/ukraine-launches-telegram-chatbot-for-digital-services-with-diia-authorization/
- https://interoperable-europe.ec.europa.eu/collection/public-sector-tech-watch/diiaai-ukraines-national-ai-agent-government-services
- https://govinsider.asia/intl-en/article/ukraine-launches-worlds-first-government-ai-agent
- https://globalcompactrefugees.org/news-stories/integreat-using-technology-welcome-refugees-germany

**AI-native / regulation**
- https://www.lawfully.com/case-tracker
- https://www.crunchbase.com/organization/alma-edbb
- https://www.geekwire.com/2025/ai2-incubator-spinout-casium-raises-5m-to-simplify-work-visa-filings/
- https://www.businesswire.com/news/home/20251019809371/en/Casium-Raises-$5M-to-Help-Employers-Hire-Global-Talent-Faster
- https://mixtpatrik.github.io/killedbyai/
- https://www.lto.de/recht/legal-tech/l/legal-tech-rechtsdienstleistungsgesetz-legal-chatbots-vertragsgeneratoren
- https://www.asyl.net/view/das-rechtsdienstleistungsgesetz/
- https://en.wikipedia.org/wiki/Immigration_Advice_Authority

**Telegram**
- https://core.telegram.org/bots/api-changelog
- https://core.telegram.org/bots/webapps
- https://telegram.org/blog/telegram-stars
- https://grambase.ai/blog/telegram-stars-guide-2026
- https://exitbid.io/blog/telegram-bot-monetization-2026
- https://gramio.dev/rate-limits
- https://botnamefinder.com/blog/telegram-bot-rate-limits-explained
- https://tg-staff.com/en/blog/telegram-bot-file-upload-limits/
- https://bigmike.help/en/devops/local-telegram-bot-api-advantages-limitations-of-the-standard-api-and-set-eb4a3b/
- https://docs.telegram-mini-apps.com/platform/init-data
- https://docs.telegram-mini-apps.com/packages/tma-js-init-data-node/validating
- https://pypi.org/project/init-data-py/
- https://crmchat.ai/blog/how-telegram-mini-apps-handle-user-authentication
- https://qualtir.com/blog/telegram-bot-privacy-what-data-is-stored
- https://www.simpleanalytics.com/is-gdpr-compliant/telegram
- https://dev.to/imthedeveloper/gdpr-and-telegram-bots-26j6
- https://tguard.pro/en/blog/can-telegram-channel-be-banned/
- https://evnreport.com/politics/armenia-a-safe-haven-for-russians-and-ukrainians/
- https://en.wikipedia.org/wiki/Guide_to_the_Free_World
- https://telegid.me/catalog/serbiya
- https://github.com/capital-G/berlin-auslanderbehorde-termin-bot
- https://github.com/christau/buergeramtstermine_bot
- https://yilmaznaslan.github.io/berlin-auslaenderbehorde-termin-bot/

**Documents / OCR / graph / security**
- https://apps.apple.com/us/app/travel-document-vault/id6757014877
- https://apps.apple.com/us/app/document-expiry-reminder/id6756968613
- https://apps.apple.com/us/app/remindme-document-date-tracker/id6478255369
- https://www.professionvisa.com/the-best-travel-apps-for-visa-and-document-management/
- https://proton.me/drive/security
- https://www.cloudwards.net/best-zero-knowledge-cloud-services/
- https://soceton.com/blogs/document-ai-ocr-pricing-comparison
- https://www.braincuber.com/blog/aws-textract-pricing-what-ocr-actually-costs
- https://aiproductivity.ai/blog/document-ai-cost-comparison/
- https://olmocr.allenai.org/papers/olmocr.pdf
- https://www.spheron.network/blog/best-open-source-ocr-vlm-self-host-gpu-cloud-2026/
- https://github.com/opendatalab/OmniDocBench
- https://github.com/konstantint/PassportEye
- https://www.e2enetworks.com/blog/complete-guide-open-source-ocr-models-2025
- https://www.opensourceaireview.com/blog/knowledge-graph-from-documents-2026
- https://neo4j.com/blog/developer/knowledge-graph-extraction-challenges/
- https://www.puppygraph.com/learn/postgres-vs-neo4j
- https://www.designgurus.io/blog/graph-database-neo4j
- https://www.osvaldorestrepo.dev/blog/graph-databases-neo4j-guide
- https://gdpr-info.eu/art-32-gdpr/
- https://legalclarity.org/gdpr-article-32-requirements-safeguards-and-penalties/
- https://didit.me/blog/gdpr-article-32-ensuring-security-of-identity-data-processing/
