# Academic Website: Integrated Revision, Design Benchmark, and Review Guide

**Owner:** Julián Fernández Mejía  
**Repository:** [julianfernandezmejia/julianfernandezmejia.github.io](https://github.com/julianfernandezmejia/julianfernandezmejia.github.io)  
**Live website:** [julianfernandezmejia.github.io](https://julianfernandezmejia.github.io/)  
**Prepared:** 4 December 2026  
**Current baseline commit:** `08198aa1a1bbc19f0d741bd09ec3444c185cb2ba`

This document integrates (i) the revised site and the content now visible in its pages, (ii) the design system and personalization features selected, (iii) the academic website benchmark discussed at the beginning of the work, including selected reference sites to inspect, and (iv) a practical code-review map for the GitHub repository. It is an explanatory design and content record, not a claim that every reference website was exhaustively audited or that public traffic rankings were obtained.

Related detailed records:
- [Sourced content audit and biographical/conference provenance](website-content-audit-and-update.md)
- [Design system and personalization blueprint](design-system-and-personalization.md)
- [Repository README](../README.md)

---

## 1. What the project set out to do

The initial request was broader than a cosmetic refresh. The aim was to benchmark personal academic websites associated with strong economics and finance departments—particularly pages hosted on GitHub Pages or built from GitHub-maintainable source—then compare those with custom-domain personal sites. The desired outcome was a professional and distinctive academic website that could be maintained in Markdown/Jekyll/GitHub, with design quality and personal identity comparable to the best examples, especially the professional clarity associated with Gita Gopinath's page.

The design objectives were:

1. **Professional identity at first glance.** Make position, research area, and scholarly identity immediately legible.
2. **Research as the principal organizing structure.** Avoid a generic chronological CV as the entire experience.
3. **Distinctive personalization without gimmicks.** Make the site feel authored and specific to the scholar, rather than a lightly edited template.
4. **Useful paths for different audiences.** Give researchers, students, policymakers, journalists, and prospective collaborators distinct routes into the site.
5. **Evidence and status discipline.** Do not fabricate talks, media appearances, data visualizations, attendance, publication status, or project results.
6. **GitHub-friendly implementation.** Prefer Jekyll, Markdown, HTML/SCSS, native accessible components, and small client-side enhancements over a complex framework that creates maintenance overhead.

### Traffic and ranking caveat

The original benchmark asked about the most-visited sites. Publicly available personal-site pages do not generally disclose verified analytics. Similarweb/SEO estimates, GitHub stars, backlinks, search visibility, repository popularity, or page indexing are **proxies**, not page-level verified traffic. The reference sites below are selected for design and information architecture; this file does not label them “the top 10 most visited” or claim a verified traffic ranking. Nor does it claim a complete census of every personal site associated with the top 50 departments.

---

## 2. Selected reference websites: what to inspect and what to learn

These were the principal design examples surfaced in the earlier benchmark discussion. The “takeaway” is a design pattern, not a request to copy their visual identity or content.

| Reference | Site | Selected design lesson | What is relevant to this website |
|---|---|---|---|
| **Gita Gopinath** | [gitagopinath.github.io](https://gitagopinath.github.io/) · [Harvard Scholars profile](https://gopinath.scholars.harvard.edu/) | High-credibility identity, concise professional positioning, prominent **Spotlight** for current paper/news/speech, research and public-policy reach in one narrative | Homepage hero and research spotlight; connect scholarly work to policy/media without turning the homepage into a press feed |
| **Matias D. Cattaneo** | [mdcattaneo.github.io](https://mdcattaneo.github.io/index.html) · [Princeton-hosted site](https://cattaneo.scholar.princeton.edu/) | A scholar's website as a substantive research/software resource; clearly separated publications, working papers, software and professional information | Separate project and publication assets; offer code, replication resources and methods material when publicly available |
| **Chen Lian** | [lianchen.github.io](https://lianchen.github.io/) | Research discovery by topical filters and clear categories, not only a flat bibliography | Theme-based research agenda and, in a later iteration, filters by research theme/status |
| **Eben Lazarus** | [ebenlazarus.github.io](https://ebenlazarus.github.io/) | Individual paper pages/details with abstracts, draft status, slides and replication files; excellent research-item granularity | Use expandable project summaries and a consistent “paper / abstract / slides / appendix / code” asset block, only where assets exist |
| **Matthew Brown** | [Personal site](https://mattbrownecon.github.io/) · [UChicago profile](https://news.uchicago.edu/profile/matthew-brown) | A compact personal identity paired with institutional credibility and a direct research description | Keep short professional bio and affiliation visible; use a clear single identity rather than duplicating institutional profile text |
| **Stefanie Stantcheva** | [Personal site](https://www.stefanie-stantcheva.com/) · [Harvard Scholars site](https://stantcheva.scholars.harvard.edu/) | Research lab identity, broader-audience writing, media, teaching, CV, and research are intentionally distinct sections | Separate media/public engagement from scholarly presentations; make teaching and public-facing work discoverable without crowding Research |
| **Eric Budish** | [ericbudish.org](https://ericbudish.org/) | Research organized by substantive topic/idea; landing pages for areas; chronological papers plus talks, policy writing and press; “all related material” asset bundles | The thematic research map and a future per-project landing-page model; include slides, data/code, talks, press and policy links where verified |
| **Andrew Heiss** | [andrewheiss.com](https://www.andrewheiss.com/) · [Teaching hub](https://www.andrewheiss.com/teaching/) · [GitHub](https://github.com/andrewheiss) | Courses as durable microsites, interactive teaching resources, open-source source and reproducible Quarto content | Treat courses as maintainable archives, not transient links; use a separate course page for material that deserves its own structure |
| **Fushcia-Ann Hoover** | [fushciahoover.com](https://www.fushciahoover.com/) | Strong individual visual identity, narrative positioning, and visual/editorial distinction from a standard faculty template | Add personal visual signature and a concise narrative proposition, while preserving restrained academic tone |

### Why these references were selected

They represent complementary strengths rather than one universal model:

- **Identity and current visibility:** Gita Gopinath.
- **Research assets and reproducibility:** Matias Cattaneo and Eben Lazarus.
- **Research navigation and thematic filtering:** Chen Lian and Eric Budish.
- **Lab, media, and broader engagement taxonomy:** Stefanie Stantcheva.
- **Teaching infrastructure and open-source practice:** Andrew Heiss.
- **Distinctive narrative/visual identity:** Fushcia-Ann Hoover.
- **Concise institutional credibility:** Matthew Brown.

### What not to copy

- A large number of navigation tabs just because the source site has them.
- Research “charts” without an attributable dataset or empirical result.
- Animated effects that are decorative rather than informative.
- Lab branding that implies a team or institution that does not exist.
- An empty “press” archive populated with weak or unverified links.
- A long list of uncurated talks, links, and project names on the homepage.

The chosen direction was an **editorial academic site**: Gita Gopinath-style clarity and spotlight, combined with project-level organization inspired by Budish/Lazarus, but adapted to a single-investigator finance profile and to GitHub/Jekyll maintainability.

---

## 3. Site-wide design selected and implemented

### Visual language

The design is intentionally calm, scholarly, and contemporary:

- White paper-like background.
- Deep navy for primary headings and identity.
- Muted academic blue for links, labels, and accents.
- Soft blue-gray surfaces and fine rules.
- Serif display typography for major headings; highly readable sans-serif body text inherited from the theme.
- Generous whitespace and clear typographic hierarchy.
- Rounded but restrained cards; no heavy shadows, neon colors, or dashboard styling.

### Color tokens

| Token | Hex | Role |
|---|---|---|
| Academic navy | `#142b4a` | Main heading, primary button, identity |
| Academic blue | `#315d8a` | Links and interaction accent |
| Light blue | `#eaf1f8` | Soft surface/hover |
| Ink | `#1d2b3c` | Body text |
| Muted text | `#64748b` | Supporting copy |
| Border/rule | `#dce4ec` | Separators and card outlines |
| Paper | `#ffffff` | Main background |

### Layout and behavior

- Main content width capped for readability rather than stretching text across a very wide monitor.
- Homepage research cards use a three-column desktop grid, two columns at tablet width, and one column on small screens.
- Research agenda nodes similarly collapse from four columns to two and then one.
- Hover treatments provide modest elevation but do not reveal essential information; links remain visible and keyboard accessible.
- Project abstracts use native HTML `<details>` / `<summary>`, avoiding unnecessary JavaScript.
- `prefers-reduced-motion` disables transitions/animation and smooth scrolling for visitors who request reduced motion.
- Responsive layout, focusable links and clear labels are favored over visual effects.

### Personalized elements selected

1. **Research spotlight**: featured latest paper plus a direct DOI/action.
2. **Research agenda map**: themes are clickable and anchor to descriptive sections; it is a navigation map, not a quantitative network or causal diagram.
3. **Project summaries**: expandable abstracts and status/assets.
4. **Separate media archive**: finance/economics engagement only, with source checks.
5. **Teaching archive cards**: recurring courses separated from private Campus Virtual content.
6. **Academic profile links**: ORCID, Google Scholar, RePEc, institutional profile, GitHub and social profiles.
7. **Current work hierarchy**: distinguish published, job-market paper, under-review, ongoing, accepted/selected, and delivered/presented.

### Features intentionally deferred

- **Plotly/D3 research visualizations:** not added because no approved, attributable dataset/figure was present. A visualization should be a genuine research object, not a decorative mock chart.
- **Search/filter controls for papers:** potential phase-two improvement; current archive and theme anchors are functional but the portfolio is still small.
- **Individual project microsites:** structure is ready conceptually; full project pages should be added when public assets (abstract, PDF, slides, replication code, figures) can be bundled.
- **Media items:** intentionally empty pending verified URLs/participation. Empty-but-truthful is preferable to a fabricated press history.
- **A custom logo or new headshot:** not created; the configured profile image remains.
- **Custom-domain migration:** current GitHub Pages URL remains. A domain can be considered separately; it is not required for quality.

---

## 4. Page-by-page explanation of the revised website

### 4.1 Home — [/] ([_pages/about.md](../_pages/about.md))

**Purpose:** immediately communicate who the scholar is, what the research does, and where the reader should go next.

**What appears:**
- Kicker: Finance · International Finance · Applied Macroeconomics.
- Main proposition: research on exchange rates, global capital markets, and macro-financial risk.
- Short affiliation/degree bio: Assistant Professor at Pontificia Universidad Javeriana, Bogotá; Ph.D. in Economics from Copenhagen Business School (2024); research on international financial linkages, uncertainty, currency markets and macroeconomic adjustment.
- Three actions: Explore Research, Academic CV, Google Scholar.
- Field chips for International Finance, Applied Macroeconomics, Financial Economics, and Bogotá/Colombia.
- Three agenda cards: FX uncertainty/parity; dollar privilege/capital flows; reserves/intervention.
- Latest publication spotlight for the 2026 CIP/macroprudential paper, with coauthor, journal, volume/article number, and DOI.
- Selected current work cards: job-market paper; food inflation; teaching and academic activities.
- Academic-profile links and a note that conference selection/acceptance is not automatically presentation.

**Design interpretation:** it is a research-led hero rather than a long “welcome to my website” biography. The CTA choices prioritize research and CV; Google Scholar is a secondary scholarly action. Spotlight creates a reason for the homepage to change when a new paper, talk, or public-facing output becomes the current highlight.

**Review point:** keep “latest publication” aligned with actual publisher status and date. The CIP article was moved out of a previous R&R/working-paper presentation into Published (2026) in this refresh.

### 4.2 Vitae — [/vitae/] ([_pages/vitae.md](../_pages/vitae.md))

**Purpose:** concise, readable academic résumé with a PDF as the authoritative full record.

**Sections:**
- Download current CV PDF hosted in the Archivos repository.
- Education: CBS Ph.D. 2021–24, Rutgers MA 2018–20, Universidad del Valle MSc 2014–16 and BA 2007–11, Minnesota visiting graduate student 2022.
- Appointments: Javeriana assistant professor; CBS Ph.D. fellow; Univalle lecturer/research roles; PROESA and CAMACOL consulting; Banco de Occidente FX trading-desk internship.
- Teaching: Javeriana finance courses; executive education in Machine Learning and ESG; CBS TA; Univalle; Universidad de Medellín.
- Awards: Best Academic Poster (2016), Fulbright Pasaporte a la Ciencia (2017), Banco de la República scholarship (2018), Otto Mønsted scholarships (2022–23).
- Research affiliation: Risval.
- Selected supervision/service with student names withheld.

**Design interpretation:** HTML Vitae gives search engines and visitors a usable summary; the PDF remains the comprehensive formal CV. It avoids embedding a giant JSON-CV-like table or fake structured CV records.

**Review point:** periodically refresh the PDF URL and add precise executive-programme names/dates only when verified.

### 4.3 Research — [/research/] ([_pages/research.md](../_pages/research.md))

**Purpose:** authoritative academic portfolio—published papers, abstracts, working papers and status.

**Organization:**
- Introductory research portfolio and four theme nodes.
- Published articles using expandable summaries/abstracts.
- Working papers and status labels.
- Research-in-progress list and a link to the thematic Research Agenda.

**Ten journal articles recorded:**
1. Fernández-Mejía & Granados (2026), “CIP Deviations, Commodity Markets Shocks, and the Role of Macroprudential Policy,” *Journal of International Financial Markets, Institutions & Money*, 113, 102392. DOI 10.1016/j.intfin.2026.102392.
2. Fernández-Mejía (2024), “Extremely Stablecoins,” *Finance Research Letters*, 63, 105268. DOI 10.1016/j.frl.2024.105268.
3. Fernández-Mejía (2023), “Exchange rate forecasts for Colombia,” *Cuadernos de Administración*, 39(76), e1013248. DOI 10.25100/cdea.v39i76.13248.
4. Fernández-Mejía, Prada & Alonso (2019), “Exchange Rate Pass-Through to Healthcare Prices in Colombia,” *Cuadernos de Economía*, 38(77), 523–550. DOI 10.15446/cuad.econ.v38n77.66189.
5. Fernández-Mejía, Chuliá & Uribe (2018), “Currency downside risk, liquidity, and financial stability,” *Journal of International Money and Finance*, 89, 83–102. DOI 10.1016/j.jimonfin.2018.09.009.
6. Fernández-Mejía (2017), “Measuring Market Risk for an Agricultural Exporter Firm: A Copula Approach,” *Academia - Revista Latinoamericana de Administración*, 30(1), 72–86. DOI 10.1108/ARLA-09-2015-0254.
7. Fernández-Mejía & Uribe (2016), “Analysis of explosive processes in financial asset prices: Evidence from around the world,” *Revista Finanzas y Política Económica*, 8(1), 83–103. DOI 10.14718/revfinanzpolitecon.2016.8.1.5.
8. Fernández-Mejía, Uribe & Jiménez (2015), “Regimes of volatility of the rate of exchange in Colombia and policy interventions,” *Investigación Económica*, 74(293), 131–170. DOI 10.1016/j.inveco.2015.06.002.
9. Fernández-Mejía & Uribe (2014), “Systemic risk in the Colombian stock market: Diversification alternatives under extreme events,” *Cuadernos de Economía*, 33(63), 613–634. DOI 10.15446/cuad.econ.v33n63.45350.
10. Fernández-Mejía & Uribe (2014), “Financial bubbles and recent behavior of the Latin American stock markets,” *Lecturas de Economía*, 81, 57–90. DOI 10.17533/udea.le.n81a3.

**Current working-paper records:**
- *The Uncertain Exorbitant Privilege and Duty* — job-market paper; structural VAR using external instruments, narrative/event inequalities and shock-dependent restrictions to examine uncertainty shocks and U.S. net foreign asset position. PDF and SSRN link supplied.
- *Exchange Rate Uncertainty and Interest Rate Parity* — under review according to last public listing; status must be updated if it changed.
- *International Reserves Patterns and Clusters* — with Humberto Martínez-Beltrán; older draft was “International Reserves Redux”; canonical title still requires confirmation.
- *Value Premium at Risk* — with Jorge Mario Uribe.
- *Fueling the Fire: Capital Flows and Financial Boom-Busts*.
- Food-inflation research with Ana M. Pérez and Metin Çakır; title discrepancy pending confirmation.
- *Measuring FX Intervention Effects*.

**Design interpretation:** article details collapse to summaries so the page remains scannable while preserving access to abstracts. The portfolio should eventually normalize every item into the same bibliographic schema (title, coauthors, status, date, journal, DOI, abstract, links).

### 4.4 Research Agenda — [/research-agenda/] ([_pages/research-agenda.md](../_pages/research-agenda.md))

**Purpose:** make the unifying intellectual programme visible, rather than requiring visitors to infer connections from a chronological list.

**Four navigable themes:**
1. **FX uncertainty & parity:** exchange-rate uncertainty, CIP, liquidity, currency risk and macroprudential policy.
2. **Global balance sheets:** U.S. NFA, exorbitant privilege, portfolio flows, convenience yield and dominant-currency pricing.
3. **Reserves & intervention:** reserve accumulation/patterns, foreign-exchange policy and intervention effects.
4. **Food inflation:** supply/demand shocks and heterogeneous responses in Latin America.

The top map is explicitly an **index of themes**, not a statistical network, quantitative relationship, or causal graph. Each theme has narrative context and connected papers/projects. The page highlights public PDFs and SSRN when known.

**Design interpretation:** this is the most distinctive personalized element of the current build. It is a compact interactive table-of-contents that supports readers who arrive with a topic rather than a paper title. It borrows the taxonomy idea from Chen Lian and Eric Budish but does not claim their research-lab scale.

### 4.5 Publications — [/publications/] ([_pages/publications.html](../_pages/publications.html), `_publications/` collection)

**Purpose:** standardized, archive-like publication discovery and citation access.

**What it does:** uses Jekyll’s publication collection and existing archive rendering; links to Google Scholar and records the ten peer-reviewed items with DOI/year metadata.

**Design interpretation:** a conventional publication archive is useful and familiar. It is deliberately separate from Research, which is explanatory and abstract-rich. Year-level date metadata is used when exact publication day was not verified; fake January 1 dates were removed.

**Review point:** confirm that citation formatting, DOI links, and any publisher-version links resolve; consider adding BibTeX downloads or a “Cite” control later.

### 4.6 Talks & Conferences — [/talks/] ([_pages/talks.html](../_pages/talks.html))

**Purpose:** distinguish actual presentation history from upcoming/selected/accepted participation.

**Selected / accepted for 2026, presentation delivery not independently confirmed:**
- *The Uncertain Exorbitant Privilege and Duty* — NASM 2026 selection.
- Same paper — SWFA 2026 selection, Dallas.
- *Exchange Rate Uncertainty and Interest Rate Parity* — SCE 2026 selection, Venice.
- Food-inflation paper — accepted for IX Congreso de Economía Colombiana, Universidad de los Andes.

**Reported/documented presentations:**
- AAEA Annual Meeting 2025: food-inflation research, listed as presented in academic profile material.
- 16th SoFiE Annual Conference, Rio de Janeiro, 3–6 June 2024: *Exchange Rate Uncertainty and Interest Rate Parity* (CVLAC/programme record; old “Expected” label corrected).
- 2023: EEA Barcelona; IAAE Oslo; Finance Forum Málaga; Paris Nanterre Ph.D. conference; Trans-Atlantic Doctoral Conference at LBS; paper listed as exchange-rate uncertainty/interest-rate parity.
- 2022 Global Finance Conference, Braga: same paper.
- 2017 Finance Forum, Madrid: currency downside risk/liquidity/financial stability.
- 2016 V Congreso de Economía Colombiana, Universidad de los Andes: pass-through paper; poster/presentation and Best Academic Poster.
- 2015 Universidad del Valle research symposium: agricultural investment/project selection.
- 2015 Charlas de los Viernes: CVLAC lists presenter, title not documented.

**Additional entries with incomplete metadata:** Minnesota Finance seminar, Rutgers, CBS seminars, EBES Warsaw and RSEP Rome appear in older records, but year/title/participation detail is incomplete and is not invented.

**Design interpretation:** status chips and separated headings are a deliberate accuracy mechanism. “Selected” must never be visually indistinguishable from “Presented.” The user should confirm outcomes after conferences occur; if delivery is verified, update status and add date/session/link.

### 4.7 Teaching — [/teaching/] ([_pages/teaching.md](../_pages/teaching.md))

**Purpose:** present teaching as a coherent professional contribution and provide stable course entry points.

**Cards:**
- Financial Theory (2025 archive).
- International Finance (2025 archive).
- Office hours.
- Executive education: Machine Learning & ESG (programme names/dates not invented).

**Historical teaching:**
- Javeriana: Financial Theory and International Finance (2024 onward); Asset Pricing and Corporate Finance (2023).
- CBS: TA for Macroeconomics and Applied Econometrics.
- Universidad del Valle: Monetary Theory and Policy; Financial Economics.
- Universidad de Medellín: Intermediate Macroeconomics, Spring 2023.

**Design interpretation:** course archive cards reduce clutter and set the expectation that course content is an organized resource. Course pages are explicitly marked as 2025 archives; the site does not imply they are live 2026 syllabi. Private Campus Virtual content is not falsely represented as open access.

### 4.8 Media & Public Engagement — [/media/] ([_pages/media.md](../_pages/media.md))

**Purpose:** host confirmed interviews, podcasts, media contributions, and public-facing finance/economics commentary.

**Current state:** a designed empty-state/curation message, not a populated media archive. No media entries were verified sufficiently to list.

**Important correction:** institutional profile items on yellow fever, mpox, and face-mask policy were misattributed. The owner states that no health-related talks were given. These items are excluded and must not be reintroduced. The academic paper on exchange-rate pass-through to healthcare prices is valid research and remains in publications; it is not a media appearance.

**Design interpretation:** a separate section is better than mixing press with conference presentations. Empty state signals a deliberate evidence policy; populate only with outlet, subject, date, link and owner-confirmed participation.

### 4.9 Useful Links and auxiliary pages

The Useful Links section remains available but was removed from the primary navigation to avoid overcrowding. It houses data sources, programming, and literature-review resources. These are supporting utilities rather than the core public narrative.

The privacy/terms page was rewritten to reflect the actual repository configuration rather than retaining generic AcademicPages boilerplate. The old CV-json route now directs visitors to the Vitae page, and the current CV route points to the maintained PDF. Template/demo pages were removed where they did not serve the scholar.

---

## 5. GitHub files to review: code and content review map

The following is the practical list of files to inspect in the repository. These are the files that implement the redesign or materially control content. “Review” here means inspect source and maintain it; the site is already committed to the default branch.

### Core design and navigation

| File | Why it matters | What to inspect |
|---|---|---|
| [`_sass/_academic.scss`](../_sass/_academic.scss) | Main custom design system | Tokens, heading/body hierarchy, card hover, breakpoints, accessibility/reduced motion, specificity conflicts with theme |
| [`assets/css/main.scss`](../assets/css/main.scss) | Imports SCSS into Jekyll build | Confirm `academic` is imported after theme/layout partials and custom rules override cleanly |
| [`_data/navigation.yml`](../_data/navigation.yml) | Primary navigation | Eight items: Home, Vitae, Research, Agenda, Publications, Talks, Teaching, Media; ensure no duplicates or overcrowding |
| [`_config.yml`](../_config.yml) | Global metadata, profile, URL, theme and analytics | Canonical URL, author/social links, image, publication/talk collection settings, analytics disabled/configuration, permalink consistency |

### Page content

| File | Responsibility |
|---|---|
| [`_pages/about.md`](../_pages/about.md) | Homepage hero, research cards, latest publication, selected current work and profile links |
| [`_pages/vitae.md`](../_pages/vitae.md) | HTML CV summary and maintained PDF link |
| [`_pages/research.md`](../_pages/research.md) | Published abstracts, working papers and project statuses |
| [`_pages/research-agenda.md`](../_pages/research-agenda.md) | Theme map and project-level explanations |
| [`_pages/talks.html`](../_pages/talks.html) | Conference selection/acceptance versus documented delivery |
| [`_pages/teaching.md`](../_pages/teaching.md) | Course archives and teaching history |
| [`_pages/media.md`](../_pages/media.md) | Public engagement archive and provenance guardrail |
| [`_pages/publications.html`](../_pages/publications.html) | Collection-based publication archive rendering |
| [`_pages/useful-links*.md`](../_pages/) | Supporting resources; secondary navigation |

### Data and collection files

- [`_publications/`](../_publications/) — one Markdown record per journal article; audit titles, author order, journal metadata, DOI, and date precision.
- [`_data/authors.yml`](../_data/authors.yml) — author identity/profile links; ensure no sample authors or fake institutional details.
- [`_data/cv.json`](../_data/cv.json) — structured CV source; verify it is not being used to regenerate content with stale/fictitious records.
- [`README.md`](../README.md) — public repository guide and page map.

### Cleanup and configuration files worth checking

- [`_pages/terms.md`](../_pages/terms.md) — privacy/terms claims must remain aligned with actual configuration.
- [`_pages/cv.md`](../_pages/cv.md) and [`_pages/cv-json.md`](../_pages/cv-json.md) — legacy CV endpoints and redirects.
- [`.github/workflows/`](../.github/workflows/) — Jekyll build/deploy and any talk-scraping automation; validate that automated imports do not silently relabel selected events as delivered presentations.
- [`markdown_generator/`](../markdown_generator/) and `scripts/` — publication/CV generation; test before regenerating so that stale BibTeX or JSON cannot reintroduce deleted placeholder content.

### Technical review checklist

- [ ] Jekyll build and deployment are both green (a green build alone does not prove deployment completed).
- [ ] No broken internal anchors, DOI links, PDF links, or mobile overflow.
- [ ] Keyboard tab order and visible focus are adequate for nav/cards/details.
- [ ] Contrast meets WCAG AA for small text; muted text is not too pale.
- [ ] Reduced-motion preference removes nonessential motion.
- [ ] Homepage latest-publication status matches Research and Publications.
- [ ] Conference status categories remain distinct.
- [ ] No sample/demo AcademicPages material remains visible.
- [ ] Structured CV, BibTeX, and Markdown collection do not contradict one another.
- [ ] Media items are direct-source verified and owner-confirmed.
- [ ] The actual public rendered page has been visually checked at desktop/tablet/mobile widths.

---

## 6. Content corrections and provenance decisions

The refresh was not simply a rewrite. It corrected or normalized source records:

- The 2026 CIP paper is now a publication, not an R&R working paper.
- Publication archive dates avoid fabricated exact days; year-level precision is used unless a day is confirmed.
- The previous “Expected” status on SoFiE 2024 was replaced with a documented presentation listing.
- Selection/acceptance in NASM, SWFA, SCE and IX CEC is not asserted as attendance/presentation.
- The reserves project title remains a documented mismatch: current label *International Reserves Patterns and Clusters*, earlier draft *International Reserves Redux*.
- Food inflation has inconsistent public titles; it is one ongoing project pending confirmation of the official manuscript title.
- The media page excludes the owner-corrected health-related misattributions.
- AcademicPages sample posts, sample author records, fake CV entries, demo portfolio records, future-dated template content, and irrelevant template pages were removed.
- Privacy/terms boilerplate was replaced by repository-specific language.
- The old CV JSON route points users to a maintained Vitae destination rather than implying that a template route is a current complete CV.

Detailed provenance and all sourced biographical/conference records are in [website-content-audit-and-update.md](website-content-audit-and-update.md).

---

## 7. Recommended next improvements, ranked

### Priority 1 — editorial maintenance and factual confirmation
1. Confirm 2026 conference outcomes: NASM, SWFA, SCE, and IX CEC.
2. Confirm canonical title for reserves project and food-inflation paper.
3. Confirm whether *Exchange Rate Uncertainty and Interest Rate Parity* remains under review.
4. Add any verified finance/economics media appearances.
5. Ensure latest PDF CV and website Vitae remain synchronized.

### Priority 2 — research assets (highest payoff)
For each flagship paper/project, create a reusable asset panel:
- Working paper/publisher PDF
- Abstract
- Slides
- Online appendix
- Replication code and data (if legally/publicly shareable)
- BibTeX
- Presentation/podcast/press links
- Short “research question / contribution / result” summary

Start with the 2026 CIP paper and the job-market paper. This is the closest adaptation of the best observed practices at Cattaneo, Lazarus and Budish.

### Priority 3 — thoughtful interactivity
- Filter publications by topic, status, year or coauthor.
- Add a lightweight project index/search.
- Add one or two original research visualizations when actual public data or published figures are available.
- Consider a citation/BibTeX button and copyable DOI.
- Use project pages rather than giant abstracts on one scroll-heavy page once there are enough active papers.

### Priority 4 — domain and visual refinement
- Consider a custom domain and canonical URL only if desired; GitHub Pages is already suitable for this content.
- Add a small custom monogram/logo only if it improves visual recognition; the current typographic identity is intentionally enough.
- Review typography and spacing on mobile and institutional networks; avoid dependency on third-party scripts for core content.

---

## 8. Current state and build note

The redesign and content edits were committed to `master`. GitHub Actions run **47425332439** reported the Jekyll build and report-build-status jobs as successful; at the last status check, the deploy job was still processing. Therefore, a successful build was verified, while deployment completion should be confirmed from the Actions run and the live site before declaring the public deployment fully finished.

---

## 9. Final design judgment

The current design is a purposeful middle ground between a standard AcademicPages CV and a bespoke research-lab site:

- It adopts **Gopinath's clarity and spotlight** without copying her exact page.
- It borrows **Cattaneo/Lazarus asset completeness** as a direction for future paper-level pages.
- It adopts **Chen Lian/Budish topic-first navigation** to communicate a coherent research programme.
- It follows **Stantcheva's separation of research, media, teaching and broader engagement**.
- It treats **Heiss-style course microsites** as a future teaching opportunity.
- It adds enough editorial styling to distinguish the scholar while remaining maintainable through Markdown, Jekyll and SCSS.

The main unfinished work is not visual decoration. It is **verified research assets, metadata consistency, and status updates**. Those additions will make the site genuinely more useful to scholars, seminar organizers, students, policymakers and media, rather than merely more attractive.
