---
layout: "project"
title: "File Permissions in Linux"
permalink: "/projects/linux-file-permissions/"
img: "linux.png"
alt: "Linux file permissions illustration"
description: "I reviewed a research team’s shared directory and worked out who should be able to edit a file, read an archive, or open the drafts folder."
---

The permissions listing showed that anyone with access to the directory could edit `project_k.txt`. The team still needed to collaborate on that file. Removing write access for “others” would keep the owner and group able to edit it.

| Item | Change I documented | Expected permissions |
| --- | --- | --- |
| Shared project file | `chmod o-w project_k.txt` removes write access for others. | `-rw-rw-r--` |
| Archived file | `chmod u=r,g=r,o= .project_x.txt` gives the owner and group read-only access. | `-r--r-----` |
| Drafts folder | `chmod g-x drafts` removes the group’s ability to enter the folder. | `drwx------` |

I used the supplied directory listing for this exercise. To verify the expected results in a shell, I would use `ls -la` to include the hidden archive and `ls -ld drafts` to inspect the directory itself.
