# Lab Report 1: Windows & Ubuntu Server Installation

## 1. Virtual Machine Configurations

| Resource | Windows Server 2022 | Ubuntu Server 22.04 |
| :--- | :--- | :--- |
| **OS Version** | Windows Server 2022 Standard (Desktop Experience) | Ubuntu 22.04 LTS Live Server |
| **Base Memory (RAM)** | 4096 MB (4 GB) | 2048 MB (2 GB) |
| **CPU Cores** | 2 Cores | 2 Cores |
| **Hard Disk** | 50 GB (VDI, Dynamic) | 30 GB (VDI, Dynamic) |
| **Network Type** | NAT | NAT |

## 2. Installation Summary

### Windows Server 2022
- Created Virtual Machine named `WindowsServer` in Oracle VirtualBox.
- Attached `SERVER_EVAL` ISO and skipped unattended installation.
- Selected Standard Evaluation (Desktop Experience) and Custom Installation on Drive 0.
- Configured Administrator account and verified desktop access.

### Ubuntu Server 22.04
- Created Virtual Machine named `Ubuntu_Server`.
- Configured language, network settings, and disk partition (30 GB VDI).
- Created user account `admin` and enabled OpenSSH server.
- Completed post-install configuration and verified command-line login (`admin@UbuntuServer`).
- Took snapshot named `Clean Install - Ubuntu Server`.