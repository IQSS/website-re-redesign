---
title: "Dataverse Software 6.6 Release"
date: 2025-04-18
draft: false
layout: "resource-page"
hero_image: ""
subtitle: "April 18, 2025"
news_article: true
lead_image: 'images/live/dataverse_project_logo_square.png'
lead_image_alt: "Dataverse Project logo"
latest_news: true
source_url: https://www.iq.harvard.edu/news/dataverse-software-66-release
---

<p class="rp-dateline">April 18, 2025</p>
<div class="align-right hwp-media hwp-media--full-width">
<div class="field field--name-field-media-image field--type-image field--label-hidden">  <img src="../../images/live/dataverse_project_logo_square.png" width="500" height="500" alt="Dataverse Project logo">
</div>
</div>
<p>Dataverse 6.6 is now available, with several important bug fixes and new features.</p><h2><strong>Bug fixes</strong></h2><p>Dataverse 6.6 fixes the following bugs, including:</p><ul><li>A bug which causes users of the Anonymous Review URL to have some metadata of published datasets withheld has been fixed. See&nbsp;<a href="https://github.com/IQSS/dataverse/issues/11202">#11202</a>&nbsp;and&nbsp;<a href="https://github.com/IQSS/dataverse/pull/11164">#11164</a>.</li><li>On the Advanced Search page, the metadata fields are now displayed in the correct order as defined in the TSV file via the displayOrder value, making the order the same as when you view or edit metadata. Note that fields that are not defined in the TSV file, like the "Persistent ID" and "Publication Date", will be displayed at the end. See&nbsp;<a href="https://github.com/IQSS/dataverse/issues/11272">#11272</a>&nbsp;and&nbsp;<a href="https://github.com/IQSS/dataverse/pull/11279">#11279</a>.</li><li>The file page version table now shows whether a file has been replaced. See&nbsp;<a href="https://github.com/IQSS/dataverse/issues/11142">#11142</a>&nbsp;and&nbsp;<a href="https://github.com/IQSS/dataverse/pull/11145">#11145</a>.</li><li>The OpenAIRE metadata export format can now correctly process one or multiple productionPlaces as geolocation. See&nbsp;<a href="https://github.com/IQSS/dataverse/issues/9546">#9546</a>&nbsp;and&nbsp;<a href="https://github.com/IQSS/dataverse/pull/11194">#11194</a></li></ul><h2><strong>New features</strong></h2><p>New release 6.6 features include:</p><ul><li>Payara and Solr infrastructure updates</li><li>Metadata fields can be "display on create" per collection</li><li>Support for ORCIDs linked to accounts</li><li>Version notes</li><li>Harvesting from DataCite</li><li>Citations using Citation Style Language (CSL)</li><li>License metadata enhancements</li><li>New metadata blocks for 3D objects and archival purposes</li><li>Metadata fields now support range searches (dates, integers, etc.)</li><li>More accurate search highlighting</li><li>Collections can be moved by using the superuser dashboard</li></ul><p>Thanks to all community members who contributed code, suggestions, bug reports, and other assistance across the project.</p><p>For a complete list of code changes in this release, see the GitHub 6.6&nbsp;<a href="https://github.com/IQSS/dataverse/releases/tag/v6.6">Milestone</a>.&nbsp;</p><p><a href="https://github.com/IQSS/dataverse/releases/tag/v6.6">View release details and upgrade instructions here</a>.</p>
