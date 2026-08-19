# Market Research — CIS & Balkans: Serbia, Georgia, Armenia, Kazakhstan

**Scope:** Assessment of Serbia, Georgia, Armenia and Kazakhstan as expansion/pivot targets for KI Kompass (a personalized, stateful, deadline-driven relocation task pipeline + AI assistant grounded in official sources), currently a Munich/Germany MVP.

**Date of research:** August 2026. All "current" statements refer to this date.

**Method / limitations:**
- Sources are web-search-retrieved. Direct page fetching was blocked by the network egress proxy in this environment, so figures are taken from search-engine extracts of the cited pages rather than from the rendered pages themselves. **Every number below should be re-verified against the primary source before it drives a funding or roadmap decision.**
- Claims are labelled `[HARD]` (official statistics office, government registry, government portal, or a named regulator/law), `[SECONDARY]` (reputable press or law-firm reporting of official data), or `[ESTIMATE]` (analyst estimate, survey extrapolation, marketing claim, or anecdote).
- Telegram channel/bot enumeration is deliberately incomplete: TGStat and Telegram itself were unreachable from this environment. Findings on the Telegram layer are directionally reliable but not exhaustively counted. **This is the single largest evidence gap in this report** and should be closed manually before committing — see "Open questions" at the end.

---

## Executive summary (read this first)

The 2022 relocation wave that created these four markets **peaked in 2022–2023 and is now in structural decline in all four countries.** What remains is not a growth market; it is a *churn* market — large gross flows in and out, near-zero net change in the resident stock.

The strongest evidence for this:

- **Georgia, 2025:** 20,139 Russian citizens immigrated, 19,226 emigrated — a net gain of **913 people** on a gross flow of ~39,000. ([Geostat via Georgia Today](https://georgiatoday.ge/geostat-georgia-posts-positive-migration-balance-in-2025/)) `[HARD]`
- **Kazakhstan:** temporary residence permits (РВП) issued to Russians fell 138,259 (2022) → 112,685 (2023) → 77,542 (2024) → 69,894 (2025). Residence permits (ВНЖ) to Russians fell for a third consecutive year, 9,761 (2024) → 8,148 (2025). ([Radio Svoboda](https://www.svoboda.org/a/chislo-rossiyan-s-vnzh-v-kazahstane-snizhaetsya-tretiy-god-podryad/33740712.html), [Lada.kz / MVD RK](https://www.lada.kz/kazakhstan-news/151892-vnzh-i-grazhdanstvo-mvd-kazakhstana-raskrylo-dannye-po-migratsii-rossiian.html)) `[SECONDARY, citing MVD data]`
- **Armenia:** IT-sector taxpayers fell 12.4% in H1 2024; sector employment fell from 36,773 (2023) to 34,814 (2024). Only **5,924 foreign nationals are officially employed in Armenian IT**, of whom 4,949 are Russian. ([JAMnews](https://jam-news.net/armenias-it-sector/), [APRI Armenia](https://apri.institute/how-russian-migration-fuels-armenias-it-sector/)) `[SECONDARY, citing state revenue committee data]`
- **Serbia** is the one partial exception: Russian temporary-residence applications *rose* every year — 20,270 (2022), 24,704 (2023), 28,223 (2024) — and Serbia is the most common *second* destination for Russians who first left elsewhere. But ~16% of Russians in Serbia had already left by early 2025. ([Serbia MoI data via IOM/press](https://serbia.iom.int/sites/g/files/tmzbdl1126/files/documents/RESOURCES/immigration-of-foreign-nationals-in-the-republic-of-serbia_eng.pdf), [OutRush 4th wave report](https://outrush.io/report_march_2025_eng)) `[HARD / SECONDARY]`

Against that, there **is** genuine new procedural pain — more than in 2022, not less. Georgia introduced mandatory work authorisation for *all* working foreigners including self-employed 1%-tax freelancers on 1 March 2026, with a hard 1 January 2027 deadline. Armenia's entire Law on Foreigners is being replaced (quota system, e-platform, biometric cards) effective 1 November 2026. Kazakhstan added a Kazakh-language exam, a points questionnaire and a ~5.7m KZT financial threshold to residence permits in 2026. Serbia raised the presumed-income basis for IT paušal freelancers in 2026 and rejections are up ~6x. Banking has become materially harder everywhere following the European Commission's 3 December 2025 addition of Russia to the high-risk AML list.

So the honest picture is: **rising pain, falling population, and — in three of four countries — an already-crowded service layer.** The rank order below reflects that.

**Ranking: 1. Georgia · 2. Serbia · 3. Kazakhstan · 4. Armenia — with an overall recommendation not to pivot wholesale, and to treat Georgia as a narrow, time-boxed, single-wedge experiment rather than a market entry.**

---

## 1. Georgia

### 1.1 Demand signal / market size

| Metric | Value | Year | Source | Label |
|---|---|---|---|---|
| Foreign citizens resident in Georgia | 133,857 (3.4% of population) | 2024 census | [Geostat via OC Media](https://oc-media.org/georgian-census-shows-mass-increase-in-russians-indians-other-foreigners/) | `[HARD]` |
| — of whom Russian citizens | 37,715 | 2024 census | same | `[HARD]` |
| — of whom Indian citizens | 23,925 | 2024 census | same | `[HARD]` |
| — of whom Ukrainian citizens | 11,542 | 2024 census | same | `[HARD]` |
| Russians who arrived in 2022 | ~74,000 | 2022 | [OutRush / The Insider](https://theins.press/en/economics/294913) | `[ESTIMATE]` |
| Russian immigration / emigration | 20,139 in / 19,226 out (net **+913**) | 2025 | [Geostat via Georgia Today](https://georgiatoday.ge/geostat-georgia-posts-positive-migration-balance-in-2025/) | `[HARD]` |
| Total immigration / emigration | 131,501 in (−5.8%) / 114,374 out (−3.2%); net +17,127 | 2025 | same | `[HARD]` |
| Money transfers from Russia | $411m (2021) → $2.1bn (2022) | 2022 | [The Insider](https://theins.press/en/economics/294913) | `[SECONDARY, NBG data]` |
| Property purchases by Russians | 4,520 Russians bought 6,062 properties | 2022 | [The Insider](https://theins.press/en/economics/294913), citing MoJ | `[SECONDARY]` |
| Individual Entrepreneurs registered (all nationalities) | "more than 100,000" | 2025/26 | [IBCCS](https://www.ibccs.ge/post/georgia-s-1-tax-regime-a-guide-to-individual-entrepreneur-and-small-business-status) | `[ESTIMATE]` — marketing claim, no official breakdown by nationality found |

**Retention verdict: plateaued, high-churn revolving door.** The 2025 Russian net figure of +913 on ~39,000 gross movements is the single most important number in this report. The *stock* is roughly stable at ~38k Russians; the *flow* is enormous. Emigration of Russians from Georgia rose sixfold to ~35,000 in 2023 ([Geostat via inosmi summary of Haqqin](https://inosmi.ru/20260610/gruziya-278839521.html)) `[SECONDARY]`.

A churn market is not automatically bad for a *transactional* product (each arrival is a new customer) but it is bad for a *retention/subscription* product, and it means marketing CAC must be paid again every cycle.

**Note the non-Russian segment.** Indians are now the second-largest foreign group (23,925) and growing fast. However reporting indicates this population is largely labour migrants and students, not well-paid IT, and that deportations of Indian nationals rose sharply in 2025 ([The Wire](https://thewire.in/rights/handcuffed-humiliated-deported-the-silent-ordeal-of-indians-in-georgia), [SOVA](https://sovanews.tv/2025/05/09/from-new-delhi-and-karachi-to-tbilisi-who-makes-up-the-new-class-in-georgia/)) `[SECONDARY]`. This segment has high need and low ability to pay — a poor fit for a paid product, a good fit for an NGO/grant-funded one.

**Willingness to pay:** ExpatHub.GE publishes ₾150/hour (~$55) for general legal work and ₾300/hour (~$110) for premium lawyer consultations, plus VAT ([ExpatHub pricing](https://expathub.ge/pricing-services/)) `[HARD — published price list]`. Government fees themselves are low: residence permit 300 GEL (30-day processing) / 450 (20-day) / 600 (10-day), plus ID card 60–150 GEL ([multiple firms, e.g. JustAdvisors](https://en.justadvisors.ge/blog/grazhdanstvo-vnzh-pmzh/vremennii-vnzh-v-gruzii)) `[SECONDARY]`. So the professional-services markup is roughly 3–10x the state fee — that spread is where a product would live.

**Adverse structural note:** the real-estate residency investment threshold rose from $100,000 to $150,000 in March 2026 ([Neginski](https://neginski.com/knowledge-center/how-to-get-residency-in-georgia-through-100000-real-estate-investment)) `[SECONDARY]`, and Georgia's EU accession process was suspended in December 2024 with continuing protests and a "foreign agents" law ([HRW World Report 2026](https://www.hrw.org/world-report/2026/country-chapters/georgia), [AFPC](https://www.afpc.org/publications/articles/georgias-aborted-eu-accession-a-political-crisis)) `[HARD/SECONDARY]`. Georgia's medium-term attractiveness to the "I want an EU path" segment is now effectively zero.

### 1.2 Bureaucratic complexity — **HIGH, and it just spiked**

This is Georgia's strongest argument, and it is new.

**The March 2026 labour migration reform.** Amendments to the Law on Labour Migration and the Law on the Legal Status of Foreigners, plus Resolution No. 70 (adopted 20 February 2026), took effect **1 March 2026**. They require any foreigner without permanent residence who is employed by a Georgian employer, performs paid work, works remotely for a local employer, **or is self-employed**, to obtain a "right to work" approved by the State Employment Support Agency. Employees' authorisation is tied to a specific employer and position; self-employed persons' to a specific field of activity. Working without it carries a **2,000 GEL fine** on employer, employee or self-employed person alike. Self-employed foreigners already operating on 1 March 2026 had until **1 May 2026** before enforcement; labour immigrants already in the ministry database must hold both a work permit and matching residence permit by **1 January 2027**.
Sources: [U.S. Embassy Tbilisi](https://ge.usembassy.gov/new-work-permit-rules-for-foreign-nationals-in-georgia-starting-march-1/), [Andersen in Georgia](https://ge.andersen.com/georgia-work-permits/), [Fragomen](https://www.fragomen.com/insights/new-work-permit-rules-georgia-immigration.html), [Eurofast](https://eurofast.eu/georgias-2026-labour-migration-law-reforms-work-permits-digital-nomads-immigration-compliance/), [OC Media explainer](https://oc-media.org/explainer-what-foreign-nationals-need-to-know-about-georgias-new-labour-laws/) `[HARD — statute + government resolution, corroborated by four independent professional-services firms and a US diplomatic mission]`

**Why this matters for a pipeline product:** this is precisely the shape KI Kompass is built for — a *stateful, deadline-driven, personalised* task chain. There is a population of tens of thousands who (a) previously needed to do nothing, (b) now must complete a multi-step authorisation, (c) face a fine if they don't, and (d) have a fixed 1 January 2027 deadline. It is the single best-defined wedge found anywhere in this research.

**Other pain points:**
- **Banking — the biggest one.** Georgian banks aligned with FATF standards and now require source-of-funds and account-purpose evidence; the National Bank requires per-client risk assessment. TBC Bank is reported to refuse account opening for Russian citizens outright and has warned of closures for sanctions-linked transactions. Rejection reasons documented by practitioners include vague business description and insufficient economic substance. Sources: [Legal.ge](https://legal.ge/en/news/why-banks-reject-accounts-georgia-2026-en), [PB Services](https://pbservices.ge/blog/common-reasons-georgian-banks-refuse-to-open-accounts-for-foreign-nationals/), [Del-Ops](https://www.del-ops.ge/en/blog/tbc-bank-account-rejection-7-hidden-reasons-solutions-2026), [Gegidze](https://www.gegidze.com/post/country-georgia-country-banking-kyc-why-foreign-clients-get), [Free Russia Forum on TBC](https://www.forumfreerussia.org/en/news-en/2023-04-21/large-georgian-bank-tbc-bank-will-close-accounts-of-violators-of-sanctions-against-russia) `[SECONDARY — practitioner reporting; no regulator statistics on rejection rates found]`
- **Tax:** the 1% Small Business Status regime (turnover ≤ 500,000 GEL, 3% above) remains, with construction services excluded from 1 February 2025. Crucially, practitioners now explicitly warn that "the 1% regime does not by itself resolve work permit, labour activity, residence permit, or banking questions" ([TaxRavens](https://taxravens.com/en/georgia/small-business-status), [ExpatHub 2026 update](https://expathub.ge/2026-updates-to-the-special-tax-regimes/)) `[SECONDARY]`. That disaggregation of concerns is exactly what confuses users.
- **Where it is genuinely easy (i.e. no product need):** entry. Citizens of 90–95+ countries get 365 days visa-free, resettable by a border run ([ExpatDen](https://www.expatden.com/georgia/moving-to-georgia/)) `[SECONDARY]`. Company/IE registration is 1–3 business days. Healthcare is private-pay and simple. These steps do not need a guided pipeline.

**Net:** pain concentrated in *work authorisation* and *banking*, not in entry or registration.

### 1.3 Existing solutions — **CROWDED (rating: crowded, arguably saturated)**

Georgia has the most developed expat-services layer of the four. Non-exhaustive list found in a single search pass:

- **Full-service expat firms:** [ExpatHub.GE](https://expathub.ge/) (law/tax/accountancy/real estate, published hourly rates), [Gegidze](https://www.gegidze.com/moving-to-georgia) (since 2017, 300+ clients, payroll/EOR), [ExpatHaus](https://expathaus.ge/category/relocating/), [PB Services](https://pbservices.ge/), [Georgia Assistant](https://georgia-assistant.ge/en/our-services/residence-permit-in-georgia/) (has a dedicated "IT residence permit" product), [RelocationGeorgia.ge](https://www.relocationgeorgia.ge/residency), [Veridia](https://veridia.ge/service/individual-entrepreneur/), [Taxters](https://taxters.com/en/services/regcompany/company-formation-in-georgia-en/), [Georgiafy](https://georgiafy.ge/opening-an-ie-in-georgia-for-foreigners/), [residencepermits.ge](https://www.residencepermits.ge/), [immigration-georgia.com](https://immigration-georgia.com/)
- **International tax/legal:** [Andersen Georgia](https://ge.andersen.com/1-tax-regime/), [Eurofast](https://eurofast.eu/), [IBCCS](https://www.ibccs.ge/), [Fragomen](https://www.fragomen.com/) (global mobility), [Nomos Georgia](https://nomosgeorgia.com/), [Legal Tbilisi](https://legaltbilisi.com/), [Del-Ops](https://www.del-ops.ge/), [Legal Vista](https://legal-vista.com/)
- **Content/SEO portals (the real competitor to an AI assistant):** [Tbilisi Expat](https://tbilisi-expat.com/) (launched Feb 2026 — a *new entrant* doing exactly guide+services), [Register-Company.ge](https://register-company.ge/), [ExpatDen Georgia](https://www.expatden.com/georgia/moving-to-georgia/), [Georgia Expats](https://georgiaexpats.com/guides/moving-to-georgia/)
- **Telegram (Russian-language, dominant channel):** `@GeorgiaRelocated` ("Georgia expats | релокация экспаты в Грузии — IT и не IT"), `@relocation_georgia`, `@expats_ge`, `@Relocats` (IT Relocation), plus city-level chats for Tbilisi, Batumi, Kutaisi. Catalogued at [TGStat relocation tag](https://tgstat.ru/en/tag/relocation) and in [RBC's expat-channel roundup](https://www.rbc.ru/life/news/634fded29a79470760df7e78) `[SECONDARY — subscriber counts not retrievable in this environment]`
- **Cross-country community wikis:** [Guide to the Free World](https://en.wikipedia.org/wiki/Guide_to_the_Free_World) — an NGO founded 22 Feb 2022, ~200,000 members, content hosted on **Notion**, free `[SECONDARY]`. [wiki.private.law](https://wiki.private.law/en) — a multi-jurisdiction knowledge base covering migration, banking and corporate structures across Georgia, Serbia, Kazakhstan `[HARD — the site exists and covers exactly this material]`.
- **Government digital services:** [sda.gov.ge](https://sda.gov.ge/) (Service Development Agency) accepts online residence-permit applications with electronic document upload and remote interviews; renewals can be done from abroad. [my.gov.ge](https://my.gov.ge/) supports qualified electronic signatures (e.g. landlord consent letters). [rs.ge](https://rs.ge/individualentrepreneur-en) handles IE registration and has English pages. `[HARD]` **No public API found.**

**Assessment:** the *information* layer is saturated and free; the *transaction* layer is served by dozens of firms at $55–110/hour. A generic "guide to moving to Georgia" product has no room. The only defensible position is the work-permit compliance wedge, and even there ExpatHub, Andersen, Nomos and Eurofast published explainers within weeks of the law.

### 1.4 Language / channel / payments

- **Languages required:** Russian (primary — the Russian/Belarusian relocant cohort), English (Western nomads, Indian community, and the language most official pages are already available in). Georgian is needed for source documents but the state publishes English versions of most foreigner-facing content.
- **Channel:** Telegram is dominant for the Russophone cohort; web/SEO dominant for the Anglophone cohort. A web product with a Telegram front-end is the realistic shape.
- **Payments — a real constraint.** **Stripe does not support Georgia as a merchant country and never has** ([Stripe global availability](https://stripe.com/global), [OneSafe](https://www.onesafe.io/blog/does-stripe-work-in-georgia)) `[HARD]`. Local options are [Payze](https://ycombinator.com/companies/payze) (YC-backed, Georgian) and the two banks' own gateways (TBC, Bank of Georgia). Russian-issued Mir and UnionPay cards are increasingly unusable abroad ([Izvestia](https://iz.ru/en/node/1814520)) `[SECONDARY]` — so the practical rails for this audience are locally-issued cards, USDT/crypto, or Telegram Stars / [Tribute](https://tribute.tg/) (Telegram's monetisation layer, ~30% take rate) `[SECONDARY]`. **Budget real engineering time for payments; this is not a Stripe-and-done market.**

### 1.5 Feasibility for a small team

- **Source stability: good.** sda.gov.ge, rs.ge, my.gov.ge all publish English. matsne.gov.ge holds consolidated legislation. `[HARD]`
- **Rate of change: very high.** Two major regime changes in 2026 alone (labour migration March, investment threshold March), plus 2025 SBS carve-outs. A grounded-AI product would need a real content-ops cadence, not quarterly refreshes.
- **API access: none found.** Assume scraping + human curation.
- **Political risk: elevated.** EU accession suspended, foreign-agents law, sustained protests, deportation of foreign nationals rising. A product whose users are foreigners in Georgia is exposed to policy volatility, and possibly to the foreign-agents regime itself if it is grant-funded.

---

## 2. Serbia

### 2.1 Demand signal / market size

| Metric | Value | Year | Source | Label |
|---|---|---|---|---|
| Russians who entered Serbia since Feb 2022 | >300,000 (some reports 370,000) | 2022–24 | [Global Citizen Solutions](https://www.globalcitizensolutions.com/serbia-residence-permit-for-russian-citizens/), [Moscow Times via Serbian Monitor](https://www.serbianmonitor.com/en/) | `[ESTIMATE]` |
| Russian TRP applications, 24 Feb 2022 – 31 Dec 2024 | 73,197 submitted; **67,236 approved** (>90%) | 2022–24 | [IOM/Serbia MoI statistics report](https://serbia.iom.int/sites/g/files/tmzbdl1126/files/documents/RESOURCES/immigration-of-foreign-nationals-in-the-republic-of-serbia_eng.pdf) | `[HARD]` |
| — by year | 20,270 (2022) → 24,704 (2023) → **28,223 (2024)** | | same | `[HARD]` |
| Russians holding valid temporary residence | just over **48,000** | Jan 2025 | same | `[HARD]` |
| Rejections of Russian TRP applications | 309 (2022) → 245 (2023) → **1,465 (2024)** | | same | `[HARD]` |
| Estimated resident Russian population | 80,000–110,000 | 2025 | [REUNIR](https://reunir-horizon.eu/against-the-war-and-putin-political-views-of-the-russian-community-in-serbia/) | `[ESTIMATE]` |
| Russian-owned companies registered | 2,128 | 2024 | [bne IntelliNews](https://www.intellinews.com/russian-owned-businesses-in-serbia-surge-to-2-128-in-2024-338975/) | `[SECONDARY, APR data]` |
| Russian sole traders (preduzetnici) active | 6,976 (Sep 2023) → **7,290** (2024) | | [European Policy Centre via Moscow Times](https://www.themoscowtimes.com/2024/02/02/russian-entrepreneurship-in-serbia-booms-as-wartime-emigres-settle-down-a83812) | `[SECONDARY]` |
| New businesses registered by Russians (cumulative) | ~9,000 | by end 2023 | APR via [Serbian Monitor](https://www.serbianmonitor.com/en/russians-who-arrived-in-serbia-recently-have-set-up-over-1000-companies/) | `[SECONDARY]` |
| Company closures by Russian owners | 25 (2023) → 66 (2024) | | [serbia-business.eu](https://serbia-business.eu/serbia-business-recent-economy-companies-russian-citizens/) | `[SECONDARY]` |
| Share of Russians in Serbia who have left | ~16% | early 2025 | [OutRush 4th wave](https://outrush.io/report_march_2025_eng) | `[SECONDARY — survey]` |
| Single Permits (residence+work) positively resolved | 41,319 since portal launch Feb 2024 | to Jan 2025 | [srbija.gov.rs](https://www.srbija.gov.rs/vest/en/242632/41319-residence-work-permits-issued-to-foreign-citizens-in-serbia.php) | `[HARD — government]` |
| Expected annual work permits | ~100,000/year; threshold crossed 2025 | 2025 | [SEECAP](https://www.seecap.com/en/blog/wp-100k.html), [China-CEE Institute briefing](https://china-cee.eu/2026/04/20/serbia-monthly-briefing-from-emigration-to-immigration-serbias-emerging-model-of-labor-import/) | `[SECONDARY]` |

**Retention verdict: the best of the four — "anchoring", not transit.** OutRush's typology finds that the 2022–23 "transit" model gave way to a growing "anchoring" share in 2024–25, and that Serbia is the **most popular second-country destination** for Russians who first left elsewhere ([OutRush](https://outrush.io/report_march_2025_eng)) `[SECONDARY]`. Rising TRP applications every year through 2024 corroborate this. Fewer than 10% of Russian emigrants overall have returned to Russia ([The Bell](https://en.thebell.io/are-russias-war-emigrants-heading-home/)) `[SECONDARY]`.

**But note the composition trap.** Serbia's headline work-permit growth (toward 100,000/year) is driven by **labour import from Nepal, India, Turkey, China, Egypt and now Ghana** — construction and services, not well-paid IT ([China-CEE briefing](https://china-cee.eu/2026/04/20/serbia-monthly-briefing-from-emigration-to-immigration-serbias-emerging-model-of-labor-import/)) `[SECONDARY]`. Do not read the 100k number as your addressable market. The IT-relocant segment is the ~48,000 Russians with TRP, minus attrition.

**Willingness to pay:** state fees are trivial — ~420 RSD submission + ~22,700 RSD issuance (~€180 total). Agency packages for residence-via-company-formation start around **€3,500** ([iWorld](https://iworld.com/en/programs/residence-permit-serbia)) `[HARD — published price]`. Again a very large markup over state cost, meaning the segment demonstrably pays for guidance.

### 2.2 Bureaucratic complexity — **MEDIUM. Partly solved by the state already.**

Serbia has done the thing that most undermines a pipeline product: **it built the pipeline.**

- **The Single Permit.** Since February 2024, applications for a combined residence-and-work permit are submitted **exclusively electronically** via [welcometoserbia.gov.rs](https://welcometoserbia.gov.rs), which issues a single biometric card, resolves applications **within 15 days**, and can be used by the foreigner or the employer. Temporary residence is now granted for **up to 3 years** (previously 1). ([Government of Serbia](https://www.srbija.gov.rs/vest/en/242632/41319-residence-work-permits-issued-to-foreign-citizens-in-serbia.php), [Welcome to Serbia — Single Permit](https://welcometoserbia.gov.rs/), [Zunic Law](https://zuniclaw.com/en/unified-permit-serbia/)) `[HARD]`
- **Tax is digitised too:** paušal decisions are delivered electronically via the **ePorezi** portal ([Creative Finance](https://creativefinance.rs/en/flat-rate-entrepreneurs-receive-new-tax-decisions-for-2026/)) `[SECONDARY]`.

**Remaining real pain:**
- **Paušal recalculation, 2026.** The government updated the presumed-income methodology, raising tax bases specifically for IT, consulting and digital services. IT/consulting freelancers in Belgrade now pay roughly **RSD 30,000–60,000/month (~€250–500)** regardless of actual earnings, under a RSD 6m (~€50,000) annual ceiling ([knjigovodstvo24](https://knjigovodstvo24.com/en/serbia-for-it-freelancers/), [FreelancerCalculator](https://freelancercalculator.com/serbian-freelancer-tax-lump-sum-2025/)) `[SECONDARY]`. This is a genuine, recurring, personalised-calculation problem — good product surface.
- **Renewals are now the hard part.** Practitioners report tightened requirements to prove real business activity at renewal, with refusals for zero-turnover entities, and stricter treatment of family reunification (financial capacity for 5 years forward) ([wiki.private.law](https://wiki.private.law/serbia-residence), [v-serbii.com](https://v-serbii.com/documents/vnzh-extension)) `[SECONDARY — practitioner]`. The 6x jump in rejections (245→1,465) is `[HARD]` corroboration.
- **Banking.** Serbian banks began blocking/closing Russian citizens' accounts — including for holders of Serbian residence permits — following the European Commission's 3 December 2025 decision to add Russia to the high-risk AML list ([bne IntelliNews](https://www.intellinews.com/armenia-orders-its-banks-to-block-payments-that-dodge-russia-sanctions-461139/), [UAWire](https://uawire.org/eu-blacklist-prompts-armenia-and-serbia-to-cut-off-russian-banking-clients), [Balkanweb](https://www.balkanweb.com/en/)) `[SECONDARY]`. Conversely, holders of an approved TRP + Serbian ID report straightforward multi-currency account opening ([RelocationSerbia](https://www.relocationserbia.com/opening-bank-account-serbia-foreigner-guide)) `[SECONDARY]` — so residence status is the gate, and the pipeline ordering matters.
- **Citizenship is a trap, and it is politically live.** Serbia has stalled naturalisation for ordinary Russians while granting 200+ "in the interests of the republic" passports to Kremlin-linked elites; **20+ people who renounced Russian citizenship in reliance on a Serbian grant have been left stateless** for six months to two years ([Balkan Insight, 4 Dec 2025](https://balkaninsight.com/2025/12/04/serbia-is-stalling-citizenship-for-some-russians-leaving-them-stateless/), [Novaya Gazeta Europe](https://novayagazeta.eu/articles/2025/05/27/stateless-in-serbia-en), [Meduza](https://meduza.io/en/news/2025/05/22/over-20-russian-born-residents-left-stateless-under-apparent-serbian-naturalization-ban)) `[SECONDARY — well-corroborated]`. **A product that advises on this path carries genuine liability.** Flag as an explicit product-safety constraint.
- **No digital nomad visa exists.** Despite widespread marketing to the contrary, Serbia has no dedicated DNV; the practical route is a TRP based on self-employment/company formation ([Citizen Remote](https://citizenremote.com/visas/serbia-digital-nomad-visa/), [Lawyer Serbia](https://lawyerserbia.com/en/serbia-digital-nomad/)) `[SECONDARY]`. Correcting this widespread misinformation is, in itself, user value.
- **Where it is genuinely easy:** entry (visa-free for Russians for 30 days), company registration (fast, APR), the Single Permit itself.

### 2.3 Existing solutions — **CROWDED, lawyer-shaped**

- **Law firms with productised offerings:** [Zunic Law](https://zuniclaw.com/en/russians-moving-to-serbia/), [Injac Attorneys](https://injac.rs/serbia-residence-permit/), [NCR Lawyers](https://ncrlawyers.com/residence-permit-in-serbia-procedure/), [LawyerSerbia](https://lawyerserbia.com/), [LawyersSerbia](https://lawyersserbia.com/), [LLD Advokati](https://lld-advokati.rs/en/blog/registering-entrepreneur-in-serbia/), [immigratetoserbia.com](https://immigratetoserbia.com/residence-permit-serbia/)
- **Relocation agencies:** [Relocation.rs](https://relocation.rs/en/), [RelocationSerbia.com](https://www.relocationserbia.com/), [iWorld](https://iworld.com/en/programs/residence-permit-serbia) (€3,500+), [Matrix Mobility](https://matrixmobility.com/), [residencepermitserbia.rs](https://residencepermitserbia.rs/)
- **Accounting/paušal specialists (the recurring-revenue layer):** [knjigovodstvo24](https://knjigovodstvo24.com/en/serbia-for-it-freelancers/), [Creative Finance](https://creativefinance.rs/), [FreelancerCalculator.com](https://freelancercalculator.com/serbian-freelancer-tax-lump-sum-2025/) — note this last one is *already a free calculator product* for exactly the paušal problem.
- **Russian-language community sites:** [v-serbii.com](https://v-serbii.com/) ("Сербия для своих"), [legkostore.rs](https://legkostore.rs/), [wiki.private.law](https://wiki.private.law/serbia-residence)
- **Government:** [welcometoserbia.gov.rs](https://welcometoserbia.gov.rs) (MoI portal, EN+SR, full e-application), [eUprava](https://euprava.gov.rs), [ePorezi](https://eporezi.purs.gov.rs). Serbia also runs [welcometoserbia.org](https://welcometoserbia.org/en/), an information portal. `[HARD]`
- **Telegram:** active Russian-language Serbia/Montenegro relocation and IT-hub chats, catalogued via [TGStat](https://tgstat.ru/en/tag/relocation) and [vc.ru's country-by-country channel index](https://vc.ru/migration/377590-kuda-i-kak-emigrirovat-bolshaya-podborka-ssylok-chatov-i-kanalov-s-razbivkoi-po-stranam) `[SECONDARY]`.

**Assessment: crowded, and the state occupies the highest-value ground.** The Single Permit portal already delivers a guided, deadline-bearing, stateful application flow for free, in English. The residual product space is (a) *deciding* which route applies to you, (b) paušal tax optimisation and annual recalculation, (c) renewal-risk management. That is a narrower, more advisory product than KI Kompass currently is.

### 2.4 Language / channel / payments

- **Languages: Serbian is mandatory** for primary sources and most document handling (certified translations required); Russian for the target cohort; English for the government portal and the international-hire segment. That is a **three-language content burden** — the heaviest of the four.
- **Channel:** Telegram + web. Serbia's cohort is more "settled" than Georgia's, so web/email retention is more plausible here than anywhere else in this set.
- **Payments:** Serbia is better than Georgia (local acquiring is mature, RSD/EUR), but Stripe support is limited and the Russian-card problem is identical. Same conclusion: local acquiring, crypto, or Telegram rails.

### 2.5 Feasibility for a small team

- **Source stability: good.** welcometoserbia.gov.rs, MoI, APR, Poreska Uprava all publish. IOM/EU-funded [migration statistics reports](https://serbia.iom.int/sites/g/files/tmzbdl1126/files/documents/RESOURCES/immigration-of-foreign-nationals-in-the-republic-of-serbia_eng.pdf) give clean annual data. `[HARD]`
- **Rate of change: moderate.** The big reform (2023 amendments, effective Feb 2024) is done and bedded in; 2026 changes are incremental (paušal methodology).
- **API access: none found**, but the state portal being the system of record means a product would be *alongside* it, not integrating with it.
- **Political/liability risk: moderate-to-high on the citizenship path specifically.** See statelessness above.

---

## 3. Kazakhstan

### 3.1 Demand signal / market size

| Metric | Value | Year | Source | Label |
|---|---|---|---|---|
| Russians arriving | ~146,000 (largest single destination that year) | 2022 | [OutRush / The Insider](https://theins.press/en/economics/294913) | `[ESTIMATE]` |
| РВП (temporary residence) issued to Russians | 138,259 → 112,685 → 77,542 → **69,894** | 2022→2025 | MVD RK via [Lada.kz](https://www.lada.kz/kazakhstan-news/151892-vnzh-i-grazhdanstvo-mvd-kazakhstana-raskrylo-dannye-po-migratsii-rossiian.html) | `[SECONDARY, citing MVD]` |
| РВП, Q1 2026 | 13,989 | 2026 | same | `[SECONDARY]` |
| ВНЖ (residence permit) issued to Russians | 9,761 (2024) → **8,148 (2025)**, −17%; third straight annual fall | 2025 | [Radio Svoboda](https://www.svoboda.org/a/chislo-rossiyan-s-vnzh-v-kazahstane-snizhaetsya-tretiy-god-podryad/33740712.html) | `[SECONDARY]` |
| Russian IT specialists relocated to Astana | ~4,000 | 2022–24 | [Times of Central Asia](https://timesca.com/kazakhstan-adds-over-4000-new-it-companies-in-two-years-amid-tech-boom/), [Leinonen](https://leinonen.eu/kaz/news/astana-it-hub-growth-accelerates-with-relocating-businesses/) | `[ESTIMATE]` |
| Astana Hub participant companies | 2,100+ (500+ with foreign participation; 1,700+ residents) | 2025/26 | [Astana Hub](https://astanahub.com/en/article/it-ryvok-kazakhstana-astana-hub-predstavil-kliuchevye-pokazateli-ekosistemy) | `[HARD — operator]` |
| Share of Astana Hub residents with Russian founders/capital | ~30% | | [Leinonen](https://leinonen.eu/kaz/news/astana-it-hub-growth-accelerates-with-relocating-businesses/) | `[ESTIMATE]` |
| Astana Hub participant revenue / IT exports | $1.7bn revenue; $634.6m of Kazakhstan's ~$1bn IT exports | 2025 | [Astana Times](https://astanatimes.com/2026/03/kazakhstans-it-exports-via-astana-hub-exceeds-680-million/) | `[SECONDARY]` |
| Registered IT companies (all) | 18,600+ (+16% over 3 years) | end 2024 | [Times of Central Asia](https://timesca.com/kazakhstan-adds-over-4000-new-it-companies-in-two-years-amid-tech-boom/) | `[SECONDARY]` |
| **Neo Nomad (B12-1) + Digital Nomad Residency (B9-1) applications** | **270+ from 20+ countries in first two months** | 2025 | [Astana Hub](https://astanahub.com/en/article/nomad-visa-kazakhstan-stanovitsia-novym-napravleniem-dlia-tsifrovykh-kochevnikov), [Immigrant Invest](https://immigrantinvest.com/insider/kazakhstan-launched-digital-nomad-visa/) | `[HARD — programme operator]` |
| OutRush 2025 survey composition in Kazakhstan | 4% of respondents | 2025 | [OutRush](https://outrush.io/report_march_2025_eng) | `[SECONDARY — sample, not population]` |

**Retention verdict: steep, sustained decline.** Kazakhstan was overwhelmingly a **transit country** in 2022 — first stop out of Russia, then onward to Georgia, Serbia, Armenia or the EU. The РВП series (a ~50% fall from the 2022 peak) is the clearest downtrend in this report. The two flagship visas designed to attract IT talent have produced **270+ applications** — a number so small it should be read as programme signalling rather than demand. The first Digital Nomad Residency recipients were IT professionals from **Algeria and Botswana** ([Astana Times](https://astanatimes.com/2025/09/kazakhstan-announces-first-recipient-of-digital-nomad-residency/)) `[SECONDARY]` — i.e. the programme is not pulling the Russophone IT cohort at all.

**Willingness to pay:** state fees are near-zero (ВНЖ ~612 KZT, ~$1.20) ([migron.kz](https://migron.kz/stati/vnzh-kazakhstana-dlya-rossiyan/)) `[SECONDARY]`. The local agency market (migrantgarant.kz, migron.kz, support-agency.kz, wpk.kz, rvp-kazakhstan.kz, dos-immigration.kz, smart-migration.kz) competes explicitly on being **"significantly cheaper than competitors"** ([rvp-kazakhstan.kz](https://www.rvp-kazakhstan.kz/)) `[SECONDARY]`. That is a price-war market. **Willingness to pay here appears materially lower than in Georgia or Serbia** — I could not find any Kazakhstan relocation package advertised near the €3,500 Serbian or $110/hr Georgian levels.

### 3.2 Bureaucratic complexity — **HIGHEST of the four, and getting worse**

Kazakhstan wins on pain and loses on everything else.

- **The 2026 residence-permit overhaul (pilot through end-2026).** Applicants must now: pass an online **KAZTEST Kazakh-language exam at A1** (in force since 13 February 2026; there are reports of a push toward B2 — [Meduza, 13 Apr 2026](https://meduza.io/en/news/2026/04/13/report-kazakhstan-raises-kazakh-language-bar-for-residency-permits-to-b2-russians-say)); complete a **scored questionnaire** (age, education, languages, work/study history, competencies, health) with a minimum points threshold; hold **≥5.7 million KZT (~$11,000–12,000)** in a bank account; undergo an **interview with security services**; and provide a **departure permit from their country of citizenship**. Sources: [internationalinvestment.biz](https://internationalinvestment.biz/en/migration/7750-new-rules-for-kazakhstan-residency-permits-2026-language-points-system-and-financial-threshold.html), [Charter'97](https://charter97.org/en/news/2026/2/24/674811), [Censor.net](https://censor.net/en/news/3610265/changes-for-russians-in-kazakhstan-knowledge-of-the-language-is-required), [dos-immigration.kz](https://dos-immigration.kz/en/news/changes-to-the-rules-for-obtaining-residence-permits-for-foreign-citizens-in-kazakhstan/) `[SECONDARY — multiple independent, consistent]`
- **New registration regime from 1 July 2026.** Automatic registration on arrival at major airports/checkpoints; otherwise registration with internal affairs within **30 calendar days** via the Migration Police Information System, requiring the *host* to electronically confirm or decline. ([Envoy Global](https://www.envoyglobal.com/news-alert/kazakhstan-government-clarifies-registration-rules/), [Erickson Immigration Group](https://eiglaw.com/?p=14072)) `[SECONDARY — global-mobility firms]`
- **Banking friction is structural.** Since **January 2025** an IIN (tax number) can no longer be obtained at Kazakh embassies/consulates in Russia and Belarus — you must attend a Population Service Centre in person ([f-chain](https://f-chain.com/kazakhstan-new-possibilities-of-obtaining-iin-for-foreigners-in-2025/)) `[SECONDARY]`. Under **Resolution No. 96 (in force 19 January 2025)**, payment cards for non-residents are issued for a maximum of **12 months** — so every non-resident re-does card issuance annually. Kaspi suspended non-resident card issuance 19 Jan – 3 Feb 2025 before resuming on the 12-month term ([internationalinvestment.biz](https://internationalinvestment.biz/en/analytics/5299-kazakhstan-banks-halt-issuance-of-cards-to-foreigners.html), [wiki.private.law](https://wiki.private.law/en/kaspi-bank)) `[SECONDARY]`. Kaspi Gold for non-residents requires in-person attendance with IIN, local SIM and (for Russians/EAEU) a border stamp — no remote path.
- **Where it is genuinely easy (removing product need):** **EAEU citizens (Russians, Belarusians, Armenians, Kyrgyz) do not need a work permit** to work in Kazakhstan. That deletes the single biggest pain point for the primary target cohort — the opposite of Georgia's situation. Also, egov.kz is genuinely capable (see below).
- **Positive-but-tiny:** Neo Nomad (B12-1, 1 year, $3,000/month income proof) and Digital Nomad Residency (B9-1, **10 years**, no income requirement, pilot from March 2025) are well-designed on paper and run through Astana Hub ([Fragomen](https://www.fragomen.com/insights/kazakhstan-digital-nomad-visa-introduced.html), [Astana Times, Feb 2025](https://astanatimes.com/2025/02/kazakhstans-three-new-visa-categories-open-doors-for-professionals-entrepreneurs/)) `[SECONDARY]`.

### 3.3 Existing solutions — **THIN (the most open space of the four)**

- **Local migration agencies:** [MigrantGarant](https://migrantgarant.kz/), [Migron](https://migron.kz/), [S-Agency](https://support-agency.kz/), [WPK](https://new.wpk.kz/), [rvp-kazakhstan.kz](https://www.rvp-kazakhstan.kz/), [DOS Immigration](https://dos-immigration.kz/), [Smart Migration](https://smart-migration.kz/) — small, Almaty/Astana-based, Russian-language, price-competitive, low digital sophistication. No productised SaaS found.
- **Institutional:** [Astana Hub](https://astanahub.com/en) runs its own onboarding, verification and content for IT companies and nomads — well-funded, English+Russian, and effectively a state-backed competitor for the *company* segment (though not for the individual life-admin segment).
- **Government digital services — strong.** [egov.kz](https://egov.kz/cms/en) offers **18 service types for entry/citizenship and 13 for going abroad**, with dedicated English pages for [temporary residence permits](https://egov.kz/cms/en/services/for_foreigners/00203002_mvd), [IIN generation for foreigners](https://egov.kz/cms/en/services/for_foreigners/pass011_mvd), and [permanent residence for foreign IT specialists](https://egov.kz/cms/en/services/for_foreigners/009pass_mvd). Applications are signed with EDS or SMS code; there is an eGov Mobile app. `[HARD]`
- **Telegram:** present but noticeably thinner than the Georgia/Serbia ecosystems in everything retrieved here. Kazakhstan appears in cross-country indexes ([vc.ru](https://vc.ru/migration/377590-kuda-i-kak-emigrirovat-bolshaya-podborka-ssylok-chatov-i-kanalov-s-razbivkoi-po-stranam), [wiki.private.law](https://wiki.private.law/en)) rather than having a dominant dedicated ecosystem. `[ESTIMATE — low confidence, see open questions]`

**Assessment: thin.** This is the clearest whitespace in the set. It is thin for a reason: the paying population is small and shrinking, EAEU status removes the work-permit pain, and egov.kz already covers a lot.

### 3.4 Language / channel / payments

- **Languages:** Russian is the working language and remains dominant. **Kazakh is now a compliance requirement** (KAZTEST A1), which is itself a product opportunity (exam prep/tracking) but also a content burden. English is available on egov.kz and Astana Hub.
- **Channel:** Telegram + web; Kaspi.kz is the dominant super-app for anything financial, and any consumer product in Kazakhstan competes for attention with it.
- **Payments:** Kaspi dominates domestic payments; a foreign-issued-card product will underperform. Non-resident cards expire annually, which creates subscription-billing failure modes.

### 3.5 Feasibility for a small team

- **Source stability: good — the best of the four.** [egov.kz](https://egov.kz/cms/en) publishes structured service pages in EN/RU/KZ, and [adilet.zan.kz](https://adilet.zan.kz/eng/docs/V1500012880) publishes consolidated legislation **in English**. `[HARD]`
- **Rate of change: very high.** Resolution No. 96 (Jan 2025), IIN consular suspension (Jan 2025), KAZTEST requirement (Feb 2026), residence-permit pilot (2026), registration rules (Jul 2026). Five material changes in eighteen months, with the residence-permit rules explicitly *provisional* until end-2026 — meaning they will change again.
- **API access: none found**, though egov.kz's structured service catalogue is the most scrape-friendly of the four.

---

## 4. Armenia

### 4.1 Demand signal / market size

| Metric | Value | Year | Source | Label |
|---|---|---|---|---|
| Russians who relocated to Armenia | ~110,000 | 2022 | Armenian authorities via [ISPI](https://www.ispionline.it/en/publication/how-russian-migration-fuels-armenias-it-sector-growth-151311) / [APRI](https://apri.institute/how-russian-migration-fuels-armenias-it-sector/) | `[ESTIMATE]` |
| Russians remaining | up to ~60,000 | Oct 2023 | same | `[ESTIMATE]` |
| Russian programmers / IT companies said to have moved | ~50,000 / ~2,000 | 2022–23 | [Kursiv](https://kz.kursiv.media/en/2026-01-30/engk-yeri-how-russian-tech-talent-is-driving-armenias-unexpected-economic-boom/) | `[ESTIMATE — widely repeated, almost certainly inflated; see contradiction below]` |
| **Foreign nationals officially employed in Armenian IT** | **5,924** (84% = 4,949 Russian; 94% arrived post-Feb 2022) | ~2024 | [APRI Armenia](https://apri.institute/how-russian-migration-fuels-armenias-it-sector/) | `[SECONDARY — official employment data]` |
| IT-sector taxpayers | 10,674 (end 2023) → **−1,320 (−12.4%) in H1 2024** | 2024 | [JAMnews](https://jam-news.net/armenias-it-sector/) | `[SECONDARY — State Revenue Committee]` |
| IT-sector employment | 36,773 (2023) → **34,814 (2024)**, −5.4% | 2024 | same | `[SECONDARY]` |
| Employees in foreign-owned IT companies | 6,301 → **6,033** | to mid-2024 | [arkatelecom](https://arkatelecom.am/en/news/regulator/there_is_a_noticeable_outflow_of_it_specialists_from_armenia/) | `[SECONDARY]` |
| IT sector output growth | +25.6% in 2026, but **employees +1.7%, wages +0.4%** | 2026 | Finance Minister via [arkatelecom](https://arkatelecom.am/en/news/telecom/armenias-it-sector-output-grew-by-25-6-in-2026-but-wage-growth-was-insignificant-finance-minister/) | `[SECONDARY — government]` |
| Money transfers from Russia | $856m (2021) → $1.75bn (2022) | 2022 | [The Insider](https://theins.press/en/economics/294913) | `[SECONDARY, CBA]` |
| OutRush 2025 survey composition in Armenia | 5% of respondents | 2025 | [OutRush](https://outrush.io/report_march_2025_eng) | `[SECONDARY — sample, not population]` |

**Note the contradiction, because it matters.** The "50,000 Russian programmers moved to Armenia" figure is repeated constantly in press and marketing, but the official employment data shows **5,924 foreign nationals in the whole IT sector**. Even allowing for self-employed and remotely-employed people outside that count, the order-of-magnitude gap means **the addressable market is in the single-digit thousands, not the tens of thousands.** Plan against ~5,000–10,000, not 50,000. `[ESTIMATE — my reconciliation of the two figures]`

**Retention verdict: clear, acknowledged outflow.** Armenia's regulator states plainly that IT specialists and companies that arrived in 2022–23 "are now moving to more developed and competitive countries" ([arkatelecom](https://arkatelecom.am/en/news/regulator/there_is_a_noticeable_outflow_of_it_specialists_from_armenia/)) `[SECONDARY]`. Drivers: dram appreciation crushing export margins, Yerevan cost of living now "commensurate with Warsaw or Tallinn", and eroding tax benefits versus improving offers next door ([EVN Report](https://evnreport.com/creative-tech/armenias-tech-labor-market-faces-a-triple-shock/), [EADaily](https://eadaily.com/en/news/2024/09/06/country-of-preferred-choice-departure-of-russian-relocators-will-upset-armenia)) `[SECONDARY]`. The 2026 output growth of +25.6% with +1.7% headcount confirms value is concentrating in a few large taxpayers, not in a growing worker population.

**Willingness to pay:** government/translation/state fees around **200,000 AMD** (~$500) as pass-through; agencies price bespoke ([Relocation2Armenia](https://www.relocation2armenia.com/eng/residence-permit), [Capeto Estate](https://capetoestate.com/relocate-to-armenia/)) `[SECONDARY]`. No published package pricing comparable to Serbia's €3,500 was found.

### 4.2 Bureaucratic complexity — **MEDIUM-HIGH, about to reset entirely**

- **The whole Law on Foreigners is being replaced.** Originally scheduled for **1 August 2026**, implementation was **delayed to 1 November 2026**. Changes: an **annual quota** on residence statuses (applications refused once the quota is exhausted); applications **exclusively** via a unified electronic platform; a new dedicated **work visa** (employers no longer need to prove no Armenian is available); **biometric residence cards** requiring personal presence in Armenia; **abolition of the "Special Residence Status" / Special Passport** (the 10-year permit used by repatriates and some investors); and **increased fees**. Sources: [EY Armenia law alert](https://www.ey.com/en_am/technical/tax-and-law-alerts/amendments-to-the-ra-law-on-foreigners), [Fragomen](https://www.fragomen.com/insights/armenia-significant-immigration-law-reforms-forthcoming.html), [Vardanyan & Partners](https://armenian-lawyer.com/uncategorized/armenias-immigration-law-overhaul-effective-august-2026/), [Intermark Relocation](https://intermarkrelocation.com/news/immigration/armenia-major-reform-ahead/), [Sunday Guardian](https://sundayguardianlive.com/world/armenias-new-law-on-foreigners-what-was-set-to-change-from-august-1-2026-why-the-rules-were-delayed-who-will-be-affected-and-whats-new-250939/) `[HARD — statute, corroborated by Big Four and two global mobility firms]`
  - **A quota system is a demand-side cap on your own market.** This is the most product-hostile change in the entire report: it puts a hard ceiling on new arrivals and makes outcomes non-deterministic (you can do everything right and still be refused because the quota ran out). A "deadline-driven pipeline" promising a successful outcome is hard to build on top of a lottery.
- **Tax regime already reset once.** The IT-certificate benefit scheme was abolished; **from 1 January 2025 no new IT certificates can be issued.** It was replaced by the Law on State Support of the High-Tech Sector (adopted **4 December 2024**, in force **1 Jan 2025 – 31 Dec 2031**): 1% turnover tax for companies with turnover ≤115m AMD (~$300k), partial income-tax cashback for hiring foreign IT specialists and for new hires/retraining. ([ArmGate](https://armgate.am/docs/it-sertifikat/obzor-zakona-ob-it-2025-novye-perspektivy-dlya-vysokotehnologichnogo-sektora-armenii), [WCR Consulting](https://wcr-consulting.com/blog/2026/04/21/it-lgoty-armeniya-2025-2031/), [EasyLife.am](https://www.easylife.am/)) `[SECONDARY — consistent across sources]`
- **Banking — the sharpest deterioration in the region.** Following the European Commission's 3 December 2025 addition of Russia to the high-risk AML list, Armenian lenders began **refusing to open accounts for Russian citizens and closing existing ones**, citing only "internal compliance requirements" — **including for holders of Armenian residence and business permits**. Armenia's regulator ordered banks to block sanctions-circumventing payments. Banks are examining source of capital, ownership structures and payment routing, not just sanctions-list membership. Tightening was still being reported in **August 2026**. Sources: [bne IntelliNews](https://www.intellinews.com/armenia-orders-its-banks-to-block-payments-that-dodge-russia-sanctions-461139/), [ArmBanks.am](https://armbanks.am/en/2025/12/22/269433/), [UNITED24](https://united24media.com/latest-news/banks-in-central-asia-and-balkans-tighten-controls-on-russian-transactions-14507), [UAWire](https://uawire.org/eu-blacklist-prompts-armenia-and-serbia-to-cut-off-russian-banking-clients), Moscow Times 13 Aug 2026 (blocked from direct fetch; reported via [UNN](https://unn.ua/en/news/banks-in-armenia-serbia-kazakhstan-tajikistan-and-oman-block-accounts-of-russians-foreign-intelligence-service)) `[SECONDARY — multiple independent, consistent; note some sourcing traces to Ukrainian state intelligence and should be treated with care]`
- **Where it is genuinely easy:** Armenia is EAEU, so Russians/Belarusians/Kazakhs/Kyrgyz have simplified work rights and 180-day visa-free stays. Company registration is fast. This removes much of the entry-level pain.

### 4.3 Existing solutions — **MODERATE, with a government incumbent**

- **Government runs its own relocation portal:** [hightech.gov.am/relocationtoarmenia](https://hightech.gov.am/relocationtoarmenia/en/) — the Ministry of High-Tech Industry's official English relocation resource. `[HARD]` A state-funded, authoritative, free competitor for exactly your content.
- **Legal/relocation firms:** [Vardanyan & Partners / armenian-lawyer.com](https://armenian-lawyer.com/), [ResidentArmenia](https://residentarmenia.com/en/residence-permit-2026/), [ArmLegal](https://armlegal.am/en/armenia-residency-rules-2026/), [Relocate Armenia](https://www.relocatearmenia.com/), [Relocation2Armenia](https://www.relocation2armenia.com/), [Capeto Estate](https://capetoestate.com/relocate-to-armenia/) (EN/RU/Chinese), [MyReloc](https://myreloc.com/it-certificate/), [EasyLife.am](https://www.easylife.am/), [ArmGate](https://armgate.am/), [DVP Audit](https://dvp-audit.com/relokaciya-biznesa-v-armeniyu), [Intermark Relocation](https://intermarkrelocation.com/)
- **Telegram:** "Армения по-русски" and similar newcomer-help chats; VipRealty for housing; catalogued in [RBC's roundup](https://www.rbc.ru/life/news/634fded29a79470760df7e78) and [telegid.me's Armenia catalogue](https://telegid.me/catalog/armeniya) (83+ Armenia supergroups indexed at [tg-cat.com](https://tg-cat.com/?search=%D0%B0%D1%80%D0%BC%D0%B5%D0%BD%D0%B8%D1%8F&type=supergroup)) `[SECONDARY]`
- **Rating: moderate.** Fewer players than Georgia or Serbia — but that is a *consequence* of the small market, not an opportunity in it.

### 4.4 Language / channel / payments

Russian primary, Armenian for source documents, English for the government portal. Telegram-dominant. Same payments constraints as Georgia (no Stripe, Russian cards impaired, banking access itself now uncertain — which is a *second-order* problem: if your users can't hold an Armenian account, they also struggle to pay you).

### 4.5 Feasibility for a small team

- **Source stability: fair.** hightech.gov.am publishes in English; the migration service and e-gov exist. The 1 November 2026 platform is new and unproven; no API.
- **Rate of change: extreme.** IT-certificate regime abolished Jan 2025 → new high-tech law Jan 2025 → whole Law on Foreigners replaced Nov 2026 (having already slipped once from Aug 2026). Every piece of content you write before November 2026 has a known expiry date.
- **This is the worst content-maintenance-cost-per-addressable-user ratio of the four.**

---

## 5. Comparison table

Scored 1–5. **Higher is always better for the business.** "Competitive whitespace" is scored so that 5 = empty/unserved and 1 = saturated.

| Country | Demand / market size | Bureaucratic pain (product need) | Competitive whitespace | Feasibility for small team | **Total** |
|---|---|---|---|---|---|
| **Georgia** | **3** | **5** | **2** | **4** | **14** |
| **Serbia** | **4** | **3** | **2** | **4** | **13** |
| **Kazakhstan** | **2** | **5** | **4** | **4** | **15** |
| **Armenia** | **2** | **4** | **3** | **2** | **11** |

### Justifications

**Demand / market size**
- **Serbia 4** — largest stable, *anchoring* population (~48,000 Russians with valid TRP, Jan 2025), TRP applications rising every year through 2024, the preferred second-country destination, and demonstrated €3,500 package pricing. The only one of the four where the resident stock was still growing as of the last hard data point.
- **Georgia 3** — comparable stock (37,715 Russians + 23,925 Indians + 11,542 Ukrainians = 133,857 foreigners) and the highest transaction *volume* of any of the four, but net Russian growth of +913 in 2025 means the stock is flat and the flow is pure churn. Volume without accumulation.
- **Kazakhstan 2** — large gross numbers but a 50% decline from peak on РВП, a third consecutive annual fall in ВНЖ, an explicitly transit-shaped 2022 cohort, only ~4,000 IT specialists in Astana, and flagship visa programmes drawing 270 applications. The paying IT segment is small and the agency market competes on cheapness.
- **Armenia 2** — the official figure of 5,924 foreign IT employees contradicts the "50,000 programmers" narrative by an order of magnitude. Sector employment and taxpayer counts both falling. 5% of the OutRush sample.

**Bureaucratic pain (higher = more product need)**
- **Georgia 5** — the March 2026 work-authorisation reform is the single best product wedge found: a brand-new obligation, applying to self-employed 1%-tax freelancers who previously needed nothing, with a 2,000 GEL fine and a hard 1 January 2027 deadline. Plus severe banking friction. Deadline-driven and stateful by construction.
- **Kazakhstan 5** — KAZTEST language exam, points questionnaire, ~$11k financial threshold, security-service interview, departure permit from country of citizenship, annual non-resident card re-issuance, in-person-only IIN. Objectively the most painful. Scored 5 on pain but note the *offset*: EAEU citizens need no work permit, which removes the biggest single pain point for the primary target cohort.
- **Armenia 4** — total statutory reset on 1 Nov 2026, plus the worst banking situation in the region. Docked from 5 because EAEU status removes work-permit pain and because the new **quota system caps the addressable flow** — pain you cannot reliably resolve for the user is worth less than pain you can.
- **Serbia 3** — genuinely reduced by the state. The Single Permit portal is electronic-only, single biometric card, 15-day resolution, 3-year validity. Real residual pain exists (paušal recalculation, renewal scrutiny, 6x rejection increase, banking, statelessness risk) but the core journey is already guided.

**Competitive whitespace (higher = emptier)**
- **Kazakhstan 4** — small local agencies competing on price, no productised SaaS, thinner Telegram ecosystem. The clearest space — though egov.kz is capable and Astana Hub owns the company segment. *Confidence: medium; Telegram could not be surveyed directly.*
- **Armenia 3** — fewer commercial players, but the Ministry of High-Tech Industry runs an official English relocation portal, which is a strong free incumbent.
- **Georgia 2** — saturated. 20+ firms found in one search pass, published hourly pricing, a *new* competitor (Tbilisi Expat) launched February 2026 doing guide-plus-services, mature Telegram ecosystem, and a free 200,000-member Notion wiki covering the region.
- **Serbia 2** — saturated *and* the state occupies the most valuable ground with welcometoserbia.gov.rs. FreelancerCalculator.com already exists as a free tool for the highest-value residual problem (paušal).

**Feasibility for a small team**
- **Georgia 4** — English official sources (sda.gov.ge, rs.ge, my.gov.ge, matsne.gov.ge), online applications already exist. Docked for very high rate of change and elevated political risk (EU accession suspended, foreign-agents law).
- **Kazakhstan 4** — best source availability of all four: egov.kz structured service catalogue in EN/RU/KZ, and adilet.zan.kz publishes legislation **in English**. Docked for five material rule changes in eighteen months and rules explicitly provisional until end-2026.
- **Serbia 4** — clean official sources plus EU/IOM-funded annual migration statistics; the big reform is already bedded in, so the *lowest* rate of change of the four. Docked for a three-language content burden (Serbian + Russian + English) and the citizenship-advice liability.
- **Armenia 2** — worst maintenance-cost-to-market-size ratio. Two complete regime resets inside 24 months, an unproven new platform arriving November 2026, and the smallest verified user base.

**A note on why total score should not decide this.** Kazakhstan tops the additive total (15) purely on pain + whitespace, but scores 2 on demand. For a small team, demand is a *gating* factor, not an averaging one: an empty, painful market with 4,000 IT relocants and a price-war agency sector cannot support a product regardless of how much whitespace exists. Treat demand as a filter first, then rank on the rest.

---

## 6. Recommendation

### 6.1 Headline

**Do not pivot away from Germany/EU toward this region.** Consider *one* narrowly-scoped, time-boxed experiment in **Georgia**, and only if it can be shipped before the 1 January 2027 deadline that makes it interesting.

The strategic reasoning:

1. **The wave is over.** All four markets peaked in 2022–2023. Three are in measurable decline; the fourth (Serbia) is flat-to-slightly-positive with 16% attrition already recorded. You would be entering a shrinking TAM with a product built for a growing one.
2. **The macro-risk is correlated and adverse.** The EC's 3 December 2025 high-risk AML listing of Russia is progressively cutting the target cohort off from banking in Armenia, Serbia and (already) Georgia. A relocation product whose users cannot open bank accounts, cannot receive salary, and cannot pay you with their cards is a product with a broken unit economic model. This risk hits your *customers*, your *value proposition* (banking is the #1 pain), and your *payment rail* simultaneously.
3. **Payments are genuinely broken.** Stripe does not serve Georgia and never has. Russian-issued Mir/UnionPay cards are increasingly unusable. The realistic rails are local acquiring (Payze, bank gateways), crypto (USDT), or Telegram Stars/Tribute at ~30%. This is weeks-to-months of engineering that produces no user value.
4. **Two of the three best-demand markets are saturated**, and in Serbia the incumbent is the government itself, offering the pipeline for free in English with a 15-day SLA.
5. **Germany, by contrast, has a growing inbound population, a stable legal source base, working payment rails, and — crucially — worse government digitisation than Serbia or Kazakhstan.** The Munich MVP's core premise (procedural pain not solved by the state) holds better at home than in three of these four markets.

### 6.2 Ranked order, if you go anyway

**1. Georgia — the only one with a real wedge.**
Not because the market is best (it isn't — Serbia's is), but because there is a *specific, dated, enforceable, personalised* compliance event happening right now that no free government portal handles: the 1 March 2026 "right to work" requirement, with self-employed 1%-tax freelancers newly in scope and a **1 January 2027** hard deadline for already-registered labour immigrants. That is the exact shape of the KI Kompass pipeline.
- **Wedge:** "Do I need a right-to-work permit, and what do I have to do before 1 January 2027?" — a triage flow (employed / self-employed / permanent resident / exempt) feeding a stateful task list with the deadline attached, plus the banking-KYC preparation checklist as the natural second step.
- **Do not** build a general "moving to Georgia" guide. That space is saturated and free.
- **Time-box hard.** The wedge's value expires with the deadline. If you cannot be live and acquiring users by roughly Q4 2026, do not start.
- **Risks:** competitors published explainers within weeks of the law; the political trajectory is deteriorating; you are late by about six months already.

**2. Serbia — best market, worst timing to enter.**
Largest anchoring population, rising applications, demonstrated €3,500 willingness to pay, most stable rules, lowest maintenance burden. But the state built the pipeline, the market is lawyer-served, and it needs three languages. If you enter, the defensible product is **not** the residence pipeline — it is the **paušal tax layer**: annual recalculation under the 2026 methodology, the 6m RSD ceiling, and renewal-risk management ("will my zero-turnover entity be refused?"). That is recurring, personalised, deadline-bearing, and the government portal does not do it.
- **Hard constraint:** do not build citizenship-path guidance. The statelessness situation is documented and ongoing; advising someone to renounce Russian citizenship in reliance on a Serbian grant is a liability you should not accept.

**3. Kazakhstan — right shape, wrong size.**
The most bureaucratic pain, the thinnest competition, the best English-language legal sources (adilet.zan.kz), and the most scrape-friendly government catalogue. If demand were 5x larger this would be the recommendation. It isn't. The IT-relocant population is ~4,000 in Astana, РВП issuance has halved, the flagship visa programmes drew 270 applications, EAEU status removes the work-permit pain for your core cohort, and the local agency market competes on being cheapest. Revisit only if Kazakhstan's Digital Nomad Residency programme shows an order-of-magnitude uptake increase.

**4. Armenia — do not enter.**
Smallest verified addressable market (5,924 foreign IT employees, of whom 4,949 Russian — not the 50,000 the press repeats), falling employment and taxpayer counts, an acknowledged outflow to "more developed countries", the worst banking situation in the region, a government incumbent running the official relocation portal, and two complete regulatory resets inside 24 months with a third platform launching 1 November 2026. Above all: **the new quota system caps the number of residence statuses granted per year**, which caps your market by statute and makes outcomes non-deterministic. There is no version of this that works for a small team.

### 6.3 What would change this conclusion

- Georgia's right-to-work enforcement generating visible mass non-compliance panic in Q4 2026 (would raise Georgia's demand score).
- Kazakhstan's Digital Nomad Residency reaching low thousands of applications rather than hundreds.
- A reversal of the EC high-risk AML listing, or the emergence of a reliable banking channel for this cohort (would remove the correlated macro-risk).
- Serbia formally launching a real digital nomad visa (currently does not exist despite widespread marketing claims) — a new regime always creates a confusion window.
- Evidence that the **Indian** cohort in Georgia and the **Nepali/Indian/Turkish/Egyptian** cohort in Serbia can pay. Both are the actual growth segments in their countries; both are currently assessed as low-ability-to-pay, but that assessment rests on thin evidence and is worth testing directly.

---

## 7. Open questions / evidence gaps

These should be closed before any commitment. In rough priority order:

1. **The Telegram layer was not directly surveyed.** TGStat and Telegram were unreachable from this environment. Subscriber counts, activity levels, existing paid/concierge bots, and monetised private channels per country are unknown. Given that Telegram is the dominant channel in all four markets, **this is the largest single gap in the report** and could change the competition scores materially — especially Kazakhstan's whitespace score of 4, which is my lowest-confidence number. Survey manually.
2. **No official statistic was found for the number of *foreign* Individual Entrepreneurs in Georgia**, only a marketing claim of "100,000+" entrepreneurs overall. This is the closest proxy for Georgia's addressable market and it is currently unmeasured. Request from rs.ge / Geostat.
3. **Willingness-to-pay evidence is published-price-list only**, not transaction data. No conversion rates, no volumes, no churn. The €3,500 (Serbia) and $55–110/hr (Georgia) figures are asks, not realised prices.
4. **The Armenia 50,000-vs-5,924 contradiction** needs a primary-source resolution from the State Revenue Committee.
5. **Every figure in this report was retrieved via search-engine extracts, not rendered pages.** Re-verify against primary sources before use in any external document.
6. **Kazakhstan's KAZTEST level is disputed** — A1 in the official rules (from 13 Feb 2026), with [Meduza reporting a push to B2](https://meduza.io/en/news/2026/04/13/report-kazakhstan-raises-kazakh-language-bar-for-residency-permits-to-b2-russians-say) in April 2026. Confirm the current requirement.
7. **Some banking-restriction reporting traces to Ukrainian state intelligence** (SZRU) via aggregators. The underlying EC high-risk listing is verifiable; the specific claims about account closures should be corroborated against Armenian and Serbian central bank or banking-association statements.
