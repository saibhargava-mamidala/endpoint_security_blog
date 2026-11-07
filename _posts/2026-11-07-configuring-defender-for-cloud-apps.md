---
title: "Configuring Defender for Cloud Apps: From Shadow IT Discovery to Session Control"
tags: [Defender-for-Cloud-Apps, CASB, Shadow-IT, SaaS-Security, Conditional-Access, Infrastructure]
series: defender
part: 4
image: /assets/img/social-part4.png
---
![Series](https://img.shields.io/badge/Series-Microsoft%20Defender%20XDR-0078D4?style=flat-square&logo=microsoft)
![Part](https://img.shields.io/badge/Part-4%20of%205-0078D4?style=flat-square)
[![LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/saibhargavamamidala/)

So far in this series we covered endpoints ([Part 1](/endpoint_security_blog/migrating-to-defender-for-endpoint/)), identity ([Part 2](/endpoint_security_blog/deploying-defender-for-identity/)), and email ([Part 3](/endpoint_security_blog/hardening-defender-for-office-365/)). The fourth area is the one many organisations only notice once something goes wrong: the SaaS apps people use every day, approved or not.

Microsoft Defender for Cloud Apps (MDCA) is Microsoft's cloud access security broker (CASB). It shows you which cloud apps are in use, watches the ones you connect, and can control sessions in real time. This post is a practical rollout order, plus a few 2026 changes that affect your plans.

> **The golden rule of MDCA:** visibility first, control second. Discover and observe in monitor mode before you block anything.

---

## 🌟 Why MDCA deserves a place in your stack

- 🔍 **Shadow IT discovery:** see the cloud apps your users really use, with a risk view for each
- 🔗 **App connectors:** read activity and settings from connected SaaS apps through their APIs, with no latency for users
- 🛂 **Session control:** apply Conditional Access policies, such as blocking downloads on unmanaged devices, to sanctioned apps
- 🧩 **App governance:** spot OAuth apps with powerful or unused permissions
- 🔗 **XDR signals:** unusual downloads, impossible travel, and risky sign-ins join your endpoint, identity, and email alerts in Defender XDR

---

## 📝 What is changing in 2026 and 2027

Check these before you design anything, because one of them is a deadline:

- **File policies retire on 6 January 2027.** File-based data protection is moving to Microsoft Purview. Review your existing file policies now and recreate them as Purview DLP or auto-labeling policies before the date.
- **Unified RBAC is on by default for new customers** (from August 2026), so permissions follow the same model as the rest of Defender XDR.
- **SaaS accounts and Identity inventory:** from 15 October 2026, this integration is enabled automatically for eligible tenants that don't use the User group admin or App/instance admin roles.
- **Portal:** everything is managed in the Microsoft Defender portal, under **Cloud apps**.

Microsoft updates its [What's new page](https://learn.microsoft.com/defender-cloud-apps/release-notes) often, so check it before you plan.

---

## 🧭 Three ways MDCA sees and controls your apps

| Method | What it gives you | Effort |
|---|---|---|
| Cloud Discovery | Which apps are used, by whom, and how risky they are | Low |
| App connectors (API) | Deep visibility into activity, files, and settings in connected apps | Medium |
| Conditional Access App Control | Real-time session control through a reverse proxy | Higher |

---

## 🗺️ Rollout at a glance

| Phase | What happens |
|---|---|
| 1. Discover | Turn on Cloud Discovery and review the app list with a pilot group |
| 2. Connect | Connect Microsoft 365 and your priority apps through API connectors, and feed in your proxy logs |
| 3. Govern | Sanction, monitor, or unsanction apps, and review OAuth apps |
| 4. Control | Add session controls with Conditional Access App Control, in monitor mode first |
| 5. Operate | Tune alerts, review policies, and connect to your SIEM |

---

## 📋 Step 1: Licences, access, and roles

- Confirm licensing for Defender for Cloud Apps. Conditional Access App Control also relies on Microsoft Entra Conditional Access, so check that licence too.
- Open the Defender portal and go to **Cloud apps**. If you can't reach it, check your firewall allow list against Microsoft's network requirements.
- Plan admin access with unified RBAC and give people only the permissions they need.

---

## 🔍 Step 2: Turn on Cloud Discovery

You have two data sources, and they work well together:

- **Defender for Endpoint integration:** if your devices are onboarded as in Part 1, enabling the integration is a toggle. It reveals apps used from managed Windows 10 and 11 devices, on and off your network.
- **Log collector or secure web gateway:** deploy the log collector on firewalls and proxies, or use a supported gateway integration, to see traffic from every device on your network.

---

## 🌐 Step 3: Integrate with your proxy or secure web gateway

If your users browse through a proxy, you can use it both as a **data source** for Cloud Discovery and as the **enforcement point** for apps you unsanction. This covers every device that goes through the proxy, not just Windows devices onboarded to Defender for Endpoint.

Microsoft provides built-in integrations for Zscaler, iboss, Corrata, Menlo Security, and Open Systems. Using Zscaler as the example:

1. **Check the prerequisites:** a Defender for Cloud Apps licence (or Microsoft Entra ID P1), a Zscaler licence that supports the integration, and an active Zscaler **NSS** (Nanolog Streaming Service) subscription.
2. **Configure the integration in the Zscaler portal,** following Zscaler's own documentation, and add the NSS feed.
3. **Add the NSS feed as a data source in Defender for Cloud Apps:** in the Defender portal, go to **Settings → Cloud apps → Cloud discovery → Automatic log upload → Add data source**. Microsoft's guide says to name it exactly `NSS`, choose **Zscaler QRadar LEEF** as the source, and **Syslog - UDP** as the receiver type. Then download the sample log and confirm your Zscaler logs match it.
4. **Unsanction in MDCA, enforce at the proxy:** Zscaler checks the apps you mark as **unsanctioned** in Defender for Cloud Apps about every two hours and blocks them using the blocking settings you configure in the Zscaler portal.

What you gain:
- **No log collector to deploy:** with the NSS feed, discovery data flows straight from the proxy
- **Coverage for every proxied device,** including devices where you can't install the Defender for Endpoint sensor
- **One decision, enforced everywhere:** unsanctioning an app in MDCA drives the block at the proxy, so you don't maintain a separate blocklist

> **⚠️ Plan for the delay:** the two-hour check means a newly unsanctioned app isn't blocked instantly. Also confirm the blocking settings on the proxy side before you unsanction anything at scale, and pilot with a small set of apps first. The exact blocking behaviour is configured in Zscaler, so follow its documentation.

📚 Reference: [Integrate Defender for Cloud Apps with Zscaler](https://learn.microsoft.com/defender-cloud-apps/zscaler-integration). If you use a different gateway, use its page in the same section of Microsoft Learn.

---

## 👥 Step 4: Start with a pilot group

Scope the deployment to specific user groups first. That keeps the first alerts and policies small and easy to review. Add more groups as the picture becomes clear.

---

## 🏷️ Step 5: Review and govern discovered apps

- Sort discovered apps by risk and usage, and review the unusual ones with their owners
- **Sanction** the apps the business approves, and **unsanction** the ones it doesn't
- With the Defender for Endpoint integration, unsanctioned apps can be blocked on your managed devices
- Expect noise at first. A preview setting lets you switch off informational alerts for blocked app access while keeping the blocking in place

---

## 🔗 Step 6: Connect your apps with API connectors

Connect Microsoft 365 first, then the SaaS apps that hold your most sensitive data. Connectors read activity and configuration out-of-band, so users notice nothing.

- Use accounts with only the permissions the connector needs. Some connectors, such as Workday, have moved to a read-only ("View") permission model
- Allow time for the initial scan after connecting
- Check that the load doesn't exceed the app's API call limits

---

## 🛂 Step 7: Conditional Access App Control

This is the most powerful and the most visible control, so go slowly:

1. In Microsoft Entra ID, create a Conditional Access policy that uses **Conditional Access app control** for the apps you want to monitor. One policy can cover several apps.
2. In Defender for Cloud Apps, create session policies, one for each control you want, such as monitoring a session or blocking downloads.
3. Start in **monitor** mode for a pilot group, review what it records, and only then switch to blocking.

> **⚠️ Avoid double proxying:** running Conditional Access App Control alongside another CASB can send traffic through two proxies, causing latency and errors. Migrate apps and policies across gradually.

---

## 🧩 Step 8: Govern OAuth apps

Attackers increasingly abuse OAuth apps, which can keep access after a password changes. Use app governance to find apps with highly privileged permissions, unused apps, and unfamiliar publishers, and review them on a schedule.

---

## 📦 Step 9: Move your file policies to Purview

If you use file policies today, treat the 6 January 2027 retirement as a small project with an owner and a date. Inventory what you have, recreate it in Microsoft Purview as DLP or auto-labeling policies, and test before the old policies go away. Microsoft's migration guide lists the parity gaps.

---

## ✅ Step 10: Integrate and operate

- Send alerts to Defender XDR and, if you use it, Microsoft Sentinel, so cloud app signals join the same incidents as Parts 1 to 3
- Use advanced hunting on cloud app events for deeper investigations
- Review policies and the discovered app list regularly, because new apps keep appearing

> **🛠️ Pro tip: if a session policy breaks an app,** switch that policy back to monitor mode, check that the app is onboarded correctly and the right users are in scope, then retest with your pilot group before blocking again.

> **💡 From my projects:** pair the proxy integration with the Defender for Endpoint integration. The proxy covers everything that goes through the gateway, and Defender for Endpoint covers managed Windows devices that are off the network, so unsanctioned apps are blocked whether the device is in the office or at home.

---

## 🚨 Common pitfalls

- ❌ **Blocking before observing,** instead of monitoring first
- ❌ **Skipping the pilot group,** so the first alerts overwhelm the team
- ❌ **Treating Cloud Discovery as a one-off report,** when new apps keep appearing
- ❌ **Running two CASBs in parallel** on the same apps
- ❌ **Ignoring OAuth apps,** where attackers keep persistent access
- ❌ **Missing the file policy retirement** on 6 January 2027
- ❌ **Giving everyone broad admin rights** instead of least-privilege roles
- ❌ **Expecting instant blocks from the proxy,** when unsanctioned apps are picked up on a schedule
- ❌ **Using the proxy feed without checking the log format,** so discovery data never matches

> **📌 Lesson learned:** don't unsanction a batch of apps on day one just because the proxy can enforce it. Review the discovered apps with their owners first, then unsanction in small groups, so the business doesn't discover the block through a help desk ticket.

---

## ⏭️ Next in this series

- Part 1: Migrating to Defender for Endpoint
- Part 2: Deploying Microsoft Defender for Identity
- Part 3: Hardening Microsoft Defender for Office 365
- Part 4: Configuring Defender for Cloud Apps (this post)
- Part 5: Operationalizing Microsoft Defender Vulnerability Management

*Disclaimer: this is an independent technical blog and is not affiliated with or endorsed by Microsoft. Features, licensing, and dates change often, so check Microsoft Learn for the current details.*
