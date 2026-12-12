---
layout: project
title: Security Incident Reports
permalink: /projects/incident-report/
img: incident.png
alt: "Incident investigation illustration"
description: "Two course investigations follow the evidence behind a sales-page outage and a compromised recipe website."
---

## A sales page stops responding

The capture starts with successful connections and ends with legitimate visitors receiving resets and timeouts. I traced that change through the TCP traffic and documented why a SYN flood fits the evidence.

[Read the SYN flood incident report]({{ '/projects/incident-report/syn-flood/' | relative_url }})

## A recipe site redirects its visitors

Customer complaints, a locked administrator account, and a second domain pointed to different pieces of the same incident. I used the network timeline and the analysts’ file review to explain what happened.

[Read the web compromise incident report]({{ '/projects/incident-report/web-compromise/' | relative_url }})
