---
layout: post
title: "IT SecOps News — December 23, 2026"
date: 2026-12-23 17:43:39 +00:00
categories: [intune-daily]
tags: [secops, security-news, cve, patch-tuesday, active-exploits, intune, endpoint-management]
author: Arnold
---

# 📡 IT SecOps News — December 23, 2026

> Daily IT SecOps, vulnerability, patch, and security news briefing.
> Sources monitored: 17 feeds across Microsoft, CISA, security news, and IT communities

---

## 🚨 High Alerts & Active Exploits

Critical vulnerabilities, zero-days, active exploits in the wild, and emergency advisories requiring immediate IT SecOps attention.

| Priority | Title | Source | Advisory / Link |
|----------|-------|--------|-----------------|
| 🔴 HIGH | [New WA Sync Malware Steals WhatsApp Web Sessions, Browser Cookies, and S...](https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html) |
| 🔴 HIGH | [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset A...](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html) |
| 🔴 HIGH | [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Sp...](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html) | The Hacker News | [Read News Article →](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html) |
| 🔥 ACTIVELY EXPLOITED | [ServiceNow warns of AI Platform zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/) | BleepingComputer | [Read News Article →](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/) |
| 🔴 HIGH | [Defending against a critical JSON.parse vulnerability in Node.js](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/) | Microsoft Security Blog | [Read News Article →](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/) |

### [New WA Sync Malware Steals WhatsApp Web Sessions, Browser Cookies, and Saved Passwords](https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html)
**Source:** The Hacker News · **Published:** December 23, 2026 at 04:50 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html)**
> Cybersecurity researchers have disclosed details of a large WhatsApp account-theft operation targeting small and medium businesses in the Asia-Pacific region, particularly in Southeast Asia. "Via a single corrupted agent, a single or small group of threat actors are taking over corporate WhatsApp accounts, sending fake invoices to customers and ...

### [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html)
**Source:** The Hacker News · **Published:** December 23, 2026 at 04:09 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html)**
> 🛡️ **CVE:** [CVE-2026-155101 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-155101) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-155101)
> A critical flaw in MongoDB Ops Manager lets an attacker without a login set the password of another local user account, including the Global Owner, the management console's most privileged account. MongoDB disclosed the flaw, tracked as [CVE-2026-155101](https://www.cve.org/CVERecord?id=CVE-2026-155101), yesterday and says it affects installations that let new users register themselves, a setting...

### [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html)
**Source:** The Hacker News · **Published:** December 23, 2026 at 03:29 PM UTC · 🔗 **[Direct Link to Article / Advisory](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html)**
> Cybersecurity researchers have disclosed details of a campaign in which a Russian-language operator used an artificial intelligence (AI)-powered penetration testing tool to compromise five gaming and software download websites and replace legitimate downloads with malware that grants the attacker remote access to infected computers. The five aff...

### 🔥 **[ACTIVELY EXPLOITED / ZERO-DAY]** [ServiceNow warns of AI Platform zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)
**Source:** BleepingComputer · **Published:** December 23, 2026 at 09:34 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)**
> ServiceNow warned customers to patch a critical-severity zero-day vulnerability in its AI Platform that threat actors have been exploiting in the wild. [...]

### [Defending against a critical JSON.parse vulnerability in Node.js](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/)
**Source:** Microsoft Security Blog · **Published:** December 23, 2026 at 02:43 AM UTC · 🔗 **[Direct Link to Article / Advisory](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/)**
> 🛡️ **CVE:** [CVE-2026-143945 (CVE.org)](https://www.cve.org/CVERecord?id=CVE-2026-143945) · [(NVD)](https://nvd.nist.gov/vuln/detail/CVE-2026-143945)
> [CVE-2026-143945](https://www.cve.org/CVERecord?id=CVE-2026-143945) lets unauthenticated attackers crash Node.js apps and, under specific conditions, run code. Learn how to find, patch, and protect affected apps. The post Defending against a critical JSON.parse vulnerability in Node.js appeared first on Microsoft Security Blog .

---

## ⚠️ Bad Updates & Known Issues

Reports of problematic updates, broken KBs, OS regressions, and patches causing issues.

*No problematic update reports detected today.*

---

## 📅 Upcoming Changes & Deprecations (14-Day Horizon)

Upcoming security changes, feature retirements, and deadlines on the horizon.

- 📆 **[SharePoint: AI-powered workflows](https://www.microsoft.com/microsoft-365/roadmap?id=583886)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583886)
  Users can create workflows using natural language and combine AI capabilities with existing workflow actions to automate business processes. AI steps can analyze and reason over SharePoint content, and workflows can run automatically based on triggers or schedules. For example...

- 📆 **[Microsoft Purview: Data Loss Prevention for Microsoft Cowork](https://www.microsoft.com/microsoft-365/roadmap?id=583635)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583635)
  Microsoft Purview Data Loss Prevention (DLP) is expanding to Microsoft Cowork, allowing data security admins to use a single policy across Microsoft 365 Copilot and Cowork. This integration helps protect sensitive AI interactions by: Preventing the use of labeled knowledge sou...

- 📆 **[Microsoft Edge: User education for clearing browsing data on exit with policy control](https://www.microsoft.com/microsoft-365/roadmap?id=583416)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583416)
  Microsoft Edge shows a warning when the browser closes, a notice in the password save and update bubble, and a banner on the Passwords settings page when an organization requires clear browsing data on exit. Administrators can turn these messages on or off with the new ClearBr...

- 📆 **[Microsoft Purview: Data Loss Prevention-Data Security for non-Microsoft connected apps](https://www.microsoft.com/microsoft-365/roadmap?id=575286)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=575286)
  Microsoft Purview Data Loss Prevention and Auto-labeling capabilities extend to non-Microsoft connected app ie Google Workspace, Box, Dropbox, Salesforce, ServiceNow, AWS, Cisco Webex. The conditions and applications supported for each of these applications vary. GA date: Marc...

- 📆 **[Microsoft Teams: My Teams chat files is now a special folder in OneDrive](https://www.microsoft.com/microsoft-365/roadmap?id=582563)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=582563)
  Files shared by users in Teams chats are stored in the Microsoft Teams chat files folder under My Files in OneDrive. This is now a special folder in OneDrive, which means users can rename the folder as they want. GA date: February CY2027

- 📆 **[Planner: Undo and redo in unified plans](https://www.microsoft.com/microsoft-365/roadmap?id=583108)** — *Microsoft 365 Roadmap* · [Read Announcement →](https://www.microsoft.com/microsoft-365/roadmap?id=583108)
  You can now undo and redo changes in unified plans in Microsoft Planner. If you make an edit by mistake, such as changing a task's details, moving a task, or deleting something, you can quickly reverse it with undo. If you change your mind, use redo to apply the change again. ...

---

## ✅ Official Updates & Security Advisories

Feature announcements, security blogs, and official releases.

*No new official announcements detected today.*

---

## 🐛 IT SecOps Community Buzz

What IT SecOps teams and sysadmins are discussing today.

- **[InfraTrust warns of exploited network device flaws, AI-powered attacks](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-network-device-flaws-ai-powered-attacks/)** — *BleepingComputer* · [View Thread →](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-network-device-flaws-ai-powered-attacks/)
  > Eclypsium's December InfraTrust report warns of attacks targeting network appliances from Fortinet, F5, Cisco, and Palo Alto Networks, as threat actors increasingly use AI agents to exploit vulnerabilities. [...]

- **[Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html)** — *The Hacker News* · [View Thread →](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html)
  > A cluster of nine news sites in the U.A.E., Turkey, Argentina, Venezuela, Nigeria, and Georgia has been observed serving the Coruna and DarkSword exploit chains. This includes the website of Khaleej Times ("khaleejtim...

- **[Ivanti takes ITSM cloud platform offline after AI-powered cybersecurity incident](https://www.neowin.net/news/ivanti-takes-itsm-cloud-platform-offline-after-ai-powered-cybersecurity-incident/?utm_source=rss)** — *Neowin* · [View Thread →](https://www.neowin.net/news/ivanti-takes-itsm-cloud-platform-offline-after-ai-powered-cybersecurity-incident/?utm_source=rss)
  > Ivanti has pulled the plug on its cloud platform as an AI-powered cyberattack raises serious concerns over stolen credentials and exposed enterprise systems. Read more...

- **[Insurance giant Sompo warns of breach exposing 27.6 million records](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/)** — *BleepingComputer* · [View Thread →](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/)
  > Sompo Japan Insurance said a cybersecurity incident disclosed earlier this month may have exposed up to 27.57 million customer data records. [...]

- **[New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)** — *The Hacker News* · [View Thread →](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)
  > Cybersecurity researchers have disclosed details of a previously unreported adversary-in-the-middle (AitM) phishing kit called Demon Cookies that's used to steal access to Microsoft 365 accounts even with multi-factor...

---

*Generated automatically at December 23, 2026 at 05:42 PM UTC · [View all IT SecOps news →](/blog/)*
