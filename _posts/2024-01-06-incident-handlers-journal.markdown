---
layout: "project"
title: "Incident Handler’s Journal"
permalink: "/projects/incident-handlers-journal/"
img: "handlersjournal.png"
alt: "Incident investigation notebook"
description: "Six practice entries document ransomware, phishing, a suspicious file hash, and packet analysis."
project-url: "https://shaycurryfleming-jpg.github.io/cybersecurity-portfolio/documents/incident-handlers-journal.pdf"
link-label: "Open the incident journal (PDF)"
---

I recorded the dates I wrote each entry. Two of them cover different parts of the same Wireshark exercise.

## 1. Ransomware at a primary care clinic

*October 28, 2026*

I traced how a phishing email led to ransomware that locked the clinic out of patient files. Since patient care depended on those files, the question I’d ask first is how quickly the clinic could restore those records. I’d want to see the results of its last backup recovery test.

## 2. A suspicious job application

*November 8, 2026*

An application sent to HR included a password-protected executable. The alert showed that the file’s SHA-256 hash matched known malware. I followed the phishing playbook and documented why the alert warranted escalation. The next question was whether anyone had opened the file.

## 3. Checking a file in VirusTotal

*November 8, 2026*

I looked up a suspicious attachment’s SHA-256 hash in VirusTotal and compared how different security vendors classified it. I also reviewed related files, network connections and reported behavior. Those details gave me specific signs to look for when checking whether the file had run on a device.

## 4. Narrowing down traffic in Wireshark

*November 20, 2026*

I used display filters to focus on specific addresses, ports and protocols without changing the original packet capture. The trickiest part was figuring out where to look. When a packet summary didn’t tell me enough, I checked the protocol details and raw bytes.

## 5. Reviewing an online retailer’s data breach

*November 8, 2026*

I reviewed the final report on a breach affecting about 50,000 customer records. Changing an order number in a confirmation link exposed another customer’s information. I’d prioritize an access check on every request to make sure each customer can see only their own orders.

## 6. Following a conversation in Wireshark

*November 20, 2026*

I used Follow Stream to piece individual packets together and read an exchange between two systems. Wireshark ended up being my favorite tool. Once I could see the request and response together, it was much easier to understand where each packet fit.

## What I took away

When I write an incident note, I think about the person who’ll pick up the investigation after me. Can they tell what I confirmed, why I escalated it and what they still need to check?
