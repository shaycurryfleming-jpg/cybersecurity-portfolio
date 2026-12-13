---
layout: project
title: Algorithm for File Updates in Python
permalink: /projects/python-file-updates/
img: python.png
alt: "Python file-update project"
description: "In a simulated healthcare network, I used Python to remove revoked IP addresses from the file that tracks approved access."
---

## Who still needs access?

In this lab, employees could reach a restricted subnetwork based on an IP allowlist. I had two inputs: the current file and four addresses designated for removal. The job was to take those addresses off the list and preserve everyone else’s entry.

## How I updated the file

I opened `allow_list.txt` in read mode and used `.split()` to turn its contents into individual addresses. Then I worked through the removal list. Checking membership first let the script skip an address that was already absent. I joined the remaining entries with a newline and wrote them back to the same file.

```python
import_file = "allow_list.txt"
remove_list = ["192.168.97.225", "192.168.158.170",
               "192.168.201.40", "192.168.58.57"]

with open(import_file, "r") as file:
    ip_addresses = file.read()

ip_addresses = ip_addresses.split()

for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)

ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

## What I would check before using this at work

The lab assumes each address appears once. Python’s `.remove()` deletes the first match, so a duplicate could leave someone on the list after their access should have ended. In a live environment, I’d check for duplicates, confirm the removal was authorized, and verify that the system enforcing access actually picked up the change.
