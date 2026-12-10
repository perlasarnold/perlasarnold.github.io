---
layout: post
title: "IT SecOps News — December 10, 2026"
date: 2026-12-10 01:16:18 +00:00
categories: [intune-daily]
tags: [secops, security-news, cve, patch-tuesday, active-exploits, intune, endpoint-management]
author: Arnold
---

# 📡 IT SecOps News — December 10, 2026

> Daily IT SecOps, vulnerability, patch, and security news briefing.
> Sources monitored: 17 feeds across Microsoft, CISA, security news, and IT communities

---

## 🚨 High Alerts & Active Exploits

Critical vulnerabilities, zero-days, active exploits in the wild, and emergency advisories requiring immediate IT SecOps attention.

| Priority | Title | Source | Advisory / Link |
|----------|-------|--------|-----------------|
| 🔴 HIGH | [Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/) |
| 🔴 HIGH | [26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on ...](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html) |
| 🔴 HIGH | [New TURNTAG Malware Alters Alarm and Safety Settings on Internet-Exposed...](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html) |
| 🔴 HIGH | [CISA Adds Six Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog) | CISA Cyber Advisories | [Read News Article →](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog) |
| 🔴 HIGH | [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours Af...](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html) |
| 🔴 HIGH | [Emperador ransomware uses new SystemKiller tool to disable security](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/) |
| 🔴 HIGH | [NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/) |
| 🔴 HIGH | [Microsoft outs KB5137299, KB5137282 to patch CVE-2026-142748 ASP.NET rem...](https://www.neowin.net/news/microsoft-outs-kb5137299-kb5137282-to-patch-cve-2026-142748-aspnet-remote-code-flaw/?utm_source=rss) | Neowin | [Read News Article →](https://www.neowin.net/news/microsoft-outs-kb5137299-kb5137282-to-patch-cve-2026-142748-aspnet-remote-code-flaw/?utm_source=rss) |
| 🔴 HIGH | [Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated R...](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html) |
| 🔴 HIGH | [Microsoft Patches Record 1,329 Security Flaws as Hackers Actively Exploi...](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html) |

### [Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)
**Source:** BleepingComputer · **Published:** December 9, 2026 at 03:52 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)**
> 🛡️ **CVE:** [CVE-2026-145705 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-145705) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-145705)
> A new vulnerability dubbed IIS2Bleed (CVE-2026-145705) in Microsoft Windows allows unauthenticated remote attackers to read server memory and steal sensitive data, potentially leading to remote code execution (RCE) under certain IIS/ASP.NET configurations. [...]

### [26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html)
**Source:** The Hacker News · **Published:** December 9, 2026 at 02:54 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html)**
> 🛡️ **CVE:** [CVE-2026-136270 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-136270) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-136270)
> A flaw in the GNU C Library (glibc) that has existed since November 2000 could allow a local attacker to gain elevated privileges through setuid programs, the library's maintainers disclosed yesterday. glibc ships with major Linux distributions, and fixed packages are already out for Ubuntu and Debian. Tracked as [CVE-2026-136270](https://www.cve.org/CVERecord?id=CVE-2026-136270) (CVSS score: 7.8...

### [New TURNTAG Malware Alters Alarm and Safety Settings on Internet-Exposed Rockwell PLCs](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html)
**Source:** The Hacker News · **Published:** December 9, 2026 at 02:27 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html)**
> Cybersecurity researchers have disclosed details of the tenth Industrial Control Systems (ICS)-focused malware that has been used to target internet-exposed Rockwell Automation programmable logic controllers (PLCs) at water, wastewater, oil and gas, and manufacturing sites at scale. The malware has been codenamed TURNTAG by Dragos, which attribu...

### [CISA Adds Six Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog)
**Source:** CISA Cyber Advisories · **Published:** December 9, 2026 at 12:00 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog)**
> 🛡️ **CVE:** [CVE-2026-23871 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-23871) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-23871) · 🛡️ **CVE:** [CVE-2026-52910 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-52910) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-52910) · 🛡️ **CVE:** [CVE-2026-131530 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-131530) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)
> CISA has added six new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. [CVE-2026-23871](https://www.cve.org/CVERecord?id=CVE-2026-23871) Meta Platforms WhatsApp Improper Input Validation Vulnerability [CVE-2026-52910](https://www.cve.org/CVERecord?id=CVE-2026-52910) Linux Kernel BPF Reuseport Race Condition Vulnerability [CVE-2026-131530](https://www.cve.org/CVERecord?id=CVE-2026-131530) Cisco Secure Email Gateway Improper Neutraliz...

### [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)
**Source:** The Hacker News · **Published:** December 9, 2026 at 11:26 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)**
> 🛡️ **CVE:** [CVE-2026-142748 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-142748) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
> A newly patched critical security flaw impacting classic ASP.NET is already witnessing active exploitation efforts in the wild, less than 24 hours of public disclosure. The vulnerability in question is [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) (CVSS score: 9.8), a case of unauthenticated remote code execution affecting Microsoft Internet Information Services (IIS) server...

---

## ⚠️ Bad Updates & Known Issues

Reports of problematic updates, broken KBs, OS regressions, and patches causing issues.

- 🟠 **[Microsoft resolves SQL Server issues caused by Windows updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/)** — *BleepingComputer* · [Article Link →](https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/)
  > Microsoft has fixed a known issue that triggers SQL Server performance and stability problems after installing Windows updates released since the October 2026 Patch Tuesday. [...]

---

## 📅 Upcoming Changes & Deprecations (14-Day Horizon)

Upcoming security changes, feature retirements, and deadlines on the horizon.

- 📆 **[Microsoft Copilot (Microsoft 365): Polished HTML reports by default in SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=583106)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583106)
  When you ask Microsoft Copilot in SharePoint to create an HTML report or dashboard from files in a document library or from a list, Copilot now applies a built-in design skill automatically. Reports get a consistent, professional look: clean layouts, color used to show status ...

- 📆 **[Microsoft 365 Apps: Cloud Update – Improvements to update delivery and rollout scheduling](https://www.microsoft.com/microsoft-365/roadmap?id=582983)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582983)
  Cloud Update is introducing improvements to policy delivery and update scheduling, making rollouts more predictable and giving IT admins more control over timing. Here is what this means for you: Updates start sooner: Each device will receive its update schedule in advance, so...

- 📆 **[Microsoft Edge: Skills Recorder](https://www.microsoft.com/microsoft-365/roadmap?id=582978)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582978)
  Teach Copilot Cowork a repeatable browser workflow by demonstrating it in Microsoft Edge. Skills Recorder turns your actions into a reusable personal skill that you can review, save, and ask Cowork to run later. GA date: March CY2027 Preview date: December CY2026

- 📆 **[Microsoft Teams: Drag and Drop Video Participants in a meeting](https://www.microsoft.com/microsoft-365/roadmap?id=582831)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582831)
  Meeting participants can now drag and drop video tiles on the main meeting stage to rearrange the order in which people appear. This lets you keep the people who matter most to the conversation in view. Changes apply only to your view and don't affect what other attendees see....

- 📆 **[Dynamics 365 Finance: Recipient generated electronic self-billed invoices in India](https://www.microsoft.com/microsoft-365/roadmap?id=582699)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582699)
  Starting from 01 January 2027, taxpayers in India must submit electronic invoices on behalf of their vendors for any acquisitions from unregistered Indian suppliers or when ordering services from foreign suppliers. GA date: December CY2026

- 📆 **[Dynamics 365 Project Operations: Expense Agent using MCP & business skills](https://www.microsoft.com/microsoft-365/roadmap?id=581897)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=581897)
  The Expense Agent in Dynamics 365 Project Operations takes the manual work out of expense reporting by automatically creating, itemizing and matching expenses. With MCP and business skills, you can also manage your expenses by chatting with an assistant on Microsoft Teams. Emp...

---

## ✅ Official Updates & Security Advisories

Feature announcements, security blogs, and official releases.

*No new official announcements detected today.*

---

## 🐛 IT SecOps Community Buzz

What IT SecOps teams and sysadmins are discussing today.

- **[Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html)** — *The Hacker News* · [View Thread →](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html)
  > Cybersecurity researchers have disclosed details of a cyber espionage campaign targeting energy, defense, government, and aviation organizations across Central Asia and the Caucasus. The activity, tracked by Check Poi...

- **[Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)** — *The Hacker News* · [View Thread →](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)
  > Cybersecurity researchers have disclosed details of a software supply chain attack targeting the ExtendThemes ecosystem by poisoning the notification feeds associated with eight WordPress plugins to run malicious Java...

- **[Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)** — *The Hacker News* · [View Thread →](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)
  > Ivanti, SAP, and WatchGuard released patches yesterday for critical flaws in their enterprise software and firewalls, including three rated a maximum 10.0 on the CVSS scale that need no login to exploit. The most seve...

- **[Windows 11 Patch Tuesday update KB5135566 fails to install for some users](https://www.neowin.net/news/windows-11-patch-tuesday-update-kb5135566-fails-to-install-for-some-users/?utm_source=rss)** — *Neowin* · [View Thread →](https://www.neowin.net/news/windows-11-patch-tuesday-update-kb5135566-fails-to-install-for-some-users/?utm_source=rss) — 🔧 **KB:** [KB5135566 (Microsoft Support)](https://support.microsoft.com/help/5135566)
  > Patch Tuesday is causing trouble for Windows 11 users once again, with some encountering the same installation errors as last month. Read more...

---

*Generated automatically at December 10, 2026 at 01:15 AM UTC · [View all IT SecOps news →](/blog/)*
