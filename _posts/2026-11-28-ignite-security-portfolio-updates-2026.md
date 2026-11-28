---
title: "Ignite Security Portfolio Updates 2026"
description: "Every Microsoft security announcement from Ignite 2026 that matters: Windows Server in Intune, Defender ClickFix protection, Windows Server 2028 hardening, Microsoft Perception and AI agent controls, with release status for each."
tags: [Ignite-2026, Intune, Defender-for-Endpoint, Windows-Server, Perception, Entra, Purview]
series: ignite
part: 1
---
![Series](https://img.shields.io/badge/Series-Ignite%20Security%20Updates-0078D4?style=flat-square&logo=microsoft)
![Event](https://img.shields.io/badge/Ignite-2026-0078D4?style=flat-square)
[![LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/saibhargavamamidala/)

Ignite 2026 (17–20 November, San Francisco) was a security-heavy year. If you only have five minutes, here's the short version: **Windows Server is finally moving into Intune**, **Defender Antivirus gets real protection against ClickFix copy-paste attacks**, **Windows Server 2028 ships hardened out of the box**, and Microsoft is betting big on **AI agents defending against AI-powered attacks** with Microsoft Perception now generally available.

Below is everything that matters for endpoint, identity and SecOps teams, with the release status for each item so you know what you can turn on today and what to put on the roadmap.

## 1. Windows Server management in Intune

This is the one many of us have waited years for. Servers have lived in Group Policy, Configuration Manager or Azure Arc while PCs moved to the cloud. Now Intune becomes a single console for both.

**What you get**

- Entra-join your servers and manage them with the same MDM stack you use for Windows clients: configuration, compliance, app deployment and Conditional Access.
- Enrolled servers appear under the Windows platform in **All devices**, right next to your managed PCs.
- **Windows Autopatch** handles updates for eligible servers and clients from one place.
- Target scenarios: **edge and branch servers** and **persistent virtual desktop sessions**.
- Azure Arc isn't going anywhere; Microsoft positions it as complementary for infrastructure governance and operations.

**Status:** Insider preview, tied to **Windows Server 2028** (Windows Server Insider builds). Autopatch for Windows Server is expected in public preview "later next spring". Test in non-production only, and note that not every Intune capability for PCs works on servers yet.

**My take:** Start inventorying your branch and edge servers now. Those are the easiest wins, and they're usually the boxes that drift furthest from policy.

## 2. Defender Antivirus and endpoint protection

**ClickFix protection.** ClickFix is the "paste this command into Run to fix your browser" trick, and it's everywhere: Microsoft says it made up 12.8% of all intrusions Defender observed this year, with volume up roughly 23x between December 2025 and May 2026. Defender now detects malicious commands copied from web content before they reach Windows execution surfaces. Rollout to Defender Antivirus devices is targeted for completion by the end of the year.

> **Action item:** This protection depends on Defender Antivirus being active. If a third-party antivirus has pushed Defender into **passive mode**, those devices won't get it. Go find them.

**Vulnerability shielding (preview, on by default).** Applies targeted, temporary protections to vulnerable assets until a patch lands. Great safety net, but it isn't a reason to slow down patching.

**Local AI agent discovery (GA).** Defender can now find local AI agents running on endpoints, such as coding assistants and CLI agents. Requires Defender for Endpoint Plan 2 with Defender Antivirus in active mode and real-time protection on.

**Also new:** better endpoint health visibility in the Defender portal, more control over preview features and settings policies, malicious QR code protection in Teams chats (public preview), new detections for device-code phishing against developer accounts, and a zero-day and emerging threats experience in threat intelligence (public preview).

## 3. Windows Server 2028: hardened by default

Microsoft announced the next Windows Server with a "secure from first boot" posture. Highlights:

- **Hardened Server Core by default**, with a new security baseline you can selectively relax.
- **Identity:** Kerberos preferred over NTLM, LSASS protection, enforced strong passwords and lockout.
- **Network:** SMB signing and encryption on, firewall on in every profile, legacy name resolution and unauthenticated RPC off.
- **Crypto:** modern TLS cipher suites only, plus hybrid **post-quantum ML-KEM** key exchange.
- **Admin access:** admin-approved elevation; installers can't elevate on their own.
- **Remote access and logging:** RDP requires NLA and TLS, WinRM rejects Basic/Digest/unencrypted traffic, PowerShell script block logging and command-line auditing on.
- **VMs:** Trusted Launch and Confidential VM support.

Still to come: full NTLM blocking, hardware-backed platform protection, and print/RPC hardening. **Status:** available through the Windows Server Insider Program or the Technology Adoption Program (TAP); no GA date yet.

## 4. Windows 11 security

- **Windows endpoint security platform — GA.** Lets security vendors (including third-party AV/EDR) do their job with less reliance on kernel drivers. Fewer kernel drivers means fewer "one bad update takes down the fleet" moments.
- **Windows baseline protection — preview.** Bundles Secure Boot, virtualization-based security and memory integrity into one versioned security state you can verify through hardware-backed attestation.
- **Administrator protection.** Users run as standard by default and elevate only when needed.
- **Passwordless upgrades.** Faster, more consistent Windows Hello sign-in, visibility into whether users sign in with biometrics or PIN, web sign-in on more devices, and easier security key sign-in and management.
- **Post-quantum TLS** added to the Windows TLS stack, as part of a broader crypto-agility effort.

## 5. Microsoft Perception and the agentic SOC

Project Perception (announced in July) is now **Microsoft Perception, generally available**. The idea is "agents to fight agents": teams of AI agents split into red (find weaknesses), blue (detect and investigate) and green (fix) roles, coordinated by playbooks.

- **GA agents:** Alert Triage, Attack Investigation, Detection Authoring, Threat Intelligence, Recon, Posture Prioritization.
- **Preview:** Risk Reduction Agent, Web App Pen Test Agent (pushes fixes through to GitHub), MCP/API integrations with SIEM, SOAR and ITSM tools, plus AWS, Okta and Salesforce signals.
- Cost dashboards and a cost estimator to track AI security spend.

**Integrated SOC (ISOC) in Defender** reaches GA for core capabilities, combining SIEM, UEBA, threat intelligence and attack disruption. Since 17 November, existing Sentinel customers with Microsoft 365 E5, E7 or Defender Suite can opt in. Sentinel ingest-time normalization arrives in public preview in December.

## 6. Securing AI agents: Intune, Entra and Purview

**Intune**

- **Software compliance policy (public preview):** flags devices running unsanctioned agents as noncompliant so Conditional Access can block them.
- **App protection for AI apps:** Microsoft Copilot, GitHub Copilot, Claude and ChatGPT now support Intune app protection policies.
- **Microsoft Execution Containers policies (rolling out):** file and network guardrails for approved agents.
- **Vulnerability Remediation Agent (limited public preview):** combines Defender vulnerability data with Intune context to run automated patching playbooks.
- **CIS benchmark auditing (public preview):** extends existing DISA STIG auditing in Advanced Analytics, without changing device settings.

**Entra**

- **Passkeys are now the default** for new Entra accounts.
- **Local agent discovery (GA):** with Defender and Global Secure Access, 60+ local agent types can be discovered.
- **Conditional Access for local agents (preview):** tells the difference between a person and an agent acting on their behalf.
- **Dynamic, time-bound permissions for agents** and **risk-adaptive Conditional Access** (limited preview).
- **Inactive agent identity cleanup (preview):** check the Learn docs for exact timing before enabling.

**Purview (previews from January 2027)**

- Copilot grounding protection based on sensitive information types, so you don't have to label every file first.
- DLP for Copilot prompts and Windows local agents.
- Enhanced data classification (GA in January 2027).

## Release status at a glance

| Announcement | Status |
| --- | --- |
| Windows Server management in Intune | Insider preview (Windows Server 2028) |
| Autopatch for Windows Server | Public preview expected spring 2027 |
| Defender ClickFix protection | Rolling out, completion targeted end of 2026 |
| Vulnerability shielding | Preview (on by default) |
| Local AI agent discovery (Defender/Entra) | GA |
| Windows endpoint security platform | GA on Windows 11 |
| Windows baseline protection | Preview |
| Windows Server 2028 | Insider / TAP, no GA date |
| Microsoft Perception | GA |
| ISOC in Defender (core) | GA |
| Intune software compliance policy for agents | Public preview |
| CIS benchmark auditing in Intune | Public preview |
| Passkeys default for new Entra accounts | Available |
| Purview Copilot grounding protection and DLP for prompts | Preview, January 2027 |

## What I'd do this week

1. **Find devices with Defender in passive mode.** They'll miss ClickFix protection and local agent discovery.
2. **Spin up a Windows Server 2028 Insider VM** and enroll it in a test Intune tenant.
3. **Run agent discovery** and see which AI agents are already running in your estate. You'll probably be surprised.
4. **Turn on CIS benchmark auditing** to get a no-risk read on configuration drift.
5. **Plan your passkey rollout** for existing accounts, since new ones now default to it.

---

*Sources: Microsoft Security blog, Windows Experience blog, Microsoft Intune blog, Microsoft Sentinel blog (Tech Community), BleepingComputer, SecurityWeek, Petri. Release statuses reflect announcements as of 28 November 2026 and may change.*
