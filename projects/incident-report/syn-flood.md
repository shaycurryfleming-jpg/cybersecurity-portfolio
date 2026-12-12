---
layout: project
title: SYN Flood Incident Report
permalink: /projects/incident-report/syn-flood/
description: "In this training case, employees lost reliable access to a sales page. The connection log helped explain when ordinary visitors started getting turned away."
---

## What changed in the log

At first, legitimate visitors could connect. The capture then showed repeated TCP SYN requests from `203.0.113.0` to the server at `192.0.2.1` on port 443. Legitimate clients began receiving connection resets (RST/ACK), and a **504 Gateway Time-out** appeared. From log entry 125 onward, the server stopped responding to legitimate visitors in the supplied trace.

## Assessment and impact

A TCP connection normally opens with SYN, SYN/ACK, and a final ACK. A server can hold resources while waiting for that last acknowledgment. The growing volume of connection requests, followed by resets and timeouts, is consistent with a SYN flood. The excerpt shows one apparent source address. It does not establish how many devices were involved.

Employees could no longer use the sales page reliably. That disrupted customer service and put potential sales at risk. The exercise provides no measured revenue loss.

## Recommended safeguards

The report recommends SYN cookies or connection-rate controls, alert thresholds for unusual traffic, and upstream denial-of-service protection. Blocking one address would give the team only temporary relief.

[Download the report (PDF)]({{ '/reports/syn-flood.pdf' | relative_url }}) · [View both incident reports]({{ '/projects/incident-report/' | relative_url }})
