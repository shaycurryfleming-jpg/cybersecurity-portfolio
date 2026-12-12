---
layout: project
title: Web Compromise Incident Report
permalink: /projects/incident-report/web-compromise/
description: "Visitors to a recipe site received an unexpected download prompt. The owner’s failed login and the network trace helped connect those reports to the same compromise."
---

## What customers reported

Visitors described a download prompt, a redirect to a second site, and slower computers after running the file. The owner could no longer sign in. In the course scenario, a former employee guessed a default administrator password, changed it, and modified the website.

## What the network evidence showed

| Time in the supplied capture | Observation |
| --- | --- |
| 14:18:32 | DNS resolved the original recipe site to `203.0.113.22`. |
| 14:18:36 | The test machine connected to the original site on TCP port 80 and sent an HTTP GET request. |
| 14:20:32 | DNS resolved the second domain to `192.0.2.17`. |
| 14:25:29 | The test machine connected to the second site on port 80 and sent another HTTP GET request. |

The traffic established the order of the two visits. The analysts traced the cause to two files. They found the added JavaScript in the website source and the redirect script in the downloaded executable.

## Impact and recommendation

The owner lost control of the administrator account, the website served altered content, and visitors were exposed to malware. My report recommends temporarily limiting repeated failed administrator logins to interrupt password guessing.

[Download the report (PDF)]({{ '/reports/web-compromise.pdf' | relative_url }}) · [View both incident reports]({{ '/projects/incident-report/' | relative_url }})
