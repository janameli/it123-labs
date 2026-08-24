# Lab Report 2: User & Group Management

## 1. Windows Server Setup

### Created Users & Groups
* **Users:** `faculty1`, `student3`
* **Groups:** `FacultyGroup` (contains `faculty1`), `StudentGroup` (contains `student3`)

![Windows Users and Groups](images/win_users_groups.png)

### Folder Permissions
* `C:\FacultyData` → Granted **Modify** rights to `FacultyGroup`.
* `C:\StudentData` → Granted **Read** rights to `StudentGroup`.

![Windows FacultyData Permissions](images/win_permissions.png)
![Windows StudentData Permissions](images/win_permissions2.png)

### Verification Results
* **`faculty1` Access Test:** Successfully created and edited files inside `C:\FacultyData`.
* **`student3` Access Test:** Attempted to create a folder/file in `C:\StudentData` → **Access Denied**.

![Windows Access Denied Screen](images/win_access_denied.png)

---

## 2. Ubuntu Server Setup

### Created Users, Groups & Permissions
* **Users:** `faculty2`, `student4`
* **Groups:** `facultygrp` (contains `faculty2`), `studentgrp` (contains `student4`)
* **Directories:** `/facultydata` (`chmod 770`), `/studentdata` (`chmod 750`)

![Ubuntu Users, Groups and Permissions](images/ubuntu_users_groups_&_permissions.png)

### Verification Results
* **`faculty2` Access Test:** Created `/facultydata/test.txt` successfully with full write permissions.

![Ubuntu Allowed Access Testing](images/ubuntu_testing.png)

* **`student4` Access Test:** Attempted `touch /studentdata/test.txt` → **Permission denied**.

![Ubuntu Permission Denied Screen](images/ubuntu_permission_denied.png)