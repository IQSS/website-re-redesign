---
title: "Data Science Services"
date: 2026-05-28
lastmod: 2026-12-04
draft: false
layout: "resource-page"
hide_header: true
subtitle: "Free help with statistics, code, data, and AI agents for Harvard and MIT researchers."
source_url: https://www.iq.harvard.edu/data-science-services
---

<div class="live-page">
<img class="page-logo" src="../../images/dss-logo-2880.png" alt="Data Science Services" />
<h2>Free help with statistics, code, data, and AI agents for Harvard and MIT researchers.</h2>
<p class="button-row button-row--center"><a class="button button--lg button--dss" href="{{< relref "services/data-science/data_science_services_contact_us" >}}">Request help</a></p>

<h2>What we can help with</h2>
<p>Any stage of a research project that will be published, from the first design to the reviewers' comments.</p>
<figure class="dss-figure">
<img class="wide" src="../../images/landing-honeycomb-3840.png" alt="What we can help with: research with AI agents, and twenty areas: study design, survey design, causal inference, regression, multilevel, and Bayesian models, machine learning, simulation, missing data, data cleaning, databases, web scraping and text, data visualization, methods, results, and reviews, dashboards and web apps, reproducible research, version control, R, Python, and Stata, R packages and software, high-performance computing, cloud and big data, data storage and sharing" />
</figure>

<style>
/* "What we do" cards open the matching terms in a navy drawer below them,
   one at a time (Liz, 2026-12-04). Each card's heading holds a button whose
   click area is stretched over the whole card; the Training card's own link
   sits above that area so it still works on its own. Without JavaScript the
   drawer simply shows all four terms. */
.resource-page .dss-terms-cards .card { position: relative; cursor: pointer; }
.resource-page .dss-term-toggle {
  all: unset;
  cursor: pointer;
  display: inline-flex;
  align-items: baseline;
  gap: 6px;
}
.resource-page .dss-term-toggle::after {   /* the click area: the whole card */
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 8px;
}
.resource-page .dss-term-toggle:focus-visible::after {
  outline: 3px solid var(--accent-dark-vibrant);
  outline-offset: 2px;
}
/* A large chevron centred at the foot of each card (Liz, 2026-12-04): it
   points down while the card's terms are closed and flips up when open.
   The cards are flex columns so every chevron sits on the same line.
   Shown only once the script is running, since without it the cards do
   not open anything. */
.resource-page .dss-terms-cards .card { display: flex; flex-direction: column; }
.resource-page .dss-card-arrow { display: none; }
.resource-page .dss-terms-cards.is-ready .dss-card-arrow {
  display: block;
  width: 16px;
  height: 16px;
  margin: auto auto 0;
  padding-top: 18px;
  box-sizing: content-box;
  position: relative;
}
.resource-page .dss-terms-cards.is-ready .dss-card-arrow::before {
  content: "";
  position: absolute;
  left: 0;
  bottom: 6px;
  width: 14px;
  height: 14px;
  border-right: 3px solid var(--accent-dark-vibrant);
  border-bottom: 3px solid var(--accent-dark-vibrant);
  transform: rotate(45deg);
  transition: transform .2s ease, bottom .2s ease;
}
.resource-page .dss-terms-cards .card.is-open .dss-card-arrow::before {
  bottom: -2px;
  transform: rotate(-135deg);
}
.resource-page .dss-terms-cards .card:hover .dss-card-arrow::before { border-color: var(--orange-brand); }
.resource-page .dss-terms-cards .card a { position: relative; z-index: 1; }
.resource-page .dss-terms-cards .card.is-open {
  border-color: var(--accent-dark-vibrant);
  box-shadow: 0 0 0 2px var(--accent-dark-vibrant), 0 6px 20px rgba(0,0,0,0.1);
}
/* A small pointer from the open card down to the drawer. */
.resource-page .dss-terms-cards .card.is-open::before {
  content: "";
  position: absolute;
  left: 50%;
  bottom: -17px;
  transform: translateX(-50%);
  border: 9px solid transparent;
  border-top-color: var(--accent-dark-vibrant);
}
.resource-page .dss-terms.band { margin-top: 24px; }
/* Once the script has moved it into the grid: a full-width row. */
.resource-page .dss-terms-cards .dss-terms.band { grid-column: 1 / -1; margin: 4px 0; padding: 32px 0 36px; }
.resource-page .dss-terms .dss-term h3 { margin-top: 0; }
.resource-page .dss-terms .dss-term + .dss-term { margin-top: 28px; }   /* no-JS: all four */
.resource-page .dss-terms .dss-term__reply { margin: 18px 0 0; font-style: italic; opacity: .9; }
.resource-page .dss-terms.is-ready .dss-term { margin-top: 0; animation: dss-term-in .25s ease; }
@keyframes dss-term-in { from { opacity: 0; transform: translateY(-6px); } to { opacity: 1; transform: none; } }
@media (prefers-reduced-motion: reduce) {
  .resource-page .dss-terms.is-ready .dss-term { animation: none; }
  .resource-page .dss-card-arrow::before { transition: none; }
}
</style>

<h2>What we do</h2>
<div class="card-grid card-grid--four dss-terms-cards">
<div class="card">
<img src="../../images/landing-service-1-consulting.png" alt="stylized lightbulb icon" />
<h3><button type="button" class="dss-term-toggle" aria-expanded="false" aria-controls="dss-term-consulting">Consulting</button></h3>
<p>Advice on a research problem: study design, data, code, models, results, and working with AI agents. Free for up to three hours per publication.</p>
<span class="dss-card-arrow" aria-hidden="true"></span>
</div>
<div class="card">
<img src="../../images/landing-service-2-collaboration.png" alt="doubled-up person icon" />
<h3><button type="button" class="dss-term-toggle" aria-expanded="false" aria-controls="dss-term-collaboration">Collaboration</button></h3>
<p>A data science specialist joins your project for as long as it takes and co-authors the output. $150 an hour.</p>
<span class="dss-card-arrow" aria-hidden="true"></span>
</div>
<div class="card">
<img src="../../images/landing-service-3-tool-building.png" alt="shipping box icon" />
<h3><button type="button" class="dss-term-toggle" aria-expanded="false" aria-controls="dss-term-tools">Analytical tool building</button></h3>
<p>We turn your method or analysis pipeline into documented R code, released as open source. Free for Harvard, except a flat $1,000 for HMS and MIT affiliates.</p>
<span class="dss-card-arrow" aria-hidden="true"></span>
</div>
<div class="card">
<img src="../../images/landing-service-4-training.png" alt="Training" />
<h3><button type="button" class="dss-term-toggle" aria-expanded="false" aria-controls="dss-term-training">Training</button></h3>
<p>Self-paced materials from our workshops in R, Python, and Stata, and beginner's guides to the tools around them. Live workshops return in 2027. Free. <a href="https://iqss.github.io/dss-training">Training materials →</a></p>
<span class="dss-card-arrow" aria-hidden="true"></span>
</div>
</div>

<div class="band band--navy dss-terms">
<div class="dss-term" id="dss-term-consulting" role="region" aria-label="Consulting terms">
<h3>Consulting</h3>
<p>Open to faculty, research associates, postdocs, graduate students, visiting scholars, staff, and undergraduates writing a senior thesis, for research that will be published, dissertations included. Not covered: coursework and contract work. If we helped, please acknowledge us in the paper.</p>
<p class="dss-term__reply">We reply to every help request within two business days.</p>
</div>
<div class="dss-term" id="dss-term-collaboration" role="region" aria-label="Collaboration terms">
<h3>Collaboration</h3>
<p>We design and build the analysis with you, from cleaning the data to answering the reviewers. In return, our team member is an author on everything the work produces and IQSS bills the hours. We take projects case by case, depending on our time, expertise, and interest. Not covered: projects whose main output is a dissertation or thesis.</p>
<p class="dss-term__reply">We reply to every help request within two business days.</p>
</div>
<div class="dss-term" id="dss-term-tools" role="region" aria-label="Analytical tool building terms">
<h3>Analytical tool building</h3>
<p>Version-controlled functions with a tutorial, or a full package with documentation, published for anyone to use; see the <a href="{{< relref "r-packages" >}}">R packages</a> we have helped build. We choose projects by how widely the code will be reusable, our time, and feasibility. R only, for now.</p>
<p class="dss-term__reply">We reply to every help request within two business days.</p>
</div>
<div class="dss-term" id="dss-term-training" role="region" aria-label="Training terms">
<h3>Training</h3>
<p>The materials are open to anyone, at your own pace; if you get stuck in one, ask us. Live workshops for departments, labs, and centers return in 2027; tell us what you would like to attend.</p>
<p class="dss-term__reply">We reply to every help request within two business days.</p>
</div>
</div>

<script>
(function () {
  var drawer = document.querySelector('.dss-terms');
  var toggles = Array.prototype.slice.call(document.querySelectorAll('.dss-term-toggle'));
  if (!drawer || !toggles.length) return;
  var terms = Array.prototype.slice.call(drawer.querySelectorAll('.dss-term'));
  var grid = document.querySelector('.dss-terms-cards');
  var cards = Array.prototype.slice.call(grid.querySelectorAll('.card'));
  // The drawer moves into the card grid so it can open right under the row
  // of the clicked card: under all four on wide screens, under the first
  // pair or the second pair when the cards sit two by two on phones.
  grid.appendChild(drawer);
  drawer.classList.add('is-ready');
  grid.classList.add('is-ready');
  cards.forEach(function (c, i) { c.style.order = i * 2; });
  var openIndex = -1;
  function place() {
    if (openIndex < 0) return;
    var cols = getComputedStyle(grid).gridTemplateColumns.split(' ').length || 1;
    var last = Math.min((Math.floor(openIndex / cols) + 1) * cols - 1, cards.length - 1);
    drawer.style.order = last * 2 + 1;
  }
  function show(id) {
    openIndex = -1;
    terms.forEach(function (t) { t.hidden = t.id !== id; });
    toggles.forEach(function (b, i) {
      var on = b.getAttribute('aria-controls') === id;
      if (on) openIndex = i;
      b.setAttribute('aria-expanded', on ? 'true' : 'false');
      b.closest('.card').classList.toggle('is-open', on);
    });
    drawer.hidden = !id;
    place();
  }
  window.addEventListener('resize', place);
  show(null);
  toggles.forEach(function (b) {
    b.addEventListener('click', function () {
      var id = b.getAttribute('aria-controls');
      show(b.getAttribute('aria-expanded') === 'true' ? null : id);
    });
  });
  // A click anywhere on a card (outside its own link) works the card's button.
  document.querySelectorAll('.dss-terms-cards .card').forEach(function (c) {
    c.addEventListener('click', function (e) {
      if (e.target.closest('a, button')) return;
      c.querySelector('.dss-term-toggle').click();
    });
  });
})();
</script>

<h2>What we have done since 2011</h2>
<figure class="dss-figure">
<img class="wide" src="../../images/landing-stats-3840.png" alt="What we have done since 2011. Help we have given: 5,900+ help requests, 2,700+ researchers helped, 13,000+ hours of support, 50+ departments, schools, and centers. What came of it: 700+ research outputs supported, 330+ papers in nearly 200 journals, 150+ dissertations and theses, 200+ talks." />
</figure>
<p>Quarterly figures are on the <a href="https://iqss.github.io/iqss-metrics-dashboard/research-services.html">IQSS metrics dashboard</a>. If we helped with a paper, please acknowledge us in it; it is how we find your work: "Statistical support was provided by data science specialist ⟨name⟩ at the Institute for Quantitative Social Science, Harvard University."</p>

<h2>The team</h2>
{{< service-team "Data Science Services" >}}

<h2>Start a help request</h2>
<p>Tell us who you are and what you are working on. The form takes two minutes, and we reply within two business days.</p>
<p class="button-row button-row--center"><a class="button button--lg button--dss" href="{{< relref "services/data-science/data_science_services_contact_us" >}}">Request help</a></p>

<h2>Related IQSS services</h2>
<div class="card-grid logo-cards">
<div class="card">
<a href="{{< relref "research-resources/rapidpeer" >}}" tabindex="-1" aria-hidden="true"><img src="../../images/live/2026-08/rapidpeer-logo-1920.png" alt=""></a>
<h3><a href="{{< relref "research-resources/rapidpeer" >}}">rapidPeer</a></h3>
</div>
<div class="card">
<a href="{{< relref "research-resources/ecee" >}}" tabindex="-1" aria-hidden="true"><img src="../../images/ecee-logo-2880.png" alt=""></a>
<h3><a href="{{< relref "research-resources/ecee" >}}">Extraordinary Claims, Extraordinary Evidence</a></h3>
</div>
<div class="card">
<a href="https://dataverse.org" tabindex="-1" aria-hidden="true"><img src="../../images/live/dataverse_project_logo_registered_wide.png" alt=""></a>
<h3><a href="https://dataverse.org">Dataverse</a></h3>
</div>
</div>
</div>
