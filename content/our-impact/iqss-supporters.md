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
#
# Later on 2026-12-09 Liz supplied a further list of 15 supporters, of which 13
# were new; they are added here, each filed alphabetically, spelled exactly as
# she gave them. Alfred P. Sloan Foundation and National Science Foundation
# were already present and were not duplicated. Liz said the list is NOT
# comprehensive, so NOTHING was removed for being absent from it.
#
# Liz then settled the wording questions, all on 2026-12-09, and her answers
# are the standard for this page -- do not "correct" them back:
#  1. "National Institutes of Health" is REMOVED. It had been added earlier
#     the same day, but NIH/NIA and NIH/ODSS cover it, so the parent body no
#     longer appears on its own. This is the only name ever taken off this
#     page; the file as it stood before is in
#     iqss-archive/2026-12-09-supporters-wording.
#  2. Spell "United States" out, never "US". So "US Department of State"
#     became "United States Department of State", and -- because spelling it
#     out changes its filing key from "US" to "United" -- it moved up two
#     places, from after University of Liverpool to just before United States
#     Department of Veterans Affairs. Liz also asked for NASA spelled out, so
#     it now reads "National Aeronautics and Space Administration"; that sits
#     in the same slot the initialism did, before National Science Foundation.
#  3. "Knime AG" became "KNIME AG", the company's own styling.
#  4. The CIDACS entry takes spaces around its dash: "CIDACS - Centro ...".
#  5. NO HONORIFICS before a donor's name. Live carried two and only two:
#     "Mr. Ryan Dale Taliaferro" and "Alexander and Ms. Diviya Magaro". Liz
#     dropped both on 2026-12-09, so individuals are listed by name alone.
#     Note that "Diviya" keeps live's spelling -- Liz wrote "Divya" when she
#     asked for this, but she was pointing at the entry, not respelling it,
#     and the name has not been changed. File before these two edits is in
#     iqss-archive/2026-12-09-supporters-honorifics.
# Anything here still spelled another way is live's wording, which Liz has not
# ruled on; ask her rather than applying rules 2-5 by analogy.
---

<ul class="supporter-list">
<li>Abigail Adams Institute</li>
<li>Aetna</li>
<li>Anglo-American Charitable Foundation Ltd.</li>
<li>G.D. Bednar</li>
<li>China Data Institute</li>
<li>CIDACS - Centro de Integração de Dados e Conhecimentos para Saúde</li>
<li>Considine Family Foundation</li>
<li>Defense Advanced Research Projects Agency</li>
<li>EZRouting</li>
<li>Facebook</li>
<li>Harvard Faculty of Arts and Sciences</li>
<li>Ford Foundation</li>
<li>Foundation for Excellence in Higher Education</li>
<li>Future Data Lab</li>
<li>Google</li>
<li>Akhilesh Krishna Gupta</li>
<li>Leona M. and Harry B. Helmsley Charitable Trust</li>
<li>George Hoguet</li>
<li>Huntsman Cancer Institute</li>
<li>Institute of Museum and Library Services</li>
<li>Ewing Marion Kauffman Foundation</li>
<li>Kern Family Foundation</li>
<li>Kelly Kimball</li>
<li>Knight News Foundation</li>
<li>KNIME AG</li>
<li>Linux Foundation</li>
<li>Alexander and Diviya Magaro</li>
<li>Donald B. Marron</li>
<li>Mellon Foundation</li>
<li>Microsoft Corporation</li>
<li>Eric M. Mindich</li>
<li>National Aeronautics and Space Administration</li>
<li>National Science Foundation</li>
<li>NIH/NIA</li>
<li>NIH/ODSS</li>
<li>OmniSci</li>
<li>Office of the President and Provost at Harvard University</li>
<li>Daniel R. Rasmussen</li>
<li>Schwab Charitable</li>
<li>Alfred P. Sloan Foundation</li>
<li>Social Science Research Council</li>
<li>Ryan Dale Taliaferro</li>
<li>Tufts University</li>
<li>United States Department of State</li>
<li>United States Department of Veterans Affairs</li>
<li>University of Liverpool</li>
<li>Wake Forest University</li>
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

<!-- The Make a Gift band, the same block as on /our-impact/ and /funding/
     (Liz, 2026-12-09). The image path is ../../ here, not the ../ those two
     carry: this page sits one level deeper, at /our-impact/iqss-supporters/.
     A relative path rather than an absolute one because the site is served
     under a different base path locally (/hugoclone-iqss/) than on GitHub
     Pages (/website-re-redesign/). Every style it uses lives in
     layouts/_default/resource-page.html, so there is nothing to add here. -->
<div class="gift-band">
<img class="gift-band__photo" src="../../images/live/harvard-iqss/files/donate-band-bg.jpg" alt="Two people sitting on a couch in conversation" />
<div class="gift-band__veil">
<div class="gift-band__content">
<div class="gift-band__text">
<h2><a href="https://community.alumni.harvard.edu/give/51724705" target="_blank" rel="noopener noreferrer">Make a Gift<span class="sr-only"> (opens in new tab)</span></a></h2>
<p>A contribution from you can provide IQSS with great opportunities to expand our research, programs, and community.</p>
<p><a href="https://community.alumni.harvard.edu/give/51724705" class="cta-button" target="_blank" rel="noopener noreferrer">Learn how <span aria-hidden="true">→</span><span class="sr-only"> (opens in new tab)</span></a></p>
</div>
</div>
</div>
</div>
