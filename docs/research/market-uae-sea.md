# Market research — UAE, Vietnam, Thailand

**Scope:** pivot/expansion assessment for KI Kompass (stateful, deadline-driven relocation task
pipeline + AI assistant grounded in official sources), currently a Munich MVP.
**Author:** research agent · **Date:** 2026-08-19
**Sibling docs:** `docs/MVP_GAP_ANALYSIS.md`, `docs/RESEARCH_BRIEF_MANUS.md`

---

## 0. Methodological caveat — read this first

This sandbox's egress proxy **blocked direct page fetches to essentially every non-search domain**
tried, including `u.ae`, `ltr.boi.go.th`, `gulfnews.com`, `imidaily.com`, `fragomen.com` and
`vietnam-briefing.com` (gateway returned 403 on CONNECT). Every URL cited below was surfaced and
summarised through the search tool, not opened and read verbatim by me.

Practical consequences:

- **No primary-source snapshotting was possible.** The `RESEARCH_BRIEF_MANUS.md` ground rules
  ("primary sources only, verbatim quote, PDF snapshot") could **not** be met here.
- Figures attributed to GDRFA Dubai, Thailand's BOI and Vietnam's MOLISA are **reported figures**
  (press release → news outlet → search index). They are almost certainly right in magnitude, but
  before anything is put in front of a customer or an investor, **re-verify against the issuing
  authority**.
- Anything sourced to a business-setup consultancy blog, a visa agency or a "top 10" listicle is
  **marketing content** and is labelled `[ESTIMATE]` or `[VENDOR CLAIM]` below. Prices in
  particular are vendor-quoted and self-serving.

Labels used throughout: `[HARD]` = attributed to a named authority or its press release;
`[REPORTED]` = credible news/professional-services secondary source; `[ESTIMATE]` = commercial blog,
aggregation, or my own inference; `[ANECDOTE]` = forum/community signal.

---

## 1. United Arab Emirates

### 1.1 Demand signal / market size

The UAE is by a wide margin the largest of the three markets, and it is the only one of the three
where the *inflow* numbers are large enough to matter on their own.

| Metric | Value | Period | Source | Label |
|---|---|---|---|---|
| New residency permits issued, Dubai only | **1,051,000+** | H1 2026 | GDRFA Dubai, via [Emirates 24/7](https://www.emirates247.com/uae/dubai-issues-over-1-million-new-residency-permits-66000-golden-visas-in-first-half-of-2026/3677), [ARN](https://www.arnnewscentre.ae/en/news/uae/gdrfa-dubai-processes-over-7-million-entry-and-residency-permits-in-h1-2026/) | [HARD] |
| Residency renewals, Dubai | 910,000+ | H1 2026 | same | [HARD] |
| Entry-permit transactions, Dubai | 5,000,000+ | H1 2026 | same | [HARD] |
| Golden Visas granted, Dubai | **66,000** | H1 2026 | same; [Gulf News](https://gulfnews.com/uae/government/dubai-grants-66000-golden-visas-as-5-year-tourist-visa-surges-1.500608837) | [HARD] |
| Golden Visas granted, Dubai | 158,000 | FY2023 (record year) | [Gulf News](https://gulfnews.com/uae/158000-golden-visas-issued-in-dubai-in-2023-1.102739311) | [HARD] |
| Golden Visas, Dubai | 79,617 (2022), 47,150 (2021) | | [JSB](https://jsb.ae/blog/uae-golden-visa-statistics-and-trends-a-data-driven-analysis/) | [REPORTED] |
| UAE population / expat share | 11.57M, **88.5% expatriate** | May 2026 | [GMI](https://www.globalmediainsight.com/blog/uae-population-statistics/) | [REPORTED] |
| Dubai population | 4.47M, 92% expat; +208k in 2024 (+5.5%) | 2026 | [Gulf News](https://gulfnews.com/uae/dubai-records-fastest-population-growth-in-its-history-surpassing-4-million-residents-1.500258586) | [REPORTED] |
| New companies registered, UAE-wide | ~250,000 (total stock >1.4M) | 2025 | [Dubai.News](https://dubai.news/business/uae-registers-250000-new-companies-in-2025-targets-2-million-by-2035/) | [REPORTED] |
| UAE Pass registered users | **11M+**, 2.6bn digital transactions, 6,000+ services | 2026 | [Digital Dubai](https://www.digitaldubai.ae/apps-services/details/uae-pass) / secondary | [REPORTED] |

**Trajectory: growing, but golden-visa issuance is off its 2023 peak.** H1 2026's 66,000 annualises
to roughly 132,000 — well above every year before 2023 but below the 158,000 record
([IMI Daily](https://www.imidaily.com/mena/dubai-issues-66000-golden-visas-over-1m-new-residence-permits-in-h1-2026/), [REPORTED]).
The *ordinary residency* flow (1.05M new permits in six months in Dubai alone) is the real volume
story and it is not slowing.

**2025–2026 policy changes (all expansionary):**
- Five new Golden Visa categories in 2025: nurses (Dubai Health, 15+ years' service, from 12 May
  2025), educators, digital content creators, e-sports professionals, luxury yacht owners
  ([Envoy Global](https://www.envoyglobal.com/news-alert/the-united-arab-emirates-expands-golden-visa-eligibility/), [Embiz](https://embiz.ae/blog/uae-expands-golden-visa-program-with-5-new-eligible-groups)) [REPORTED].
- Skilled-professional route for data science / AI / healthcare / clean-energy engineering at
  AED 30,000/month minimum salary [REPORTED].
- Property-investor down-payment requirement removed (2024 AED 1M down payment; a further easing
  reported from Feb 2026) [ESTIMATE — vendor sources, verify].
- **Important negative event:** in July 2025 a "nomination-based lifetime Golden Visa for
  AED 100,000" was widely publicised by a Dubai consultancy (Rayad Group) and **flatly denied by the
  ICP**, which stated that Golden Visa applications must be submitted **"exclusively through
  authorised government channels"** and that **"no commercial or consultancy entities are
  recognised as authorised intermediaries."** Rayad apologised
  ([Khaleej Times](https://www.khaleejtimes.com/life-and-living/visa-and-immigration-in-uae/uae-golden-visa-confusion-apology-clarification),
  [Gulf News](https://gulfnews.com/uae/government/uae-denies-rumours-about-lifetime-golden-visa-for-certain-nationalities-1.500191616)) [HARD].
  **This is the single most important regulatory sentence in this whole report for the UAE** — see §1.4.

### 1.2 Willingness to pay — high, and demonstrably paid today

The UAE has a genuinely large *paid* intermediation market. People already pay for this.

| Service | Typical price | Source | Label |
|---|---|---|---|
| Free-zone company setup, single-visa package | AED 11,000–15,000 realistic minimum; licences from AED 5,750–12,900 | [Dubai Business Services](https://www.dubaibusinessservices.com/dubai-company-setup-cost-2026/), [Incorporate.ae](https://incorporate.ae/en/ifza) | [VENDOR CLAIM] |
| Mainland company setup | from AED 34,000 | same | [VENDOR CLAIM] |
| Consultancy service fee on top of government fees | AED 5,000 (lean) → AED 15,000+ (legacy firms) | [Incorpify](https://incorpify.ai/blog/dubai-company-setup-cost-2026) | [VENDOR CLAIM] |
| **PRO services retainer, SME** | **AED 1,500–5,000 / month** | [Noble Core](https://noblecoreventures.com/pro-services-cost-dubai/), [DBS](https://www.dubaibusinessservices.com/pro-services-dubai-business-2026-guide/) | [VENDOR CLAIM] |
| PRO services retainer, large corporate | AED 10,000–20,000 / month | same | [VENDOR CLAIM] |
| Golden Visa: government fee | AED 2,800–3,800 (in-country) / 3,800–4,800 (outside) | [Takween](https://takweenadvisory.ae/en/blog/uae-golden-visa-price-fees-cost) | [VENDOR CLAIM] |
| Golden Visa: PRO/advisory markup | AED 2,000–7,000 | same | [VENDOR CLAIM] |
| Golden Visa: all-in per person | AED 14,000–25,000 | [Ancova](https://ancova-associates.com/insights/uae-golden-visa-cost-2026) | [VENDOR CLAIM] |
| Amer centre transaction fee | AED 100 (basic) – AED 600 (full residence visa) | [Amer Centre](https://amercentre.ae/) | [VENDOR CLAIM] |
| Freelance permit (GoFreelance/TECOM) | AED 4,600 (1yr visa) / AED 5,042 (2yr) + AED 2,000 establishment card | [GoFreelance](https://www.gofreelance.ae/), [Emirabiz](https://emirabiz.com/uae-freelance-permit/) | [VENDOR CLAIM] |
| Degree attestation | MOFA AED 150/doc; all-in AED 900–2,200 for an Indian degree | [Abacco](https://abacco.ae/mofa-attestation-fees-in-uae-2026-latest-cost-breakdown/), [Sarmat](https://sarmat.ae/resources/degree-certificate-attestation-uae-2026) | [VENDOR CLAIM] |

Incumbent scale (self-reported, therefore `[VENDOR CLAIM]`): Shuraa "100,000+ clients", Virtuzone
"80,000+ entrepreneurs from 180 countries" since 2009, Creative Zone "45,000+ clients" since 2010.
Even discounting heavily, this is a market where **tens of thousands of people per year pay
four-figure AED sums** for guidance that is largely procedural.

### 1.3 Bureaucratic complexity — real, but concentrated in *decisions*, not *forms*

Genuine pain points:
- **Free zone vs mainland vs offshore**, across **~40–45 free zones** UAE-wide
  ([Vertix](https://www.vertixauditing.ae/free-zones-in-uae/), [Global Citizen Solutions](https://www.globalcitizensolutions.com/uae-free-zones/)) [REPORTED].
  Since corporate tax (9% standard, 0% Qualifying Free Zone Person regime) the choice has real
  money attached ([Fragomen](https://www.fragomen.com/insights/mainland-vs-free-zone-in-the-uae-choosing-the-right-company-structure-in-2026.html)) [REPORTED].
  This is a **decision-support** problem — exactly the kind of thing an LLM grounded in official
  sources is good at, and exactly the thing consultancies are paid to answer (with an obvious
  conflict of interest, since most are commission-linked to specific zones).
- **Document attestation chain**: issuing institution → home-country MFA → UAE embassy → UAE MOFAIC.
  Now largely digital, MOFAIC turnaround 0–3 business days, but 7–15 working days end-to-end
  depending on origin country [REPORTED].
- **Medical fitness test + Emirates ID biometrics + visa stamping**, all inside a **60-day** entry
  permit window [REPORTED].
- **Banking is the standout pain.** Corporate account rejection/indefinite delay estimated at
  **30–40% of new SME applications in 2025**, higher for certain nationalities and free-zone
  structures; approval 3–10 business days for clean profiles, up to 6 weeks otherwise
  ([GCG Structuring](https://gcg-structuring.com/uae-bank-account-rejection-2026/), [Recorporate](https://www.recorporate.net/uae-bank-account-rejections-2026/)) `[ESTIMATE — consultancy blogs, no regulator figure found]`.
  Banking is *not* something a guidance product can fix; it needs relationships.

**Counter-signal, and it is a big one:** the government has already removed most of the
form-filling pain. GDRFA Dubai reports **100% digital transformation**, an **average transaction
time of four minutes**, and 95% customer satisfaction in H1 2026 [HARD]. **ICP Smart Services**
(`smartservices.icp.gov.ae`, UAE Pass login) lets individuals apply for and renew entry permits,
residence visas, Golden Visas and Emirates ID **without visiting a typing centre**, for all emirates
except Dubai [REPORTED]. UAE Pass has 11M+ users.

So the honest reading: **the transactional layer is solved by the state; the residual pain is
(a) choosing a structure, (b) document readiness, (c) banking, (d) knowing what happens next.**
Only (a), (b) and (d) are addressable by software.

### 1.4 Where an intermediary is legally mandatory — the critical constraint

Three separate constraints stack:

1. **Employment visas are employer-sponsored, full stop.** The employer holds the MOHRE work permit
   (Tasheel portal for mainland; free-zone portal otherwise), pays the fees, and drives the process;
   the individual is a passenger. Standard processing 2–6 weeks
   ([Playroll](https://www.playroll.com/work-permit-visas/the-united-arab-emirates), [EGSH](https://egsh.ae/insights/employment-visa-uae-process-guide)) [REPORTED].
   For the *majority* of skilled IT arrivals in the UAE, there is no self-serve pipeline to build,
   because the individual is not the actor.
2. **Dubai residence-visa applications go through authorised AMER centres.** 25+ branches, GDRFA-
   authorised typing/submission arm ([Amer Centre](https://amercentre.ae/), [Arabian ME](https://arabianme.ae/blogs/amer-centre-dubai-visa-typing-and-processing-centers/)) [REPORTED].
   Outside Dubai, ICP Smart Services permits self-service.
3. **Legal advice is a licensed activity.** UAE Ministry of Justice registration is required to
   provide legal advice; unregistered provision draws fines, closure and sanctions
   ([Federal Decree-Law regulating the legal profession](https://uaelegislation.gov.ae/en/legislations/1566), [DIAC](https://diac.ae/blog/legal-consultancy-license-uae/)) [HARD/REPORTED].
   "Immigration consultancy" is a separate, **licensable DED activity** — permitted to advise on
   residency, investor, employment and family-sponsorship applications, not to represent before
   courts ([Dubai South BH](https://dubaisouthbh.com/business-activity-hub/immigration-consultancy-business-license-dubai)) [REPORTED].
4. **The ICP has said in public that no consultancy is an authorised intermediary** (July 2025,
   above). Read narrowly this was aimed at a specific false claim; read broadly it is a warning shot
   at anyone positioning themselves as a Golden Visa channel.

**Implication for KI Kompass:** a purely informational, non-advisory product ("here is the official
requirement, here is the official link, here is your deadline") is defensible. The moment it says
"you should apply under category X" it is arguably immigration consultancy, and a UAE trade licence
plus (for anything legal-adjacent) MoJ registration becomes the safe path. Budget for a UAE entity.

### 1.5 Existing solutions — **CROWDED. The most crowded of the three.**

- **Business-setup / PRO consultancies:** hundreds. Virtuzone, Creative Zone, Shuraa, Meydan Free
  Zone, IFZA channel partners, Adam Global, plus long-tail. Multiple 2026 "top 10/12/15/36" listicles
  exist purely as SEO battlegrounds; one source states plainly that "competition in 2026 is stronger
  than ever" ([Kanoony](https://kanoony.com/best-business-setup-consultants-dubai-2026/)) [ESTIMATE].
- **Government apps that already do the job:** UAE Pass (11M users), DubaiNow, ICP Smart Services /
  UAEICP app, GDRFA Dubai portal. These are free, official, in English, and fast.
- **Amer centres:** 25+ branches, physically everywhere, AED 100–600 per transaction.
- **Global mobility platforms already here:** **Deel has secured its first standalone in-house
  immigration services licence — in the UAE, as its first launch country** — and has a partnership
  with the UAE Office for AI, Digital Economy and Remote Work Applications for faster Golden/Green
  visa access for tech workers
  ([Deel](https://www.deel.com/blog/deel-partners-with-the-uae/), [People Matters ME](https://me.peoplemattersglobal.com/news/hr-technology/deel-enters-uae-immigration-space-adds-business-visas-to-global-hr-platform-43357), [Onrec](https://www.onrec.com/news/launch/deel-expands-immigration-support-with-business-visas-and-first-in-house-license)) [REPORTED].
  Deel Mobility is also now open to individuals, not just companies
  ([Deel](https://www.deel.com/blog/deel-immigration-open-to-individuals/)).
- **Localyze was acquired by Boundless Immigration (Oct 2025)** — the European comparable to
  KI Kompass's adjacent space consolidated ([Jobbatical](https://www.jobbatical.com/blog/immigration-platform-acquisition-employer-considerations)) [REPORTED].
- **Content/guide players:** Relocate2UAE (51+ free guides, expat-founded, monetises via vetted
  partner referrals), Bayut/MyBayut, hundreds of consultancy SEO blogs.

**Verdict: crowded, well-capitalised, and now includes a category-defining incumbent (Deel) holding
an actual UAE immigration licence.** A free-guides-plus-checklist product enters a market where the
same content is already given away as lead-gen by firms that make AED 5,000–15,000 on the conversion.

### 1.6 Language / channel / payments

- **Language:** English is the working language of expat life and of nearly all government digital
  services. Arabic is official; South Asian language support (Hindi/Urdu/Malayalam/Tagalog) is a
  differentiator for the blue-collar segment but that segment is employer-sponsored and doesn't pay.
  **English-only is viable for the skilled-IT segment.**
- **Channel: WhatsApp, decisively.** 93% of UAE adults use WhatsApp daily; 65% used it to contact a
  business in the past year; ~98% message open rates; 55% of large UAE organisations name WhatsApp
  Business a top-5-year digital investment
  ([Communicate Online](https://communicateonline.me/news/85-percent-of-uae-residents-want-businesses-to-use-whatsapp/), [SleekFlow](https://sleekflow.io/blog/bulk-whatsapp-vs-email-marketing-uae), [Message Central](https://www.messagecentral.com/blog/whatsapp-marketing-uae)) [REPORTED].
  A web app with email notifications will underperform badly. **WhatsApp is the product surface.**
- **Payments:** international cards work universally; Stripe/Checkout.com/Telr all operate. No
  local-rail problem. Corporate banking is hard, but *accepting card payments* is not.

---

## 2. Thailand

### 2.1 Demand signal / market size

Thailand's headline programmes are **an order of magnitude smaller than the UAE's**, but the
compliance burden per person is far higher.

| Metric | Value | Period | Source | Label |
|---|---|---|---|---|
| **LTR visas approved (cumulative)** | **7,000+** | Sep 2022 – Sep 2025 | [Thailand BOI press release, 11 Sep 2025](https://www.boi.go.th/index.php?page=press_releases_detail&topic_id=136393&_module=news&from_page=press_releases2&language=en), via [Khaosod English](https://www.khaosodenglish.com/featured/2025/09/12/thailands-ltr-visa-program-draws-7000-high-quality-foreign-professionals/) | [HARD] |
| LTR BOI endorsements | 6,562 (2,036 = Wealthy Pensioner) | as of 28 Feb 2025 | BOI, via [AIM Bangkok](https://aimbangkok.com/thailand-ltr-visa-results-2025/) | [REPORTED] |
| LTR economic value | THB 23bn (~USD 651–725M): 13.2bn spending, 8.1bn investment, 0.8bn tax, **0.351bn visa fees** | to Sep 2025 | BOI | [HARD] |
| LTR nationality mix | Europe 42%, US 19%, Japan 9%, China 5%, India 4% | to Sep 2025 | BOI | [HARD] |
| LTR cumulative approvals | 10,473 | Sep 2022 – 30 Jun 2026 | [Issa Compass](https://www.issacompass.com/insights/ltr-visa-thailand) | [ESTIMATE — commercial blog] |
| LTR cumulative approvals | ">20,000 by early 2026" | early 2026 | same page | **[CONTRADICTION — do not use]** |
| **DTV applications** | **35,000+** | Jul 2024 – Jul 2025 (year 1) | [Thailand Business News](https://www.thailand-business-news.com/news/233875-thailands-destination-visa-program-draws-over-35000-applications), [SCMP](https://www.scmp.com/week-asia/lifestyle-culture/article/3317922/thailands-dtv-digital-nomad-visa-proves-runaway-success-1-year) | [REPORTED] |
| DTV approvals / rejections | **Not published by Thai authorities** | — | multiple | [HARD — absence of data] |

Note the internal contradiction on the LTR total (10,473 vs ">20,000" on the same commercial page).
Only the BOI's own 7,000+ / Sep 2025 figure should be treated as reliable. **My working estimate:
LTR is running at roughly 2,500–4,000 approvals/year and passed ~10,000 cumulative in mid-2026
`[ESTIMATE]`.**

**Trajectory: growing but small, and increasingly policy-constrained.** DTV demand was genuinely
strong in year one, but rejection rates rose through 2025–2026 — commonly cited causes are recently
deposited (unseasoned) funds against the THB 500,000 requirement, thin freelance documentation, and
non-qualifying "soft power" providers; **Thai language schools were dropped from the soft-power
category in 2026** ([Thai Visa Services](https://www.thai-visa-services.com/dtv-visa/dtv-visa-complete-guide-2026), [Thailand Starter Kit](https://www.thailandstarterkit.com/visas/destination-thailand-visa-dtv/)) [ESTIMATE — agency sources, no official rejection stats exist].

**No published estimate of the total digital-nomad population in Thailand was found** in any
credible source — a notable data gap given how confidently the figure is thrown around in marketing.
Treat all "Thailand has N digital nomads" claims as unsourced.

### 2.2 Willingness to pay

| Service | Price | Source | Label |
|---|---|---|---|
| DTV government fee | THB 10,000 (~USD 275–300), 5-year validity | [Thai eVisa](https://www.thaievisa.go.th/visa/dtv-visa) | [HARD] |
| DTV extension (180 days) | THB 1,900 at local immigration | [Vera Visa](https://vera-visa.com/dtv-visa-thailand-cost/) | [REPORTED] |
| **DTV agent service fee** | **THB 9,000–20,000** (some quote 3,000–7,000 for doc-prep only) | [Issa Compass](https://www.issacompass.com/insights/dtv-visa-total-cost-breakdown-government-fees-agent-charges-and-hidden-expenses-) | [VENDOR CLAIM] |
| LTR government fee | THB 50,000 per applicant (10 years) | BOI | [HARD] |
| **LTR agent service fee** | **THB 15,000–35,000** (platforms) / THB 150,000–200,000 (Bangkok law firms, complex) | [Issa Compass](https://www.issacompass.com/insights/the-real-cost-of-a-thailand-ltr-visa-government-fees-service-fees-and-what-to-bu) | [VENDOR CLAIM] |
| LTR all-in typical | ~THB 85,000 | same | [VENDOR CLAIM] |
| 90-day report late fine | THB 2,000 | Immigration Bureau | [HARD] |
| Thailand Privilege (Elite) Bronze | THB 650,000 / 5 years (until 30 Sep 2026) | [Thailand Elite](https://thailand-elite.com/) | [VENDOR CLAIM] |
| **Iglu (employer-of-record)** | **flat 30% of billings** — covers social security, work permit, visa, insurance | [Iglu](https://iglu.net/thailand-business-visa-and-work-permit-process-with-iglu/) | [VENDOR CLAIM] |

So people **do** pay — THB 9,000–35,000 (~EUR 240–900) is a normal one-off agent fee. But that is a
one-off, at a much lower absolute level than the UAE, from a smaller population, and the recurring
compliance (90-day reports, extensions) is currently priced at near-zero because it's DIY-able.

### 2.3 Bureaucratic complexity — **the highest of the three, and the best structural fit for a
deadline-driven pipeline product**

This is where Thailand shines for KI Kompass's *architecture*:

- **TM30** — the accommodation provider must notify immigration of a foreigner's address **within
  24 hours** of arrival at any address. Re-triggered by domestic travel.
- **TM47 / 90-day reporting** — every 90 days of continuous stay. Filing window: **no earlier than
  15 days before, no later than 7 days after**; THB 2,000 fine if missed; online portal at
  `tm47.immigration.go.th`; receipt by email in 2–3 business days
  ([Thai Law Online](https://www.thailawonline.com/90-day-report-thailand/), [Thailand Elite](https://thailand-elite.com/guides/90-day-reporting)) [REPORTED].
- **The classic failure mode is a data-integrity one:** the single most common cause of online TM47
  rejection is an **address mismatch between the latest TM30 and the TM47** [REPORTED]. That is a
  state-tracking bug in the user's life. It is precisely what a stateful pipeline fixes.
- Since 2026, the online TM47 also requires a **TDAC** (Thailand Digital Arrival Card) number; TDAC
  replaced the paper TM6 on **1 May 2025** [REPORTED].
- **Extensions** (180+180 on DTV), **re-entry permits**, work-permit renewals, and — for LTR holders
  — the digital work permit.
- **Tax residency is a live, unresolved mess.** From 1 Jan 2024, Order Por. 161/2566 makes Thai tax
  residents (180+ days) taxable on **foreign-sourced income remitted into Thailand**, regardless of
  the year earned ([HLB Thailand](https://www.hlbthai.com/wp-content/uploads/2024/01/HLB-Thailand-brochure_taxation-of-foreign-income.pdf)) [HARD].
  A Revenue Department draft to exempt income remitted within the same or following calendar year
  was proposed in 2025 but **remains a draft and is reportedly stalled by the parliamentary
  situation** ([Nishimura & Asahi](https://www.nishimura.com/en/knowledge/publications/20250601-112896), [Forvis Mazars](https://www.forvismazars.com/th/en/insights/doing-business-in-thailand/tax/tax-rules-on-foreign-sourced-income), [AIM Bangkok](https://aimbangkok.com/thailand-foreign-income-tax-relaxation-2025/)) [REPORTED].
  This is the #1 anxiety topic for well-paid remote workers in Thailand and it is genuinely
  uncertain — **which means it is dangerous content to automate.**
- Work-permit ratio rules (generally 4 Thai employees per foreigner; **BOI-promoted companies like
  Iglu are exempt**, which is the whole basis of the Thai EOR industry) [REPORTED].

**Mandatory intermediary? No — and that is a genuine advantage over the UAE.** DTV, LTR and 90-day
reporting can all be filed by the individual. Thai e-Visa has been the standard route at all **94**
Royal Thai Embassies/Consulates-General worldwide since **1 January 2025**
([TAT Newsroom](https://www.tatnews.org/2024/12/thai-e-visa-launches-worldwide-on-1-january-2025/)) [HARD].
The agent industry exists because the process is confusing and locally discretionary, not because
it is legally reserved.

### 2.4 Rule-change frequency — quantified

Between May 2025 and June 2026 (13 months), Thailand made at least **six** material immigration
changes:

| Date | Change | Source |
|---|---|---|
| 1 Jan 2025 | Thai e-Visa mandatory-in-practice at all 94 missions worldwide | [TAT](https://www.tatnews.org/2024/12/thai-e-visa-launches-worldwide-on-1-january-2025/) |
| 1 May 2025 | TDAC replaces paper TM6 arrival card | [REPORTED] |
| 31 Aug 2025 | **Non-immigrant visa categories cut from 17 to 7** (B/ED/M/O/L-A/F/O L-A) | [Fragomen](https://www.fragomen.com/insights/thailand-restructuring-of-non-immigrant-visa-categories.html), [KPMG](https://kpmg.com/xx/en/our-insights/gms-flash-alert/flash-alert-2025-198.html), [Business Today](https://www.businesstoday.in/nri/visa/story/visa-reform-in-thailand-17-non-immigrant-categories-reduced-to-seven-493534-2025-09-11) |
| Nov 2025 | Stricter entry screening; cybercrime/scam-centre crackdown | [REPORTED] |
| Jan 2026 | **Land-border entries capped at 2 per calendar year**, 15-day max, no extensions | [REPORTED] |
| 19 May 2026 | **Visa-free stay cut 60 → 30 days** (Cabinet approved) | [REPORTED] |
| 2026 | Thai language schools removed from DTV soft-power category | [ESTIMATE] |

Plus continuous enforcement churn: ~10,000 student visas revoked in a 2026 crackdown; 110
immigration officers prosecuted over bogus visas; a Bangkok visa agency raided in **August 2026**
over alleged forged stamps and bank documents tied to 400+ clients
([Nation Thailand](https://www.nationthailand.com/thailand/general/40024682), [Pattaya News](https://thepattayanews.com/2026/08/17/royal-thai-immigration-raids-visa-agency-in-bangkok-seizes-alleged-fake-stamps-and-alleged-fake-bank-documents-linked-to-over-400-clients-worth-16-million-baht/), [Bangkok Post](https://www.bangkokpost.com/thailand/general/3091888/crackdown-on-student-visa-abuse-continues)) [REPORTED].

**Roughly one material rule change every two months, plus well-documented per-province discretion.**
For a small team this is a content-maintenance treadmill. It is also, arguably, the moat: a
maintained, sourced, always-current answer is worth something precisely *because* it decays.

### 2.5 Existing solutions — **fragmented, low-tech, reputationally mixed. Thin on the software side.**

- **Visa agents:** dozens-to-hundreds of small operators (Thai Visa Centre, Star Visa Service,
  Visa Support Thailand, Chiang Mai Visa Shop, Assist Thai Visa, The Colonel Visa Company, Thai Visa
  Link, VisaThailand.com). No published market-size figure exists. Mostly single-office, WhatsApp/
  LINE-driven, no product.
- **Law firms:** Siam Legal, Acclime, HLB Thailand, Benoit & Partners — credible, expensive, B2B-tilted.
- **Government e-services:** thaievisa.go.th (all 94 missions), tm47.immigration.go.th,
  eta.in.th, TDAC. Functional, but the TM30/TM47 mismatch problem shows the joins are weak.
- **Employer-of-record / "digital expat" players:** Iglu (BOI-promoted, 30% flat), Rippling and
  Multiplier at the enterprise end.
- **Community:** ASEAN Now (ex-ThaiVisa) is *the* forum — dedicated "Thai Visas, Residency and Work
  Permits" boards with long-running DTV/nomad threads. Free, high-volume, and the default answer
  channel today ([ASEAN Now](https://aseannow.com/forum/1-thai-visas-residency-and-work-permits/)) [ANECDOTE].
- **Content sites:** ExpatDen, Thailand Starter Kit, Thaiger, Issa Compass, Thai Visa Services —
  heavy SEO, affiliate/lead-gen monetised.

**Verdict: moderately crowded in *services*, genuinely thin in *software*.** Nobody found is
shipping a stateful, deadline-tracking compliance product. That is a real gap. The problem is that
the gap is thin because the willingness to pay for *recurring* compliance is unproven — today it's
served by a free forum and a THB 2,000 fine.

### 2.6 Language / channel / payments

- **Language:** English works for the target segment (the LTR mix is 42% Europe / 19% US). Thai is
  required for anything touching local immigration offices in practice, and official Thai-language
  notices lead their English translations. Expect stale English government pages — the same failure
  mode `RESEARCH_BRIEF_MANUS.md` flags for Munich.
- **Channel: LINE, not WhatsApp.** LINE has **56M MAU in Thailand = 82.6% of all internet users**
  ([DataReportal Digital 2026 Thailand](https://datareportal.com/reports/digital-2026-thailand), [Business of Apps](https://www.businessofapps.com/data/line-statistics/)) [REPORTED].
  A LINE Official Account is the correct surface. This is a real, non-trivial engineering and
  ops commitment distinct from WhatsApp.
- **Payments:** PromptPay/Thai QR is universal domestically and now cross-border-interoperable with
  several ASEAN countries plus Japan/Korea/HK ([Wise](https://wise.com/en-th/blog/qr-payment-foreigners), [Tazapay](https://tazapay.com/blog/local-payment-methods-in-thailand-how-promptpay-works-in-an-international-payment-gateway)) [REPORTED].
  International cards are widely accepted in tourist/urban contexts. Charging in EUR/USD by card
  from an EU entity is fine.

### 2.7 Legal risk — moderate-to-high **if you operate in-country**, low if you don't

- **Foreign Business Act B.E. 2542 (1999)** restricts foreigners from most service businesses;
  penalties up to **THB 1,000,000 and imprisonment**
  ([Acclime](https://thailand.acclime.com/formation/foreign-business-license/), [Thailand Law Online](https://www.thailandlawonline.com/thai-company-and-foreign-business-law/foreign-business-law-thailand)) [REPORTED].
- **Reserved occupations:** the 2022 Reserved-Occupations Regulation (Royal Gazette, 3 Feb 2022)
  trimmed the banned list from 39 to **20**; **legal/litigation services remain restricted to Thai
  nationals** ([Acclime](https://thailand.acclime.com/guides/restricted-jobs/), [Thai Work Permit](https://www.thaiworkpermit.com/prohibited-occupations-in-thailand.html)) [REPORTED].
- **Immigration Act penalties:** helping, assisting or facilitating an alien's entry in
  contravention of the Act carries up to **10 years' imprisonment** and a fine
  ([Thailand Law Library, ss.61–84](https://library.siam-legal.com/thai-law/thai-immigration-act-penalty-sections-61-84/)) [REPORTED].
  That provision targets smuggling, not information products — but the 2026 raids show enforcement
  appetite against agencies whose paperwork doesn't hold up.
- **Practical rule: do not incorporate in Thailand, do not file on anyone's behalf, do not touch
  documents.** An EU-domiciled information/reminder product that the user acts on themselves is a
  materially different risk posture from a Thai-registered agency.

---

## 3. Vietnam

### 3.1 Demand signal / market size — **the weakest of the three**

| Metric | Value | Period | Source | Label |
|---|---|---|---|---|
| Foreign workers in Vietnam | **161,992** (12,797 work-permit-exempt → ~149,195 needing permits) | end-2024 | MOLISA, via [InCorp Vietnam](https://vietnam.incorp.asia/hiring-foreign-employees-in-vietnam/) | [REPORTED] |
| Foreign workers in Vietnam | **>135,000 from 110+ countries** | Aug 2025 | [Tuoi Tre News](https://news.tuoitre.vn/over-135000-foreigners-from-110-countries-working-in-vietnam-103250826110245874.htm) | [REPORTED] |
| Expat population (all categories) | "over 100,000" | 2025 | [The Digital Nomad Asia](https://www.thedigitalnomad.asia/inspiration/digital-nomads/digital-nomad-in-vietnam/) | [ESTIMATE] |
| Digital nomad population | **no credible figure found** | — | — | [absence of data] |

The two official-ish figures (161,992 end-2024 vs >135,000 Aug 2025) are **not reconcilable** and
likely reflect different counting bases. Either way: **the entire stock of foreign workers in
Vietnam is roughly one-eighth of the residency permits Dubai issued in six months.** This is a small
market.

**Digital nomad policy status: there is no digital nomad visa, and there will not be one soon.**
- No standalone DNV exists. Remote workers use the **90-day e-visa** (single or multiple entry;
  expanded from 30 to 90 days in Aug 2023) or visa-free entry (45 days for many Western nationals)
  ([evisa.gov.vn](https://evisa.gov.vn/)) [HARD].
- **Article 8.2 of the 2014 Law on Entry, Exit, Transit and Residence bars tourist-visa holders from
  "labour activities."** Remote work for foreign clients on an e-visa is a **grey zone — "tolerated
  but not officially permitted"** [REPORTED]. **This is a product-liability problem:** the largest
  addressable segment is doing something that is not clearly legal, and a product that guides them
  through it is guiding them into a grey zone.
- **The 10-year "Golden Visa" is a draft.** Proposed by the Tourism Advisory Board to the PM in
  Q1 2025; as of April 2026 there is **no decree number and no National Assembly schedule**; it
  "almost certainly will not launch in 2026" ([Shareuhack](https://www.shareuhack.com/en/posts/vietnam-golden-visa-guide-2026), [Rumavi](https://rumavi.com/en/property-guides/vietnam-golden-visa)) [ESTIMATE].
- **What actually shipped instead** is elite-tier only:
  - **Decree 221/2025/ND-CP (15 Aug 2025)** — Special Visa Exemption Card, for top academics,
    PhD-level scientists, senior executives at major corporations, prominent artists.
    **Freelancers and remote employees are effectively ineligible.** [REPORTED]
  - **From 1 Jul 2026: new UĐ1 / UĐ2 visa categories**, up to 5 years, for high-quality digital
    technology and special-talent professionals (UĐ1) and their spouse/minor children (UĐ2)
    [REPORTED]. **This is the one genuinely relevant 2026 development for skilled IT** — worth
    monitoring, but it is a talent visa with a high bar, not a nomad visa.
  - Digital arrival card pilot at Tan Son Nhat (HCMC) from 15 Apr 2026 [REPORTED].
  - Phu Quoc 30-day visa-free [REPORTED].

### 3.2 Willingness to pay — low

| Service | Price | Source | Label |
|---|---|---|---|
| TRC government fee | USD 145 (≤2yr) / 155 (2–5yr) / 165 (5–10yr); renewal USD 10 | [EIV](https://eiv.edu.vn/en/temporary-residence-card-fees-for-foreigners-in-vietnam/), [Tân Văn Lang](https://tanvanlang.com/en/temporary-residence-card-fee/) | [REPORTED] |
| TRC via agency, all-in | ~VND 6,220,000 (~USD 235) | [VisaInfo.vn](https://visainfo.vn/en/temporary-residence-card-service) | [VENDOR CLAIM] |
| Work permit via agency | from ~VND 9,000,000 (~USD 340) | [Tân Văn Lang](https://tanvanlang.com/en/vietnam-work-permit-service/) | [VENDOR CLAIM] |
| Police-check legalisation | USD 80–200 | [Tân Văn Lang](https://tanvanlang.com/en/vietnam-work-permit-cost/) | [VENDOR CLAIM] |
| Qualification legalisation | USD 150–300 | same | [VENDOR CLAIM] |
| Health examination | VND 1–4M (USD 40–160) | same | [VENDOR CLAIM] |

**Total intermediary spend per person is roughly USD 250–600** — a fifth to a tenth of the UAE
equivalent, and the payer is usually the **employer**, not the individual.

### 3.3 Bureaucratic complexity — real, but employer-owned

- **Work permit chain:** criminal record check (home country + Vietnam) → degree/experience
  documents → consular legalisation → Vietnamese notarised translation → health check at an approved
  hospital → employer files → then TRC.
- **Decree 219/2025/ND-CP (7 Aug 2025)** streamlined procedures, cut processing time, expanded
  exemptions, and **devolved issue/reissue/extend/revoke authority from MOLISA centrally to
  provincial People's Committees** ([Vietnam Briefing](https://www.vietnam-briefing.com/news/vietnam-work-permit-regulations-for-foreign-workers-from-august-2025.html/), [Government Portal](https://en.baochinhphu.vn/fresh-regulations-on-work-permit-issuance-to-foreign-workers-111250808104813884.htm)) [REPORTED].
  **Devolution to 30+ provinces means 30+ interpretations** — the same discretion problem as
  Thailand, without the English-language community to crowd-source the answers.
- **A 2025 draft decree** allows university graduates into priority sectors (finance, science,
  technology, innovation, digital transformation) **without prior experience** — a genuine
  liberalisation for junior IT talent [REPORTED].
- **The employer is the mandatory actor.** Work permits are issued to the employer for a named
  foreigner; there is no self-sponsored skilled route. TRC follows from the work permit.
  **A self-serve individual pipeline has almost nothing to do in Vietnam.**

### 3.4 Existing solutions — **thin, but thin because the market is thin**

- Agencies and law firms: Viet An Law, Tân Văn Lang, InCorp Vietnam, Acclime Vietnam, Emerhub,
  Siglaw, VisaInfo.vn, vietnam-visa.com. Mostly SEO-driven, price-competitive, low-tech.
- Government e-services: `evisa.gov.vn` / `thithucdientu.gov.vn` (both live since 11 Nov 2024),
  `immigration.gov.vn`. E-visa is genuinely self-serve and cheap. Work permits are **not**
  centrally digitised for the individual.
- No global mobility platform found making a Vietnam-specific push.

**Verdict: empty-ish, but that is a demand signal, not an opportunity.** No one has built the
product because ~150k foreign workers, employer-paid, at USD 250–600 a head, isn't a business.

### 3.5 Language / channel / payments

- **Language:** Vietnamese-first. English government content exists but is thinner and staler than
  Thailand's or the UAE's. Decrees are published in Vietnamese; English summaries come from law
  firms, days-to-weeks later. **A small team without a Vietnamese speaker cannot maintain accuracy
  here.** This is the hardest feasibility blocker in the whole report.
- **Channel: Zalo, overwhelmingly.** **78.3M MAU**, 98% app-open rate — ahead of Facebook (91%),
  Messenger (88%), TikTok (82%); 15.7% of all messaging-app time vs Messenger's 6.0%
  ([Zalo statistics](https://expandedramblings.com/index.php/zalo-statistics-and-facts/), [Q&Me](https://qandme.net/en/report/popular-communication-tool-in-viet-nam.html), [Elite Asia](https://www.eliteasia.co/top-digital-and-social-media-trends-in-vietnam-in-2026/)) [REPORTED].
  Zalo Official Account tooling is a third distinct integration.
- **Payments:** MoMo / ZaloPay / VNPay / ViettelPay; VietQR interoperable across banks and wallets
  and linked to Thai PromptPay since 2025 ([Kaadxpay](https://www.kaadxpay.com/en/countries/vietnam)) [REPORTED].
  Foreign-card acceptance is adequate in tier-1 cities.

### 3.6 Legal risk

- Vietnam operates a **conditional business lines** regime — 227 sectors under Appendix 4 of the
  Law on Investment 2020; **Law 143/2025/QH15 (effective 1 Mar 2026)** and **Decree 96/2026/ND-CP**
  reduce the list and update FDI approvals
  ([Viet An Law](https://vietanlaw.com/conditional-business-lines-vietnams-official-2026-list/), [Global Law Experts](https://globallawexperts.com/investment-law-vietnam-2026-conditional-business-lines-post-inspection-tax-fdi-approvals/)) [REPORTED].
- **Foreign law firms may advise only on non-Vietnamese law; Vietnamese legal practice is reserved
  for Vietnamese lawyers.** Legal consultancy must employ licensed Vietnamese professionals
  ([Acclime](https://vietnam.acclime.com/guides/restricted-foreign-business-sectors-vietnam/)) [REPORTED].
- **The bigger risk is reputational/ethical, not licensing:** the honest answer to "can I live in
  Da Nang and work remotely for my German employer?" is "not clearly legally, and Article 8.2 says
  no." A product whose main use case requires that answer has a business-model problem.

---

## 4. Comparison table

All dimensions scored **1–5 where 5 = most favourable to KI Kompass**. Note that "Pain",
"Competition headroom" and "Regulatory safety" are inverted relative to their raw quantities
(high pain = good for us; crowded market = low headroom = bad).

| Dimension (weight) | 🇦🇪 UAE | 🇹🇭 Thailand | 🇻🇳 Vietnam |
|---|---|---|---|
| **Demand / market size** (25%) | **5** — 1.05M new residency permits in Dubai alone in H1 2026; 66k Golden Visas H1 2026; ~250k new companies UAE-wide 2025; 88.5% expat population | **3** — 7,000 LTR in three years (BOI); 35k DTV applications in year one; real but two orders of magnitude smaller | **2** — ~135–162k foreign workers *in total*; no DNV; Golden Visa is a draft with no decree number |
| **Bureaucratic pain** (15%) | **4** — attestation chain, medical, Emirates ID, 45 free zones, 30–40% SME bank rejection. But GDRFA is 100% digital at a 4-min average transaction — the *forms* are already easy | **5** — TM30 within 24h + TM47 every 90 days with a 22-day window and a THB 2,000 fine; the top online-filing failure is a TM30/TM47 address mismatch; unresolved foreign-income remittance tax. Textbook recurring-deadline product | **4** — legalisation, translation, health check, work permit → TRC. But the *employer* owns the pipeline, not the individual |
| **Competition headroom** (20%) | **1** — hundreds of setup/PRO consultancies; 25+ Amer centres; free official apps (UAE Pass 11M users); **Deel holds an in-house UAE immigration licence and a UAE government partnership**; Localyze absorbed by Boundless | **3** — many small visa agents and law firms, but **nobody shipping stateful compliance software**; the free incumbent is ASEAN Now forum | **3** — few players, but empty because the market is small; no global platform bothering |
| **Regulatory safety** (20%) | **2** — employment visas are employer-sponsored by law; Dubai residence filings run through authorised AMER centres; MoJ registration required for legal advice; immigration consultancy is a licensable activity; **ICP publicly stated no consultancy is an authorised intermediary** (Jul 2025) | **2** — FBA penalties to THB 1M + prison; legal services reserved to Thais; Immigration Act aiding provisions to 10 years; active 2025–26 raids on agencies. Self-filing by the individual **is** permitted, which is the redeeming factor | **3** — conditional business lines; legal consultancy reserved; employer-mandatory permits. Main risk is that the core nomad use case sits in an Art. 8.2 grey zone |
| **Feasibility for a small team** (20%) | **4** — English-first official sources; ICP/GDRFA/UAE Pass are well-documented and stable; changes are expansionary and well-publicised; no public immigration API found | **2** — **~6 material rule changes in 13 months** plus per-province discretion; Thai-language notices lead English; official portals exist but joins are weak; no API | **2** — Vietnamese-first sources, stale English; work-permit authority devolved to 30+ provincial People's Committees (Decree 219/2025); needs a Vietnamese-speaking maintainer |
| **Weighted score** | **3.25** | **2.90** | **2.70** |

Supplementary read (not scored): **willingness to pay** — UAE **high** (AED 5,000–25,000 routinely
paid per person/company, plus AED 1,500–5,000/month PRO retainers); Thailand **medium** (THB
9,000–35,000 one-off agent fees; recurring compliance currently priced at zero); Vietnam **low**
(USD 250–600, employer-paid).

**Channel** — UAE **WhatsApp** (93% daily adult use, 65% business contact); Thailand **LINE**
(56M MAU = 82.6% of internet users); Vietnam **Zalo** (78.3M MAU, 98% open rate). All three are
different integrations. None is "a web app with email."

---

## 5. Ranked recommendation

### 1st — 🇦🇪 UAE, **but not as the product you have today**

The UAE is the only one of the three with proven, large-scale, individual-paid demand. It is also
the one where a straight port of the KI Kompass MVP is most likely to fail, for two reasons the
research is unambiguous about:

1. **The state already won the form-filling layer.** GDRFA Dubai: 100% digital, 4-minute average
   transaction, 95% satisfaction, 11M UAE Pass users. A checklist app cannot beat that.
2. **The individual often isn't the actor.** Employment visas are employer-sponsored by law; Dubai
   residence filings go through authorised AMER centres; ICP has publicly disclaimed commercial
   intermediaries.

**The defensible wedge is the part the government does *not* do and the consultancies do badly:**
- **Pre-arrival and pre-decision:** free zone vs mainland vs offshore across ~45 zones, with the
  9% / 0% QFZP tax consequences made explicit — **from a source with no zone commission**. Every
  incumbent answering this question is paid by the answer.
- **Document readiness:** the attestation chain per origin country, and the specific documentation
  patterns that drive the estimated 30–40% SME bank-account rejection rate.
- **B2B / B2B2C:** sell into employers, free zones and setup firms as the client-onboarding layer,
  rather than competing with them. This also resolves the licensing question — you are a tool, not
  an intermediary.
- **WhatsApp-first, English-only.** Anything else leaves most of the value on the table.

**Do this only with a UAE entity and, if you ever give category-level recommendations, legal advice
on whether an immigration-consultancy licence is required.** Budget for it.

### 2nd — 🇹🇭 Thailand, **the best fit for the machine you already built**

If the team optimises for **product-mechanic fit and low CAC rather than revenue per user, Thailand
is #1.** TM30 + TM47 + extension + re-entry-permit + 180-day tax-residency tracking is *precisely* a
personalised, stateful, deadline-driven pipeline. The single most common online TM47 rejection cause
is a TM30/TM47 address mismatch — a state-consistency bug that a stateful product fixes and a PDF
checklist cannot. Self-filing is legally permitted for the individual. Nobody found is shipping
software here; the incumbent is a forum.

The reasons it is not ranked first:
- **ARPU is low and the recurring layer is currently free.** People pay THB 9,000–35,000 once, to an
  agent, at application time — not monthly for reminders.
- **~6 material rule changes in 13 months** plus per-province discretion. This is either a moat or a
  treadmill; for a small team it is a treadmill first and a moat only after you survive it.
- **Do not incorporate in Thailand.** FBA penalties to THB 1M and prison, legal services reserved to
  Thai nationals, and documented 2025–26 raids on visa agencies. Stay an EU-domiciled information
  and reminder product; never file, never handle documents.
- **Do not automate tax advice.** The foreign-income remittance regime (Por. 161/2566) is unresolved
  and the fix is stalled in draft. Point at sources, flag the uncertainty, refuse to compute.

**Recommended play if pursued: a paid LINE + web compliance tracker at roughly EUR 40–80/year**,
targeted at DTV and LTR holders, monetising the recurring deadline burden that agents ignore.
Validate willingness to pay *before* building — this is the key unproven assumption.

### 3rd — 🇻🇳 Vietnam — **skip**

Honest negative finding. Every gate fails:
- **Demand:** ~135–162k foreign workers total — smaller than Dubai's *monthly* residency issuance.
- **No digital nomad visa**, and none coming: the Golden Visa has no decree number and no NA
  schedule as of April 2026. What shipped instead (Decree 221/2025 Special Visa Exemption Card;
  UĐ1/UĐ2 from 1 Jul 2026) is elite-tier and explicitly out of reach for freelancers.
- **The main use case is a legal grey zone** (Art. 8.2, 2014 Law on Entry/Exit) — a bad thing to
  build a guided pipeline around.
- **The employer owns the process**, so the self-serve pipeline has no job to do.
- **Vietnamese-first sources plus devolution to 30+ provincial People's Committees** means the
  maintenance burden is high and the team almost certainly lacks the language capacity.
- Payer is the employer, at USD 250–600 a head.

**Revisit trigger:** if the 10-year Golden Visa gets an actual decree number and a portal, or if
UĐ1 uptake among IT professionals turns out to be material, Vietnam becomes worth a second look.
Not before.

### Cross-cutting warnings for any of the three

- **Three countries, three channels** (WhatsApp / LINE / Zalo). Do not assume one build serves all.
- **No government immigration APIs were found in any of the three.** All content is scrape-and-
  maintain, exactly as with the Munich MVP — but now in a jurisdiction whose language you may not
  read and whose rules change monthly.
- **Deel now holds an in-house immigration licence in the UAE and Boundless has absorbed Localyze.**
  The category is consolidating around well-funded B2B platforms. A B2C wedge needs to be somewhere
  they structurally can't or won't go — which points at the *individual, self-sponsored, recurring*
  segment (Thailand DTV/LTR holders), not the *employer-sponsored* one.
- **Re-verify every number in this document against the issuing authority** before it leaves the
  building. See §0.

