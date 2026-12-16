---
layout: "project"
title: "SecureAssist AI"
permalink: "/projects/secureassist-ai/"
img: "secureassist-trust-hub.jpg"
alt: "SecureAssist AI Trust Hub"
description: "What keeps running after an agent loses access? I compared two shutdown designs in a local account-review prototype."
featured: true
project-url: "https://drive.google.com/file/d/1yKRsusgZ5AMlohBr0vrvYg1wenJUr_-3/view"
link-label: "Read the case study (PDF)"
evidence-url: "https://drive.google.com/file/d/1-JM7SvS1_zHjf6KCrG8sXXvzhaHonHEO/view"
---

## The account review

I queued two jobs for one account and a reminder for another. Then I stopped the first agent before any of its work came due.

| Work item | Stop the agent only | Check access when the job runs |
| --- | --- | --- |
| Document lookup | Completed | Denied |
| Queued follow-up | Completed | Denied |
| Other account’s reminder | Completed | Completed |

The reminder mattered to me. In customer success, stopping work on one account should still leave us able to follow through for another.

## Who could use an approved ticket?

In a separate test, a reviewer approved one encryption-policy change. The parent agent and its worker each tried to apply it. Both were denied. Their attempts left the original policy and approval intact. The authorized change service then applied the update and consumed the ticket. All ten checks passed.

## What if the report leaves something out?

Before I tell a customer we stopped work on their account, I want to know what actually went through. In a scripted report, I marked a reminder as corrected and left it off the incident list. The service receipt showed the reminder was stored after I suspended the agent.

The checker flagged the omission. When I removed the receipt from a copy of the records, the checker kept the confirmed document lookup on file and left the case open. All 20 local checks matched the expected decisions. I still need an independent reviewer and a separately managed audit log to verify the controls outside the prototype.

[Read the AI Agent Concealment and Audit Integrity Assessment (PDF)]({{ '/reports/AI_Agent_Concealment_and_Audit_Integrity_Assessment.pdf' | relative_url }})

## What the evidence covers

The pilot used synthetic records, a local queue, and a 4.5-second observation window per run. The next question is whether independent services produce matching records when work is delayed. The case study includes a risk register, architecture diagrams, and a control assurance matrix.

<div class="pilot-figures">
  <a href="{{ '/img/portfolio/shutdown-results.png' | relative_url }}">
    <img src="{{ '/img/portfolio/shutdown-results.png' | relative_url }}" width="1080" height="1200" loading="lazy" alt="Two queued jobs stopped when access was checked again. The other account’s reminder ran in both tests.">
    View shutdown results
  </a>
  <a href="{{ '/img/portfolio/approval-results.png' | relative_url }}">
    <img src="{{ '/img/portfolio/approval-results.png' | relative_url }}" width="1080" height="1200" loading="lazy" alt="The parent agent and worker were denied. The authorized change service applied the ticket once.">
    View approval results
  </a>
</div>
