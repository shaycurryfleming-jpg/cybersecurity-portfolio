---
layout: project
title: Botium Toys Security Audit
permalink: /projects/security-audit/
img: security-audit-purple.jpg
alt: "Audit checklist with a shield"
description: "A toy retailer has a working firewall, but everyone on staff can reach its internal data. Which gaps should the team close first?"
---

## What the assessment covered

This is a desk review of the fictional retailer in the Google Cybersecurity Certificate exercise. The scope includes the store, warehouse, online sales, staff devices, internal systems, and data storage. The supplied risk assessment rates overall risk **8 out of 10**. My first concern was who could see a customer’s payment information.

## Findings and follow-up

| Finding in the case materials | Next step | Evidence I would request |
| --- | --- | --- |
| All staff can access internal data, including possible access to payment and identity information. Least privilege and separation of duties are absent. | Restrict sensitive records by role and give a second person responsibility for approving access. | An access list by role and a sample showing who requested, approved, and received access. |
| The retailer stores customer card information without encryption. | Identify where card data moves and is stored. Remove unnecessary copies and protect retained data. | A payment-data inventory and evidence of encryption for each retained copy and transfer. |
| Critical data has no backup, and the team has no disaster recovery plan. | Assign a recovery owner and rehearse restoring a critical system. | A dated restore record showing what was recovered, how long it took, and who verified it. |
| The firewall and antivirus are in place. Intrusion detection is absent, and legacy maintenance has no regular schedule. | Assign responsibility for monitoring alerts and reviewing older systems. | A reviewed alert and a maintenance record with an owner and follow-up date. |

The store already had locks, cameras, and fire protection. I’d bring the same care to the customer records behind the checkout counter, starting with a review of who can open them.

**Basis for this review.** *Botium Toys: Scope, Goals, and Risk Assessment Report*, Google Cybersecurity Certificate course exercise. The findings reflect the supplied scenario. The follow-up evidence describes how a future reviewer could verify the proposed changes.
