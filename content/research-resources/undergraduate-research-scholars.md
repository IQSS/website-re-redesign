---
title: "Undergraduate Research Scholars"
meta_description: "The IQSS Undergraduate Research Scholars (URS) program is an opportunity for Harvard College students to gain first-hand research experience working with faculty members all across the University."
date: 2026-05-28
lastmod: 2026-11-24
draft: false
layout: "resource-page"
hero_image: "images/live/harvard-iqss/files/urs-hero.jpg"
hero_image_alt: "students at poster session"
# The hero subtitle moved into the page body (Liz, 2026-12-09).
source_url: https://www.iq.harvard.edu/undergraduate-research-scholars
# Retires two duplicate scrapes (Liz, 2026-12-09); both addresses land here:
# content/misc/undergraduate_research_scholars.md and
# content/misc/filter_by_current_opportunities.md.
# The four URS subpages and the About page are retired into this page
# (Liz, 2026-12-09); their
# addresses, and the /misc/ ones they had taken over, land here too.
aliases: ["/misc/undergraduate_research_scholars/", "/misc/filter_by_current_opportunities/", "/research-resources/urs-for-faculty/", "/research-resources/urs-for-students/", "/research-resources/urs-how-to-apply/", "/research-resources/urs-research-opportunities/", "/misc/undergraduate_research_scholars_for_faculty/", "/misc/undergraduate_research_scholars_for_students/", "/about/undergraduate_research_scholars_about/"]
---

<!-- On hold (Liz, 2026-12-09): remove this notice when applications reopen. -->
<div class="notice-bar">
<p>The Undergraduate Research Scholars (URS) program is currently <strong>on hold</strong> and closed to applications. We hope to offer this funding opportunity again in the future.</p>
</div>

<p>The IQSS Undergraduate Research Scholars (URS) program is an opportunity for Harvard College students to gain first-hand research experience working with faculty members all across the University.</p>
<p>The IQSS Undergraduate Research Scholars (URS) program connects Harvard undergraduates to affiliated faculty by providing grants and payroll infrastructure for students to be hired as research assistants. Funding may be used solely to hire undergraduates. Fully spent awards may be augmented with additional funding, depending on available resources.</p>
<p>Undergraduate Research Scholars are an integral part of an academic team and start building valuable research and work experience. Students hired as Undergraduate Research Scholars become IQSS affiliates and are part of the IQSS community.</p>

<style>
/* Program Benefits and How to Apply cards open their sub-page's copy in an
   orange drawer below them, one at a time, like the DSS "What we do" cards
   (Liz, 2026-12-09). Each card's heading holds a button whose click area is
   stretched over the whole card. Without JavaScript the drawer shows both. */
.resource-page .urs-drawer-cards .card {
  position: relative;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  overflow: visible;
}
.resource-page .urs-drawer-cards .card img { border-radius: 7px 7px 0 0; }
/* Two columns, stacking on phones. The default auto-fit grid has room for a
   third, empty column that it hides, but the full-width drawer brings that
   column back and narrows the cards; fixed columns keep them steady. */
.resource-page .rp-content .card-grid.urs-drawer-cards { grid-template-columns: repeat(2, minmax(0, 1fr)); }
@media (max-width: 640px) {
  .resource-page .rp-content .card-grid.urs-drawer-cards { grid-template-columns: minmax(0, 1fr); }
}
.resource-page .urs-drawer-toggle {
  all: unset;
  cursor: pointer;
}
.resource-page .urs-drawer-toggle::after {   /* the click area: the whole card */
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 8px;
}
.resource-page .urs-drawer-toggle:focus-visible::after {
  outline: 3px solid var(--orange-brand);
  outline-offset: 2px;
}
/* A chevron centred at the foot of each card: down while closed, up while
   open. Shown only once the script is running. */
.resource-page .urs-card-arrow { display: none; }
.resource-page .urs-drawer-cards.is-ready .urs-card-arrow {
  display: block;
  width: 16px;
  height: 16px;
  margin: auto auto 0;
  padding-top: 18px;
  box-sizing: content-box;
  position: relative;
}
.resource-page .urs-drawer-cards.is-ready .urs-card-arrow::before {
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
.resource-page .urs-drawer-cards .card.is-open .urs-card-arrow::before {
  bottom: -2px;
  transform: rotate(-135deg);
}
.resource-page .urs-drawer-cards .card:hover .urs-card-arrow::before { border-color: var(--orange-brand); }
.resource-page .urs-drawer-cards .card.is-open {
  border-color: var(--orange-brand);
  box-shadow: 0 0 0 2px var(--orange-brand), 0 6px 20px rgba(0,0,0,0.1);
}
/* A small pointer from the open card down to the drawer. */
.resource-page .urs-drawer-cards .card.is-open::before {
  content: "";
  position: absolute;
  left: 50%;
  bottom: -17px;
  transform: translateX(-50%);
  border: 9px solid transparent;
  border-top-color: var(--orange-brand);
}
/* The orange drawer: a full-width band, white text. */
.resource-page .urs-drawer.band {
  margin-top: 24px;
  background: var(--orange-brand);
  box-shadow: 0 0 0 100vmax var(--orange-brand);
  color: #fff;
}
.resource-page .urs-drawer h3,
.resource-page .urs-drawer h4,
.resource-page .urs-drawer p,
.resource-page .urs-drawer a { color: #fff; }
.resource-page .urs-drawer a { text-decoration: underline; }
.resource-page .urs-drawer h3 { margin-top: 0; }
.resource-page .urs-drawer h4 { margin: 20px 0 6px; }
/* Once the script has moved it into the grid: a full-width row. */
.resource-page .urs-drawer-cards .urs-drawer.band { grid-column: 1 / -1; margin: 4px 0; padding: 32px 0 36px; }
.resource-page .urs-drawer .urs-drawer__item + .urs-drawer__item { margin-top: 28px; }   /* no-JS: both */
.resource-page .urs-drawer.is-ready .urs-drawer__item { margin-top: 0; animation: urs-drawer-in .25s ease; }
/* Research Opportunities: a full-width light-blue band (Liz, 2026-12-09). */
.resource-page .urs-opportunities.band {
  background: var(--accent-light-regular);
  box-shadow: 0 0 0 100vmax var(--accent-light-regular);
}
.resource-page .urs-opportunities h2 { margin-top: 0; }
@keyframes urs-drawer-in { from { opacity: 0; transform: translateY(-6px); } to { opacity: 1; transform: none; } }
@media (prefers-reduced-motion: reduce) {
  .resource-page .urs-drawer.is-ready .urs-drawer__item { animation: none; }
  .resource-page .urs-card-arrow::before { transition: none; }
}
</style>

<h2>Program Benefits</h2>

<!-- "More About the Program" link removed from view (Liz, 2026-12-09):
<p><a href="/about/undergraduate_research_scholars_about/">More About the Program</a></p>
-->

<!-- Drawer copy is from the For Faculty and For Students sub-pages
     (urs-for-faculty.md, urs-for-students.md), verbatim (Liz, 2026-12-09). -->
<div class="card-grid card-grid--photos urs-drawer-cards">
<div class="card">
<img src="../../images/live/harvard-iqss/files/urs-1.jpg" alt="urs-1.jpg" />
<h3><button type="button" class="urs-drawer-toggle" aria-expanded="false" aria-controls="urs-drawer-faculty">For Faculty</button></h3>
<p>Get funding to hire Undergraduate Research Scholars as research assistants for your project.</p>
<p hidden><a href="#urs-drawer-faculty">What URS offers to researchers</a></p>
<span class="urs-card-arrow" aria-hidden="true"></span>
</div>
<div class="card">
<img src="../../images/live/harvard-iqss/files/urs-3.jpg" alt="student speaking at event" />
<h3><button type="button" class="urs-drawer-toggle" aria-expanded="false" aria-controls="urs-drawer-students">For Students</button></h3>
<p>Gain valuable experience as a paid research assistant on new and exciting research projects led by Harvard faculty.</p>
<p hidden><a href="#urs-drawer-students">What URS offers to students</a></p>
<span class="urs-card-arrow" aria-hidden="true"></span>
</div>
</div>

<div class="band urs-drawer">
<div class="urs-drawer__item" id="urs-drawer-faculty" role="region" aria-label="For Faculty">
<h3>For Faculty</h3>
<!-- Trimmed (Liz, 2026-12-09). The sub-page's wording was:
     "...on approved projects, up to a maximum grant of $1,250 per year."
     "To begin, visit our How To Apply page. Once you receive funding, you can either:" -->
<p>Take advantage of Undergraduate Research Scholars funding to bring in more research support for your project. The URS Program provides grant funding and payroll infrastructure to compensate undergraduates to work as research assistants on approved projects.</p>
<p>Once you receive funding, you can either:</p>
<p>1. Inform us of any Harvard undergraduate(s) you plan to hire,</p>
<p><strong>-OR-</strong></p>
<!-- "posting the opportunity" linked to the Research Opportunities page; plain
     text while that band is hidden (Liz, 2026-12-09). When it is shown again:
     <a href="#research-opportunities">posting the opportunity</a> -->
<p>2. Let us help you find a research assistant by posting the opportunity.</p>
</div>
<div class="urs-drawer__item" id="urs-drawer-students" role="region" aria-label="For Students">
<h3>For Students</h3>
<p>Harvard undergraduates can participate in the research mission of the University by working as paid research assistants to IQSS Faculty Affiliates. Faculty funded by the URS program come from a wide array of schools and disciplines at Harvard. There are two ways you can join our program:</p>
<!-- Links on "current job postings" and "applying" removed (Liz, 2026-12-09). -->
<p>1. Check out our current job postings for projects in need of research assistants.</p>
<p><strong>-OR-</strong></p>
<p>2. Reach out to a faculty member you would like to work for as a research assistant, and talk to them about applying for a URS grant to hire you.</p>
</div>
</div>

<!-- How to Apply is hidden while the program is on hold (Liz, 2026-12-09).
     To bring it back, remove the hidden attribute on the next line. -->
<div class="urs-how-to-apply" hidden>

<h2>How to Apply</h2>

<!-- "More About the Program" link removed from view (Liz, 2026-12-09):
<p><a href="/about/undergraduate_research_scholars_about/">More About the Program</a></p>
-->

<!-- Drawer copy is from the How to Apply sub-page (urs-how-to-apply.md):
     its faculty and student sections, verbatim (Liz, 2026-12-09). -->
<div class="card-grid card-grid--photos urs-drawer-cards">
<div class="card">
<img src="../../images/live/harvard-iqss/files/urs-2.jpg" alt="faculty member speaking at event" />
<h3><button type="button" class="urs-drawer-toggle" aria-expanded="false" aria-controls="urs-drawer-apply-faculty">For Faculty</button></h3>
<p>Applying for URS funding is simple and will benefit both you and the undergraduates you hire.</p>
<p hidden><a href="#urs-drawer-apply-faculty">Apply for funding</a></p>
<span class="urs-card-arrow" aria-hidden="true"></span>
</div>
<div class="card">
<img src="../../images/live/harvard-iqss/files/urs-5.jpg" alt="student listening at event" />
<h3><button type="button" class="urs-drawer-toggle" aria-expanded="false" aria-controls="urs-drawer-apply-students">For Students</button></h3>
<p>Students wishing to participate in the URS program can either apply for jobs on the opportunities page, or contact a faculty member they wish to work with.</p>
<p hidden><a href="#urs-drawer-apply-students">Get research experience</a></p>
<span class="urs-card-arrow" aria-hidden="true"></span>
</div>
</div>

<div class="band urs-drawer">
<div class="urs-drawer__item" id="urs-drawer-apply-faculty" role="region" aria-label="Faculty affiliates: Apply for Funding">
<h3>Faculty affiliates: Apply for Funding</h3>
<p>Faculty wishing to receive funding through the Undergraduate Scholars Program should fill out <a href="https://www.iq.harvard.edu/urs-grant-application-closed-semester">this survey form</a>. After the application has been reviewed, an administrative member of the Undergraduate Research Scholars Program will be in contact.</p>
<h4>Submission Deadlines</h4>
<p><em>URS Funding is currently <strong>on hold</strong>. We hope to re-open applications in the future.</em></p>
</div>
<div class="urs-drawer__item" id="urs-drawer-apply-students" role="region" aria-label="For Students: Get Experience">
<h3>For Students: Get Experience</h3>
<p>Undergraduates interested in participating in the URS Program should check our <a href="#research-opportunities">Research Opportunities</a> page to find out more about projects currently in need of researchers. To apply, send a resume and cover letter detailing relevant qualifications and experience to the contact person listed under the project description. Even if you do not see opportunities listed, you may still be able to participate by reaching out to faculty whose work is of interest to you to tell them about the URS program. Once approved for a grant, faculty can work with IQSS administrators to hire you and/or other undergraduates.</p>
<p>Undergraduates may also participate in the program more than once, and are encouraged to apply in consecutive terms to continue research programs or embark upon a new project. Please note that students involved in the URS Program are paid $18/hr and are expected to spend between three-five hours per week at a minimum, but often more than this, with their faculty sponsor and/or research group.</p>
</div>
</div>

</div><!-- /urs-how-to-apply -->

<!-- Research Opportunities: the urs-research-opportunities sub-page as a
     band of its own (Liz, 2026-12-09). Add openings here as on that page. -->
<!-- Hidden while the program is on hold (Liz, 2026-12-09). To bring it back,
     remove the hidden attribute on the next line. -->
<div class="band urs-opportunities" hidden>
<h2 id="research-opportunities">Research Opportunities</h2>
<p>We encourage you to check this webpage regularly, as grant applications are accepted year-round and faculty who have received grants can advertise opportunities here.</p>

{{< opening href="https://www.iq.harvard.edu/" hide="true" >}}Example: project title (copy this line per opening, set its link, remove hide){{< /opening >}}

{{< no-openings >}}No current openings for now—check again later for new opportunities.{{< /no-openings >}}

</div>

<script>
(function () {
  // Each card grid gets the drawer that follows it. The drawer moves into
  // the grid so it opens right under the row of the clicked card: under
  // both cards on wide screens, under the clicked one when they stack.
  document.querySelectorAll('.urs-drawer-cards').forEach(function (grid) {
    var drawer = grid.nextElementSibling;
    if (!drawer || !drawer.classList.contains('urs-drawer')) return;
    var toggles = Array.prototype.slice.call(grid.querySelectorAll('.urs-drawer-toggle'));
    var items = Array.prototype.slice.call(drawer.querySelectorAll('.urs-drawer__item'));
    var cards = Array.prototype.slice.call(grid.querySelectorAll('.card'));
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
      items.forEach(function (t) { t.hidden = t.id !== id; });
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
    cards.forEach(function (c) {
      c.addEventListener('click', function (e) {
        if (e.target.closest('a, button')) return;
        c.querySelector('.urs-drawer-toggle').click();
      });
    });
  });
})();
</script>

<h2>Questions?</h2>

<p>Still have questions after reading about the program? You can reach out to the URS team at IQSS.</p>

<p class="button-row"><a class="button" href="mailto:funding@iq.harvard.edu?subject=URS%20Program"><svg class="btn-icon" aria-hidden="true" focusable="false" viewBox="0 0 24 24" fill="currentColor"><path d="M20 8 12 13 4 8V6l8 5 8-5zm0-4H4C2.9 4 2 4.9 2 6v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2z"/></svg>Contact us</a></p>
