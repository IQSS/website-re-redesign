---
title: "IQSS Supporters"
date: 2026-05-26
lastmod: 2026-12-09
draft: false
layout: "resource-page"
source_url: https://www.iq.harvard.edu/iqss-supporters
# Rebuilt from the raw scrape on 2026-12-09 (Liz): it was still on the
# single-iqss layout, so it had no breadcrumb, carried live's empty Drupal
# sidebar container, and listed the donors as one paragraph of <br/> line
# breaks, which a screen reader reads as a single run-on sentence. Now a real
# list on the standard layout. The scrape's `section: our-impact` key is gone
# with the layout that used it; the page sits in content/our-impact/, so the
# breadcrumb finds Our Impact as its parent on its own. A copy of the old file
# is in iqss-archive/2026-12-09-iqss-supporters.
#
# The ORDER is live's, deliberately unchanged (Liz, 2026-12-09): live files
# Harvard Faculty of Arts and Sciences between Facebook and Ford Foundation,
# and Office of the President and Provost after OmniSci. Not errors to fix.
# Two content changes Liz approved on 2026-12-09: "Consindine Family
# Foundation" corrected to "Considine", and three donors added -- Google,
# Kelly Kimball and National Institutes of Health -- each filed alphabetically.
---

<ul class="supporter-list">
<li>Abigail Adams Institute</li>
<li>Aetna</li>
<li>Anglo-American Charitable Foundation Ltd.</li>
<li>G.D. Bednar</li>
<li>China Data Institute</li>
<li>Considine Family Foundation</li>
<li>Defense Advanced Research Projects Agency</li>
<li>Facebook</li>
<li>Harvard Faculty of Arts and Sciences</li>
<li>Ford Foundation</li>
<li>Foundation for Excellence in Higher Education</li>
<li>Google</li>
<li>Akhilesh Krishna Gupta</li>
<li>Leona M. and Harry B. Helmsley Charitable Trust</li>
<li>George Hoguet</li>
<li>Institute of Museum and Library Services</li>
<li>Ewing Marion Kauffman Foundation</li>
<li>Kelly Kimball</li>
<li>Knight News Foundation</li>
<li>Linux Foundation</li>
<li>Alexander and Ms. Diviya Magaro</li>
<li>Donald B. Marron</li>
<li>Microsoft Corporation</li>
<li>Eric M. Mindich</li>
<li>NASA</li>
<li>National Institutes of Health</li>
<li>National Science Foundation</li>
<li>OmniSci</li>
<li>Office of the President and Provost at Harvard University</li>
<li>Daniel R. Rasmussen</li>
<li>Schwab Charitable</li>
<li>Alfred P. Sloan Foundation</li>
<li>Social Science Research Council</li>
<li>Mr. Ryan Dale Taliaferro</li>
<li>US Department of State</li>
</ul>

<style>
/* Two columns so 35 names do not run down one long strip; one column on
   phones. break-inside keeps a long name from splitting across columns. */
.supporter-list {
    columns: 2;
    column-gap: 40px;
    list-style: none;
    padding: 0;
    margin: 0;
}
.supporter-list li {
    break-inside: avoid;
    padding: 4px 0;
}
@media (max-width: 600px) {
    .supporter-list { columns: 1; }
}
</style>
