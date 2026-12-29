---
layout: post
title: "IT SecOps News — December 29, 2026"
date: 2026-12-29 18:30:01 +00:00
categories: [intune-daily]
tags: [secops, security-news, cve, patch-tuesday, active-exploits, intune, endpoint-management]
author: Arnold
---

# 📡 IT SecOps News — December 29, 2026

> Daily IT SecOps, vulnerability, patch, and security news briefing.
> Sources monitored: 17 feeds across Microsoft, CISA, security news, and IT communities

---

## 🚨 High Alerts & Active Exploits

Critical vulnerabilities, zero-days, active exploits in the wild, and emergency advisories requiring immediate IT SecOps attention.

| Priority | Title | Source | Advisory / Link |
|----------|-------|--------|-----------------|
| 🔴 HIGH | [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Block...](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html) |
| 🔴 HIGH | [Red Hat takes Ansible Galaxy offline following security breach](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/) |
| 🔴 HIGH | [CISA confirms SonicWall auth bypass now exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/) |
| 🔴 HIGH | [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 np...](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html) |
| 🔥 ACTIVELY EXPLOITED | [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted...](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html) |
| 🔥 ACTIVELY EXPLOITED | [HaloPSA urges self-hosted users to go offline amid zero-day attacks](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/) |

### [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)
**Source:** The Hacker News · **Published:** December 29, 2026 at 12:46 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)**
> 🛡️ **CVE:** [CVE-2026-157642 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-157642) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-157642)
> A flaw in the Linux kernel can let traffic from the public IPv6 internet reach an SSH service that the server's own firewall blocks, researchers at Ikotas Labs, a security research firm, demonstrated yesterday. The flaw, called BunkerBuster and tracked as [CVE-2026-157642](https://www.cve.org/CVERecord?id=CVE-2026-157642), needs its own fix, separate from an earlier IPv6 firewall bypass patched t...

### [Red Hat takes Ansible Galaxy offline following security breach](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)
**Source:** BleepingComputer · **Published:** December 29, 2026 at 12:28 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)**
> Red Hat has taken its Ansible Galaxy community hub offline while it investigates a security breach that cybersecurity firm Lava reported over the weekend. [...]

### [CISA confirms SonicWall auth bypass now exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/)
**Source:** BleepingComputer · **Published:** December 29, 2026 at 09:16 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/)**
> The US Cybersecurity and Infrastructure Security Agency (CISA) has confirmed that a recently patched SonicWall authentication bypass flaw is now being exploited in attacks and ordered federal agencies to secure their systems by Thursday. [...]

### [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)
**Source:** The Hacker News · **Published:** December 29, 2026 at 07:50 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)**
> 🛡️ **CVE:** [CVE-2026-81735 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-81735) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-81735)
> A maximum-severity security flaw impacting ByteDance UI-TARS, an open-source artificial intelligence (AI) agent, has come under active exploitation in the wild. The vulnerability, tracked as [CVE-2026-81735](https://www.cve.org/CVERecord?id=CVE-2026-81735) (CVSS score: 10.0), is a case of missing authentication for a critical function that could allow arbitrary command execution as the user runn...

### 🔥 **[ACTIVELY EXPLOITED / ZERO-DAY]** [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)
**Source:** The Hacker News · **Published:** December 29, 2026 at 04:18 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)**
> Halo has disclosed that it's seeing limited exploitation associated with a newly disclosed critical security flaw in the HaloPSA Professional Services Automation (PSA) platform. "Exploitation of the zero-day vulnerability published yesterday has now been observed in some unpatched self-hosted instances," the company said in an update. "Hosted in...

---

## ⚠️ Bad Updates & Known Issues

Reports of problematic updates, broken KBs, OS regressions, and patches causing issues.

*No problematic update reports detected today.*

---

## 📅 Upcoming Changes & Deprecations (14-Day Horizon)

Upcoming security changes, feature retirements, and deadlines on the horizon.

- 📆 **[Copilot Studio: Share workflows with co-owners for collaborative editing in GCC High](https://www.microsoft.com/microsoft-365/roadmap?id=583881)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583881)
  Makers can share a workflow with other users as co-owners so they can view, edit, and manage it. Share from the workflows page or the designer. Review the connections the workflow uses and their permissions before sharing. See who the workflow is shared with when reopening Sha...

- 📆 **[Copilot Studio: Share workflows with co-owners for collaborative editing in GCC](https://www.microsoft.com/microsoft-365/roadmap?id=583880)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583880)
  Makers can share a workflow with other users as co-owners so they can view, edit, and manage it. Share from the workflows page or the designer. Review the connections the workflow uses and their permissions before sharing. See who the workflow is shared with when reopening Sha...

- 📆 **[Copilot Studio: Service principal owner for workflows in GCC High](https://www.microsoft.com/microsoft-365/roadmap?id=583879)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583879)
  Workflows can now be owned by a service principal (a Microsoft Entra app registration) instead of a named user account. GA date: February CY2027

- 📆 **[Copilot Studio: Service principal owner for workflows in GCC](https://www.microsoft.com/microsoft-365/roadmap?id=583878)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583878)
  In GCC, workflows can now be owned by a service principal, a Microsoft Entra app registration, instead of a named user account. GA date: January CY2027

- 📆 **[Viva Glint: View and export deleted users](https://www.microsoft.com/microsoft-365/roadmap?id=583497)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583497)
  Glint service admins can view and export a list of eligible deleted users, including deletion details, to support user management, auditing, and reconciliation. The view is read-only and does not restore users. GA date: February CY2027

- 📆 **[Outlook: Select a range of cells in a table column in received email on Outlook on the web and new Outlook for Windows](https://www.microsoft.com/microsoft-365/roadmap?id=583235)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583235)
  When you receive a table in an email on Outlook Web or New Outlook for Windows, your ability to select content will be much improved. Soon, you will be able to use your mouse to select content in a column, not just content across a row or the whole table. GA date: January CY2027

- 📆 **[Dynamics 365 Contact Center: Personalized overflow and transfer experiences for DID overflows](https://www.microsoft.com/microsoft-365/roadmap?id=580878)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=580878)
  Enhance DID overflow with more flexible, context-aware actions when a dialed-in user is unable to accept a call. Using Conversation Orchestration playbooks, organizations can tailor the overflow experience based on the dialed user and give callers multiple paths to continue th...

- 📆 **[Dynamics 365 Project Operations: Enable Scheduled Vendor Invoices Auto-Matching and Confirmation](https://www.microsoft.com/microsoft-365/roadmap?id=582577)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582577)
  This feature supports reliable subcontract vendor invoice processing in environments that use asynchronous dual-write. When the feature is enabled, vendor invoice line matching and vendor invoice confirmation are performed through scheduled processing instead of being triggere...

- 📆 **[Outlook: Quick Actions for Calendar Events](https://www.microsoft.com/microsoft-365/roadmap?id=582580)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582580)
  Enable users to quickly edit, duplicate, RSVP to, and manage events directly from the calendar grid without opening event details. Simply long-press an event when viewing your calendar, and select the action from the context menu. GA date: January CY2027

- 📆 **[Power Automate: Build and maintain desktop flows with AI coding assistants using the Power Automate for desktop MCP server](https://www.microsoft.com/microsoft-365/roadmap?id=582581)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582581)
  We're introducing the Power Automate for desktop MCP server in public preview, enabling makers to create, troubleshoot, and maintain desktop flows using their preferred AI coding assistants, including GitHub Copilot CLI , Claude Code , Codex , Cursor , and OpenCode . By connec...

- 📆 **[Power Automate: Replay desktop flow runs in the designer](https://www.microsoft.com/microsoft-365/roadmap?id=582582)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582582)
  We're introducing a new debugging experience in Power Automate for desktop that enables makers to open previously executed desktop flow runs directly from the Power Automate portal and replay them in the designer. Instead of investigating execution logs separately, makers can ...

- 📆 **[Power Automate: Access desktop flow execution logs from external logging systems](https://www.microsoft.com/microsoft-365/roadmap?id=582583)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582583)
  We're introducing a new capability that allows organizations to access desktop flow execution logs stored in their own external logging systems directly from Power Automate. Organizations can configure an external logging URL at the environment level. When users investigate a ...

- 📆 **[Dynamics 365 Contact Center: Enhanced conversation supervision](https://www.microsoft.com/microsoft-365/roadmap?id=582958)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582958)
  Conversation supervision and actions are now built into the new supervisor application. Supervisors can see what is happening in any ongoing conversation and take action without switching to another app. Key capabilities include: • Conversation details: Open any ongoing or clo...

---

## ✅ Official Updates & Security Advisories

Feature announcements, security blogs, and official releases.

- **[CISA Warns of Active Attacks Exploiting SonicWall, Movable Type, and Rocket Software Flaws](https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html)** — *The Hacker News* · [Read Article →](https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html)
  The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Monday added three security flaws impacting Six Apart Movable Type, SonicWall Secure Mobile Access 1000 (SMA 1000) series appliances, and Rocket Software Rocket Terminal Emulator to its Known Exploited Vulnera...

---

## 🐛 IT SecOps Community Buzz

What IT SecOps teams and sysadmins are discussing today.

- **[Google confirms hackers stole Gemini 4 AI model code in breach](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/)** — *BleepingComputer* · [View Thread →](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/)
  > Google has disclosed a cybersecurity incident where a threat actor breached a cloud testing environment and stole code from two of its Gemini artificial intelligence models. [...]

- **[Microsoft Defender fails to block malicious sites on iPhones](https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/)** — *BleepingComputer* · [View Thread →](https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/)
  > Microsoft says iPhone users who updated to iOS 27 can still open malicious websites that IT teams have blocked using Microsoft Defender for Endpoint Web Protection. [...]

- **[What Happens When Security Teams Give AI a Goal Instead of a Task](https://thehackernews.com/2026/12/what-happens-when-security-teams-give.html)** — *The Hacker News* · [View Thread →](https://thehackernews.com/2026/12/what-happens-when-security-teams-give.html)
  > At 2 a.m., an attacker points AI at a target and lets the campaign run itself. It finds an exposed VPN gateway, tries an exploit, fails, automatically rewrites it, and tries again. Twenty minutes later it's inside, an...

- **[Japan suspends some online services after My Number Portal breach](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/)** — *BleepingComputer* · [View Thread →](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/)
  > Japan's Digital Agency has disclosed a cybersecurity incident involving unauthorized access to government application systems that has potentially exposed the data of 300,000 people. [...]

---

*Generated automatically at December 29, 2026 at 06:29 PM UTC · [View all IT SecOps news →](/blog/)*
