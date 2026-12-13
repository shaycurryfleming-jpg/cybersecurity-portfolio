---
layout: project
title: Security Incident Reports
permalink: /projects/incident-report/
img: syn-flood-purple.jpg
alt: "Network traffic converging on a server"
description: "Two course investigations follow the evidence behind a sales-page outage and a compromised recipe website."
---

## A sales page stops responding

The capture starts with successful connections and ends with legitimate visitors receiving resets and timeouts. I traced that change through the TCP traffic and documented why a SYN flood fits the evidence.

<a class="report-link" href="{{ '/projects/incident-report/syn-flood/' | relative_url }}"><img src="{{ '/img/portfolio/syn-flood-purple.jpg' | relative_url }}" alt="" width="70" height="70"><span>Read the SYN flood incident report</span></a>

## A recipe site redirects its visitors

Customer complaints, a locked administrator account, and a second domain pointed to different pieces of the same incident. I used the network timeline and the analysts’ file review to explain what happened.

<a class="report-link" href="{{ '/projects/incident-report/web-compromise/' | relative_url }}"><img src="{{ '/img/portfolio/web-compromise-purple.jpg' | relative_url }}" alt="" width="70" height="70"><span>Read the web compromise incident report</span></a>
