---
layout: post
title: "IT SecOps News — December 16, 2026"
date: 2026-12-16 20:08:45 +00:00
categories: [intune-daily]
tags: [secops, security-news, cve, patch-tuesday, active-exploits, intune, endpoint-management]
author: Arnold
---

# 📡 IT SecOps News — December 16, 2026

> Daily IT SecOps, vulnerability, patch, and security news briefing.
> Sources monitored: 17 feeds across Microsoft, CISA, security news, and IT communities

---

## 🚨 High Alerts & Active Exploits

Critical vulnerabilities, zero-days, active exploits in the wild, and emergency advisories requiring immediate IT SecOps attention.

| Priority | Title | Source | Advisory / Link |
|----------|-------|--------|-----------------|
| 🔴 HIGH | [New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root Across ...](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html) |
| 🔥 ACTIVELY EXPLOITED | [Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD...](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html) |
| 🔴 HIGH | [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using ...](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) |
| 🔴 HIGH | [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to E...](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html) |
| 🔴 HIGH | [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution v...](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html) |
| 🔴 HIGH | [Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html) |
| 🔴 HIGH | [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/) |
| 🔴 HIGH | [Attackers leverage malware to automate NemesIIS flaw discovery and explo...](https://www.neowin.net/news/attackers-leverage-malware-to-automate-nemesiis-flaw-discovery-and-exploitation/?utm_source=rss) | Neowin | [Read News Article →](https://www.neowin.net/news/attackers-leverage-malware-to-automate-nemesiis-flaw-discovery-and-exploitation/?utm_source=rss) |
| 🔴 HIGH | [CISA Flags Critical VMware vCenter and ONLYOFFICE Flaws Exploited in Rea...](https://thehackernews.com/2026/12/cisa-flags-critical-vmware-vcenter-and.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/cisa-flags-critical-vmware-vcenter-and.html) |
| 🔥 ACTIVELY EXPLOITED | [AI Attack Tools are Making Margin Calls on Tech Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) | Krebs on Security | [Read News Article →](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) |

### [New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root Across Major Distributions](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html)
**Source:** The Hacker News · **Published:** December 16, 2026 at 07:26 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html)**
> 🛡️ **CVE:** [CVE-2026-145930 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-145930) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-145930)
> A newly disclosed flaw in the Linux kernel, called Dirty Wrap, lets an unprivileged local user gain root on affected systems. A security researcher also reported using it to escape from Docker containers to the host under certain conditions. The flaw is tracked as [CVE-2026-145930](https://www.cve.org/CVERecord?id=CVE-2026-145930) and sits in kTLS, the part of the kernel that handles TLS encrypti...

### 🔥 **[ACTIVELY EXPLOITED / ZERO-DAY]** [Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)
**Source:** The Hacker News · **Published:** December 16, 2026 at 06:49 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)**
> 🛡️ **CVE:** [CVE-2026-131524 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-131524) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-131524)
> A critical flaw in Cisco Secure Firewall ASA and FTD software has been exploited in the wild, Cisco warned yesterday. Tracked as [CVE-2026-131524](https://www.cve.org/CVERecord?id=CVE-2026-131524) (CVSS score: 10.0), the bug could allow a remote attacker with no login access to run code as root or crash the device. It sits in the VPN web server, which runs when remote-access VPN is turned on. The...

### [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html)
**Source:** The Hacker News · **Published:** December 16, 2026 at 05:00 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html)**
> Germany's Federal Office for Information Security (BSI) has begun displaying a warning on the screens of Android devices infected with Keenadu, a backdoor that ships from the factory in the firmware and preinstalled apps of low-cost tablets. The agency said it sends commands to the malware itself, over connections it has rerouted to its own serv...

### [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html)
**Source:** The Hacker News · **Published:** December 16, 2026 at 03:16 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html)**
> Cybersecurity researchers have disclosed details of a new Rust backdoor called Pendlock that executes only on machines the operator has approved. The backdoor, according to Bitdefender, has been detected in two intrusions at a U.K. and an Italian organization. The malware was first detected in October 2026. "The stager fingerprints the host and ...

### [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)
**Source:** The Hacker News · **Published:** December 16, 2026 at 11:24 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)**
> 🛡️ **CVE:** [CVE-2026-151084 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-151084) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-151084)
> GitLab has released security updates for Community Edition (CE) and Enterprise Edition (EE) to address a critical flaw in the Image::ExifTool library that could be exploited to execute arbitrary Perl code. The vulnerability, tracked as [CVE-2026-151084](https://www.cve.org/CVERecord?id=CVE-2026-151084), affects Image::ExifTool versions from 13.20 before 13.68 for Perl. "This release addresses the...

---

## ⚠️ Bad Updates & Known Issues

Reports of problematic updates, broken KBs, OS regressions, and patches causing issues.

*No problematic update reports detected today.*

---

## 📅 Upcoming Changes & Deprecations (14-Day Horizon)

Upcoming security changes, feature retirements, and deadlines on the horizon.

- 📆 **[The Real Challenge Isn’t the Deadline; It’s Knowing Your Exposure](https://www.bleepingcomputer.com/news/security/the-real-challenge-isnt-the-deadline-its-knowing-your-exposure/)** — *BleepingComputer* · [Read Announcement →](https://www.bleepingcomputer.com/news/security/the-real-challenge-isnt-the-deadline-its-knowing-your-exposure/)
  As CISA's Known Exploited Vulnerabilities catalog grows, security teams face increasing pressure to quickly determine their actual exposure. RapidFort explains how runtime visibility, continuous vulnerability intelligence, and container hardening can help teams prioritize reme...

- 📆 **[Microsoft Agent 365: FinOps - Agent value metrics](https://www.microsoft.com/microsoft-365/roadmap?id=583100)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583100)
  Admins can view AI value and task completion rate metrics for agents in the Microsoft 365 admin center. The metrics appear in the agent registry and in a new Cost tab in agent details, allowing admins to compare what an agent costs with the work it completes. GA date: April CY...

- 📆 **[SharePoint: Prompt Gallery in Copilot](https://www.microsoft.com/microsoft-365/roadmap?id=583101)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583101)
  The Prompt Gallery in Copilot in SharePoint offers ready-to-use prompts for common SharePoint tasks. It helps users get started quickly, discover what Copilot can do across sites, pages, lists, and libraries, and customize prompts to fit their needs. Users can open the Prompt ...

- 📆 **[Dynamics 365 Contact Center: Human assist](https://www.microsoft.com/microsoft-365/roadmap?id=576304)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=576304)
  Empower contact center representatives with AI-powered assistance during customer conversations. Human assist analyzes the ongoing interaction and uses your configured knowledge, instructions, and tools to provide contextual suggested responses, resolution guidance, and recomm...

- 📆 **[Microsoft Copilot (Microsoft 365): Learning Agent personalization updates](https://www.microsoft.com/microsoft-365/roadmap?id=579904)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=579904)
  Learning Agent now personalizes learning for each user. Based on the memory across Teams, chats, emails, meeting transcripts, it provides a personalized homepage and learning experience in the agent. GA date: December CY2026 Preview date: November CY2026

- 📆 **[Power Automate: Built-in Power Automate credential vault](https://www.microsoft.com/microsoft-365/roadmap?id=579908)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=579908)
  Power Automate will introduce a secure, built-in credential store for desktop flows, providing a first-party option for storing and using credentials directly within Power Automate. Makers can securely manage credentials without setting up or maintaining an external credential...

- 📆 **[Power Automate: Remote monitoring and controlling of unattended machine runs](https://www.microsoft.com/microsoft-365/roadmap?id=579909)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=579909)
  Power Automate will enable users to remotely monitor and control unattended desktop flow runs directly from Power Automate. Users can view the live execution of a desktop flow and remotely interact with the machine when needed, making it easier to troubleshoot issues and manag...

- 📆 **[Microsoft Dataverse: Support Customer Managed Key (CMK) in Sovereign Clouds](https://www.microsoft.com/microsoft-365/roadmap?id=580463)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=580463)
  Customer-managed key (CMK) for Microsoft Dataverse and Power Platform environments will be supported in sovereign clouds. Admins in these clouds can encrypt environment data with their own key, stored in Azure Key Vault, and keep control of key lifecycle operations, including ...

- 📆 **[Dynamics 365 Customer Insights: Enhanced security controls for Customer Insights - Data administrators](https://www.microsoft.com/microsoft-365/roadmap?id=580467)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=580467)
  Customer Insights - Data introduces additional administrative controls that allow super administrators to disable selected product features at the environment level. These controls help organizations tailor the capabilities available to users based on their security policies a...

- 📆 **[Dynamics 365 Customer Insights: Make a copy of a Customer Insights - Data environment](https://www.microsoft.com/microsoft-365/roadmap?id=580469)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=580469)
  Dynamics 365 Customer Insights - Data introduces application lifecycle management capabilities that enable administrators to copy an existing Customer Insights - Data environment, and edit data sources to keep development, pre-production and production environment configuratio...

- 📆 **[Dynamics 365 Customer Insights: Compare configurations across Customer Insights - Data environments](https://www.microsoft.com/microsoft-365/roadmap?id=580471)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=580471)
  Dynamics 365 Customer Insights - Data introduces a configuration comparison report that enables administrators to identify differences between two Customer Insights - Data instances. The report provides a clear view of configuration differences, helping organizations understan...

---

## ✅ Official Updates & Security Advisories

Feature announcements, security blogs, and official releases.

- **[CISA warns of critical VMware vCenter Server flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/)** — *BleepingComputer* · [Read Article →](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/)
  The U.S. Cybersecurity and Infrastructure Security Agency (CISA) is warning that attackers are exploiting two critical vulnerabilities in VMware vCenter Server and ONLYOFFICE Workspace to gain unauthenticated access and execute arbitrary commands. [...]

- **[Microsoft named an Overall Leader in the KuppingerCole Analysts Leadership Compass AI-SPM 2026](https://www.microsoft.com/en-us/security/blog/2026/12/15/microsoft-named-an-overall-leader-in-the-kuppingercole-analysts-leadership-compass-ai-spm-2026/)** — *Microsoft Security Blog* · [Read Article →](https://www.microsoft.com/en-us/security/blog/2026/12/15/microsoft-named-an-overall-leader-in-the-kuppingercole-analysts-leadership-compass-ai-spm-2026/)
  Discover how Microsoft is helping organizations manage AI security risks across agents, identities, sensitive data, and cloud environments, following its recognition in the KuppingerCole Leadership Compass for AI-SPM. The post Microsoft named an Overall Leader in the Kuppinger...

---

## 🐛 IT SecOps Community Buzz

What IT SecOps teams and sysadmins are discussing today.

- **[Google unveils Gemini Titanium, its most powerful AI cybersecurity model yet](https://www.neowin.net/news/google-unveils-gemini-titanium-its-most-powerful-ai-cybersecurity-model-yet/?utm_source=rss)** — *Neowin* · [View Thread →](https://www.neowin.net/news/google-unveils-gemini-titanium-its-most-powerful-ai-cybersecurity-model-yet/?utm_source=rss)
  > Google DeepMind has introduced Gemini Titanium, a specialized frontier AI model engineered specifically for offensive and defensive cybersecurity tasks. Read more...

- **[Phishing kit automates attacks, establishes persistent access in 18 seconds](https://www.neowin.net/news/phishing-kit-automates-attacks-establishes-persistent-access-in-18-seconds/?utm_source=rss)** — *Neowin* · [View Thread →](https://www.neowin.net/news/phishing-kit-automates-attacks-establishes-persistent-access-in-18-seconds/?utm_source=rss)
  > Cybersecurity company Huntress discovered a phishing campaign that can abuse legitimate platforms to avoid triggering security alerts. Here's how it works. Read more...

- **[Security company Trend Micro suffers data breach, revealing partner portal data](https://www.neowin.net/news/security-company-trend-micro-suffers-data-breach-revealing-partner-portal-data/?utm_source=rss)** — *Neowin* · [View Thread →](https://www.neowin.net/news/security-company-trend-micro-suffers-data-breach-revealing-partner-portal-data/?utm_source=rss)
  > Cybersecurity company Trend Micro has fallen victim to a data breach caused by an exploitation of the NemesIIS vulnerability. Here's what you need to know. Read more...

---

*Generated automatically at December 16, 2026 at 08:07 PM UTC · [View all IT SecOps news →](/blog/)*
