---
title: "Dataverse Software 5.11.1 Release"
date: 2022-08-08
draft: false
layout: "resource-page"
hero_image: ""
subtitle: "August 08, 2022"
news_article: true
lead_image: "images/live/dataverse_project_logo_square.png"
lead_image_alt: "dataverse_project_logo2_"
latest_news: true
source_url: https://www.iq.harvard.edu/news/dataverse-software-5111-release
---

<h4 class="rp-byline">by Dataverse Staff</h4><p class="rp-dateline">August 08, 2022</p><p>This is a bug fix release of the Dataverse Software. The .war file for v5.11 will no longer be made available and installations should upgrade directly from v5.10.1 to v5.11.1. To do so you will need&nbsp;<strong>to follow the instructions for installing release 5.11 using the v5.11.1 war file</strong>. (Note specifically the upgrade steps 6-9 from the 5.11 release note; most importantly, the ones related to the citation block and the Solr schema).&nbsp;<strong>If you had previously installed v5.11</strong>&nbsp;(no longer available), follow the simplified instructions in the link below.</p><p><a href="https://github.com/IQSS/dataverse/releases/tag/v5.11.1">https://github.com/IQSS/dataverse/releases/tag/v5.11.1</a></p><h2>Release Highlights</h2><p>Dataverse Software 5.11 contains two critical issues that are fixed in this release.</p><p>First, if you delete a file from a published version of a dataset, the file will be deleted from the file system (or S3) and lose its "owner id" in the database. For details, see Issue #8867.</p><p>Second, if you are a superuser, it's possible to click "Delete Draft" and delete a published dataset if it has restricted files. For details, see #8845 and #8742.</p><h2>Notes for Dataverse Installation Administrators</h2><h3>Identifying Datasets with Deleted Files</h3><p>If you have been running 5.11, check if any files show "null" for the owner id. The "owner" of a file is the parent dataset:</p><p><code>select * from dvobject where dtype = 'DataFile' and owner_id is null;</code></p><p>For any of these files, change the owner id to the database id of the parent dataset. In addition, the file on disk (or in S3) is likely gone. Look at the "storageidentifier" field from the query above to determine the location of the file then restore the file from backup.</p><h3>Identifying Datasets Superusers May Have Accidentally Destroyed</h3><p>Check the "actionlogrecord" table for DestroyDatasetCommand. While these "destroy" entries are normal when a superuser uses the API to destroy datasets, an entry is also created if a superuser has accidentally deleted a published dataset in the web interface with the "Delete Draft" button.</p><p><em>Follow the Dataverse blog for more updates.</em></p><p>&nbsp;</p>
