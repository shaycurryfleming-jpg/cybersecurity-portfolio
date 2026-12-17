---
layout: "project"
title: "TryHackMe Journal"
permalink: "/projects/tryhackme-journal/"
img: "tryhackme.png"
alt: "TryHackMe lab journal"
description: "I documented 15 rooms, from my first Linux commands to guided investigations in Splunk. Each entry includes the date and three things I’d want to remember."
---

<p><a class="project-action" href="https://shaycurryfleming-jpg.github.io/cybersecurity-portfolio/documents/tryhackme-journal.pdf">Read the full journal (PDF, 3 pages)</a></p>

One lesson I took back to [SecureAssist AI](https://shaycurryfleming-jpg.github.io/cybersecurity-portfolio/projects/secureassist-ai/) was to check what actually happened. A log saying I revoked access answered one question. I needed a record of each queued task to see whether the work still ran.

## Linux, logs and network traffic

<article class="lab-note">
  <h3>Linux Fundamentals 1</h3>
  <time datetime="2026-10-02">October 2, 2026</time>
  <ul>
    <li>I got in the habit of checking my directory with <code>pwd</code> before searching for a file.</li>
    <li>I used <code>find</code> to locate files and <code>grep</code> to pull matching lines from a log.</li>
    <li>A syntax error taught me when to chain commands and how to append output without replacing earlier notes.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Linux Fundamentals 2</h3>
  <time datetime="2026-11-08">November 8, 2026</time>
  <ul>
    <li>I practiced switching Linux users and checking which files each account could read.</li>
    <li>I learned how owner, group and other permissions affect access to a file.</li>
    <li>Knowing where Linux stores configuration files and logs gave me a starting point for an access review.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Linux Fundamentals 3</h3>
  <time datetime="2026-11-16">November 16, 2026</time>
  <ul>
    <li>I learned how to check which processes and services are running on a Linux host.</li>
    <li>I’d review scheduled jobs in <code>cron</code> when an unexpected process keeps coming back.</li>
    <li>I learned where to look in <code>/var/log</code> for evidence of sign-ins and service activity.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Intro to Logs</h3>
  <time datetime="2026-11-22">November 22, 2026</time>
  <ul>
    <li>I looked for the time, source, user and action in each log entry.</li>
    <li>I learned how the format of a log changes the way I search it.</li>
    <li>Putting events from different systems in order helped me see what happened around an alert.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Wireshark Basics</h3>
  <time datetime="2026-11-20">November 20, 2026</time>
  <ul>
    <li>I used display filters to narrow a packet capture while preserving the original evidence.</li>
    <li>I moved from the packet list to individual fields to check addresses, ports and protocols.</li>
    <li>I learned how DNS requests and web traffic can help explain a connection.</li>
  </ul>
</article>

## Windows fundamentals and forensics

<article class="lab-note">
  <h3>Windows Fundamentals 1</h3>
  <time datetime="2026-11-17">November 17, 2026</time>
  <ul>
    <li>I reviewed local accounts and group memberships to see who had access.</li>
    <li>I learned how Windows file permissions limit what each user can do.</li>
    <li>I’d start with Task Manager to check which processes are running when a device slows down.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Windows Fundamentals 2</h3>
  <time datetime="2026-11-17">November 17, 2026</time>
  <ul>
    <li>I found a hidden network share in Computer Management and learned why it belongs in an access review.</li>
    <li>I compared the information available in Event Viewer and Resource Monitor.</li>
    <li>Using the wrong Registry utility reminded me to record the exact tool I used.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Windows Fundamentals 3</h3>
  <time datetime="2026-11-22">November 22, 2026</time>
  <ul>
    <li>I checked whether Defender was up to date and real-time protection was on.</li>
    <li>I compared firewall profiles and learned which settings apply on public Wi-Fi.</li>
    <li>I learned how BitLocker protects stored files and how volume snapshots can support recovery.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Windows Forensics 1</h3>
  <time datetime="2026-11-22">November 22, 2026</time>
  <ul>
    <li>I reviewed Windows Registry records for user accounts, recent files and USB connections.</li>
    <li>I compared the traces different applications leave behind on a device.</li>
    <li>Before attributing an action to someone, I’d check timestamps against another source.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Windows Forensics 2</h3>
  <time datetime="2026-11-22">November 22, 2026</time>
  <ul>
    <li>I opened a USB drive image in Autopsy and identified deleted file entries.</li>
    <li>Finding a deleted filename didn’t tell me whether I could recover its contents.</li>
    <li>I learned how shortcuts, file records and timestamps can help reconstruct activity on a device.</li>
  </ul>
</article>

## Log analysis and Splunk

<article class="lab-note">
  <h3>Intro to Log Analysis</h3>
  <time datetime="2026-11-22">November 22, 2026</time>
  <ul>
    <li>I learned to put timestamps in the same time zone before combining logs.</li>
    <li>I practiced filtering Apache logs and decoding requests in CyberChef.</li>
    <li>I’d check the surrounding events before treating repeated failed sign-ins as an attack.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Splunk Basics</h3>
  <time datetime="2026-11-23">November 23, 2026</time>
  <ul>
    <li>I followed how Splunk collects, indexes and makes events searchable.</li>
    <li>I learned to check the index, time range and field names before comparing VPN event counts.</li>
    <li>I practiced narrowing a search by user, source address and country.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Incident Handling with Splunk</h3>
  <time datetime="2026-11-23">November 23, 2026</time>
  <ul>
    <li>I organized evidence from a simulated intrusion into phases of the Cyber Kill Chain.</li>
    <li>Trouble accessing the lab index taught me to check the connection, index and time range first.</li>
    <li>I used the room’s evidence where I couldn’t verify a search directly.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Splunk 2</h3>
  <time datetime="2026-12-12">December 12, 2026</time>
  <ul>
    <li>I used guided examples to study how email, device and network records fit together.</li>
    <li>I learned what connection details can tell me even when traffic is encrypted.</li>
    <li>I’d check the timing and purpose of a scheduled task before calling it suspicious.</li>
  </ul>
</article>

<article class="lab-note">
  <h3>Splunk 3</h3>
  <time datetime="2026-12-13">December 13, 2026</time>
  <ul>
    <li>I reviewed guided AWS scenarios involving exposed credentials and changes to storage permissions.</li>
    <li>I learned why a spike in CPU use needs supporting evidence before I’d suspect cryptomining.</li>
    <li>I checked what action the security tool took to distinguish a detection from a blocked threat.</li>
  </ul>
</article>

