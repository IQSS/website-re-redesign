---
title: "Dataverse 6.1 is Here"
date: 2023-12-20
draft: false
layout: "resource-page"
hero_image: ""
subtitle: "December 20, 2023"
news_article: true
lead_image: "images/live/dataverse_project_logo_square.png"
lead_image_alt: "dataverse_project_logo2_1_02"
latest_news: true
source_url: https://www.iq.harvard.edu/news/dataverse-61-here
---

<p class="rp-dateline">December 20, 2023</p>
<p>Dataverse 6.1 is now available. Many thanks to all of the community members who contributed code, suggestions, bug reports, and other assistance across the project.</p><p>View release details and upgrade instructions here:&nbsp;<a href="https://github.com/IQSS/dataverse/releases/tag/v6.1">https://github.com/IQSS/dataverse/releases/tag/v6.1</a></p><p><em>This update was originally posted in the Dataverse Blog. </em><a href="https://dataverse.org/blog/dataverse-software-61-release"><em>See the original blog post here.</em></a></p><h2>Release Overview</h2><p>This release contains a number of updates and new features including:</p><ul><li><strong>Guestbook at request</strong>. Dataverse can now be configured to display any configured guestbook to users when they request restricted files (new functionality) or when they download files (previous behavior).</li><li><strong>Collection-level storage quotas</strong>&nbsp;(experimental). Support for defining storage size quotas for collections. See the API guide for details.</li><li><strong>Improved Globus support</strong>. Now includes support for using file-based Globus endpoints, including the case where files are stored on tape and are not immediately accessible and for the case of referencing files stored on remote Globus endpoints.</li><li><strong>Alternative Title now allows multiple values</strong>.</li><li><strong>External tools</strong>. Read/write "configure" tools (a type of external tool) are now available at the dataset level. They appear under the "Edit Dataset" menu. </li><li><strong>S3 out-of-band upload.</strong>&nbsp;This pull request adds an option to&nbsp;<a href="https://github.com/IQSS/dataverse/pull/9003">allow direct uploads via API only</a>&nbsp;enabling third party applications to use direct upload from within the internal network.</li><li><strong>JSON Schema for datasets.</strong>&nbsp;Functionality has been added to help validate dataset JSON prior to dataset creation, including two new API endpoints.</li></ul><p>The release also includes new or improved API endpoints and improvements to OpenID Connect (OIDC) and&nbsp;Solr.</p><p>For a complete list of code changes in this release, see the GitHub&nbsp;<a href="https://github.com/IQSS/dataverse/milestone/110?closed=1">6.1 Milestone</a>.</p><p>View release details and upgrade instructions here:&nbsp;<a href="https://github.com/IQSS/dataverse/releases/tag/v6.1">https://github.com/IQSS/dataverse/releases/tag/v6.1</a></p><p>&nbsp;</p><p><em>You can stay up to date on Dataverse news by following the&nbsp;</em><a href="https://dataverse.org/blog"><em>Dataverse Blog</em></a><em>.</em></p><p>&nbsp;</p>
