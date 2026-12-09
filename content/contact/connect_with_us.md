---
title: Connect with Us
date: '2026-05-26 13:37:16'
lastmod: 2026-12-04
draft: false
section: contact
layout: "resource-page"
source_url: https://www.iq.harvard.edu/connect-with-us
url: /connect-with-us/
# Short address (Liz, 2026-12-04); the file stays in content/contact/.
# The old addresses redirect here.
aliases:
  - /contact/
  - /contact/connect_with_us/
  - /contact/contact/
# Breadcrumb: Home > About > Connect with Us, as in the menu. The Contacts
# section index (/contact/) is retired and redirects here.
back_to: /about
# Liz's photo of the Quantina (2026-12-04). The previous banner,
# images/live/harvard-iqss/files/discussion-3.jpg, stays in the repo; the
# raw May scrape of this page is in iqss-archive/2026-12-04-connect-with-us.
hero_image: "images/connect-hero-2026-12.jpg"
hero_image_alt: "people talking at tables"
subtitle: "Follow us on multiple platforms for the latest news on what’s happening at IQSS."
---

<style>
/* Banner: taller than the usual 350px on wide screens so the frame can hold
   the two people in front from their heads down to the table (Liz,
   2026-12-04). That band is about 40% of the photo's height; at 27vw the
   banner shows that much of it at any width above ~1300px. */
.resource-page .rp-hero,
.resource-page .rp-hero-overlay { min-height: max(350px, 27vw); }
.resource-page .rp-hero-image img { object-position: 50% 52%; }
@media (max-width: 768px) {
  .resource-page .rp-hero,
  .resource-page .rp-hero-overlay { min-height: 250px; }
}

/* Section 1: Contact (left) and the newsletter signup (right). */
.resource-page .cwu-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: start;
  margin-bottom: 24px;
}
.resource-page .cwu-map {
  display: block;
  width: 100%;
  height: 300px;
  border: 0;
  border-radius: 8px;
  margin-top: 8px;
}
.resource-page .cwu-newsletter {
  display: block;
  width: 100%;
  height: 470px;
  border: 0;
}

/* Section 2: Find us on -- heading and logos at left, photo at right with
   its top level with the heading (Liz, 2026-12-04). */
.resource-page .cwu-find {
  display: grid;
  grid-template-columns: 1fr 239px;
  column-gap: 40px;
  align-items: start;
  margin: 40px 0 8px;
}
.resource-page .cwu-find__text h2 { margin-top: 0; }
/* Cropped 10% shorter, 5% off top and bottom (Liz, 2026-12-04):
   360px tall becomes 324px. */
.resource-page .cwu-find__photo {
  display: block;
  width: 239px;
  height: 324px;
  object-fit: cover;
  object-position: 50% 50%;
  margin: 0;
}
.resource-page .cwu-logos {
  list-style: none;
  padding: 0;
  margin: 8px 0 0;
  display: flex;
  flex-wrap: wrap;
  gap: 14px 18px;
  align-items: center;
  justify-content: flex-start;
}
.resource-page .cwu-logos li { margin: 0; }
.resource-page .cwu-logos a {
  display: flex;
  align-items: center;
  height: 60px;
  padding: 0 12px;
  border-radius: 10px;
  transition: transform .15s ease, background-color .15s ease;
}
.resource-page .cwu-logos a:hover,
.resource-page .cwu-logos a:focus-visible { background: var(--panel-grey-200); transform: translateY(-2px); }
.resource-page .cwu-logos img { width: auto; max-width: none; margin: 0; border-radius: 0; display: block; }

/* Section 3: Juicer feed. */
.resource-page .cwu-feed {
  display: block;
  width: 100%;
  height: 1000px;
  border: 0;
  overflow: hidden;
}

@media (max-width: 860px) {
  .resource-page .cwu-columns { grid-template-columns: 1fr; gap: 24px; }
}
/* Phones: the photo becomes the backdrop of the logo list, and each logo
   sits on a frosted white tile so it reads against the orange. */
@media (max-width: 620px) {
  .resource-page .cwu-find { grid-template-columns: 1fr; }
  .resource-page .cwu-find__photo { display: none; }
  .resource-page .cwu-logos {
    justify-content: center;
    gap: 12px;
    margin-top: 12px;
    padding: 28px 16px;
    border-radius: 8px;
    background: url("../images/live/2026-02/social-media-philip-oroni_2x3_unsplash.jpg") center 55% / cover no-repeat;
  }
  .resource-page .cwu-logos a {
    height: 56px;
    padding: 0 14px;
    background: rgba(255, 255, 255, 0.88);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.18);
    -webkit-backdrop-filter: blur(4px);
    backdrop-filter: blur(4px);
  }
  .resource-page .cwu-logos a:hover,
  .resource-page .cwu-logos a:focus-visible { background: var(--surface-raised); }
}
</style>

<div class="cwu-columns">
<div class="cwu-contact">
<h2>Contact</h2>
<p><strong>Institute for Quantitative Social Science</strong><br>1737 Cambridge Street<br>CGIS Knafel Building, Room 350<br>Cambridge, MA 02138<br>Phone: 617-496-2450<br>Email: <a href="mailto:gen_inquiries@iq.harvard.edu">gen_inquiries@iq.harvard.edu</a></p>
<iframe class="cwu-map" src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2947.4463079003212!2d-71.11542428454317!3d42.37563797918582!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89e37744241b934f%3A0x70603c849cad1301!2sCgis+Knafel%2C+1737+Cambridge+St%2C+Cambridge%2C+MA+02138!5e0!3m2!1sen!2sus!4v1558013584527!5m2!1sen!2sus" title="map" loading="lazy" allowfullscreen></iframe>
</div>
<div class="cwu-signup">
<iframe class="cwu-newsletter" src="https://mailchi.mp/iq/subscribe-to-our-newsletter" title="Subscribe to our newsletter"></iframe>
</div>
</div>

<div class="cwu-find">
<div class="cwu-find__text">
<h2>Find us on</h2>
{{< social-logos >}}
</div>
<img class="cwu-find__photo" src="../images/live/2026-02/social-media-philip-oroni_2x3_unsplash.jpg" alt="cell phone under social react and chat icons" width="239" height="360">
</div>

<h2>The latest posts from IQSS</h2>
<iframe class="cwu-feed" src="https://www.juicer.io/api/feeds/iqss/iframe" title=".juicer" loading="lazy"></iframe>
