---
title: "The IQSS Privacy Insights Project"
date: 2026-05-26
lastmod: 2026-12-04
draft: false
layout: "resource-page"
back_to: /scientific-programs
back_label: Scientific Programs
source_url: https://www.iq.harvard.edu/privacy-insights
# Moved out of /misc/ (Liz, 2026-12-04); the raw scrape there is retired and
# its address lands here. Liz's padlock graphic is the banner, with the page
# title laid over its white space; live's square padlock image is dropped.
aliases: ["/misc/privacy_insights/"]
hero_image: "images/privacy-insights-banner.png"
hero_image_alt: "Black padlock graphic unlocked by a gold noisy-textured key"
---

<style>
/* The banner graphic is a padlock on a transparent ground at the left
   (its left 28%), so the title sits on white to its right in the brand
   orange, not on the usual dark overlay. On phones, where the banner is too
   narrow to hold both, the graphic shrinks to a strip at the top and the
   title sits beneath it. */
.resource-page .rp-hero { background: var(--surface-raised); border-bottom: 1px solid var(--border-soft-b); }
.resource-page .rp-hero-image img { object-position: left center; }
.resource-page .rp-hero-overlay { background: none; }
.resource-page .rp-hero-overlay .container { padding-left: max(20px, calc(max(31vw, 390px) - (100vw - min(100vw, 1200px)) / 2)); }
.resource-page .rp-hero-overlay h1 { color: var(--orange-brand); }
@media (max-width: 768px) {
  .resource-page .rp-hero-image img { object-fit: contain; object-position: left top; height: auto; }
  .resource-page .rp-hero-overlay { align-items: flex-end; min-height: 0; padding: 0; }
  .resource-page .rp-hero-overlay .container { padding: calc(27vw + 12px) 20px 24px; }
}
</style>

<p>Unprecedented quantities of data that could help social scientists understand and ameliorate the challenges of human society are presently locked away inside companies, governments, and other organizations, in part because of worries about privacy violations.  Differential Privacy is a technique that might help change this—a technological solution to the political problem of data sharing. Differential privacy provides mathematical guarantees to protect the privacy of individuals who may be in the data while simultaneously making it possible for social scientists to gain insights into societal level patterns and relationships.  However, many differentially private solutions are statistically invalid—giving biased estimates or no measures of uncertainty.  We aim to fix this.  Just as differential privacy can protect individuals, we are developing statistically valid differentially private systems that will also protect researchers and society so that we can be confident of scholarly conclusions, policy advice, and personal recommendations.</p>
<p>As part of this effort, we are <a href="{{< relref "news/harvard-iqss-and-microsoft-announce-major-opendp-collaborati" >}}">partnering with Microsoft</a> and the <a href="https://privacytools.seas.harvard.edu/">Privacy Tools Project</a> (at SEAS) to incubate <a href="https://projects.iq.harvard.edu/opendp/">OpenDP</a>, a set of open source software tools for privacy-protective statistically valid analyses of sensitive personal data; the first end-to-end system we've built together is <a href="https://opendifferentialprivacy.github.io/">SmartNoise</a>.  We are also working together to build a broader OpenDP community with stakeholders and contributors from across academia, industry, and government.  Together, we will design, implement, and govern an “OpenDP Commons” that includes a library of differentially private algorithms and other general-purpose tools for use in end-to-end differential privacy systems.</p>
<p>In addition to providing our tools to the public, we are integrating them into IQSS' <a href="http://dataverse.org">Dataverse</a> project to enable privacy protected data sharing. These developments are especially helpful in enabling commercial entities to share data with academics to create public good, an effort we organize at <a href="https://socialscience.one/">Social Science One</a>, which includes a consortium of social science research centers we have organized and various data sharing collaborations with industry.</p>
<p>For generous contributions to the Privacy Insights Project, we thank the Alfred P. Sloan Foundation, Microsoft, Facebook, and private donors.</p>
