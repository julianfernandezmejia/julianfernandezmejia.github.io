---
layout: single
permalink: /
title: "Julián Fernández Mejía"
author_profile: false
classes: [home-page]
redirect_from: [/about/, /about.html]
---

{% assign latest = site.data.news | sort: "date" | reverse %}

<div class="academic-home">

<section class="home-hero" aria-labelledby="home-name">
  <svg class="home-hero__waves" viewBox="0 0 1200 400" preserveAspectRatio="none" aria-hidden="true" focusable="false">
    <path d="M0 300 C 150 250, 260 330, 400 280 S 650 180, 800 230 S 1050 140, 1200 170" />
    <path d="M0 340 C 180 300, 300 360, 460 320 S 700 240, 860 270 S 1080 200, 1200 220" />
    <path d="M0 250 C 120 220, 240 280, 380 240 S 620 140, 760 180 S 1020 100, 1200 120" />
  </svg>
  <div class="home-hero__text">
    <p class="home-hero__kicker">International Finance · Applied Macroeconomics · Financial Economics</p>
    <h1 id="home-name" class="home-hero__name">Julián Fernández Mejía</h1>
    <p class="home-hero__role">Assistant Professor of Finance · Ph.D. in Economics, Copenhagen Business School, 2024</p>
    <p class="home-hero__lede">I study how currency markets interact with the broader financial system and what determines them. In particular, I focus on how exchange rates affect the valuation of, and the interaction between, economies, which in turn shapes international capital flows and global balance sheets. Because these flows respond to international shocks, they also drive the reserve accumulation and foreign-exchange interventions of central banks, whose actions then feed back into the currency market. Through this lens, my work helps explain deviations from exchange-rate parity and the evolution of the U.S. external position.</p>
    <div class="home-hero__actions">
      <a class="hero-btn hero-btn--solid" href="/research/">Explore research</a>
      <a class="hero-btn" href="https://raw.githubusercontent.com/julianfernandezmejia/Archivos/main/JMP%20-%20The_Uncertain_Exorbitant_Privilege_and_Duty.pdf">Job-market paper (PDF)</a>
      <a class="hero-btn" href="/files/CV-Julian-Fernandez-Mejia.pdf">CV (PDF)</a>
    </div>
  </div>
  <figure class="home-hero__portrait">
    <img src="/images/portrait-julian-fernandez-mejia.jpg" alt="Portrait of Julián Fernández Mejía" width="900" height="893" fetchpriority="high">
  </figure>
</section>

<ul class="home-keywords" aria-label="Research keywords">
  <li>Exchange-rate uncertainty</li>
  <li>Covered interest parity</li>
  <li>Capital flows</li>
  <li>Net foreign assets</li>
  <li>Exorbitant privilege</li>
  <li>International reserves</li>
  <li>FX intervention</li>
  <li>Macroprudential policy</li>
  <li>Commodity shocks</li>
  <li>Food inflation</li>
  <li>Currency risk</li>
  <li>Structural VARs</li>
</ul>

<section class="home-section home-about" aria-labelledby="home-about-title">
  <header class="home-section__head">
    <p class="academic-eyebrow">Research</p>
    <h2 id="home-about-title">What I work on</h2>
  </header>
  <div class="home-about__grid">
    <div class="home-about__item">
      <h3>Currency markets and global balance sheets</h3>
      <p>The dollar sits at the center of the international monetary system. When uncertainty rises, investors rebalance toward U.S. safe assets, the U.S. net foreign asset position improves, and funding conditions tighten for the rest of the world. My job-market paper, <a href="/research/#jmp"><em>The Uncertain Exorbitant Privilege and Duty</em></a>, quantifies this mechanism: shocks to exchange-rate and macroeconomic uncertainty reduce the U.S. net foreign asset deficit, and macroeconomic uncertainty has the larger and more persistent effect. Related work builds a direct measure of exchange-rate uncertainty and shows that it helps explain deviations from covered interest parity, the textbook no-arbitrage condition of currency markets.</p>
    </div>
    <div class="home-about__item">
      <h3>Macroeconomic Policy Effects on Open Economies</h3>
      <p>In open economies, global shocks arrive through the exchange rate, and the effects of policy depend on how it interacts with currency markets. With <a href="https://scholar.google.com/citations?user=DvhsuuQAAAAJ">Camilo Granados</a>, I show that macroprudential tightening and commodity shocks move covered-interest-parity deviations very differently in advanced and emerging economies, so the same regulation can shield domestic markets while also limiting arbitrage. Building on this, my work in progress studies how countries accumulate international reserves and why their strategies cluster (with <a href="https://scholar.google.com/citations?user=bJPLi10AAAAJ">Humberto Martínez-Beltrán</a>), and how foreign-exchange intervention shocks transmit through the economy. On the inflation side, with <a href="https://sites.google.com/view/anamelissaperez/">Ana M. Pérez</a> and <a href="https://scholar.google.com/citations?user=TwPxTFAAAAAJ">Metin Çakır</a>, I find that monetary tightening lowers food inflation only in some Latin American countries; my funded project, <a href="/research/#grants"><em>What Do We Know about Inflation and Poverty in Latin America?</em></a>, extends this work to the effects of inflation on household welfare.</p>
    </div>
    <div class="home-about__item">
      <h3>Asset pricing, risk, and liquidity</h3>
      <p>My asset-pricing work studies how risk and liquidity are priced across markets. With <a href="https://scholar.google.com/citations?user=dXsEMwUAAAAJ">Jorge M. Uribe</a>, I study the link between tail risk and the value premium in U.S. equity markets, and a second project examines how ESG indicators steer financial flows across world markets. In Latin America, I study how a few large "granular" firms shape asset prices, liquidity, and risk. Earlier work documents tail-risk and liquidity spillovers across global currencies, extreme price swings in stablecoins, and systemic risk and bubbles in Latin American stock markets.</p>
    </div>
  </div>
</section>

<section class="home-section home-news" aria-labelledby="home-news-title">
  <header class="home-section__head">
    <p class="academic-eyebrow">What's new</p>
    <h2 id="home-news-title">Latest news</h2>
    <a class="home-section__more" href="/news/">All news, filterable →</a>
  </header>
  <ol class="news-list news-list--compact">
    {% for n in latest limit: 5 %}{% include news-item.html item=n %}{% endfor %}
  </ol>
</section>

<section class="home-spotlight" aria-labelledby="jmp-title">
  <div class="home-spotlight__text">
    <p class="academic-eyebrow">Job-market paper</p>
    <h2 id="jmp-title">The Uncertain Exorbitant Privilege and Duty</h2>
    <p>How do shocks to exchange-rate and macroeconomic uncertainty affect the U.S. net foreign asset position? A structural VAR combining external instruments, narrative (event) inequalities, and shock-dependent restrictions shows that both shocks <strong>reduce the U.S. NFA deficit</strong>, with macroeconomic uncertainty exerting the larger and more persistent effect — consistent with convenience-yield and dominant-currency-pricing views of the dollar.</p>
    <p class="home-spotlight__links">
      <a class="academic-button primary" href="https://raw.githubusercontent.com/julianfernandezmejia/Archivos/main/JMP%20-%20The_Uncertain_Exorbitant_Privilege_and_Duty.pdf">Latest version (PDF)</a>
      <a class="academic-button" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4800889">SSRN</a>
      <a class="academic-button" href="/research/#working-papers">Abstract</a>
    </p>
  </div>
  <figure class="home-spotlight__figure">
    <img src="/images/jmp-impulse-responses.jpg" alt="Grid of impulse-response functions from the job-market paper: responses of macroeconomic uncertainty, net foreign assets, and exchange-rate uncertainty to each structural shock over 60 months." loading="lazy" width="1100" height="850">
    <figcaption>Impulse responses to macroeconomic-uncertainty, NFA, and exchange-rate-uncertainty shocks (60 months). Figure from the paper.</figcaption>
  </figure>
</section>

<section class="home-section" aria-labelledby="agenda-title">
  <header class="home-section__head">
    <p class="academic-eyebrow">Research agenda</p>
    <h2 id="agenda-title">Four connected questions</h2>
    <a class="home-section__more" href="/research-agenda/">Agenda map →</a>
  </header>
  <div class="theme-grid">
    <a class="theme-card" href="/research-agenda/#fx-parity"><span class="theme-card__num">01</span><strong>FX uncertainty &amp; parity</strong><span>Why do covered-interest-parity deviations widen with exchange-rate uncertainty, and when does macroprudential policy help?</span></a>
    <a class="theme-card" href="/research-agenda/#global-balance-sheets"><span class="theme-card__num">02</span><strong>The dollar &amp; global balance sheets</strong><span>Uncertainty shocks, the U.S. net foreign asset position, convenience yields, and capital flows.</span></a>
    <a class="theme-card" href="/research-agenda/#policy-risk"><span class="theme-card__num">03</span><strong>Reserves &amp; intervention</strong><span>Patterns of reserve accumulation and the transmission of foreign-exchange intervention.</span></a>
    <a class="theme-card" href="/research-agenda/#inflation"><span class="theme-card__num">04</span><strong>Food inflation in Latin America</strong><span>Heterogeneous responses of food prices to oil, activity, and monetary-policy shocks.</span></a>
  </div>
</section>

<section class="home-feature" aria-labelledby="latest-pub">
  <p class="academic-eyebrow">Latest publication · 2026</p>
  <h2 id="latest-pub">CIP Deviations, Commodity Markets Shocks, and the Role of Macroprudential Policy</h2>
  <p>With <a href="https://scholar.google.com/citations?user=DvhsuuQAAAAJ">Camilo Granados</a> · <em>Journal of International Financial Markets, Institutions &amp; Money</em>, 113, 102392.</p>
  <a class="academic-button primary" href="https://doi.org/10.1016/j.intfin.2026.102392">Read the article</a>
  <a class="academic-button" href="/research/#published">All publications</a>
</section>

<section class="home-journalists" aria-labelledby="home-journalists-title">
  <p class="academic-eyebrow">Media</p>
  <h2 id="home-journalists-title">For journalists</h2>
  <p>I comment on the Colombian peso and the dollar, interest rates and inflation, oil prices, pensions, and digital payments, in Spanish and English. See <a href="/media/">recent interviews</a> or write to <a href="mailto:fernandez.julian@javeriana.edu.co">fernandez.julian@javeriana.edu.co</a>.</p>
</section>

<section class="home-section home-contact" aria-labelledby="contact-title">
  <div>
    <p class="academic-eyebrow">Contact</p>
    <h2 id="contact-title">Get in touch</h2>
    <p><a href="mailto:fernandez.julian@javeriana.edu.co">fernandez.julian@javeriana.edu.co</a><br>
    Office 39, Fourth Floor, Edificio Jorge Hoyos Vásquez S.J.<br>
    Cra. 7 No. 40-62, Bogotá, Colombia</p>
    <p class="academic-note">Students: advising is by appointment — see <a href="/teaching/office-hours/">office hours</a>. Thesis supervision is described in the <a href="/vitae/#supervision">Vitae</a>.</p>
  </div>
  <div>
    <p class="academic-eyebrow">Academic profiles</p>
    <ul class="profile-links">
      <li><a href="https://scholar.google.com/citations?user=xfHHF94AAAAJ">Google Scholar</a></li>
      <li><a href="https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=5204270">SSRN</a></li>
      <li><a href="https://ideas.repec.org/f/pfe461.html">RePEc / IDEAS</a></li>
      <li><a href="https://orcid.org/0000-0003-1701-5164">ORCID</a></li>
      <li><a href="https://www.researchgate.net/profile/Julian_Fernandez_Mejia">ResearchGate</a></li>
      <li><a href="https://scienti.minciencias.gov.co/cvlac/visualizador/generarCurriculoCv.do?cod_rh=0001612276">CvLAC</a></li>
      <li><a href="https://www.linkedin.com/in/juli%C3%A1n-fern%C3%A1ndez-6784416a/">LinkedIn</a></li>
      <li><a href="https://twitter.com/julianfdezme">X / Twitter</a></li>
      <li><a href="https://github.com/julianfernandezmejia">GitHub</a></li>
    </ul>
  </div>
</section>

</div>
