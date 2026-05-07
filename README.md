# 🏥 Enterprise Windows Server Infrastructure — NovaMed Health Systems

> **Designed, deployed, and validated on a live multi-server production environment**  
> **Author:** Hossein Akbari — Systems Engineer  
> **Organization:** NovaMed Health Systems | Healthcare & Medical Research | 5,000+ Employees

---

## 🗂️ Project Summary

NovaMed Health Systems required a secure, scalable Windows Server infrastructure spanning its **Toronto headquarters** and **Montreal regional office**. I led the end-to-end deployment covering domain services, DHCP, DNS, enterprise storage, iSCSI SAN connectivity, Hyper-V virtualization with disaster recovery, automated OS deployment, and centralized patch management.

All components were configured, integrated, and validated on **live servers**.

---

## 🏗️ Architecture Overview

```
┌───────────────────────────────────────────────────────────────────────────┐
│                       AKBARI.local  (AD Forest Root)                      │
│                                                                           │
│  ┌─────────────────┐   ┌──────────────────┐   ┌──────────────────┐      │
│  │    SERVER 1     │   │    SERVER 2      │   │    SERVER 3      │      │
│  │  (Server Core)  │   │ (Windows Server) │   │ (Windows Server) │      │
│  │                 │   │                  │   │                  │      │
│  │  ▸ AD DS / DC   │   │  ▸ DHCP          │   │  ▸ iSCSI Init.  │      │
│  │  ▸ DNS + Fwd    │   │  ▸ iSCSI Target  │   │  ▸ Hyper-V      │      │
│  │  ▸ Group Policy │   │  ▸ Storage Pool  │   │  ▸ HV Replica   │      │
│  │                 │   │  ▸ Hyper-V Host  │   │    (DR Node)    │      │
│  │                 │   │  ▸ WDS / WSUS    │   │                  │      │
│  └─────────────────┘   └────────┬─────────┘   └────────┬─────────┘      │
│                                 │  iSCSI TCP/3260        │               │
│                                 └───────────────────────►│               │
│                                 │  Hyper-V Replica HTTP  │               │
│                                 └───────────────────────►│               │
└───────────────────────────────────────────────────────────────────────────┘

Toronto:   AKBARI-TorontoLab (192.168.1.x)  |  AKBARI-TorontoOffice (192.168.2.x)
Montreal:  AKBARI-MontrealLab (192.168.3.x) |  AKBARI-MontrealOffice (192.168.4.x)
```

---

## Deployment Checklist

| # | Component | Details | Status |
|---|-----------|---------|--------|
| 01 | **Active Directory** | AKBARI.local domain on Server Core via PowerShell | ✅ |
| 02 | **Password Policy** | GPO — 30-day max password age, all accounts | ✅ |
| 03 | **DNS Forwarder** | External forwarding to 8.8.8.8, AD-integrated | ✅ |
| 04 | **DHCP — 4 Scopes** | Toronto Lab/Office + Montreal Lab/Office | ✅ |
| 05 | **Superscope** | AKBARI-Superscope aggregating both Montreal scopes | ✅ |
| 06 | **Multicast Scope** | 224.0.0.1–224.0.0.100 | ✅ |
| 07 | **DHCP Reservation** | 192.168.2.50 bound to MAC 00-11-22-33-44-55 | ✅ |
| 08 | **DHCP Server Options** | Router + DNS configured at server scope | ✅ |
| 09 | **Storage Pool** | AKBARI-Pool from physical disks | ✅ |
| 10 | **Virtual Disk** | AKBARI-Disk on pool | ✅ |
| 11 | **iSCSI Target** | 10 GB dynamic disk on SRV2, IQN-authenticated | ✅ |
| 12 | **iSCSI Initiator** | SRV3 connected, disk online and formatted | ✅ |
| 13 | **Hyper-V + VM** | AKBARI-VM01 provisioned on SRV2 | ✅ |
| 14 | **Hyper-V Replica** | SRV2 → SRV3 at 5-minute replication frequency | ✅ |
| 15 | **WDS / PXE** | Automated OS deployment, always-continue boot policy | ✅ |
| 16 | **WSUS + GPO** | Centralized patching — Critical, Definition, Security | ✅ |

---

## Technologies

![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-003087?style=for-the-badge&logo=microsoft&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![DHCP](https://img.shields.io/badge/DHCP-0D2240?style=for-the-badge&logo=cisco&logoColor=white)
![iSCSI](https://img.shields.io/badge/iSCSI%20SAN-1C3F6E?style=for-the-badge&logo=dell&logoColor=white)

- Windows Server Core (GUI-less, PowerShell-only administration)
- Active Directory Domain Services
- DNS with external forwarder
- DHCP — multi-scope, superscope, multicast, reservations
- iSCSI Target Server + Initiator (IQN authentication)
- Windows Storage Spaces (Storage Pools + Virtual Disks)
- Hyper-V with Hyper-V Replica (5-min RPO)
- Windows Deployment Services (WDS / PXE boot)
- Windows Server Update Services (WSUS)
- Group Policy (GPO) — security, WDS, WSUS enforcement

---

## Key Configuration Reference

### Domain Deployment — PowerShell on Server Core
```powershell
Install-WindowsFeature AD-Domain-Services
Install-ADDSForest -DomainName "AKBARI.local"
Set-ADDefaultDomainPasswordPolicy -Identity AKBARI.local -MaxPasswordAge 30.00
```

### DNS External Forwarder
```powershell
Add-DnsServerForwarder -IPAddress 8.8.8.8
```

### DHCP Scope Layout
| Scope | Range | Type |
|-------|-------|------|
| AKBARI-TorontoLab | 192.168.1.10 – 192.168.1.100 | Standard |
| AKBARI-TorontoOffice | 192.168.2.10 – 192.168.2.100 | Standard |
| AKBARI-MontrealLab | 192.168.3.10 – 192.168.3.100 | Standard |
| AKBARI-MontrealOffice | 192.168.4.10 – 192.168.4.100 | Standard |
| AKBARI-Superscope | Aggregates both Montreal scopes | Superscope |
| AKBARI-MulticastScope | 224.0.0.1 – 224.0.0.100 | Multicast |

### iSCSI — Post-Config Service Restart
```powershell
Restart-Service WinTarget
```

### WSUS — GPO Policy Path
```
Computer Configuration > Policies > Administrative Templates >
Windows Components > Windows Update >
"Specify intranet Microsoft update service location"
→ http://192.168.10.2:8530
```

---

## Screenshots

> *Live environment screenshots are in the `/screenshots` folder.*

```
screenshots/
├── 01_server_core_dc_promotion.png
├── 02_ad_domain_live.png
├── 03_gpo_password_policy.png
├── 04_dns_forwarder.png
├── 05_dhcp_all_scopes.png
├── 06_superscope_configured.png
├── 07_multicast_scope.png
├── 08_dhcp_reservation.png
├── 09_storage_pool_disk.png
├── 10_iscsi_target_connected.png
├── 11_iscsi_disk_online_srv3.png
├── 12_hyperv_vm_running.png
├── 13_hyperv_replica_receiving.png
├── 14_wds_pxe_configured.png
└── 15_wsus_gpo_enforced.png
```

---

## Full Documentation

📄 **[Download Full Infrastructure Report (PDF)](./Hossein_Akbari_Infrastructure_Report.pdf)**

---

## About

**Hossein Akbari** — Systems Engineer  
Specializing in Windows Server infrastructure, Active Directory, enterprise networking, and virtualization.

🔗 [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE)
