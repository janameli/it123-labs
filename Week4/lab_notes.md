# Week 4 — File Systems and Storage Management

**Course:** IT 123 — System Administration and Maintenance
**Section:** BSIT-4A
**Names:** Jana Melissa V. Regondola & Natasha Nicole E. Remoto
**Date Submitted:** September 2, 2026

## Part 1 — Windows Server

### A. Partition Creation
Created a new simple volume (5.00 GB, NTFS) using Disk Management.

![Disk Management](screenshots/win_disk_management.jpg)

### B. Folder Setup & Permissions
Set up the `FacultyDocs` shared folder and configured NTFS security permissions for `FacultyGroup` and `StudentGroup`.

![Folder Explorer](screenshots/win_folder_explorer.jpg)
![Security Permissions](screenshots/win_security_permissions.png)

### C. Verification
- **Faculty account → Allowed** — able to open and edit the test file.
- **Student account → Denied** — permission error when attempting to open the file.

![Faculty Access Allowed](screenshots/win_faculty_access_allowed.jpg)
![Student Access Denied](screenshots/win_student_access_denied.jpg)

## Part 2 — Ubuntu Server

### A. Partition & Mount
Used `fdisk /dev/sdb` to create a new primary Linux partition (5 GiB).

![fdisk Partition Creation](screenshots/linux_fdisk_partition.jpg)

### B. Directory Setup & Permissions
Created `/mnt/data`, mounted the partition, and set ownership/permissions (`chown root:facultygrp`, `chmod 770`).

![Directory Setup 1](screenshots/linux_directory_setup_1.jpg)
![Directory Setup 2](screenshots/linux_directory_setup_2.jpg)

### C. Verification
- **faculty2 → Access Allowed** — able to create `faculty_test.txt` in `/mnt/data`.
- **student4 → Access Denied** — `touch` failed with "Permission denied".

![Faculty2 Access Allowed](screenshots/linux_faculty2_access_allowed.jpg)
![Student4 Access Denied](screenshots/linux_student4_access_denied.jpg)

## Part 3 — Reflection

**What challenges did you encounter in creating partitions and managing permissions?**

The creation process itself was straightforward using Disk Management and fdisk utilities, but the proper display of NTFS permissions in Windows was complicated by the fact that permissions did not appear on the Security tab as Allow/Deny permissions for FacultyGroup and StudentGroup, but appeared under "CREATOR OWNER" instead. Checking group permissions became more complicated, requiring additional steps to confirm their actual access level. On Linux, the difficulty was less about complexity and more about following the correct sequence — first creating the group, then assigning the correct owner (`root:facultygrp`) and permission bits (`770`) in order, to get correct results from the tests.

**How can these skills be applied in real-world system administration duties?**

These skills are directly applicable to day-to-day system management, since controlling different users' access to specific files and directories is essential for securing sensitive information. In an organization, the same approach would be used to restrict access to personnel files, financial data, or faculty-only documents to those with the appropriate rights. Being able to set and verify permissions on both Windows Server (NTFS) and Linux (`chmod`/`chown`) is especially valuable since many businesses run mixed environments and expect administrators to handle both. Testing the configuration after setting it up also demonstrates due diligence in real-world administration.
