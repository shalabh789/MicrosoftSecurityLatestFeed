# Microsoft security digest: 21-27 December 2026 (IST), 2026-W52

Window: **2026-12-21 00:00 to 2026-12-27 23:59:59 IST (UTC+05:30)**. CVEs: December 2026 (current calendar month), from the MSRC "December 2026 Security Updates" CVRF (`2026-Dec`, last revised 2026-12-28). Generated 2026-12-29T00:37:58+00:00.

## Leadership summary

- Four Critical December vulnerabilities are being exploited; patch affected systems first. Microsoft fixed some cloud-service flaws itself, requiring no customer action. (CVE-2026-142748, CVE-2026-139934, CVE-2026-145693, CVE-2026-105519, CVE-2026-128173)
- Storm-3429 abused Ivanti integration credentials to access Entra tenants and mailboxes. Ask teams to rotate affected secrets and remove any attacker-added application credentials. (t01, t04)
- Microsoft observed attackers using groups of AI agents with little supervision. Direct teams to reduce exposed services and excessive permissions, and to monitor unusual application activity. (t02, t07)
- A Critical Node.js flaw can be triggered without authentication. Prioritize upgrading internet-facing Node.js applications; third-party code needs separate tracking from Microsoft updates. (b07, x04)
- Defender for Cloud Apps file policies retire on 6 January 2027. Confirm that data-loss policies have moved to Purview and that monitoring reflects Defender's new DLP default. (ch13, b03)

## Key dates

Next 60 days (28 Dec 2026 to 25 Feb 2027).

- 2026-12-28: [Microsoft Entra Suite holiday how-to series, Part 3](https://techcommunity.microsoft.com/t5/microsoft-entra-blog/holiday-how-to-part-2-swap-your-vpn-for-zero-trust-access-with/ba-p/4583091)
- 2027-01-06: [Microsoft Defender for Cloud Apps file policies retire](https://learn.microsoft.com/en-us/defender-cloud-apps/release-notes#file-policies-retiring-january-6-2027)
- 2027-01-12: [Patch Tuesday](https://msrc.microsoft.com/update-guide/)
- 2027-02-09: [Patch Tuesday](https://msrc.microsoft.com/update-guide/)
- 2027-02-23: [Defender for SQL on Machines protection based on Microsoft Monitoring Agent retires](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#defender-for-sql-on-machines-protection-based-on-microsoft-monitoring-agent-mma-retirement)

## TL;DR

- **Research: Agent-driven attacks and stolen application credentials.** Microsoft Security Research examined hundreds of exposed servers where attackers ran groups of AI agents. These agents shared information and changed tactics with little human supervision. A separate investigation found that Storm-3429 used credentials stolen through Ivanti integrations to explore Entra tenants and search mailboxes. Microsoft also published defenses for a Critical Node.js vulnerability. These findings matter because automated attackers can reuse legitimate application access and force defenders to detect unusual identity, mail and network activity quickly.
- **Exploited December vulnerabilities and update verification.** MSRC lists four Critical December vulnerabilities as exploited, affecting .NET Framework, IIS, Azure API Management and Exchange Server. Microsoft corrected an issue on 23 December that had prevented December updates from reaching Hyper-V systems. Several IIS-related Windows updates also have known issues listed on their support pages. Community discussions report difficulty verifying IIS fixes and installing certain Windows updates. Administrators need to verify installation and restarts, and to rotate exposed credentials where patching alone does not remove access.
- **Governing and containing AI agents.** Microsoft published videos and posts on discovering, monitoring and restricting AI agents used inside organizations. Agent 365, Defender, Entra and Intune provide inventory, access policies and containment controls for local and cloud agents. Another post describes why containers alone may not keep Kubernetes agents within their intended boundaries. Organizations adopting agents therefore need a clear owner for each one and access limited to what its tasks require, with controls enforced outside the agent itself.
- **Identity access and credential-based defenses.** Microsoft described ways to replace broad VPN access with application-specific access through Entra Private Access and Conditional Access. Other Microsoft Mechanics posts covered revoking access after token theft and filtering sensitive prompts sent to AI platforms. In the community, an administrator reported inconsistent screens while moving users from SMS authentication to Authenticator. Identity remains a central control point, so organizations should plan user migrations early and regularly review which applications hold persistent credentials.
- **Data protection changes and upcoming retirements.** Microsoft changed Defender so that Purview data-loss matches are recorded as behaviors by default, and published guidance for hunting those signals. Two technical posts show how to automate Purview configuration with PowerShell. Defender for Cloud Apps file policies retire on 6 January 2027, and legacy monitoring-agent protection for Defender for SQL on Machines ends on 23 February 2027. Teams should confirm that data-protection alerts still reach analysts and schedule these migrations before the stated dates.

## Videos

| id | date (IST) | channel | title | views | summary | asset |
|---|---|---|---|---|---|---|
| v01 | 2026-12-21 22:10 | Microsoft Security Community | [Is it an exception or a policy?](https://www.youtube.com/watch?v=XwVoujkW3K4) | 235 | A short community clip; its only description links to a full interview with a speaker named Mark. | [thumbnail](assets/yt-is-it-an-exception-or-a-policy.jpg) |
| v02 | 2026-12-21 22:31 | Microsoft Security | [Observability for Every AI Agent: Agent 365 and Microsoft Perception](https://www.youtube.com/watch?v=ucwop3ZfcSc) | 4769 | Presents Agent 365 monitoring of agents, tools and MCP servers, alongside Microsoft Perception for security oversight. | [thumbnail](assets/yt-observability-for-every-ai-agent-agent-365-and-microsoft-percepti.jpg) |
| v03 | 2026-12-22 13:30 | Microsoft Developer | [Path to Production for AI: Extending to Foundry for Greater Control](https://www.youtube.com/watch?v=z57aWhqqjXY) | 2731 | Shows how a regulated bank could keep Copilot Studio as its front end while moving sensitive agent workloads to Foundry for network, residency and audit controls. | [thumbnail](assets/yt-path-to-production-for-ai-extending-to-foundry-for-greater-contro.jpg) |
| v04 | 2026-12-23 02:58 | Microsoft Security | [Member Stories: What MISA Membership Really Means](https://www.youtube.com/watch?v=SmARmhdFLKY) | 680 | Members of Microsoft Intelligent Security Association describe their experience with the security partner program. | [thumbnail](assets/yt-member-stories-what-misa-membership-really-means.jpg) |
| v05 | 2026-12-23 06:30 | Microsoft Security | [Find and Fix Code Vulnerabilities Faster with Codename MDASH](https://www.youtube.com/watch?v=DeIzhz23bRQ) | 2249 | Introduces Codename MDASH, which uses multiple AI agents to find and validate exploitable code vulnerabilities. | [thumbnail](assets/yt-find-and-fix-code-vulnerabilities-faster-with-codename-mdash.jpg) |
| v06 | 2026-12-23 22:30 | Microsoft Security | [Contain risky AI agents, not your people: Microsoft Security for AI](https://www.youtube.com/watch?v=M30OfCTktfM) | 1624 | Describes a four-part approach to securing AI agents: discovery, containment, protection and adaptation. | [thumbnail](assets/yt-contain-risky-ai-agents-not-your-people-microsoft-security-for-ai.jpg) |
| v07 | 2026-12-24 00:00 | Microsoft Security | [Microsoft Perception \| Detect Emerging Threats Playbook to Stay Ahead of AI-Powered Attacks](https://www.youtube.com/watch?v=Jv07jpqFsEU) | 2344 | Demonstrates a Perception playbook that turns a threat-intelligence article into detections. | [thumbnail](assets/yt-microsoft-perception-detect-emerging-threats-playbook-to-stay-ahe.jpg) |
| v08 | 2026-12-24 00:30 | Microsoft Azure | [Cyber recovery readiness with Azure Backup](https://www.youtube.com/watch?v=6Yg1_eZz5XE) | 2310 | Uses a ransomware scenario to show how Azure Backup supports preparation and recovery after a cyberattack. | [thumbnail](assets/yt-cyber-recovery-readiness-with-azure-backup.jpg) |
| v09 | 2026-12-24 00:30 | Microsoft Security | [What's new in Microsoft Entra: Secure access for people and AI agents](https://www.youtube.com/watch?v=EQYORTwrJbM) | 2890 | Demonstrates recent Entra changes for securing people and AI agents, including Conditional Access and privileged access. | [thumbnail](assets/yt-what-s-new-in-microsoft-entra-secure-access-for-people-and-ai-age.jpg) |

Top 5 videos by views:

**v02: Observability for Every AI Agent: Agent 365 and Microsoft Perception**

![v02](assets/yt-observability-for-every-ai-agent-agent-365-and-microsoft-percepti.jpg)

**v09: What's new in Microsoft Entra: Secure access for people and AI agents**

![v09](assets/yt-what-s-new-in-microsoft-entra-secure-access-for-people-and-ai-age.jpg)

**v03: Path to Production for AI: Extending to Foundry for Greater Control**

![v03](assets/yt-path-to-production-for-ai-extending-to-foundry-for-greater-contro.jpg)

**v07: Microsoft Perception \| Detect Emerging Threats Playbook to Stay Ahead of AI-Powered Attacks**

![v07](assets/yt-microsoft-perception-detect-emerging-threats-playbook-to-stay-ahe.jpg)

**v08: Cyber recovery readiness with Azure Backup**

![v08](assets/yt-cyber-recovery-readiness-with-azure-backup.jpg)

Short GIFs for the top 3 by views: skipped this week (recorded under Gaps).

## X

Official handles checked: @msftsecurity, @MsftSecIntel, @msftsecresponse, @Microsoft, @MSFTMechanics. @MicrosoftEntra does not exist on X (see Gaps). Only security-related posts are listed; threat-intelligence posts appear under Threat intelligence.
### x01: @MSFTMechanics, 2026-12-21 10:48 IST

- Link: https://x.com/MSFTMechanics/status/2134881087079829883
- Summary: Presents Perception agents that find, verify and patch vulnerabilities while keeping people in control.
- Engagement: 40 likes, 6 replies, 6 reposts, 1 quotes, 7639 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2134881087079829883.png) (public embed, post only)

### x02: @msftsecurity, 2026-12-21 22:30 IST

- Link: https://x.com/msftsecurity/status/2135057710634680612
- Summary: Announces that KuppingerCole Analysts rated Microsoft a Leader in four AI security posture management categories.
- Engagement: 15 likes, 2 replies, 2 reposts, 1 quotes, 5794 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftsecurity-2135057710634680612.png) (public embed, post only)

### x03: @msftsecurity, 2026-12-22 09:15 IST

- Link: https://x.com/msftsecurity/status/2135220033861169513
- Summary: Announces public preview of Perception playbooks for threat hunting and incident remediation in response to ARTEX campaigns.
- Engagement: 161 likes, 7 replies, 62 reposts, 1 quotes, 13631 views
- What replies say: A reply discussed the low cost of AI-driven attack campaigns.
- Asset: [png](assets/x-msftsecurity-2135220033861169513.png) (public embed, post only)

### x04: @MsftSecIntel, 2026-12-23 08:21 IST

- Link: https://x.com/MsftSecIntel/status/2135568840683646999
- Summary: Warns that critical Node.js flaw CVE-2026-143945 can crash applications or, in some conditions, allow remote code execution.
- Engagement: 499 likes, 20 replies, 121 reposts, 4 quotes, 105808 views
- What replies say: Replies emphasized service disruption, since one request can crash an internet-facing Node.js application even without code execution.
- Related: b07
- Asset: [png](assets/x-msftsecintel-2135568840683646999.png) (public embed, post only)

### x05: @MSFTMechanics, 2026-12-23 12:25 IST

- Link: https://x.com/MSFTMechanics/status/2135630234523181237
- Summary: Shows how Agent 365 and Intune can block unsanctioned local AI agents and isolate them in Execution Containers.
- Engagement: 19 likes, 1 replies, 5 reposts, 0 quotes, 3312 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2135630234523181237.png) (public embed, post only)

### x06: @MSFTMechanics, 2026-12-23 13:29 IST

- Link: https://x.com/MSFTMechanics/status/2135646340306571489
- Summary: Describes dynamic Entra Suite policies that revoke access when token-theft risk rises.
- Engagement: 47 likes, 1 replies, 15 reposts, 0 quotes, 7496 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2135646340306571489.png) (public embed, post only)

### x07: @MSFTMechanics, 2026-12-24 10:17 IST

- Link: https://x.com/MSFTMechanics/status/2135960410024968318
- Summary: Recommends Conditional Access policies that block unverified AI agents by default and allow verified agents with limited privileges.
- Engagement: 82 likes, 1 replies, 16 reposts, 1 quotes, 22270 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2135960410024968318.png) (public embed, post only)

### x08: @MSFTMechanics, 2026-12-25 10:17 IST

- Link: https://x.com/MSFTMechanics/status/2136322798259724633
- Summary: Describes Entra Suite protection that checks outbound prompts and blocks prompt-injection patterns before agents process them.
- Engagement: 45 likes, 2 replies, 8 reposts, 1 quotes, 7517 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2136322798259724633.png) (public embed, post only)

### x09: @MSFTMechanics, 2026-12-25 11:21 IST

- Link: https://x.com/MSFTMechanics/status/2136338904139678115
- Summary: Explains how Defender discovers local AI agents and Agent 365 inventories their risks, connections and usage.
- Engagement: 18 likes, 1 replies, 6 reposts, 0 quotes, 3302 views
- What replies say: Replies were not retrieved.
- Related: v02
- Asset: [png](assets/x-msftmechanics-2136338904139678115.png) (public embed, post only)

### x10: @MSFTMechanics, 2026-12-26 11:21 IST

- Link: https://x.com/MSFTMechanics/status/2136701292248526946
- Summary: Describes Entra Suite network DLP checking pasted content against Purview labels before it reaches AI platforms.
- Engagement: 55 likes, 1 replies, 14 reposts, 1 quotes, 12080 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2136701292248526946.png) (public embed, post only)

### x11: @MSFTMechanics, 2026-12-27 12:20 IST

- Link: https://x.com/MSFTMechanics/status/2137078528210251997
- Summary: Shows real-time application of Entra Conditional Access to each AI agent authorization request.
- Engagement: 74 likes, 3 replies, 12 reposts, 1 quotes, 10209 views
- What replies say: Replies were not retrieved.
- Asset: [png](assets/x-msftmechanics-2137078528210251997.png) (public embed, post only)

## CVEs this month

Source: MSRC CVRF `2026-Dec` (https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec), titled "December 2026 Security Updates", last revised 2026-12-28. Listed: 1344 CVEs assigned by Microsoft (118 Critical, 4 exploited, 3 publicly disclosed). The same document also carries 2,992 third-party CVEs, which are excluded (see Gaps). Sorted by CVSS, highest first. Severity is as MSRC publishes it.

| CVE | title | product | MSRC severity | CVSS | exploited | disclosed | link |
|---|---|---|---|---|---|---|---|
| CVE-2026-133300 | Azure Center for SAP Solutions Remote Code Execution Vulnerability | Azure Center for SAP Solutions | Critical | 10.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133300) |
| CVE-2026-136558 | Microsoft Azure Kubernetes Service Elevation of Privilege Vulnerability | Microsoft Azure Kubernetes Service | Important | 9.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136558) |
| CVE-2026-44816 | Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | Microsoft Identity Manager (MIM) | Important | 9.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-44816) |
| CVE-2026-45493 | Microsoft Identity manager (MIM) Remote Code Execution Vulnerability | Microsoft Identity Manager (MIM) | Important | 9.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-45493) |
| CVE-2026-96240 | Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | Microsoft Identity Manager (MIM) | Important | 9.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96240) |
| CVE-2026-118158 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) |
| CVE-2026-122851 | Windows DNS Elevation of Privilege Vulnerability | Windows DNS | Important | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122851) |
| CVE-2026-125148 | Microsoft Purview Elevation of Privilege Vulnerability | Microsoft Purview | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125148) |
| CVE-2026-125570 | Microsoft OpenSSH for Windows Remote Code Execution Vulnerability | OpenSSH for Windows | Important | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125570) |
| CVE-2026-128173 | Microsoft Exchange Online Remote Code Execution Vulnerability | Microsoft Exchange Online | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128173) |
| CVE-2026-130095 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130095) |
| CVE-2026-130098 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130098) |
| CVE-2026-130196 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130196) |
| CVE-2026-131664 | Microsoft Exchange Online Remote Code Execution Vulnerability | Microsoft Exchange Online | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131664) |
| CVE-2026-132566 | Windows Kerberos Remote Code Execution Vulnerability | Windows Kerberos | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132566) |
| CVE-2026-132575 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) |
| CVE-2026-135332 | Microsoft Defender Remote Code Execution Vulnerability | Microsoft Defender | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135332) |
| CVE-2026-135352 | Microsoft QUIC Remote Code Execution Vulnerability | Microsoft QUIC | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135352) |
| CVE-2026-135353 | Windows OLE Remote Code Execution Vulnerability | Windows OLE | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135353) |
| CVE-2026-136561 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136561) |
| CVE-2026-136562 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136562) |
| CVE-2026-139934 | Azure API Management Elevation of Privilege Vulnerability | Azure API Management | Critical | 9.8 | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) |
| CVE-2026-141666 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141666) |
| CVE-2026-142748 | .NET Framework Remote Code Execution Vulnerability | .NET Framework | Critical | 9.8 | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) |
| CVE-2026-145700 | Microsoft Intune Remote Code Execution Vulnerability | Microsoft Intune | Critical | 9.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145700) |
| CVE-2026-109470 | Remote Desktop Client Remote Code Execution Vulnerability | Remote Desktop Client | Important | 9.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109470) |
| CVE-2026-118743 | Microsoft Copilot Elevation of Privilege Vulnerability | Microsoft Copilot | Critical | 9.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743) |
| CVE-2026-122186 | Microsoft Dataverse Elevation of Privilege Vulnerability | Microsoft Dataverse | Critical | 9.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122186) |
| CVE-2026-132573 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server | Important | 9.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132573) |
| CVE-2026-145693 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server | Critical | 9.3 | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) |
| CVE-2026-139933 | Microsoft Teams SDK Spoofing Vulnerability | Microsoft Teams SDK | Critical | 9.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139933) |
| CVE-2026-144371 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 9.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144371) |
| CVE-2026-118155 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) |
| CVE-2026-122205 | Microsoft Windows Codecs Library Remote Code Execution Vulnerability | Microsoft Windows Codecs Library | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122205) |
| CVE-2026-122208 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Windows Remote Desktop | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122208) |
| CVE-2026-122481 | Microsoft Trace Data Helper Remote Code Execution Vulnerability | Microsoft Trace Data Helper | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122481) |
| CVE-2026-122505 | Windows EAP-TTLS Remote Code Execution Vulnerability | Windows EAP-TTLS | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122505) |
| CVE-2026-122539 | Console Window Host Elevation of Privilege Vulnerability | Console Window Host | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122539) |
| CVE-2026-122597 | Internet Explorer Remote Code Execution Vulnerability | Internet Explorer | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122597) |
| CVE-2026-122599 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122599) |
| CVE-2026-122600 | Internet Explorer Remote Code Execution Vulnerability | Internet Explorer | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122600) |
| CVE-2026-122612 | Windows App Client for Windows Desktop Elevation of Privilege Vulnerability | Windows Remote Desktop Licensing Service | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122612) |
| CVE-2026-122613 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122613) |
| CVE-2026-122618 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122618) |
| CVE-2026-122630 | Windows Remote Assistance Remote Code Execution Vulnerability | Windows Remote Assistance | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122630) |
| CVE-2026-122709 | Windows Media Elevation of Privilege Vulnerability | Windows Media | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122709) |
| CVE-2026-122732 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122732) |
| CVE-2026-122744 | Windows AppX Deployment Service Security Feature Bypass Vulnerability | Windows AppX Deployment Service | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122744) |
| CVE-2026-122767 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122767) |
| CVE-2026-122789 | Visual Studio Code Remote Code Execution Vulnerability | Visual Studio Code | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122789) |
| CVE-2026-122899 | Microsoft Windows Search Component Remote Code Execution Vulnerability | Microsoft Windows Search Component | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122899) |
| CVE-2026-122907 | Windows Shell Remote Code Execution Vulnerability | Windows Shell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122907) |
| CVE-2026-122940 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122940) |
| CVE-2026-122945 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122945) |
| CVE-2026-124080 | Windows SNMP Service Remote Code Execution Vulnerability | Windows SNMP Service | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124080) |
| CVE-2026-124085 | Windows SNMP Service Remote Code Execution Vulnerability | Windows SNMP Service | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124085) |
| CVE-2026-124095 | Windows DNS Spoofing Vulnerability | Windows DNS | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124095) |
| CVE-2026-124101 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124101) |
| CVE-2026-124139 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124139) |
| CVE-2026-124157 | Windows BitLocker Remote Code Execution Vulnerability | Windows BitLocker | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124157) |
| CVE-2026-124189 | Web Account Manager Elevation of Privilege Vulnerability | Windows Web Account Manager | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124189) |
| CVE-2026-124208 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124208) |
| CVE-2026-124232 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124232) |
| CVE-2026-124234 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124234) |
| CVE-2026-124237 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124237) |
| CVE-2026-124240 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124240) |
| CVE-2026-124242 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124242) |
| CVE-2026-125145 | Microsoft Windows Media Foundation Remote Code Execution Vulnerability | Microsoft Windows Media Foundation | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125145) |
| CVE-2026-125156 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125156) |
| CVE-2026-125488 | Microsoft Windows Media Foundation Remote Code Execution Vulnerability | Microsoft Windows Media Foundation | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125488) |
| CVE-2026-125555 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125555) |
| CVE-2026-125558 | Windows PowerShell Remote Code Execution Vulnerability | Windows PowerShell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125558) |
| CVE-2026-125567 | Windows PowerShell Remote Code Execution Vulnerability | Windows PowerShell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125567) |
| CVE-2026-126515 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126515) |
| CVE-2026-126516 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126516) |
| CVE-2026-126528 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126528) |
| CVE-2026-127961 | Windows SMB Client Elevation of Privilege Vulnerability | Windows SMB Client | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127961) |
| CVE-2026-127984 | Windows Remote Desktop Services Elevation of Privilege Vulnerability | Windows Remote Desktop Services | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127984) |
| CVE-2026-128149 | Windows Storage Spaces Controller Remote Code Execution Vulnerability | Windows Storage Spaces Controller | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128149) |
| CVE-2026-128283 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128283) |
| CVE-2026-129193 | Console Window Host Elevation of Privilege Vulnerability | Console Window Host | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129193) |
| CVE-2026-129200 | Windows CNG Key Isolation Service Elevation of Privilege Vulnerability | Windows CNG Key Isolation Service | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129200) |
| CVE-2026-129203 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129203) |
| CVE-2026-129204 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129204) |
| CVE-2026-129205 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129205) |
| CVE-2026-129207 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129207) |
| CVE-2026-129209 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129209) |
| CVE-2026-129210 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129210) |
| CVE-2026-129212 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129212) |
| CVE-2026-129214 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129214) |
| CVE-2026-129216 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129216) |
| CVE-2026-130097 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130097) |
| CVE-2026-130101 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130101) |
| CVE-2026-130103 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130103) |
| CVE-2026-130105 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130105) |
| CVE-2026-130106 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130106) |
| CVE-2026-130107 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130107) |
| CVE-2026-130108 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130108) |
| CVE-2026-130109 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130109) |
| CVE-2026-130110 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130110) |
| CVE-2026-130113 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130113) |
| CVE-2026-130116 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130116) |
| CVE-2026-130117 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130117) |
| CVE-2026-130119 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130119) |
| CVE-2026-130120 | Microsoft Office Access Remote Code Execution Vulnerability | Microsoft Office Access | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130120) |
| CVE-2026-130122 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130122) |
| CVE-2026-130123 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130123) |
| CVE-2026-130124 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130124) |
| CVE-2026-130125 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130125) |
| CVE-2026-130127 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130127) |
| CVE-2026-130128 | Microsoft Office Access Remote Code Execution Vulnerability | Microsoft Office Access | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130128) |
| CVE-2026-130129 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130129) |
| CVE-2026-130130 | Microsoft Office Access Remote Code Execution Vulnerability | Microsoft Office Access | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130130) |
| CVE-2026-130133 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130133) |
| CVE-2026-130135 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130135) |
| CVE-2026-130137 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130137) |
| CVE-2026-130140 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130140) |
| CVE-2026-130142 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130142) |
| CVE-2026-130145 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130145) |
| CVE-2026-130181 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130181) |
| CVE-2026-130183 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130183) |
| CVE-2026-130189 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130189) |
| CVE-2026-130193 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130193) |
| CVE-2026-130195 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130195) |
| CVE-2026-130197 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130197) |
| CVE-2026-130198 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130198) |
| CVE-2026-130202 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130202) |
| CVE-2026-130204 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130204) |
| CVE-2026-130205 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130205) |
| CVE-2026-130207 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130207) |
| CVE-2026-130213 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130213) |
| CVE-2026-130215 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130215) |
| CVE-2026-130216 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130216) |
| CVE-2026-130219 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130219) |
| CVE-2026-130220 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130220) |
| CVE-2026-130222 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130222) |
| CVE-2026-130223 | Azure DevOps Server Elevation of Privilege Vulnerability | Azure DevOps Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130223) |
| CVE-2026-130225 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130225) |
| CVE-2026-130227 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130227) |
| CVE-2026-130228 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130228) |
| CVE-2026-130229 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130229) |
| CVE-2026-130232 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130232) |
| CVE-2026-130237 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130237) |
| CVE-2026-130238 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130238) |
| CVE-2026-130239 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130239) |
| CVE-2026-130240 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130240) |
| CVE-2026-130244 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130244) |
| CVE-2026-130245 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130245) |
| CVE-2026-130246 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130246) |
| CVE-2026-130248 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130248) |
| CVE-2026-130249 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130249) |
| CVE-2026-130251 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130251) |
| CVE-2026-130252 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130252) |
| CVE-2026-130255 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130255) |
| CVE-2026-130256 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130256) |
| CVE-2026-130257 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130257) |
| CVE-2026-130260 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130260) |
| CVE-2026-130261 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130261) |
| CVE-2026-130265 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130265) |
| CVE-2026-130266 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130266) |
| CVE-2026-130267 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130267) |
| CVE-2026-130268 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130268) |
| CVE-2026-130269 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130269) |
| CVE-2026-130270 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130270) |
| CVE-2026-130271 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130271) |
| CVE-2026-130272 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130272) |
| CVE-2026-130275 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130275) |
| CVE-2026-130277 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130277) |
| CVE-2026-130278 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130278) |
| CVE-2026-130279 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130279) |
| CVE-2026-130281 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130281) |
| CVE-2026-130284 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130284) |
| CVE-2026-130285 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130285) |
| CVE-2026-130286 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130286) |
| CVE-2026-130287 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130287) |
| CVE-2026-130288 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130288) |
| CVE-2026-130289 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130289) |
| CVE-2026-130293 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130293) |
| CVE-2026-130314 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130314) |
| CVE-2026-131661 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131661) |
| CVE-2026-131662 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131662) |
| CVE-2026-131676 | Windows App Client for Windows Desktop Elevation of Privilege Vulnerability | Windows Remote Desktop Services | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131676) |
| CVE-2026-133373 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133373) |
| CVE-2026-133375 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133375) |
| CVE-2026-133380 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133380) |
| CVE-2026-133384 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133384) |
| CVE-2026-133392 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133392) |
| CVE-2026-134071 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134071) |
| CVE-2026-134076 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134076) |
| CVE-2026-134077 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134077) |
| CVE-2026-134081 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134081) |
| CVE-2026-134096 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134096) |
| CVE-2026-134100 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134100) |
| CVE-2026-134102 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134102) |
| CVE-2026-134103 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134103) |
| CVE-2026-134115 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134115) |
| CVE-2026-134121 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134121) |
| CVE-2026-134143 | Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | Microsoft Dynamics 365 (on-premises) | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134143) |
| CVE-2026-134144 | Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | Microsoft Dynamics 365 (on-premises) | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134144) |
| CVE-2026-134160 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134160) |
| CVE-2026-135314 | Windows Storage Spaces Controller Remote Code Execution Vulnerability | Windows Storage Spaces Controller | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135314) |
| CVE-2026-135336 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135336) |
| CVE-2026-135338 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135338) |
| CVE-2026-135344 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135344) |
| CVE-2026-135354 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135354) |
| CVE-2026-136576 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136576) |
| CVE-2026-139915 | Microsoft Management Infrastructure Remote Code Execution Vulnerability | Microsoft Management Infrastructure | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139915) |
| CVE-2026-139925 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139925) |
| CVE-2026-139931 | Visual Studio Code Remote Code Execution Vulnerability | Visual Studio Code | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139931) |
| CVE-2026-141571 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141571) |
| CVE-2026-141581 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141581) |
| CVE-2026-141582 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141582) |
| CVE-2026-141586 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141586) |
| CVE-2026-141649 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141649) |
| CVE-2026-141650 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141650) |
| CVE-2026-141652 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141652) |
| CVE-2026-141653 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141653) |
| CVE-2026-141656 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141656) |
| CVE-2026-141657 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141657) |
| CVE-2026-141659 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141659) |
| CVE-2026-141660 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141660) |
| CVE-2026-141661 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141661) |
| CVE-2026-141662 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141662) |
| CVE-2026-141664 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141664) |
| CVE-2026-141665 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141665) |
| CVE-2026-141667 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141667) |
| CVE-2026-141668 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141668) |
| CVE-2026-141670 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141670) |
| CVE-2026-141671 | Windows Text Shaping Remote Code Execution Vulnerability | Windows Text Shaping | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141671) |
| CVE-2026-141672 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141672) |
| CVE-2026-141674 | Microsoft PowerShell Security Feature Bypass Vulnerability | Microsoft PowerShell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141674) |
| CVE-2026-142657 | Microsoft PowerShell Security Feature Bypass Vulnerability | Microsoft PowerShell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142657) |
| CVE-2026-142658 | PowerShell Remote Code Execution Vulnerability | Microsoft PowerShell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142658) |
| CVE-2026-142659 | PowerShell Elevation of Privilege Vulnerability | Microsoft PowerShell | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142659) |
| CVE-2026-142712 | Microsoft Failover Cluster Remote Code Execution Vulnerability | Windows Failover Cluster | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142712) |
| CVE-2026-142713 | Microsoft Failover Cluster Remote Code Execution Vulnerability | Windows Failover Cluster | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142713) |
| CVE-2026-142730 | Microsoft Windows Codecs Library Remote Code Execution Vulnerability | Microsoft Windows Codecs Library | Critical | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142730) |
| CVE-2026-142732 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142732) |
| CVE-2026-142744 | SQL Server ODBC driver Remote Code Execution Vulnerability | SQL Server ODBC driver | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142744) |
| CVE-2026-142762 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142762) |
| CVE-2026-144354 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144354) |
| CVE-2026-145312 | Windows Fax Compose Form Remote Code Execution Vulnerability | Windows Fax Compose Form | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145312) |
| CVE-2026-145323 | Windows Redirected Drive Buffering Remote Code Execution Vulnerability | Windows Redirected Drive Buffering | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145323) |
| CVE-2026-145335 | Remote Desktop Client Remote Code Execution Vulnerability | Remote Desktop Client | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145335) |
| CVE-2026-145706 | Microsoft Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145706) |
| CVE-2026-145711 | Windows Admin Center Elevation of Privilege Vulnerability | Windows Admin Center | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145711) |
| CVE-2026-45590 | Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | Microsoft Identity Manager (MIM) | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-45590) |
| CVE-2026-67634 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67634) |
| CVE-2026-67640 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67640) |
| CVE-2026-116716 | Azure AI Foundry Information Disclosure Vulnerability | Azure AI Foundry | Critical | 8.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116716) |
| CVE-2026-124115 | M365 Copilot Information Disclosure Vulnerability | M365 Copilot | Critical | 8.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124115) |
| CVE-2026-125568 | Microsoft Defender for Identity Denial of Service Vulnerability | Microsoft Defender for Identity | Important | 8.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125568) |
| CVE-2026-133381 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133381) |
| CVE-2026-139920 | Microsoft Teams SDK Information Disclosure Vulnerability | Microsoft Teams SDK | Important | 8.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139920) |
| CVE-2026-142761 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142761) |
| CVE-2026-103566 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-103566) |
| CVE-2026-116711 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116711) |
| CVE-2026-118281 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118281) |
| CVE-2026-119973 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119973) |
| CVE-2026-122215 | Windows Cryptographic Services Remote Code Execution Vulnerability | Windows Cryptographic Services | Critical | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122215) |
| CVE-2026-122632 | Console Window Host Elevation of Privilege Vulnerability | Console Window Host | Important | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122632) |
| CVE-2026-124132 | M365 Copilot Information Disclosure Vulnerability | M365 Copilot | Critical | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124132) |
| CVE-2026-139932 | Visual Studio Code Security Feature Bypass Vulnerability | Visual Studio Code | Important | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139932) |
| CVE-2026-144359 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144359) |
| CVE-2026-145330 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 8.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145330) |
| CVE-2026-105519 | Microsoft Internet Information Services Remote Code Execution Vulnerability | Microsoft Internet Information Services | Critical | 8.1 | yes | yes | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519) |
| CVE-2026-109489 | Microsoft Entra ID Elevation of Privilege Vulnerability | Microsoft Entra ID | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109489) |
| CVE-2026-121666 | Azure CycleCloud Elevation of Privilege Vulnerability | Azure CycleCloud | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-121666) |
| CVE-2026-122199 | Windows Routing and Remote Access Service (RRAS) Remote Code Execution Vulnerability | Windows Routing and Remote Access Service (RRAS) | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122199) |
| CVE-2026-122206 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122206) |
| CVE-2026-122207 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122207) |
| CVE-2026-122217 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122217) |
| CVE-2026-122275 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122275) |
| CVE-2026-122277 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122277) |
| CVE-2026-122283 | Windows DNS Elevation of Privilege Vulnerability | Windows DNS | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122283) |
| CVE-2026-122781 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122781) |
| CVE-2026-122879 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122879) |
| CVE-2026-122917 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122917) |
| CVE-2026-122941 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122941) |
| CVE-2026-122975 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122975) |
| CVE-2026-124096 | Microsoft Windows Search Component Remote Code Execution Vulnerability | Microsoft Windows Search Component | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124096) |
| CVE-2026-124137 | Windows Deployment Services Remote Code Execution Vulnerability | Windows Deployment Services | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124137) |
| CVE-2026-125457 | M365 Copilot Information Disclosure Vulnerability | M365 Copilot | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125457) |
| CVE-2026-125548 | Windows Point of Service Remote Code Execution Vulnerability | Windows Point of Service | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125548) |
| CVE-2026-125554 | NetBIOS Remote Code Execution Vulnerability | Windows NetBIOS | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125554) |
| CVE-2026-125602 | Windows Routing and Remote Access Service (RRAS) Remote Code Execution Vulnerability | Windows Routing and Remote Access Service (RRAS) | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125602) |
| CVE-2026-128005 | Windows Network File System Remote Code Execution Vulnerability | Windows Network File System | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128005) |
| CVE-2026-128008 | Windows Internet Information Services Remote Code Execution Vulnerability | Windows Internet Information Services | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128008) |
| CVE-2026-128142 | Windows Internet Information Services Remote Code Execution Vulnerability | Windows Internet Information Services | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128142) |
| CVE-2026-128170 | Windows Internet Information Services Remote Code Execution Vulnerability | Windows Internet Information Services | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128170) |
| CVE-2026-128304 | Windows Fax and Scan Service Remote Code Execution Vulnerability | Windows Fax and Scan Service | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128304) |
| CVE-2026-129192 | Line Printer Daemon Service (LPD) Remote Code Execution Vulnerability | Line Printer Daemon Service (LPD) | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129192) |
| CVE-2026-129213 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129213) |
| CVE-2026-130273 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130273) |
| CVE-2026-132569 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) |
| CVE-2026-132572 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132572) |
| CVE-2026-132584 | Skype for Business Spoofing Vulnerability | Skype for Business | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132584) |
| CVE-2026-133293 | .NET Remote Code Execution Vulnerability | .NET | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133293) |
| CVE-2026-137207 | Windows Distributed Transaction Coordinator Remote Code Execution Vulnerability | Windows Distributed Transaction Coordinator | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137207) |
| CVE-2026-139922 | Microsoft QUIC Remote Code Execution Vulnerability | Microsoft QUIC | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139922) |
| CVE-2026-141572 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141572) |
| CVE-2026-142747 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Critical | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142747) |
| CVE-2026-144362 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144362) |
| CVE-2026-70002 | Remote Desktop Services Remote Code Execution Vulnerability | Windows Remote Desktop Services | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70002) |
| CVE-2026-70061 | Windows iSCSI Remote Code Execution Vulnerability | Windows iSCSI | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70061) |
| CVE-2026-84002 | Microsoft Project Server Elevation of Privilege Vulnerability | Microsoft Office Project | Important | 8.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-84002) |
| CVE-2026-122783 | Microsoft Teams for Android Elevation of Privilege Vulnerability | Microsoft Teams for Android | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122783) |
| CVE-2026-128160 | Windows Remote Assistance Security Feature Bypass Vulnerability | Windows Remote Assistance | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128160) |
| CVE-2026-128290 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128290) |
| CVE-2026-133382 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133382) |
| CVE-2026-133383 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133383) |
| CVE-2026-134109 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134109) |
| CVE-2026-142758 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142758) |
| CVE-2026-142759 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142759) |
| CVE-2026-142763 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142763) |
| CVE-2026-144368 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144368) |
| CVE-2026-144369 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 8.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144369) |
| CVE-2026-122184 | Desktop Window Manager Elevation of Privilege Vulnerability | Desktop Window Manager | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122184) |
| CVE-2026-122201 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122201) |
| CVE-2026-122280 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122280) |
| CVE-2026-122284 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122284) |
| CVE-2026-122295 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122295) |
| CVE-2026-122511 | Windows Defender Application Control (WDAC) Security Feature Bypass Vulnerability | Windows Defender Application Control (WDAC) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122511) |
| CVE-2026-122514 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122514) |
| CVE-2026-122517 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122517) |
| CVE-2026-122530 | Microsoft Storage Port Driver Elevation of Privilege Vulnerability | Storage Port Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122530) |
| CVE-2026-122535 | Windows Network Setup Service Elevation of Privilege Vulnerability | Windows Network Setup Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122535) |
| CVE-2026-122541 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122541) |
| CVE-2026-122553 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122553) |
| CVE-2026-122560 | Windows Host Guardian Service Elevation of Privilege Vulnerability | Windows Host Guardian Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122560) |
| CVE-2026-122563 | Windows MultiPoint Services Elevation of Privilege Vulnerability | Windows MultiPoint Services | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122563) |
| CVE-2026-122566 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122566) |
| CVE-2026-122573 | Windows Imaging Component Elevation of Privilege Vulnerability | Windows Imaging Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122573) |
| CVE-2026-122577 | Windows Services and Controller App Elevation of Privilege Vulnerability | Windows Services and Controller App | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122577) |
| CVE-2026-122589 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122589) |
| CVE-2026-122594 | Windows Event Logging Service Elevation of Privilege Vulnerability | Windows Event Logging Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122594) |
| CVE-2026-122614 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122614) |
| CVE-2026-122636 | Windows DWM Core Library Elevation of Privilege Vulnerability | Windows DWM Core Library | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122636) |
| CVE-2026-122645 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122645) |
| CVE-2026-122677 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122677) |
| CVE-2026-122682 | Windows Web Platform Storage Elevation of Privilege Vulnerability | Windows Web Platform Storage | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122682) |
| CVE-2026-122683 | Windows COM+ Event System Service Information Disclosure Vulnerability | Windows COM+ Event System Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122683) |
| CVE-2026-122688 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122688) |
| CVE-2026-122690 | Windows PKU2U Elevation of Privilege Vulnerability | Windows PKU2U | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122690) |
| CVE-2026-122696 | Windows Audio Service Elevation of Privilege Vulnerability | Windows Audio Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122696) |
| CVE-2026-122705 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122705) |
| CVE-2026-122706 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122706) |
| CVE-2026-122711 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122711) |
| CVE-2026-122714 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122714) |
| CVE-2026-122722 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122722) |
| CVE-2026-122738 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122738) |
| CVE-2026-122742 | Windows CoreShell Elevation of Privilege Vulnerability | Windows CoreShell | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122742) |
| CVE-2026-122754 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122754) |
| CVE-2026-122769 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122769) |
| CVE-2026-122786 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122786) |
| CVE-2026-122791 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122791) |
| CVE-2026-122798 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122798) |
| CVE-2026-122801 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122801) |
| CVE-2026-122804 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | Critical | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122804) |
| CVE-2026-122805 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122805) |
| CVE-2026-122819 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122819) |
| CVE-2026-122821 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122821) |
| CVE-2026-122829 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122829) |
| CVE-2026-122837 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122837) |
| CVE-2026-122842 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122842) |
| CVE-2026-122843 | Remote Procedure Call Elevation of Privilege Vulnerability | Windows Remote Procedure Call | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122843) |
| CVE-2026-122849 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122849) |
| CVE-2026-122853 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122853) |
| CVE-2026-122858 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122858) |
| CVE-2026-122898 | Application Information Services Elevation of Privilege Vulnerability | Application Information Services | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122898) |
| CVE-2026-122903 | Windows EAPHost Service Elevation of Privilege Vulnerability | Windows EAPHost Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122903) |
| CVE-2026-122908 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122908) |
| CVE-2026-122920 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122920) |
| CVE-2026-122937 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122937) |
| CVE-2026-122943 | Windows Storage Management Provider Elevation of Privilege Vulnerability | Windows Storage Management Provider | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122943) |
| CVE-2026-122947 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122947) |
| CVE-2026-124119 | Microsoft Windows Search Component Elevation of Privilege Vulnerability | Microsoft Windows Search Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124119) |
| CVE-2026-124124 | Windows Frame Server Network Camera Source Elevation of Privilege Vulnerability | Windows Frame Server Network Camera Source | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124124) |
| CVE-2026-124127 | Windows Connected Devices Platform Service Elevation of Privilege Vulnerability | Windows Connected Devices Platform Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124127) |
| CVE-2026-124129 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124129) |
| CVE-2026-124154 | Windows Device Query Broker Elevation of Privilege Vulnerability | Windows Device Query Broker | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124154) |
| CVE-2026-124202 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124202) |
| CVE-2026-125144 | Windows Isolation Session Service Elevation of Privilege Vulnerability | Windows Isolation Session Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125144) |
| CVE-2026-125152 | Windows CoreShell Elevation of Privilege Vulnerability | Windows CoreShell | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125152) |
| CVE-2026-125471 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125471) |
| CVE-2026-125473 | Microsoft Windows Search Component Elevation of Privilege Vulnerability | Microsoft Windows Search Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125473) |
| CVE-2026-125478 | Microsoft Color Management Remote Code Execution Vulnerability | Microsoft Color Management | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125478) |
| CVE-2026-125483 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125483) |
| CVE-2026-125486 | Microsoft Internet Messaging API Remote Code Execution Vulnerability | Microsoft Internet Messaging API | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125486) |
| CVE-2026-125492 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125492) |
| CVE-2026-125494 | Windows AppX Deployment Service Elevation of Privilege Vulnerability | Windows AppX Deployment Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125494) |
| CVE-2026-125497 | Microsoft Windows Codecs Library Remote Code Execution Vulnerability | Microsoft Windows Codecs Library | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125497) |
| CVE-2026-125499 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125499) |
| CVE-2026-125502 | Application Information Services Elevation of Privilege Vulnerability | Application Information Services | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125502) |
| CVE-2026-125513 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125513) |
| CVE-2026-125516 | Windows COM Elevation of Privilege Vulnerability | Windows COM | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125516) |
| CVE-2026-125524 | Microsoft OneDrive Elevation of Privilege Vulnerability | Microsoft OneDrive | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125524) |
| CVE-2026-125527 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125527) |
| CVE-2026-125529 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125529) |
| CVE-2026-125546 | Microsoft User Experience Virtualization (UE-V) Elevation of Privilege Vulnerability | Microsoft User Experience Virtualization (UE-V) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125546) |
| CVE-2026-125547 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125547) |
| CVE-2026-125553 | Windows NTFS Remote Code Execution Vulnerability | Windows NTFS | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125553) |
| CVE-2026-125557 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125557) |
| CVE-2026-125561 | Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125561) |
| CVE-2026-125562 | Windows Diagnostic Execution Service Elevation of Privilege Vulnerability | Windows Diagnostic Execution Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125562) |
| CVE-2026-125579 | Windows Event Logging Service Elevation of Privilege Vulnerability | Windows Event Logging Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125579) |
| CVE-2026-125583 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125583) |
| CVE-2026-125590 | Azure CLI Remote Code Execution Vulnerability | Azure CLI | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125590) |
| CVE-2026-125608 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125608) |
| CVE-2026-126521 | Azure Arc SQL Server Elevation of Privilege Vulnerability | Azure Arc SQL Server | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126521) |
| CVE-2026-126522 | Azure CLI Remote Code Execution Vulnerability | Azure CLI | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126522) |
| CVE-2026-126530 | Windows Smart Card Remote Code Execution Vulnerability | Windows Smart Card | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126530) |
| CVE-2026-127936 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127936) |
| CVE-2026-127949 | Role: Windows Fax Service Elevation of Privilege Vulnerability | Role: Windows Fax Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127949) |
| CVE-2026-127951 | Windows Process State Manager Elevation of Privilege Vulnerability | Windows Process State Manager | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127951) |
| CVE-2026-127953 | Windows iSCSI Elevation of Privilege Vulnerability | Windows iSCSI | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127953) |
| CVE-2026-127954 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127954) |
| CVE-2026-127956 | Windows TCP/IP Elevation of Privilege Vulnerability | Windows TCP/IP | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127956) |
| CVE-2026-127968 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127968) |
| CVE-2026-127986 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127986) |
| CVE-2026-127993 | Internet Explorer Elevation of Privilege Vulnerability | Internet Explorer | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127993) |
| CVE-2026-128151 | Windows Telephony Service Elevation of Privilege Vulnerability | Windows Telephony Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128151) |
| CVE-2026-128153 | Windows Projected File System Elevation of Privilege Vulnerability | Windows Projected File System | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128153) |
| CVE-2026-128168 | Windows Configuration Manager Elevation of Privilege Vulnerability | Windows Configuration Manager | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128168) |
| CVE-2026-128171 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128171) |
| CVE-2026-128185 | Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128185) |
| CVE-2026-128243 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128243) |
| CVE-2026-128256 | Windows Kernel Transaction Manager Elevation of Privilege Vulnerability | Kernel Transaction Manager | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128256) |
| CVE-2026-128268 | Windows Distributed File System (DFS) Elevation of Privilege Vulnerability | Windows Distributed File System (DFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128268) |
| CVE-2026-128276 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128276) |
| CVE-2026-128287 | Windows SymCrypt Elevation of Privilege Vulnerability | Windows SymCrypt | Critical | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128287) |
| CVE-2026-128307 | Windows Distributed File System (DFS) Elevation of Privilege Vulnerability | Windows Distributed File System (DFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128307) |
| CVE-2026-128311 | BranchCache Elevation of Privilege Vulnerability | BranchCache | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128311) |
| CVE-2026-130134 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | Critical | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130134) |
| CVE-2026-130217 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130217) |
| CVE-2026-130224 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130224) |
| CVE-2026-130231 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130231) |
| CVE-2026-130316 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130316) |
| CVE-2026-131659 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131659) |
| CVE-2026-131660 | Microsoft Office Publisher Remote Code Execution Vulnerability | Microsoft Office Publisher | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131660) |
| CVE-2026-131669 | M365 Copilot Elevation of Privilege Vulnerability | M365 Copilot | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131669) |
| CVE-2026-131679 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131679) |
| CVE-2026-131683 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131683) |
| CVE-2026-132567 | GitHub Copilot Remote Code Execution Vulnerability | Github Copilot | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132567) |
| CVE-2026-134098 | Microsoft Office Click-To-Run Elevation of Privilege Vulnerability | Microsoft Office Click-To-Run | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134098) |
| CVE-2026-134139 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134139) |
| CVE-2026-134158 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134158) |
| CVE-2026-135304 | Windows iSCSI Elevation of Privilege Vulnerability | Windows iSCSI | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135304) |
| CVE-2026-135305 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135305) |
| CVE-2026-135306 | Windows iSCSI Elevation of Privilege Vulnerability | Windows iSCSI | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135306) |
| CVE-2026-135308 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135308) |
| CVE-2026-135315 | Microsoft Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135315) |
| CVE-2026-135326 | Windows Device Association Service Elevation of Privilege Vulnerability | Windows Device Association Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135326) |
| CVE-2026-135327 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135327) |
| CVE-2026-135347 | Windows PowerShell Remote Code Execution Vulnerability | Windows PowerShell | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135347) |
| CVE-2026-137211 | Windows Work Folder Service Elevation of Privilege Vulnerability | Windows Work Folder Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137211) |
| CVE-2026-137213 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137213) |
| CVE-2026-137217 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137217) |
| CVE-2026-137226 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137226) |
| CVE-2026-139924 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139924) |
| CVE-2026-139926 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139926) |
| CVE-2026-139927 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139927) |
| CVE-2026-139929 | Visual Studio Code Remote Code Execution Vulnerability | Visual Studio Code | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139929) |
| CVE-2026-141570 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141570) |
| CVE-2026-141574 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141574) |
| CVE-2026-141576 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141576) |
| CVE-2026-141577 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141577) |
| CVE-2026-141578 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141578) |
| CVE-2026-141580 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141580) |
| CVE-2026-141651 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141651) |
| CVE-2026-141669 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141669) |
| CVE-2026-142663 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142663) |
| CVE-2026-142671 | Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142671) |
| CVE-2026-142679 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142679) |
| CVE-2026-142722 | Windows TPM Elevation of Privilege Vulnerability | Windows TPM | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142722) |
| CVE-2026-142740 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142740) |
| CVE-2026-142741 | Windows DWM Core Library Elevation of Privilege Vulnerability | Windows DWM Core Library | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142741) |
| CVE-2026-142749 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142749) |
| CVE-2026-145284 | Windows DIAL Client Elevation of Privilege Vulnerability | Windows DIAL Client | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145284) |
| CVE-2026-145286 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145286) |
| CVE-2026-145296 | Windows Broadcast DVR User Service Elevation of Privilege Vulnerability | Windows Broadcast DVR User Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145296) |
| CVE-2026-145298 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145298) |
| CVE-2026-145304 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145304) |
| CVE-2026-145305 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145305) |
| CVE-2026-145309 | Remote Access API Elevation of Privilege Vulnerability | Windows Remote Access API | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145309) |
| CVE-2026-145318 | Internet Explorer Elevation of Privilege Vulnerability | Internet Explorer | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145318) |
| CVE-2026-145320 | Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | Windows Portable Device MTP Driver | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145320) |
| CVE-2026-145326 | Windows Error Reporting Elevation of Privilege Vulnerability | Windows Error Reporting | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145326) |
| CVE-2026-145331 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145331) |
| CVE-2026-145703 | Content Delivery Manager Elevation of Privilege Vulnerability | Content Delivery Manager | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145703) |
| CVE-2026-145704 | Winlogon Elevation of Privilege Vulnerability | Winlogon | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145704) |
| CVE-2026-145712 | Windows Distributed File System (DFS) Elevation of Privilege Vulnerability | Windows Distributed File System (DFS) | Important | 7.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145712) |
| CVE-2026-128282 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128282) |
| CVE-2026-134108 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 7.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134108) |
| CVE-2026-130298 | Windows Network Address Translation (NAT) Elevation of Privilege Vulnerability | Windows Network Address Translation (NAT) | Critical | 7.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130298) |
| CVE-2026-116709 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116709) |
| CVE-2026-118121 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118121) |
| CVE-2026-118284 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118284) |
| CVE-2026-122200 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122200) |
| CVE-2026-122202 | Windows Local Security Authority (LSA) Remote Code Execution Vulnerability | Windows Local Security Authority (LSA) | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122202) |
| CVE-2026-122203 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122203) |
| CVE-2026-122209 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122209) |
| CVE-2026-122212 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122212) |
| CVE-2026-122213 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Windows Remote Desktop | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122213) |
| CVE-2026-122214 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122214) |
| CVE-2026-122216 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122216) |
| CVE-2026-122218 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122218) |
| CVE-2026-122219 | Windows GDI+ Remote Code Execution Vulnerability | Windows GDI+ | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122219) |
| CVE-2026-122273 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Windows Remote Desktop | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122273) |
| CVE-2026-122278 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122278) |
| CVE-2026-122492 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122492) |
| CVE-2026-122519 | Windows DNS Information Disclosure Vulnerability | Windows DNS | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122519) |
| CVE-2026-122622 | Credential Security Support Provider Protocol (CredSSP) Elevation of Privilege Vulnerability | Windows Cred SSProvider Protocol | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122622) |
| CVE-2026-122687 | PowerShell Elevation of Privilege Vulnerability | Windows PowerShell | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122687) |
| CVE-2026-122772 | Telnet Client Remote Code Execution Vulnerability | Telnet Client | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122772) |
| CVE-2026-122793 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122793) |
| CVE-2026-122825 | Windows HTTP Protocol Stack Denial of Service Vulnerability | Windows HTTP Protocol Stack | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122825) |
| CVE-2026-122857 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122857) |
| CVE-2026-122883 | Windows DNS Server Information Disclosure Vulnerability | Windows DNS | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122883) |
| CVE-2026-122906 | Windows EAP-TTLS Elevation of Privilege Vulnerability | Windows EAP-TTLS | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122906) |
| CVE-2026-122981 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122981) |
| CVE-2026-124120 | Windows Event Logging Service Elevation of Privilege Vulnerability | Windows Event Logging Service | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124120) |
| CVE-2026-124162 | Windows HTTP Protocol Stack Tampering Vulnerability | Windows HTTP Protocol Stack | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124162) |
| CVE-2026-124243 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124243) |
| CVE-2026-125133 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125133) |
| CVE-2026-125153 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125153) |
| CVE-2026-125464 | Windows Performance Counters Remote Code Execution Vulnerability | Windows Performance Counters | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125464) |
| CVE-2026-125475 | Windows Link Layer Topology Discovery Protocol Remote Code Execution Vulnerability | Windows Link Layer Topology Discovery Protocol | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125475) |
| CVE-2026-125593 | Windows Management Instrumentation Remote Code Execution Vulnerability | Windows Management Instrumentation | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125593) |
| CVE-2026-125600 | Windows TCP/IP Elevation of Privilege Vulnerability | Windows TCP/IP | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125600) |
| CVE-2026-125601 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125601) |
| CVE-2026-125604 | Windows DNS Server Remote Code Execution Vulnerability | Role: DNS Server | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125604) |
| CVE-2026-125605 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125605) |
| CVE-2026-125610 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125610) |
| CVE-2026-126507 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126507) |
| CVE-2026-126517 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126517) |
| CVE-2026-126520 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126520) |
| CVE-2026-128145 | .NET Denial of Service Vulnerability | .NET | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128145) |
| CVE-2026-128183 | Windows IIS Tampering Vulnerability | Windows IIS | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128183) |
| CVE-2026-128272 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128272) |
| CVE-2026-129191 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129191) |
| CVE-2026-129196 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Remote Desktop Client | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129196) |
| CVE-2026-129197 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129197) |
| CVE-2026-129198 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129198) |
| CVE-2026-129199 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129199) |
| CVE-2026-129208 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129208) |
| CVE-2026-130096 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130096) |
| CVE-2026-130100 | Microsoft Office Outlook Spoofing Vulnerability | Microsoft Office Outlook | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130100) |
| CVE-2026-130102 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130102) |
| CVE-2026-130104 | Microsoft Office OneNote Remote Code Execution Vulnerability | Microsoft Office OneNote | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130104) |
| CVE-2026-130112 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130112) |
| CVE-2026-130136 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130136) |
| CVE-2026-130143 | Microsoft PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130143) |
| CVE-2026-130146 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130146) |
| CVE-2026-130147 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130147) |
| CVE-2026-130185 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130185) |
| CVE-2026-130186 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130186) |
| CVE-2026-130187 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130187) |
| CVE-2026-130188 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130188) |
| CVE-2026-130194 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130194) |
| CVE-2026-130199 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130199) |
| CVE-2026-130209 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130209) |
| CVE-2026-130210 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130210) |
| CVE-2026-130214 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130214) |
| CVE-2026-130218 | Microsoft Office Visio Information Disclosure Vulnerability | Microsoft Office Visio | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130218) |
| CVE-2026-130230 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130230) |
| CVE-2026-130250 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130250) |
| CVE-2026-130253 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130253) |
| CVE-2026-130254 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130254) |
| CVE-2026-130258 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130258) |
| CVE-2026-130259 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130259) |
| CVE-2026-130262 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130262) |
| CVE-2026-130274 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130274) |
| CVE-2026-130280 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130280) |
| CVE-2026-130291 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130291) |
| CVE-2026-130297 | Windows TCP/IP Remote Code Execution Vulnerability | Windows TCP/IP | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130297) |
| CVE-2026-131670 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131670) |
| CVE-2026-132577 | Microsoft Exchange Server Denial of Service Vulnerability | Microsoft Exchange Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132577) |
| CVE-2026-132586 | Skype for Business Elevation of Privilege Vulnerability | Skype for Business | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132586) |
| CVE-2026-133277 | Skype for Business and Lync Denial of Service Vulnerability | Skype for Business | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133277) |
| CVE-2026-133279 | Skype for Business Information Disclosure Vulnerability | Skype for Business | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133279) |
| CVE-2026-133285 | .NET Denial of Service Vulnerability | .NET | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133285) |
| CVE-2026-133286 | .NET Denial of Service Vulnerability | .NET | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133286) |
| CVE-2026-133289 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133289) |
| CVE-2026-133290 | ASP.NET Core Elevation of Privilege Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133290) |
| CVE-2026-133292 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133292) |
| CVE-2026-133298 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133298) |
| CVE-2026-133377 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133377) |
| CVE-2026-133379 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133379) |
| CVE-2026-133386 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133386) |
| CVE-2026-133387 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133387) |
| CVE-2026-133394 | SQL Server Denial of Service Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133394) |
| CVE-2026-134083 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134083) |
| CVE-2026-134093 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134093) |
| CVE-2026-134107 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134107) |
| CVE-2026-134113 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134113) |
| CVE-2026-134114 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134114) |
| CVE-2026-134137 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134137) |
| CVE-2026-135309 | Windows Fax and Scan Service Denial of Service Vulnerability | Windows Fax and Scan Service | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135309) |
| CVE-2026-135313 | Windows Message Queuing Denial of Service Vulnerability | Windows Message Queuing | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135313) |
| CVE-2026-135342 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135342) |
| CVE-2026-135351 | Universal Plug and Play (upnp.dll) Remote Code Execution Vulnerability | Universal Plug and Play (upnp.dll) | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135351) |
| CVE-2026-136567 | NuGet Client Remote Code Execution Vulnerability | NuGet Client | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136567) |
| CVE-2026-136568 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136568) |
| CVE-2026-136570 | .NET Denial of Service Vulnerability | .NET | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136570) |
| CVE-2026-136572 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136572) |
| CVE-2026-136580 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136580) |
| CVE-2026-137227 | Windows NVMe over Fabrics Remote Code Execution Vulnerability | Windows NVMe over Fabrics | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137227) |
| CVE-2026-139928 | Microsoft Exchange Online Spoofing Vulnerability | Microsoft Exchange Online | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139928) |
| CVE-2026-141583 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141583) |
| CVE-2026-141654 | Microsoft Office Outlook Information Disclosure Vulnerability | Microsoft Office Outlook | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141654) |
| CVE-2026-141655 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141655) |
| CVE-2026-142727 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142727) |
| CVE-2026-142731 | DirectX Elevation of Privilege Vulnerability | Windows DirectX | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142731) |
| CVE-2026-142756 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142756) |
| CVE-2026-142764 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142764) |
| CVE-2026-144367 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144367) |
| CVE-2026-144370 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144370) |
| CVE-2026-144372 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144372) |
| CVE-2026-145261 | Windows Storage Port Driver Remote Code Execution Vulnerability | Windows Storage Port Driver | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145261) |
| CVE-2026-145324 | Windows Remote POS Driver Remote Code Execution Vulnerability | Windows Remote POS Driver | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145324) |
| CVE-2026-145327 | Windows Fax and Scan Service Information Disclosure Vulnerability | Windows Fax and Scan Service | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145327) |
| CVE-2026-145328 | Windows Secure Kernel Mode Elevation of Privilege Vulnerability | Windows Secure Kernel Mode | Critical | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145328) |
| CVE-2026-145705 | Windows HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705) |
| CVE-2026-145709 | Windows Fax and Scan Service Remote Code Execution Vulnerability | Windows Fax and Scan Service | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145709) |
| CVE-2026-67647 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67647) |
| CVE-2026-127963 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | Important | 7.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127963) |
| CVE-2026-132578 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server | Important | 7.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132578) |
| CVE-2026-132587 | Skype for Business Spoofing Vulnerability | Skype for Business | Important | 7.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132587) |
| CVE-2026-133284 | .NET Security Feature Bypass Vulnerability | .NET | Important | 7.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133284) |
| CVE-2026-136560 | Azure Synapse Spoofing Vulnerability | Azure Synapse | Critical | 7.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136560) |
| CVE-2026-139917 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | Important | 7.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139917) |
| CVE-2026-122642 | Windows AppX Deployment Service Elevation of Privilege Vulnerability | Windows AppX Deployment Service | Important | 7.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122642) |
| CVE-2026-122929 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 7.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122929) |
| CVE-2026-130141 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 7.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130141) |
| CVE-2026-130191 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 7.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130191) |
| CVE-2026-130201 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 7.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130201) |
| CVE-2026-144378 | PowerShell Elevation of Privilege Vulnerability | Windows PowerShell | Important | 7.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144378) |
| CVE-2026-116713 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116713) |
| CVE-2026-122195 | Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | Microsoft Dynamics 365 (on-premises) | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122195) |
| CVE-2026-122978 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122978) |
| CVE-2026-124081 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124081) |
| CVE-2026-124238 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124238) |
| CVE-2026-124247 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124247) |
| CVE-2026-125609 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125609) |
| CVE-2026-128254 | Microsoft Internet Information Services Elevation of Privilege Vulnerability | Windows Internet Information Services | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128254) |
| CVE-2026-128280 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128280) |
| CVE-2026-133280 | Skype for Business Remote Code Execution Vulnerability | Skype for Business | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133280) |
| CVE-2026-134079 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134079) |
| CVE-2026-134095 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134095) |
| CVE-2026-134140 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134140) |
| CVE-2026-20961 | Microsoft Entra Connect Elevation of Privilege Vulnerability | Microsoft Entra Connect Sync | Important | 7.2 | no | yes | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-20961) |
| CVE-2026-45477 | Microsoft Identity manager (MIM) Remote Code Execution Vulnerability | Microsoft Identity Manager (MIM) | Critical | 7.2 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-45477) |
| CVE-2026-122777 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122777) |
| CVE-2026-122905 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122905) |
| CVE-2026-124241 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124241) |
| CVE-2026-124246 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124246) |
| CVE-2026-127980 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127980) |
| CVE-2026-128164 | Windows Remote Assistance Security Feature Bypass Vulnerability | Windows Remote Assistance | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128164) |
| CVE-2026-132564 | Windows EAP-TTLS Remote Code Execution Vulnerability | Windows EAP-TTLS | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132564) |
| CVE-2026-132585 | Skype for Business Spoofing Vulnerability | Skype for Business | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132585) |
| CVE-2026-134078 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134078) |
| CVE-2026-134110 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134110) |
| CVE-2026-142755 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142755) |
| CVE-2026-144357 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144357) |
| CVE-2026-105555 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105555) |
| CVE-2026-105730 | Windows Subsystem for Linux Elevation of Privilege Vulnerability | Windows Subsystem for Linux | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105730) |
| CVE-2026-109458 | Windows Parental Controls Elevation of Privilege Vulnerability | Windows Parental Controls | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109458) |
| CVE-2026-122272 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | Critical | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122272) |
| CVE-2026-122294 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122294) |
| CVE-2026-122478 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122478) |
| CVE-2026-122479 | Windows Push Notification Core Elevation of Privilege Vulnerability | Windows Push Notification Core | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122479) |
| CVE-2026-122487 | Windows CD-ROM Driver Elevation of Privilege Vulnerability | Windows CD-ROM Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122487) |
| CVE-2026-122490 | Windows Filtering Platform (WFP) Elevation of Privilege Vulnerability | Windows Filtering Platform (WFP) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122490) |
| CVE-2026-122497 | Microsoft Bluetooth Driver Elevation of Privilege Vulnerability | Microsoft Bluetooth Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122497) |
| CVE-2026-122499 | Windows Bluetooth Port Driver Elevation of Privilege Vulnerability | Windows Bluetooth Port Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122499) |
| CVE-2026-122506 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122506) |
| CVE-2026-122510 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122510) |
| CVE-2026-122516 | Windows DNS Elevation of Privilege Vulnerability | Windows DNS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122516) |
| CVE-2026-122520 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122520) |
| CVE-2026-122528 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122528) |
| CVE-2026-122537 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122537) |
| CVE-2026-122538 | Windows LUA File Virtualization Filter Driver Elevation of Privilege Vulnerability | Windows LUAFV | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122538) |
| CVE-2026-122547 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122547) |
| CVE-2026-122549 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122549) |
| CVE-2026-122555 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122555) |
| CVE-2026-122572 | Windows GDI Elevation of Privilege Vulnerability | Windows GDI | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122572) |
| CVE-2026-122580 | Windows GDI Elevation of Privilege Vulnerability | Windows GDI | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122580) |
| CVE-2026-122585 | Windows MIDI Service Module Elevation of Privileges Vulnerability | Windows MIDI Service Module | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122585) |
| CVE-2026-122588 | Windows MIDI Service Module Elevation of Privileges Vulnerability | Windows MIDI Service Module | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122588) |
| CVE-2026-122590 | Winlogon Elevation of Privilege Vulnerability | Winlogon | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122590) |
| CVE-2026-122591 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122591) |
| CVE-2026-122615 | Windows Portable Device File System Driver Elevation of Privilege Vulnerability | Windows Portable Device File System Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122615) |
| CVE-2026-122616 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122616) |
| CVE-2026-122626 | Windows Wireless Networking Elevation of Privilege Vulnerability | Windows Wireless Networking | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122626) |
| CVE-2026-122638 | Windows PushToInstall Service Elevation of Privilege Vulnerability | Windows PushToInstall Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122638) |
| CVE-2026-122643 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122643) |
| CVE-2026-122649 | Windows Wired AutoConfig Service Remote Code Execution Vulnerability | Windows Wired AutoConfig Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122649) |
| CVE-2026-122694 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122694) |
| CVE-2026-122704 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122704) |
| CVE-2026-122713 | Microsoft ActiveX Installer Service Elevation of Privilege Vulnerability | Microsoft ActiveX Installer Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122713) |
| CVE-2026-122716 | Microsoft Windows Search Component Elevation of Privilege Vulnerability | Microsoft Windows Search Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122716) |
| CVE-2026-122717 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122717) |
| CVE-2026-122725 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122725) |
| CVE-2026-122737 | Windows User Manager Service Elevation of Privilege Vulnerability | Windows User Manager Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122737) |
| CVE-2026-122739 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122739) |
| CVE-2026-122743 | Windows Group Policy Elevation of Privilege Vulnerability | Windows Group Policy | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122743) |
| CVE-2026-122745 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122745) |
| CVE-2026-122756 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122756) |
| CVE-2026-122762 | Windows Registry Elevation of Privilege Vulnerability | Windows Registry | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122762) |
| CVE-2026-122770 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122770) |
| CVE-2026-122771 | Windows DHCP Client Elevation of Privilege Vulnerability | Windows DHCP Client | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122771) |
| CVE-2026-122779 | Windows Assigned Access Elevation of Privilege Vulnerability | Windows Assigned Access | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122779) |
| CVE-2026-122780 | Windows Compatibility Inventory Service Elevation of Privilege Vulnerability | Windows Compatibility Inventory Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122780) |
| CVE-2026-122787 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122787) |
| CVE-2026-122802 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122802) |
| CVE-2026-122810 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122810) |
| CVE-2026-122813 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122813) |
| CVE-2026-122820 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122820) |
| CVE-2026-122823 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122823) |
| CVE-2026-122839 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122839) |
| CVE-2026-122840 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122840) |
| CVE-2026-122845 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122845) |
| CVE-2026-122846 | Windows User Manager Service Elevation of Privilege Vulnerability | Windows User Manager Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122846) |
| CVE-2026-122854 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122854) |
| CVE-2026-122855 | Microsoft Bluetooth Driver Elevation of Privilege Vulnerability | Microsoft Bluetooth Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122855) |
| CVE-2026-122874 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122874) |
| CVE-2026-122878 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122878) |
| CVE-2026-122891 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122891) |
| CVE-2026-122894 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122894) |
| CVE-2026-122897 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122897) |
| CVE-2026-122910 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122910) |
| CVE-2026-122916 | Windows Narrator Elevation of Privilege Vulnerability | Windows Narrator | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122916) |
| CVE-2026-122926 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122926) |
| CVE-2026-122936 | Windows COM+ Event System Service Elevation of Privilege Vulnerability | Windows COM+ Event System Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122936) |
| CVE-2026-122942 | Push message Routing Service Elevation of Privilege Vulnerability | Push Message Routing Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122942) |
| CVE-2026-122949 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122949) |
| CVE-2026-122951 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122951) |
| CVE-2026-122953 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122953) |
| CVE-2026-122970 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122970) |
| CVE-2026-122972 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122972) |
| CVE-2026-122973 | Windows AppX Deployment Service Elevation of Privilege Vulnerability | Windows AppX Deployment Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122973) |
| CVE-2026-123399 | Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | Windows Diagnostic Policy Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-123399) |
| CVE-2026-124083 | Windows Network Connection Broker Elevation of Privilege Vulnerability | Windows Network Connection Broker | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124083) |
| CVE-2026-124086 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124086) |
| CVE-2026-124088 | Windows TCP/IP Elevation of Privilege Vulnerability | Windows TCP/IP | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124088) |
| CVE-2026-124090 | Windows Camera Frame Server Elevation of Privilege Vulnerability | Windows Camera Frame Server | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124090) |
| CVE-2026-124100 | Windows SNMP Service Elevation of Privilege Vulnerability | Windows SNMP Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124100) |
| CVE-2026-124103 | Windows Network Setup Service Elevation of Privilege Vulnerability | Windows Network Setup Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124103) |
| CVE-2026-124107 | Windows Camera Frame Server Elevation of Privilege Vulnerability | Windows Camera Frame Server | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124107) |
| CVE-2026-124109 | Windows Local Security Authority (LSA) Elevation of Privilege Vulnerability | Windows Local Security Authority (LSA) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124109) |
| CVE-2026-124110 | Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | Windows Diagnostic Policy Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124110) |
| CVE-2026-124111 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124111) |
| CVE-2026-124117 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124117) |
| CVE-2026-124118 | Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | Windows Diagnostic Policy Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124118) |
| CVE-2026-124128 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124128) |
| CVE-2026-124169 | Windows Sensor Data Service Elevation of Privilege Vulnerability | Windows Sensor Data Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124169) |
| CVE-2026-124186 | Windows Performance Logs and Alerts Service Elevation of Privilege Vulnerability | Windows Performance Logs and Alerts Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124186) |
| CVE-2026-124193 | Windows Task Scheduler Elevation of Privilege Vulnerability | Windows Task Scheduler | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124193) |
| CVE-2026-124197 | Windows Secure Socket Tunneling Protocol (SSTP) Elevation of Privilege Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124197) |
| CVE-2026-124203 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124203) |
| CVE-2026-125141 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125141) |
| CVE-2026-125458 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125458) |
| CVE-2026-125480 | Windows Isolation Session Service Elevation of Privilege Vulnerability | Windows Isolation Session Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125480) |
| CVE-2026-125495 | Windows Group Policy Preference Client Elevation of Privilege Vulnerability | Windows Group Policy Preference Client | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125495) |
| CVE-2026-125505 | Microsoft Windows Search Component Remote Code Execution Vulnerability | Microsoft Windows Search Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125505) |
| CVE-2026-125526 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125526) |
| CVE-2026-125530 | Desktop Window Manager Elevation of Privilege Vulnerability | Desktop Window Manager | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125530) |
| CVE-2026-125532 | Windows User Manager Service Elevation of Privilege Vulnerability | Windows User Manager Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125532) |
| CVE-2026-125534 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125534) |
| CVE-2026-125539 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125539) |
| CVE-2026-125541 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125541) |
| CVE-2026-125550 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125550) |
| CVE-2026-125581 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125581) |
| CVE-2026-125586 | Windows CNG Key Isolation Service Elevation of Privilege Vulnerability | Windows CNG Key Isolation Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125586) |
| CVE-2026-125587 | Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125587) |
| CVE-2026-125595 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125595) |
| CVE-2026-125596 | Windows Wi-Fi Driver Elevation of Privilege Vulnerability | Windows Wi-Fi Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125596) |
| CVE-2026-125597 | Windows Network Connectivity Assistant Service Elevation of Privilege Vulnerability | Windows Network Connectivity Assistant Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125597) |
| CVE-2026-125611 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | Critical | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125611) |
| CVE-2026-126509 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126509) |
| CVE-2026-126511 | Windows Workstation Service Elevation of Privilege Vulnerability | Windows Workstation Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126511) |
| CVE-2026-126514 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126514) |
| CVE-2026-126532 | Windows Overlay Filter Elevation of Privilege Vulnerability | Windows Overlay Filter | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126532) |
| CVE-2026-127931 | Windows MIDI Service Module Elevation of Privileges Vulnerability | Windows MIDI Service Module | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127931) |
| CVE-2026-127939 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127939) |
| CVE-2026-127962 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127962) |
| CVE-2026-127966 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127966) |
| CVE-2026-127971 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127971) |
| CVE-2026-127972 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127972) |
| CVE-2026-127976 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127976) |
| CVE-2026-127983 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127983) |
| CVE-2026-127990 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127990) |
| CVE-2026-127991 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127991) |
| CVE-2026-127992 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127992) |
| CVE-2026-127997 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127997) |
| CVE-2026-128000 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128000) |
| CVE-2026-128155 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128155) |
| CVE-2026-128163 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128163) |
| CVE-2026-128180 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128180) |
| CVE-2026-128247 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128247) |
| CVE-2026-128248 | Windows Storage Management Provider Elevation of Privilege Vulnerability | Windows Storage Management Provider | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128248) |
| CVE-2026-128284 | Windows Resource Manager Elevation of Privilege Vulnerability | Windows Resource Manager | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128284) |
| CVE-2026-128292 | Windows Kernel Transaction Manager Elevation of Privilege Vulnerability | Kernel Transaction Manager | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128292) |
| CVE-2026-128303 | Windows Common Log File System Driver Elevation of Privilege Vulnerability | Windows Common Log File System Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128303) |
| CVE-2026-128314 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128314) |
| CVE-2026-128315 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128315) |
| CVE-2026-128319 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128319) |
| CVE-2026-129194 | Windows Mobile Broadband Elevation of Privilege Vulnerability | Windows Mobile Broadband | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129194) |
| CVE-2026-130241 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130241) |
| CVE-2026-131672 | Windows Resilient File System (ReFS) Deduplication Service Elevation of Privilege Vulnerability | Windows Resilient File System (ReFS) Deduplication Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131672) |
| CVE-2026-131673 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131673) |
| CVE-2026-131681 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131681) |
| CVE-2026-132563 | Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | Windows Quality of Service (QoS) Packet Scheduler | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132563) |
| CVE-2026-132565 | Windows Wi-Fi Direct Services Connection Manager Elevation of Privilege Vulnerability | Windows Wi-Fi Direct Services Connection Manager | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132565) |
| CVE-2026-134091 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134091) |
| CVE-2026-134105 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134105) |
| CVE-2026-134149 | Windows Server Gateway Health Monitoring Service Elevation of Privilege Vulnerability | Windows Server Gateway Health Monitoring Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134149) |
| CVE-2026-134152 | Windows Active Directory Lightweight Directory Services Elevation of Privilege Vulnerability | Windows Active Directory Lightweight Directory Services | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134152) |
| CVE-2026-135303 | Windows Universal Plug and Play (UPnP) Device Host Elevation of Privilege Vulnerability | Windows Universal Plug and Play (UPnP) Device Host | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135303) |
| CVE-2026-135321 | Windows File Server Resource Management Service Elevation of Privilege Vulnerability | Windows File Server Resource Management Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135321) |
| CVE-2026-135322 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135322) |
| CVE-2026-135349 | Windows Server Service Elevation of Privilege Vulnerability | Windows Server Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135349) |
| CVE-2026-136557 | Windows EAPHost Service Elevation of Privilege Vulnerability | Windows EAPHost Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136557) |
| CVE-2026-136563 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136563) |
| CVE-2026-136564 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136564) |
| CVE-2026-136565 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136565) |
| CVE-2026-136569 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136569) |
| CVE-2026-136571 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136571) |
| CVE-2026-136573 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136573) |
| CVE-2026-136574 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136574) |
| CVE-2026-136575 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136575) |
| CVE-2026-136577 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136577) |
| CVE-2026-136578 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136578) |
| CVE-2026-136579 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136579) |
| CVE-2026-136582 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136582) |
| CVE-2026-137210 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137210) |
| CVE-2026-137222 | Windows Network Diagnostics Elevation of Privilege Vulnerability | Windows Network Diagnostics | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137222) |
| CVE-2026-137223 | Windows Remote Access Connection Manager Elevation of Privilege Vulnerability | Windows Remote Access Connection Manager | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137223) |
| CVE-2026-137225 | Windows Background Intelligent Transfer Service (BITS) Elevation of Privilege Vulnerability | Windows Background Intelligent Transfer Service (BITS) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137225) |
| CVE-2026-139930 | Visual Studio Code Security Feature Bypass Vulnerability | Visual Studio Code | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139930) |
| CVE-2026-141565 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141565) |
| CVE-2026-141566 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141566) |
| CVE-2026-141567 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141567) |
| CVE-2026-141568 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141568) |
| CVE-2026-141569 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141569) |
| CVE-2026-141575 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141575) |
| CVE-2026-141579 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141579) |
| CVE-2026-141584 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141584) |
| CVE-2026-142662 | Windows MIDI Service Module Elevation of Privilege Vulnerability | Windows MIDI Service Module | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142662) |
| CVE-2026-142664 | Windows Overlay Filter Elevation of Privilege Vulnerability | Windows Overlay Filter | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142664) |
| CVE-2026-142672 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142672) |
| CVE-2026-142674 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142674) |
| CVE-2026-142675 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142675) |
| CVE-2026-142676 | Windows Bind Filter Driver Elevation of Privilege Vulnerability | Windows Bind Filter Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142676) |
| CVE-2026-142678 | Windows Defender Firewall Service Elevation of Privilege Vulnerability | Windows Defender Firewall Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142678) |
| CVE-2026-142681 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142681) |
| CVE-2026-142714 | Microsoft Cryptographic Services Elevation of Privilege Vulnerability | Windows Cryptographic Services | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142714) |
| CVE-2026-142718 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142718) |
| CVE-2026-142719 | Windows NDIS Elevation of Privilege Vulnerability | Windows NDIS | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142719) |
| CVE-2026-142721 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142721) |
| CVE-2026-142724 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142724) |
| CVE-2026-142726 | Active Directory Domain Services Elevation of Privilege Vulnerability | Windows Active Directory | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142726) |
| CVE-2026-142728 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142728) |
| CVE-2026-142750 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142750) |
| CVE-2026-142751 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142751) |
| CVE-2026-142752 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142752) |
| CVE-2026-142753 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142753) |
| CVE-2026-142754 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142754) |
| CVE-2026-142760 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142760) |
| CVE-2026-144360 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144360) |
| CVE-2026-144361 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144361) |
| CVE-2026-144363 | Windows VBScript Engine Remote Code Execution Vulnerability | VBScript | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144363) |
| CVE-2026-144377 | Microsoft UxTheme Library (uxtheme.dll) Elevation of Privilege Vulnerability | Microsoft UxTheme Library (uxtheme.dll) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144377) |
| CVE-2026-145263 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145263) |
| CVE-2026-145283 | Windows Kernel-Mode Drivers Elevation of Privilege Vulnerability | Windows Kernel-Mode Drivers | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145283) |
| CVE-2026-145285 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145285) |
| CVE-2026-145303 | Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | Windows Quality of Service (QoS) Packet Scheduler | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145303) |
| CVE-2026-145308 | Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | Windows Quality of Service (QoS) Packet Scheduler | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145308) |
| CVE-2026-145311 | Windows Remote POS Driver Elevation of Privilege Vulnerability | Windows Remote POS Driver | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145311) |
| CVE-2026-145325 | Windows Link Layer Topology Discovery Protocol Elevation of Privilege Vulnerability | Windows Link Layer Topology Discovery Protocol | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145325) |
| CVE-2026-145698 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145698) |
| CVE-2026-145701 | Windows Network Connectivity Assistant Service Elevation of Privilege Vulnerability | Windows Network Connectivity Assistant Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145701) |
| CVE-2026-145702 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145702) |
| CVE-2026-145707 | Windows Push Notifications Elevation of Privilege Vulnerability | Windows Push Notifications | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145707) |
| CVE-2026-145713 | Microsoft AutoUpdate (MAU) Elevation of Privilege Vulnerability | Microsoft AutoUpdate (MAU) | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145713) |
| CVE-2026-81965 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81965) |
| CVE-2026-81966 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81966) |
| CVE-2026-81967 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81967) |
| CVE-2026-81968 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81968) |
| CVE-2026-81970 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81970) |
| CVE-2026-85937 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85937) |
| CVE-2026-85944 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85944) |
| CVE-2026-87703 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-87703) |
| CVE-2026-95967 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-95967) |
| CVE-2026-96170 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96170) |
| CVE-2026-96221 | Windows Assigned Access Elevation of Privilege Vulnerability | Windows Assigned Access | Important | 7.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96221) |
| CVE-2026-122285 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122285) |
| CVE-2026-122768 | Windows Devices Human Interface Elevation of Privilege Vulnerability | Windows Devices Human Interface | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122768) |
| CVE-2026-122848 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122848) |
| CVE-2026-122852 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122852) |
| CVE-2026-122862 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122862) |
| CVE-2026-122873 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122873) |
| CVE-2026-122896 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122896) |
| CVE-2026-125540 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125540) |
| CVE-2026-125594 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125594) |
| CVE-2026-128258 | Windows Mobile Broadband Elevation of Privilege Vulnerability | Windows Mobile Broadband | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128258) |
| CVE-2026-128316 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128316) |
| CVE-2026-128317 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128317) |
| CVE-2026-128318 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128318) |
| CVE-2026-134080 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134080) |
| CVE-2026-134084 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134084) |
| CVE-2026-135312 | Windows Narrator Elevation of Privilege Vulnerability | Windows Narrator | Important | 6.8 | no | yes | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135312) |
| CVE-2026-137206 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137206) |
| CVE-2026-137215 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137215) |
| CVE-2026-137216 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137216) |
| CVE-2026-139916 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139916) |
| CVE-2026-139923 | Windows Kernel Remote Code Execution Vulnerability | Windows Kernel | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139923) |
| CVE-2026-142665 | Windows Smart Card Remote Code Execution Vulnerability | Windows Smart Card | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142665) |
| CVE-2026-142673 | Windows Fast FAT Driver Remote Code Execution Vulnerability | Windows Fast FAT Driver | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142673) |
| CVE-2026-142715 | Windows Universal Disk Format File System Driver (UDFS) Remote Code Execution Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142715) |
| CVE-2026-142729 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142729) |
| CVE-2026-142739 | Windows Kernel Remote Code Execution Vulnerability | Windows Kernel | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142739) |
| CVE-2026-144374 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144374) |
| CVE-2026-144379 | Windows Kernel Remote Code Execution Vulnerability | Windows Kernel | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144379) |
| CVE-2026-145306 | Windows Storage Remote Code Execution Vulnerability | Windows Storage | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145306) |
| CVE-2026-145310 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145310) |
| CVE-2026-145329 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145329) |
| CVE-2026-145336 | Remote Desktop Client Spoofing Vulnerability | Remote Desktop Client | Important | 6.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145336) |
| CVE-2026-122583 | Windows Compressed Folder Elevation of Privilege Vulnerability | Windows Compressed Folder | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122583) |
| CVE-2026-122731 | NXT OS Security Feature Bypass Vulnerability | NXT OS | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122731) |
| CVE-2026-122815 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122815) |
| CVE-2026-122931 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122931) |
| CVE-2026-127950 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127950) |
| CVE-2026-127964 | Windows Private Character Editor Elevation of Privilege Vulnerability | Windows Private Character Editor | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127964) |
| CVE-2026-128188 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128188) |
| CVE-2026-128267 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128267) |
| CVE-2026-129195 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129195) |
| CVE-2026-134145 | PowerShellGet Elevation of Privilege Vulnerability | PowerShellGet | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134145) |
| CVE-2026-142680 | Windows Private Character Editor Elevation of Privilege Vulnerability | Windows Private Character Editor | Important | 6.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142680) |
| CVE-2026-122548 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122548) |
| CVE-2026-122578 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122578) |
| CVE-2026-122582 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122582) |
| CVE-2026-122586 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122586) |
| CVE-2026-122625 | Windows DNS Elevation of Privilege Vulnerability | Role: DNS Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122625) |
| CVE-2026-122723 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122723) |
| CVE-2026-122724 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122724) |
| CVE-2026-122733 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122733) |
| CVE-2026-122763 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122763) |
| CVE-2026-122766 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122766) |
| CVE-2026-122774 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122774) |
| CVE-2026-122795 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122795) |
| CVE-2026-122859 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122859) |
| CVE-2026-122892 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122892) |
| CVE-2026-124108 | Windows Problem Steps Recorder Remote Code Execution Vulnerability | Windows Problem Steps Recorder | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124108) |
| CVE-2026-124140 | Windows Problem Steps Recorder Remote Code Execution Vulnerability | Windows Problem Steps Recorder | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124140) |
| CVE-2026-124236 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124236) |
| CVE-2026-125467 | Windows EAPHost Service Elevation of Privilege Vulnerability | Windows EAPHost Service | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125467) |
| CVE-2026-125509 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125509) |
| CVE-2026-125575 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125575) |
| CVE-2026-128177 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128177) |
| CVE-2026-130132 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130132) |
| CVE-2026-130200 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130200) |
| CVE-2026-130203 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130203) |
| CVE-2026-131675 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131675) |
| CVE-2026-133372 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133372) |
| CVE-2026-133388 | SQL Server Remote Code Execution Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133388) |
| CVE-2026-134073 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134073) |
| CVE-2026-134074 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134074) |
| CVE-2026-134075 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134075) |
| CVE-2026-134090 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134090) |
| CVE-2026-134147 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134147) |
| CVE-2026-134150 | Microsoft Local Security Authority (LSA) Server Elevation of Privilege Vulnerability | Microsoft Local Security Authority Server (lsasrv) | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134150) |
| CVE-2026-135346 | Windows Storport Miniport Driver Elevation of Privilege Vulnerability | Windows Storport Miniport Driver | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135346) |
| CVE-2026-137229 | Windows Enhanced Storage Elevation of Privilege Vulnerability | Windows Enhanced Storage | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137229) |
| CVE-2026-142666 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142666) |
| CVE-2026-142667 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142667) |
| CVE-2026-142723 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142723) |
| CVE-2026-142733 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142733) |
| CVE-2026-144376 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144376) |
| CVE-2026-145264 | Windows HID Telephony Driver Remote Code Execution Vulnerability | Windows HID Telephony Driver | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145264) |
| CVE-2026-145267 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145267) |
| CVE-2026-145287 | Windows Remote POS Driver Elevation of Privilege Vulnerability | Windows Remote POS Driver | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145287) |
| CVE-2026-145307 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145307) |
| CVE-2026-66823 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-66823) |
| CVE-2026-105019 | Microsoft Windows Codecs Library Information Disclosure Vulnerability | Microsoft Windows Codecs Library | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105019) |
| CVE-2026-119926 | Windows Kerberos Denial of Service Vulnerability | Windows Kerberos | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119926) |
| CVE-2026-120781 | Azure CycleCloud Information Disclosure Vulnerability | Azure CycleCloud | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-120781) |
| CVE-2026-122620 | Windows DHCP Server Denial of Service Vulnerability | Windows DHCP Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122620) |
| CVE-2026-122637 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122637) |
| CVE-2026-122747 | Windows Installer Security Feature Bypass Vulnerability | Windows Installer | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122747) |
| CVE-2026-122753 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122753) |
| CVE-2026-122887 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122887) |
| CVE-2026-122960 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122960) |
| CVE-2026-122965 | Windows TCP/IP Denial of Service Vulnerability | Windows TCP/IP | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122965) |
| CVE-2026-122969 | Windows CloudStore Information Disclosure Vulnerability | Windows CloudStore | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122969) |
| CVE-2026-124122 | Windows Bind Filter Driver Security Feature Bypass Vulnerability | Windows Bind Filter Driver | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124122) |
| CVE-2026-124138 | Windows Internal System User Profile Tampering Vulnerability | Windows Internal System User Profile | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124138) |
| CVE-2026-124235 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124235) |
| CVE-2026-124239 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124239) |
| CVE-2026-125150 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125150) |
| CVE-2026-125528 | Windows Active Directory Denial of Service Vulnerability | Windows Active Directory | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125528) |
| CVE-2026-125576 | Windows CloudStore Information Disclosure Vulnerability | Windows CloudStore | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125576) |
| CVE-2026-126513 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126513) |
| CVE-2026-126524 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126524) |
| CVE-2026-126527 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126527) |
| CVE-2026-128158 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128158) |
| CVE-2026-128179 | Windows Cryptographic Services Information Disclosure Vulnerability | Windows Cryptographic Services | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128179) |
| CVE-2026-128192 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128192) |
| CVE-2026-128260 | Windows DNS Denial of Service Vulnerability | Windows DNS | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128260) |
| CVE-2026-128289 | Windows Win32K Denial of Service Vulnerability | Windows Win32K | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128289) |
| CVE-2026-128293 | Windows Console Driver Information Disclosure Vulnerability | Windows Console Driver | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128293) |
| CVE-2026-129215 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129215) |
| CVE-2026-130099 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130099) |
| CVE-2026-130111 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130111) |
| CVE-2026-130114 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130114) |
| CVE-2026-130115 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130115) |
| CVE-2026-130118 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130118) |
| CVE-2026-130126 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130126) |
| CVE-2026-130131 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130131) |
| CVE-2026-130139 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130139) |
| CVE-2026-130144 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130144) |
| CVE-2026-130180 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130180) |
| CVE-2026-130182 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130182) |
| CVE-2026-130184 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130184) |
| CVE-2026-130190 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130190) |
| CVE-2026-130192 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130192) |
| CVE-2026-130208 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130208) |
| CVE-2026-130211 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130211) |
| CVE-2026-130212 | Microsoft Office Access Information Disclosure Vulnerability | Microsoft Office Access | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130212) |
| CVE-2026-130226 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130226) |
| CVE-2026-130242 | Microsoft Office Information Disclosure Vulnerability | Microsoft Office | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130242) |
| CVE-2026-130247 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130247) |
| CVE-2026-130276 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130276) |
| CVE-2026-130282 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130282) |
| CVE-2026-130283 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130283) |
| CVE-2026-130292 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130292) |
| CVE-2026-132570 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132570) |
| CVE-2026-132576 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132576) |
| CVE-2026-132583 | Skype for Business Information Disclosure Vulnerability | Skype for Business | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132583) |
| CVE-2026-133374 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133374) |
| CVE-2026-133385 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133385) |
| CVE-2026-133389 | SQL Server Denial of Service Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133389) |
| CVE-2026-133390 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133390) |
| CVE-2026-133395 | SQL Server Denial of Service Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133395) |
| CVE-2026-134072 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134072) |
| CVE-2026-134101 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134101) |
| CVE-2026-134104 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134104) |
| CVE-2026-134111 | Azure SQL Database Information Disclosure Vulnerability | Azure SQL Database | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134111) |
| CVE-2026-134117 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134117) |
| CVE-2026-134119 | Azure SQL Database Information Disclosure Vulnerability | Azure SQL Database | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134119) |
| CVE-2026-134141 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134141) |
| CVE-2026-135334 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135334) |
| CVE-2026-135335 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135335) |
| CVE-2026-135339 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135339) |
| CVE-2026-135340 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135340) |
| CVE-2026-135341 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135341) |
| CVE-2026-135343 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135343) |
| CVE-2026-136581 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136581) |
| CVE-2026-137205 | Windows Client for NFS Information Disclosure Vulnerability | Windows Client for NFS | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137205) |
| CVE-2026-141658 | Microsoft Office Outlook Information Disclosure Vulnerability | Microsoft Office Outlook | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141658) |
| CVE-2026-141673 | Window Virtual Filtering Platform (VFP) Denial of Service Vulnerability | Windows Virtual Filtering Platform (VFP) | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141673) |
| CVE-2026-142670 | Windows SMB Client Denial of Service Vulnerability | Windows SMB Client | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142670) |
| CVE-2026-142725 | Windows SMB Server Information Disclosure Vulnerability | Windows SMB Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142725) |
| CVE-2026-144355 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144355) |
| CVE-2026-144356 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144356) |
| CVE-2026-144358 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144358) |
| CVE-2026-144364 | Windows App Client for Windows Desktop Information Disclosure Vulnerability | Windows Remote Desktop Services | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144364) |
| CVE-2026-145321 | Windows WinHTTP Spoofing Vulnerability | Windows WinHTTP | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145321) |
| CVE-2026-145332 | Windows Failover Cluster Denial of Service Vulnerability | Windows Failover Cluster | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145332) |
| CVE-2026-58648 | Microsoft SQL Server Denial of Service Vulnerability | SQL Server | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-58648) |
| CVE-2026-64918 | Microsoft Office Spoofing Vulnerability | Microsoft Office | Important | 6.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-64918) |
| CVE-2026-122684 | Windows Devices Human Interface Elevation of Privilege Vulnerability | Windows Devices Human Interface | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122684) |
| CVE-2026-122856 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122856) |
| CVE-2026-124121 | Windows PCI Bus Driver Elevation of Privilege Vulnerability | Windows PCI Bus Driver | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124121) |
| CVE-2026-125484 | Windows USB Serial Driver Remote Code Execution Vulnerability | Windows USB Serial Driver | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125484) |
| CVE-2026-125519 | Windows Fast FAT Driver Remote Code Execution Vulnerability | Windows Fast FAT Driver | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125519) |
| CVE-2026-134116 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134116) |
| CVE-2026-145274 | Windows Storage Port Driver Remote Code Execution Vulnerability | Windows Storage Port Driver | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145274) |
| CVE-2026-145275 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145275) |
| CVE-2026-145281 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145281) |
| CVE-2026-145317 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | Important | 6.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145317) |
| CVE-2026-122617 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122617) |
| CVE-2026-122915 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122915) |
| CVE-2026-124199 | Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | Windows Portable Device MTP Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124199) |
| CVE-2026-125517 | Windows Telephony Service Elevation of Privilege Vulnerability | Windows Telephony Service | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125517) |
| CVE-2026-127989 | Windows Device Association Service Elevation of Privilege Vulnerability | Windows Device Association Service | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127989) |
| CVE-2026-129202 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129202) |
| CVE-2026-130243 | Microsoft Authenticator Elevation of Privilege Vulnerability | Microsoft Authenticator | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130243) |
| CVE-2026-134157 | Windows Image Acquisition Elevation of Privilege Vulnerability | Windows Image Acquisition | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134157) |
| CVE-2026-135333 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135333) |
| CVE-2026-142669 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142669) |
| CVE-2026-144365 | Windows Hyper-V Information Disclosure Vulnerability | Windows Hyper-V | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144365) |
| CVE-2026-145266 | Windows Storage Port Driver Remote Code Execution Vulnerability | Windows Storage Port Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145266) |
| CVE-2026-145268 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145268) |
| CVE-2026-145269 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145269) |
| CVE-2026-145270 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145270) |
| CVE-2026-145271 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145271) |
| CVE-2026-145272 | Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | Windows Portable Device MTP Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145272) |
| CVE-2026-145273 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145273) |
| CVE-2026-145291 | Windows Point of Service Elevation of Privilege Vulnerability | Windows Point of Service | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145291) |
| CVE-2026-145292 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145292) |
| CVE-2026-145293 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145293) |
| CVE-2026-145294 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145294) |
| CVE-2026-145300 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145300) |
| CVE-2026-145319 | Windows Remote POS Driver Elevation of Privilege Vulnerability | Windows Remote POS Driver | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145319) |
| CVE-2026-145694 | Visual Studio Code Information Disclosure Vulnerability | Visual Studio Code | Important | 6.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145694) |
| CVE-2026-144375 | Windows RNDIS Tampering Vulnerability | Windows RNDIS | Important | 6.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144375) |
| CVE-2026-127945 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | Important | 6.0 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127945) |
| CVE-2026-122289 | Windows IKE Extension Information Disclosure Vulnerability | Windows IKE Extension | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122289) |
| CVE-2026-122507 | HTTP.sys Denial of Service Vulnerability | Windows HTTP.sys | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122507) |
| CVE-2026-122542 | Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122542) |
| CVE-2026-122752 | Windows DNS Denial of Service Vulnerability | Windows DNS | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122752) |
| CVE-2026-124112 | Azure Functions Spoofing Vulnerability | Azure Functions | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124112) |
| CVE-2026-125462 | Azure Storage Library Security Feature Bypass Vulnerability | Azure Storage Library | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125462) |
| CVE-2026-127973 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127973) |
| CVE-2026-128002 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128002) |
| CVE-2026-128167 | Windows DHCP Server Denial of Service Vulnerability | Windows DHCP Server | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128167) |
| CVE-2026-128253 | Windows Defender Firewall Service Security Feature Bypass Vulnerability | Windows Defender Firewall Service | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128253) |
| CVE-2026-128288 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128288) |
| CVE-2026-128309 | Server for NFS Denial of Service Vulnerability | Windows Server for NFS | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128309) |
| CVE-2026-132571 | Microsoft Exchange Server Information Disclosure Vulnerability | Microsoft Exchange Server | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132571) |
| CVE-2026-133283 | SQL Server Denial of Service Vulnerability | SQL Server | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133283) |
| CVE-2026-133287 | .NET Information Disclosure Vulnerability | .NET | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133287) |
| CVE-2026-133288 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133288) |
| CVE-2026-133297 | ASP.NET Core Information Disclosure Vulnerability | ASP.NET Core | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133297) |
| CVE-2026-133301 | .NET Security Feature Bypass Vulnerability | .NET | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133301) |
| CVE-2026-134097 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134097) |
| CVE-2026-134118 | SQL Server Tampering Vulnerability | SQL Server | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134118) |
| CVE-2026-134151 | Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134151) |
| CVE-2026-134153 | Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134153) |
| CVE-2026-137209 | Server for NFS Denial of Service Vulnerability | Windows Server for NFS | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137209) |
| CVE-2026-137214 | Windows Work Folder Service Information Disclosure Vulnerability | Windows Work Folder Service | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137214) |
| CVE-2026-137219 | Microsoft Authentication Library (MSAL) for Node.js Information Disclosure Vulnerability | Microsoft Authentication Library (MSAL) for Node.js | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137219) |
| CVE-2026-137220 | Windows Routing and Remote Access Service (RRAS) Denial of Service Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137220) |
| CVE-2026-142716 | Windows HTTP Protocol Stack Denial of Service Vulnerability | Windows HTTP Protocol Stack | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142716) |
| CVE-2026-145297 | Windows Internet Information Services Information Disclosure Vulnerability | Windows Internet Information Services | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145297) |
| CVE-2026-145708 | Microsoft QUIC Denial of Service Vulnerability | Microsoft QUIC | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145708) |
| CVE-2026-88108 | Windows Message Queuing Denial of Service Vulnerability | Windows Message Queuing | Important | 5.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-88108) |
| CVE-2026-122592 | Windows Remote Assistance Security Feature Bypass Vulnerability | Windows Remote Assistance | Important | 5.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122592) |
| CVE-2026-124098 | Windows Connect Now Service Information Disclosure Vulnerability | Windows Connect Now Service | Important | 5.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124098) |
| CVE-2026-134112 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 5.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134112) |
| CVE-2026-122689 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | Important | 5.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122689) |
| CVE-2026-124084 | Windows Named Pipe File System Information Disclosure Vulnerability | Windows Named Pipe File System | Important | 5.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124084) |
| CVE-2026-134161 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | Important | 5.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134161) |
| CVE-2026-145288 | Windows Graphics Kernel Denial of Service Vulnerability | Windows Graphics Kernel | Important | 5.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145288) |
| CVE-2026-119915 | Windows Input System Information Disclosure Vulnerability | Windows Input System | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119915) |
| CVE-2026-122480 | Windows Connected Devices Platform Service Information Disclosure Vulnerability | Windows Connected Devices Platform Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122480) |
| CVE-2026-122488 | Microsoft Graphics Component Information Disclosure Vulnerability | Microsoft Graphics Component | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122488) |
| CVE-2026-122508 | Windows Security Center Tampering Vulnerability | Windows Security Center | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122508) |
| CVE-2026-122512 | Windows Client for NFS Information Disclosure Vulnerability | Windows Client for NFS | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122512) |
| CVE-2026-122513 | Windows Local Security Authority (LSA) Denial of Service Vulnerability | Windows Local Security Authority (LSA) | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122513) |
| CVE-2026-122523 | Windows Update Stack Information Disclosure Vulnerability | Windows Update Stack | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122523) |
| CVE-2026-122533 | Windows Update Stack Denial of Service Vulnerability | Windows Update Stack | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122533) |
| CVE-2026-122536 | Windows COM Information Disclosure Vulnerability | Windows COM | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122536) |
| CVE-2026-122546 | Windows User Manager Service Information Disclosure Vulnerability | Windows User Manager Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122546) |
| CVE-2026-122550 | Client Server Run-Time Subsystem (CSRSS) Information Disclosure Vulnerability | Client Server Run-time Subsystem (CSRSS) | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122550) |
| CVE-2026-122554 | Windows Hello Elevation of Privilege Vulnerability | Windows Hello | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122554) |
| CVE-2026-122595 | Windows Encrypting File System (EFS) Information Disclosure Vulnerability | Windows Encrypting File System (EFS) | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122595) |
| CVE-2026-122619 | Windows Program Compatibility Assistant Service Information Disclosure Vulnerability | Windows Program Compatibility Assistant Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122619) |
| CVE-2026-122633 | Windows Event Logging Service Information Disclosure Vulnerability | Windows Event Logging Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122633) |
| CVE-2026-122634 | Windows Cabinet File API Information Disclosure Vulnerability | Windows Cabinet File API | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122634) |
| CVE-2026-122691 | Windows Installer Information Disclosure Vulnerability | Windows Installer | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122691) |
| CVE-2026-122759 | Windows Mobile Device Management Security Feature Bypass Vulnerability | Windows Mobile Device Management | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122759) |
| CVE-2026-122761 | Win32k Information Disclosure Vulnerability | Windows Win32K | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122761) |
| CVE-2026-122764 | Windows Event Logging Service Information Disclosure Vulnerability | Windows Event Logging Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122764) |
| CVE-2026-122838 | Windows CNG Key Isolation Service Information Disclosure Vulnerability | Windows CNG Key Isolation Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122838) |
| CVE-2026-122869 | Windows Cloud Files Mini Filter Driver Information Disclosure Vulnerability | Windows Cloud Files Mini Filter Driver | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122869) |
| CVE-2026-122882 | Windows Camera Frame Server Monitor Information Disclosure Vulnerability | Windows Camera Frame Server Monitor | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122882) |
| CVE-2026-122902 | Windows Overlay Filter Information Disclosure Vulnerability | Windows Overlay Filter | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122902) |
| CVE-2026-122952 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122952) |
| CVE-2026-122968 | Windows Compatibility Inventory Service Information Disclosure Vulnerability | Windows Compatibility Inventory Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122968) |
| CVE-2026-124082 | Windows Device Query Broker Information Disclosure Vulnerability | Windows Device Query Broker | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124082) |
| CVE-2026-124089 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124089) |
| CVE-2026-124104 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124104) |
| CVE-2026-124143 | Console Window Host Information Disclosure Vulnerability | Console Window Host | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124143) |
| CVE-2026-124160 | Windows Mobile Device Management Information Disclosure Vulnerability | Windows Mobile Device Management | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124160) |
| CVE-2026-124167 | Windows USB Driver Information Disclosure Vulnerability | Windows USB Driver | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124167) |
| CVE-2026-124180 | RPC Runtime Information Disclosure Vulnerability | RPC Runtime | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124180) |
| CVE-2026-124201 | Windows Portable Device File System Driver Information Disclosure Vulnerability | Windows Portable Device File System Driver | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124201) |
| CVE-2026-124204 | Windows Hello Information Disclosure Vulnerability | Windows Hello | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124204) |
| CVE-2026-125481 | Windows Event Collector Service Information Disclosure Vulnerability | Windows Event Collector Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125481) |
| CVE-2026-125498 | Windows Client/Server Runtime Subsystem Information Disclosure Vulnerability | Windows Client/Server Runtime Subsystem | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125498) |
| CVE-2026-125501 | Windows TCP/IP Information Disclosure Vulnerability | Windows TCP/IP | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125501) |
| CVE-2026-125511 | Microsoft Windows App Store Information Disclosure Vulnerability | Microsoft Windows App Store | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125511) |
| CVE-2026-125537 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125537) |
| CVE-2026-125543 | Windows Universal Disk Format File System Driver (UDFS) Information Disclosure Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125543) |
| CVE-2026-125577 | Windows User Manager Service Information Disclosure Vulnerability | Windows User Manager Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125577) |
| CVE-2026-125580 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125580) |
| CVE-2026-126512 | Windows Overlay Filter Information Disclosure Vulnerability | Windows Overlay Filter | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126512) |
| CVE-2026-126529 | Windows Web Threat Defense User Service Tampering Vulnerability | Windows Web Threat Defense User Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126529) |
| CVE-2026-126531 | Windows Projected File System Security Feature Bypass Vulnerability | Windows Projected File System | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126531) |
| CVE-2026-127942 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127942) |
| CVE-2026-127967 | Windows Wi-Fi Direct Services Connection Manager Information Disclosure Vulnerability | Windows Wi-Fi Direct Services Connection Manager | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127967) |
| CVE-2026-127994 | Windows Event Logging Service Tampering Vulnerability | Windows Event Logging Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127994) |
| CVE-2026-128174 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128174) |
| CVE-2026-128191 | Windows Overlay Filter Information Disclosure Vulnerability | Windows Overlay Filter | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128191) |
| CVE-2026-128252 | Windows EAPHost Service Information Disclosure Vulnerability | Windows EAPHost Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128252) |
| CVE-2026-128271 | Windows Storage Port Driver Denial of Service Vulnerability | Windows Storage Port Driver | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128271) |
| CVE-2026-128279 | Windows DNS Information Disclosure Vulnerability | Windows DNS | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128279) |
| CVE-2026-128298 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128298) |
| CVE-2026-128305 | Windows Distributed File System (DFS) Information Disclosure Vulnerability | Windows Distributed File System (DFS) | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128305) |
| CVE-2026-128306 | Windows NFC Class Extension Information Disclosure Vulnerability | Windows NFC Class Extension | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128306) |
| CVE-2026-130296 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130296) |
| CVE-2026-131674 | Windows Credential Manager Information Disclosure Vulnerability | Windows Credential Manager | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131674) |
| CVE-2026-131677 | Windows WLAN AutoConfig Service Information Disclosure Vulnerability | Windows WLAN Auto Config Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131677) |
| CVE-2026-134146 | Windows Remote Access Connection Manager Information Disclosure Vulnerability | Windows Remote Access Connection Manager | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134146) |
| CVE-2026-134155 | Windows Remote Access Connection Manager Information Disclosure Vulnerability | Windows Remote Access Connection Manager | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134155) |
| CVE-2026-134162 | Windows IP Routing Management Snapin Information Disclosure Vulnerability | Windows IP Routing Management Snapin | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134162) |
| CVE-2026-135307 | Windows Work Folders Information Disclosure Vulnerability | Windows Work Folders | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135307) |
| CVE-2026-135350 | Windows Remote Access Connection Manager Information Disclosure Vulnerability | Windows Remote Access Connection Manager | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135350) |
| CVE-2026-136566 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136566) |
| CVE-2026-137208 | Windows Telephony Service Information Disclosure Vulnerability | Windows Telephony Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137208) |
| CVE-2026-137228 | Windows Remote Access Connection Manager Tampering Vulnerability | Windows Remote Access Connection Manager | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137228) |
| CVE-2026-139913 | Windows Workstation Service Information Disclosure Vulnerability | Windows Workstation Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139913) |
| CVE-2026-142661 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142661) |
| CVE-2026-142668 | Windows Modern Device Management (MDM) Security Feature Bypass Vulnerability | Windows Modern Device Management (MDM) | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142668) |
| CVE-2026-142677 | Windows Portable Device MTP Driver Information Disclosure Vulnerability | Windows Portable Device MTP Driver | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142677) |
| CVE-2026-142743 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142743) |
| CVE-2026-142746 | Windows Universal Plug and Play (UPnP) Device Host Information Disclosure Vulnerability | Windows Universal Plug and Play (UPnP) Device Host | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142746) |
| CVE-2026-145277 | Windows Autopilot Security Feature Bypass Vulnerability | Windows Autopilot | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145277) |
| CVE-2026-145282 | Windows Mobile Device Management Tampering Vulnerability | Windows Mobile Device Management | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145282) |
| CVE-2026-145299 | Windows Shell Information Disclosure Vulnerability | Windows Shell | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145299) |
| CVE-2026-145322 | Windows Remote POS Driver Information Disclosure Vulnerability | Windows Remote POS Driver | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145322) |
| CVE-2026-145338 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145338) |
| CVE-2026-145339 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145339) |
| CVE-2026-145342 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145342) |
| CVE-2026-145692 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145692) |
| CVE-2026-145696 | Windows Host Guardian Service Tampering Vulnerability | Windows Host Guardian Service | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145696) |
| CVE-2026-145697 | Windows Storage Information Disclosure Vulnerability | Windows Storage | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145697) |
| CVE-2026-70180 | Win32k Information Disclosure Vulnerability | Windows Win32K | Important | 5.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70180) |
| CVE-2026-122773 | Windows Mark of the Web Security Feature Bypass Vulnerability | Windows Mark of the Web (MOTW) | Important | 5.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122773) |
| CVE-2026-125459 | Windows Mark of the Web Security Feature Bypass Vulnerability | Windows Mark of the Web (MOTW) | Important | 5.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125459) |
| CVE-2026-129201 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 5.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129201) |
| CVE-2026-129206 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 5.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129206) |
| CVE-2026-139921 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | Important | 5.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139921) |
| CVE-2026-122287 | Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | Windows IKE Extension | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122287) |
| CVE-2026-122293 | Windows TCP/IP Denial of Service Vulnerability | Windows TCP/IP | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122293) |
| CVE-2026-122814 | Windows TCP/IP Denial of Service Vulnerability | Windows TCP/IP | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122814) |
| CVE-2026-124244 | Microsoft SQL Server Denial of Service Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124244) |
| CVE-2026-125158 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125158) |
| CVE-2026-127969 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127969) |
| CVE-2026-128007 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128007) |
| CVE-2026-128157 | Windows App Client for Windows Desktop Information Disclosure Vulnerability | Windows Remote Desktop | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128157) |
| CVE-2026-128175 | Windows SMB Server Information Disclosure Vulnerability | Windows SMB Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128175) |
| CVE-2026-128184 | Telnet Client Denial of Service Vulnerability | Telnet Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128184) |
| CVE-2026-128255 | Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | Windows IKE Extension | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128255) |
| CVE-2026-128291 | Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | Windows IKE Extension | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128291) |
| CVE-2026-129211 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129211) |
| CVE-2026-130138 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130138) |
| CVE-2026-130264 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130264) |
| CVE-2026-133278 | Skype for Business Information Disclosure Vulnerability | Skype for Business | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133278) |
| CVE-2026-133291 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133291) |
| CVE-2026-133295 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133295) |
| CVE-2026-133299 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133299) |
| CVE-2026-133302 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133302) |
| CVE-2026-133393 | SQL Server Denial of Service Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133393) |
| CVE-2026-134085 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134085) |
| CVE-2026-134087 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134087) |
| CVE-2026-134088 | SQL Server Elevation of Privilege Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134088) |
| CVE-2026-134089 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134089) |
| CVE-2026-134120 | Azure SQL Database Denial of Service Vulnerability | Azure SQL Database | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134120) |
| CVE-2026-134156 | Windows App Client for Windows Desktop Denial of Service Vulnerability | Windows Remote Desktop Services | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134156) |
| CVE-2026-135317 | Windows App Client for Windows Desktop Information Disclosure Vulnerability | Remote Desktop Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135317) |
| CVE-2026-135318 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135318) |
| CVE-2026-135319 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135319) |
| CVE-2026-135325 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135325) |
| CVE-2026-137204 | Windows Message Queuing Information Disclosure Vulnerability | Windows Message Queuing | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137204) |
| CVE-2026-142745 | Windows SMB Client Denial of Service Vulnerability | Windows SMB Client | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142745) |
| CVE-2026-142757 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142757) |
| CVE-2026-144366 | Windows Hyper-V Information Disclosure Vulnerability | Windows Hyper-V | Important | 5.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144366) |
| CVE-2026-124245 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124245) |
| CVE-2026-133391 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133391) |
| CVE-2026-134082 | Azure SQL Managed Instance Information Disclosure Vulnerability | Azure SQL Managed Instance | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134082) |
| CVE-2026-134092 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134092) |
| CVE-2026-134099 | SQL Server Information Disclosure Vulnerability | SQL Server | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134099) |
| CVE-2026-135337 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135337) |
| CVE-2026-67649 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | Important | 4.9 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67649) |
| CVE-2026-105550 | Windows Maps Information Disclosure Vulnerability | Windows Maps | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105550) |
| CVE-2026-105576 | Windows CNG Key Isolation Service Information Disclosure Vulnerability | Windows CNG Key Isolation Service | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105576) |
| CVE-2026-122628 | Windows Fast FAT Driver Information Disclosure Vulnerability | Windows Fast FAT Driver | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122628) |
| CVE-2026-122635 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122635) |
| CVE-2026-122658 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122658) |
| CVE-2026-122746 | Windows Filtering Platform (WFP) Denial of Service Vulnerability | Windows Filtering Platform (WFP) | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122746) |
| CVE-2026-122841 | Windows CNG Key Isolation Service Information Disclosure Vulnerability | Windows CNG Key Isolation Service | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122841) |
| CVE-2026-122901 | Windows Local Security Authority Subsystem Service (LSASS) Information Disclosure Vulnerability | Windows Local Security Authority Subsystem Service (LSASS) | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122901) |
| CVE-2026-122904 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122904) |
| CVE-2026-122912 | Windows Group Policy Information Disclosure Vulnerability | Windows Group Policy | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122912) |
| CVE-2026-123397 | Windows User Profile Service Information Disclosure Vulnerability | Windows User Profile Service | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-123397) |
| CVE-2026-124087 | Microsoft User Experience Virtualization (UE-V) Information Disclosure Vulnerability | Microsoft User Experience Virtualization (UE-V) | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124087) |
| CVE-2026-124097 | Windows Camera Frame Server Information Disclosure Vulnerability | Windows Camera Frame Server | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124097) |
| CVE-2026-124161 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124161) |
| CVE-2026-127952 | Windows Connected User Experiences and Telemetry Information Disclosure Vulnerability | Windows Connected User Experiences and Telemetry | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127952) |
| CVE-2026-128295 | Windows Error Reporting Tampering Vulnerability | Windows Error Reporting | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128295) |
| CVE-2026-131682 | Windows PowerShell Security Feature Bypass Vulnerability | Windows PowerShell | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131682) |
| CVE-2026-134154 | Windows Remote Access API Information Disclosure Vulnerability | Windows Remote Access API | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134154) |
| CVE-2026-135302 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135302) |
| CVE-2026-135323 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135323) |
| CVE-2026-135324 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135324) |
| CVE-2026-139918 | Windows USB Audio Class driver (usbaudio.sys) Information Disclosure Vulnerability | Windows USB Audio Class driver (usbaudio.sys) | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139918) |
| CVE-2026-142682 | Windows Resilient File System (ReFS) Denial of Service Vulnerability | Windows Resilient File System (ReFS) | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142682) |
| CVE-2026-144373 | Windows Hello Denial of Service Vulnerability | Windows Hello | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144373) |
| CVE-2026-145289 | Windows Autopilot Security Feature Bypass Vulnerability | Windows Autopilot | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145289) |
| CVE-2026-145290 | Windows SMB Information Disclosure Vulnerability | Windows SMB | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145290) |
| CVE-2026-145691 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 4.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145691) |
| CVE-2026-122800 | Windows Encrypting File System (EFS) Information Disclosure Vulnerability | Windows Encrypting File System (EFS) | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122800) |
| CVE-2026-122824 | Windows USB Hub Driver Information Disclosure Vulnerability | Windows USB Hub Driver | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122824) |
| CVE-2026-122833 | Windows USB Hub Driver Information Disclosure Vulnerability | Windows USB Hub Driver | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122833) |
| CVE-2026-124092 | Windows PCI Bus Driver Information Disclosure Vulnerability | Windows PCI Bus Driver | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124092) |
| CVE-2026-128150 | Storage Spaces Controller Information Disclosure Vulnerability | Windows Storage Spaces Controller | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128150) |
| CVE-2026-130295 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130295) |
| CVE-2026-139914 | Windows NTFS Information Disclosure Vulnerability | Windows NTFS | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139914) |
| CVE-2026-142717 | Windows Universal Disk Format File System Driver (UDFS) Information Disclosure Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | Important | 4.6 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142717) |
| CVE-2026-124150 | Windows Hyper-V Security Feature Bypass Vulnerability | Windows Hyper-V | Important | 4.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124150) |
| CVE-2026-124123 | Windows TPM Security Feature Bypass Vulnerability | Windows TPM | Important | 4.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124123) |
| CVE-2026-125151 | Windows DNS Server Information Disclosure Vulnerability | Role: DNS Server | Important | 4.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125151) |
| CVE-2026-137212 | Storage Spaces Controller Information Disclosure Vulnerability | Windows Storage Spaces Controller | Important | 4.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137212) |
| CVE-2026-122281 | Windows USB Driver Information Disclosure Vulnerability | Windows USB Driver | Important | 4.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122281) |
| CVE-2026-125490 | Windows EAP-TTLS Information Disclosure Vulnerability | Windows EAP-TTLS | Important | 4.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125490) |
| CVE-2026-130221 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | Important | 4.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130221) |
| CVE-2026-130294 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | Important | 4.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130294) |
| CVE-2026-122749 | Windows DNS Information Disclosure Vulnerability | Windows DNS | Important | 4.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122749) |
| CVE-2026-145276 | Windows Media Information Disclosure Vulnerability | Windows Media | Important | 3.8 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145276) |
| CVE-2026-133296 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | Important | 3.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133296) |
| CVE-2026-122562 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 3.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122562) |
| CVE-2026-125465 | Windows Brokering File System Security Feature Bypass Vulnerability | Windows Brokering File System | Important | 3.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125465) |
| CVE-2026-142720 | Windows Workstation Service Security Feature Bypass Vulnerability | Windows Workstation Service | Important | 3.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142720) |
| CVE-2026-145340 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 3.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145340) |
| CVE-2026-145341 | Visual Studio Information Disclosure Vulnerability | Visual Studio | Important | 3.3 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145341) |
| CVE-2026-122967 | Windows DNS Denial of Service Vulnerability | Windows DNS | Important | 3.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122967) |
| CVE-2026-145280 | Windows Routing and Remote Access Service (RRAS) Information Disclosure Vulnerability | Windows Routing and Remote Access Service (RRAS) | Important | 3.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145280) |
| CVE-2026-133378 | SQL Server Tampering Vulnerability | SQL Server | Important | 2.7 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133378) |
| CVE-2026-122834 | Windows WinHTTP Tampering Vulnerability | Windows WinHTTP | Important | 2.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122834) |
| CVE-2026-125599 | Windows Internet (wininet.dll) Tampering Vulnerability | Windows Internet (wininet.dll) | Important | 2.5 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125599) |
| CVE-2026-126523 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | Important | 2.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126523) |
| CVE-2026-141573 | Microsoft Office Project Server Spoofing Vulnerability | Microsoft Office Project | Important | 2.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141573) |
| CVE-2026-145265 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | Important | 2.4 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145265) |
| CVE-2026-145262 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | Important | 2.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145262) |
| CVE-2026-145278 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | Important | 2.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145278) |
| CVE-2026-145279 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | Important | 2.1 | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145279) |
| CVE-2026-118738 | .NET Spoofing Vulnerability | .NET Core | Important | null | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118738) |
| CVE-2026-122185 | Microsoft QUIC Spoofing Vulnerability | Microsoft QUIC | Important | null | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122185) |
| CVE-2026-122187 | Microsoft QUIC Spoofing Vulnerability | Microsoft QUIC | Important | null | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122187) |
| CVE-2026-145337 | Remote Desktop Client Spoofing Vulnerability | Remote Desktop Client | Important | null | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145337) |

Key CVEs:

- Patch first: CVE-2026-142748 (.NET Framework, NemesIIS — now targeted by a self-propagating worm reported 16 December) and CVE-2026-105519 (IIS, out-of-band 10 December) are both exploited and require separate updates plus a server restart.
- Two more exploited flaws have no downloadable update: CVE-2026-139934 (Azure API Management Classic tier; rotate exposed credentials and check Service Health MZK9-GH0) and CVE-2026-145693 (Exchange Server; apply emergency mitigation and the December security update after CU1).
- Among unexploited Critical bugs requiring customer action, SharePoint CVE-2026-130196 (CVSS 9.8, Exploitation More Likely) is fixed by KB5002953. Separately, MSRC noted evidence of exploitation in CVE-2026-145705 on 16 December while its CVRF exploited flag remains No.

## CVE spotlight

Five December 2026 Microsoft CVEs. Ranked from MSRC CVRF data for December 2026 Microsoft-CNA CVEs: exploited first; then CVEs where MSRC marks Customer Action Required = Yes (a patch, update or configuration change), ahead of those MSRC says are fixed in the service with no customer action; then MSRC severity, Critical before Important (a CVE rated differently per product counts at its highest severity); then highest CVSS base score. MSRC's own severity rating leads CVSS because this feed follows Microsoft's assessment. Ties are broken by MSRC exploitability assessment (Exploitation Detected, then More Likely, then Less Likely, then none), then having a downloadable security update, then the lower CVE number. All facts are from the MSRC CVRF; guidance comes only from Microsoft's update and FAQ text and known-issues checks on each recommended KB support page.

### 1. CVE-2026-142748: Exploited .NET Framework flaw hits IIS web apps

.NET Framework Remote Code Execution Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required yes, exploited yes, publicly disclosed no, MSRC exploitability: Exploitation More Likely.

This bug, nicknamed NemesIIS, sits in the ASP.NET runtime compilation pipeline of .NET Framework. An unauthenticated attacker can send a crafted request to an app that allows runtime compilation and run code with that app's permissions. MSRC confirmed active exploitation on 9 December, and on 16 December Microsoft Threat Intelligence reported a self-propagating worm exploiting this flaw alongside new Defender detections and IOCs. Third-party apps and frameworks using the same pipeline can also be affected, while .NET 5 and later and .NET Core are not. On 23 December, MSRC said it had corrected metadata that prevented the December updates from being offered to Hyper-V systems.

Why it matters:
- Microsoft has observed attacks, and the flaw needs no sign-in or user interaction.
- Microsoft Threat Intelligence links exploitation to the ARTEX framework and post-breach activity on IIS servers.
- Any web server running .NET Framework apps is in scope, not only Microsoft ASP.NET sites.

What to do (Microsoft guidance):
- Install the 8 December 2026 .NET Framework security update for each Windows and Windows Server version (for example KB5137282 on Windows 11 24H2 and 25H2, KB5134786 on Windows Server 2016), then restart.
- Check Hyper-V systems that had not received the December updates before Microsoft corrected the update offering on 23 December.
- Cover third-party web apps and frameworks on .NET Framework too, because MSRC says anything using the runtime compilation pipeline could be affected.
- Also install the separate 10 December IIS out-of-band update for CVE-2026-105519; MSRC says that update does not include this .NET fix.
- Known issues: the Microsoft support pages checked on 29 December 2026 for all twelve .NET KBs listed here (KB5138063, KB5134786, KB5137282-KB5137299) report no known issues.

Affected products: Microsoft .NET Framework 3.5, 4.6.2-4.7.2, 4.8 and 4.8.1 on supported Windows 10, Windows 11 and Windows Server versions

Fix: [KB5138063 support article](https://support.microsoft.com/help/5138063), [KB5134786 support article](https://support.microsoft.com/help/5134786), [KB5137290 support article](https://support.microsoft.com/help/5137290), [KB5137289 support article](https://support.microsoft.com/help/5137289), [KB5137288 support article](https://support.microsoft.com/help/5137288), [KB5137287 support article](https://support.microsoft.com/help/5137287), [KB5137285 support article](https://support.microsoft.com/help/5137285), [KB5137282 support article](https://support.microsoft.com/help/5137282), [KB5137299 support article](https://support.microsoft.com/help/5137299), [KB5137284 support article](https://support.microsoft.com/help/5137284), [KB5137295 support article](https://support.microsoft.com/help/5137295), [KB5137297 support article](https://support.microsoft.com/help/5137297)

Sources: [MSRC Security Update Guide: CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748), [MSRC blog: Customer guidance for the out-of-band IIS security update CVE-2026-105519](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519), [Microsoft Security Blog: Critical ASP.NET and IIS vulnerabilities](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)

Items: CVE-2026-142748, r01

### 2. CVE-2026-139934: Exploited APIM flaw still needs credential rotation

Azure API Management Elevation of Privilege Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), severity Critical, impact Elevation of Privilege, customer action required yes, exploited yes, publicly disclosed no, MSRC exploitability: Exploitation Less Likely.

This elevation-of-privilege bug affects Azure API Management classic tiers. Microsoft marks it exploited and says crafted network requests could allow administrative operations, including secrets management. Microsoft fixed the platform on 19 November 2026, but that fix does not cancel credentials that were already exposed. Customers on classic Developer, Basic, Standard or Premium tiers still need to check exposure and rotate secrets.

Why it matters:
- Microsoft has detected exploitation, and customer action is still required after the platform fix.
- Exposed secrets can open other systems those credentials reach.

What to do (Microsoft guidance):
- Review the Azure Service Health notices for tracking ID MZK9-GH0 (21 and 24 November 2026) for exposure criteria and recommended actions.
- For exposed classic instances, rotate credentials and secrets stored in APIM and the Key Vault secrets that APIM references, then investigate unexpected activity where those secrets grant access.
- Secrets already rotated after either Service Health notice do not need another rotation; v2 and Consumption tiers are not affected.
- No downloadable security update is listed, so no KB is recommended and no KB known-issues check applies.

Affected products: Azure API Management (classic tiers)

Fix: none to install (no downloadable KB listed)

Sources: [MSRC Security Update Guide: CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)

Items: CVE-2026-139934

### 3. CVE-2026-145693: Exploited Exchange spoofing through Outlook on the web

Microsoft Exchange Server Spoofing Vulnerability. CVSS 9.3 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N/E:F/RL:O/RC:C`), severity Critical, impact Spoofing, customer action required yes, exploited yes, publicly disclosed no, MSRC exploitability: Exploitation Detected.

This cross-site scripting spoofing bug affects Exchange Server Subscription Edition and is marked exploited. A crafted email can run script in the session of a user who opens it in Outlook on the web, letting the attacker read or send mail as that user. Microsoft offers an emergency mitigation rather than a permanent update. On 10 December MSRC added that servers moved to Exchange SE Cumulative Update 1 must then install the December 2026 security update.

Why it matters:
- Microsoft has detected exploitation, and customer action is required.
- Installing CU1 alone does not protect a server, according to the new MSRC FAQ.

What to do (Microsoft guidance):
- Use the Exchange Emergency Mitigation Service on Exchange SE servers updated to June 2026 or later, and confirm the mitigation with Exchange Health Checker.
- If the EM Service cannot be used, run the Exchange On-premises Mitigation Tool specifying CVE-2026-42897; servers still carrying that mitigation are already covered.
- If you install Exchange SE CU1, install the December 2026 security update afterwards, as the MSRC FAQ and Exchange blog describe.
- The mitigation does not protect OWA in Internet Explorer or Edge IE mode. MSRC lists no KB for this CVE, so no KB known-issues check applies.

Affected products: Microsoft Exchange Server Subscription Edition RTM

Fix: none to install (no downloadable KB listed)

Sources: [MSRC Security Update Guide: CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693), [Exchange Team Blog: Released Exchange Subscription Edition (SE) Cumulative Update 1](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076)

Items: CVE-2026-145693

### 4. CVE-2026-105519: Exploited IIS flaw fixed by out-of-band update

Internet Information Services (IIS) Remote Code Execution Vulnerability. CVSS 8.1 (`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required yes, exploited yes, publicly disclosed yes, MSRC exploitability: Exploitation Detected.

Microsoft released out-of-band Windows updates on 10 December for this IIS flaw, which is exploited and publicly disclosed. An unauthenticated attacker can send a crafted request to an IIS app; impact ranges from bypassing access rules to remote code execution in the worst case. Exploitation needs an app that uses ASP.NET Forms authentication or URL-based authorization. On 11 December MSRC added Visual Studio 2017 to 2026 as affected.

Why it matters:
- It is exploited and publicly disclosed, and needs no sign-in or user interaction.
- It is separate from the .NET Framework fix for CVE-2026-142748, so both updates are needed.
- Several of the out-of-band KBs carry known issues that can affect rollout.

What to do (Microsoft guidance):
- Install the out-of-band update for each Windows version (KB5143579, KB5143578, KB5143583, KB5143582, KB5143581, KB5143584, KB5143580, or hotpatch KB5143587 or KB5143588) and restart; you are not protected until the restart.
- Update Visual Studio 2017, 2019, 2022 and 2026 installations as well, using their release notes.
- The Bluetooth issue was fixed by later updates, including KB5143899 and KB5143901; those pages list other known issues below.
- Known issues: KB5143579 lists Bluetooth hands-free calling failures, unreadable Autodesk Desktop Connector files, high CPU usage and slow sign-in with the November 2026 update, and installation error 0x800f081f.
- Known issues: KB5143578 lists Bluetooth hands-free calling failures and high CPU usage and slow sign-in with the November 2026 update.
- Known issues: hotpatch KB5143587 lists Office apps crashing or failing to install, unreadable Autodesk Desktop Connector files, and printing failures with Forcepoint DLP Endpoint Agent; KB5143580 and KB5143584 list WSUS not displaying synchronization error details.
- Known issues: KB5143899 lists unreadable Autodesk Desktop Connector files, high CPU usage and slow sign-in, and installation error 0x800f081f; KB5143901 lists the Autodesk and high-CPU issues.
- KB5143581, KB5143582, KB5143583 and KB5143588 list no known issues.

Affected products: Windows 10 1607, 1809, 21H2 and 22H2; Windows 11 24H2, 25H2, 26H1 and 26H2; Windows Server 2016, 2019, 2022 and 2025; Visual Studio 2017 15.9, 2019 16.11, 2022 17.14, 2026 18.11 and 18.13

Fix: [KB5143581 support article](https://support.microsoft.com/help/5143581), [KB5143582 support article](https://support.microsoft.com/help/5143582), [KB5143583 support article](https://support.microsoft.com/help/5143583), [KB5143579 support article](https://support.microsoft.com/help/5143579), [KB5143587 support article](https://support.microsoft.com/help/5143587), [KB5143578 support article](https://support.microsoft.com/help/5143578), [KB5143584 support article](https://support.microsoft.com/help/5143584), [KB5143580 support article](https://support.microsoft.com/help/5143580), [KB5143588 support article](https://support.microsoft.com/help/5143588), [Visual Studio 2022 release history](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history), [Visual Studio 2026 release history](https://learn.microsoft.com/en-us/visualstudio/releases/2026/release-history)

Sources: [MSRC Security Update Guide: CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519), [MSRC blog: Customer guidance for the out-of-band IIS security update CVE-2026-105519](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)

Items: CVE-2026-105519, r01

### 5. CVE-2026-130196: SharePoint deserialization bug allows remote code execution

Microsoft Office SharePoint Remote Code Execution Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:U/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required yes, exploited no, publicly disclosed no, MSRC exploitability: Exploitation More Likely.

Unsafe handling of untrusted data in SharePoint Server Subscription Edition could let an unauthenticated attacker run code over the network. Microsoft rates it Critical with CVSS 9.8 and assesses exploitation as more likely, though it is not marked exploited or disclosed. The fix is the December SharePoint update, KB5002953. The Preview Pane is not an attack vector.

Why it matters:
- Critical, CVSS 9.8, unauthenticated and reachable over the network.
- It is the highest-ranked December CVE that is not yet exploited and has a downloadable fix.

What to do (Microsoft guidance):
- Install KB5002953 on every SharePoint Server Subscription Edition farm server; MSRC marks customer action as required.
- The KB page says to install Workflow Manager update KB5002799 first if you use Workflow Manager, and to install the 8 December Windows and .NET updates on farm servers too.
- Known issues: the KB5002953 support page has no known-issues section. It notes that a July 13, 2027 update will remove SharePoint 2010 workflows and InfoPath support.

Affected products: Microsoft SharePoint Server Subscription Edition

Fix: [Security update KB5002953 (download)](https://www.microsoft.com/download/details.aspx?familyid=2c203b5e-c8ac-48e8-a234-63b6aa070999), [KB5002953 support article](https://support.microsoft.com/help/5002953)

Sources: [MSRC Security Update Guide: CVE-2026-130196](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130196)

Items: CVE-2026-130196


## Threat intelligence

Sources checked for 21-27 Dec 2026: Microsoft Security Blog, @MsftSecIntel and @msftsecresponse on X, the MSRC blog category page (https://www.microsoft.com/en-us/msrc/blog/category?cat=MSRC), Security Insider, the Microsoft Threat Intelligence Podcast, and MSRC advisories.
| id | cves | summary | link |
|---|---|---|---|
| t01 | - | Storm-3429 used stolen Ivanti integration credentials to map Entra tenants, search mailboxes for secrets and, in some cases, add credentials to other applications. | [link](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/) |
| t02 | - | Microsoft examined exposed attacker servers and found teams of AI agents sharing findings, adapting tactics and operating with limited human supervision. | [link](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/) |
| t03 | - | Reports growing abuse of agentic offensive frameworks besides ARTEX, including CyberStrikeAI, whose agents can plan and adapt attacks. | [link](https://x.com/MsftSecIntel/status/2135056358298828823) |
| t04 | - | Warns of a Storm-3429 campaign abusing credentials of Ivanti service principals and application integrations in Entra tenants. | [link](https://x.com/MsftSecIntel/status/2135135786915807389) |
| t05 | - | Links to Microsoft’s full Storm-3429 analysis with hunting queries, indicators and containment guidance. | [link](https://x.com/MsftSecIntel/status/2135580967657979919) |
| t06 | - | Describes Storm-3429 using valid application secrets to enumerate Entra tenants through Microsoft Graph and search mailboxes. | [link](https://x.com/MsftSecIntel/status/2135582499140927625) |
| t07 | - | Reports findings from hundreds of exposed attacker servers, including conversations, configurations and work files associated with agentic attacks. | [link](https://x.com/MsftSecIntel/status/2135865580137726251) |
| t08 | - | Encore episode in which researchers discuss how attackers use AI and where AI helps defenders with detection and triage. | [link](https://www.thecyberwire.com/podcasts/microsoft-threat-intelligence/61/notes) |

Details:

- t01: 2026-12-23 09:05 IST, Microsoft Security Blog; screenshot: [png](assets/blog-storm-3429-uses-aofs-and-targets-ivanti-integration-credentials-f.png); related: t04, t05, t06
- t02: 2026-12-24 03:52 IST, Microsoft Security Blog; screenshot: [png](assets/blog-behind-the-prompts-what-agentic-attackers-own-conversations-revea.png); related: t07
- t03: 2026-12-21 22:24 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2135056358298828823.png); what replies say: Replies were not retrieved.
- t04: 2026-12-22 03:40 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2135135786915807389.png); what replies say: Replies were not retrieved.; related: t01
- t05: 2026-12-23 09:09 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2135580967657979919.png); what replies say: Replies were not retrieved.; related: t01
- t06: 2026-12-23 09:15 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2135582499140927625.png); what replies say: A reply warned that rotating stolen integration credentials would not remove additional secrets created by the attacker.; related: t01
- t07: 2026-12-24 04:00 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2135865580137726251.png); what replies say: Replies focused on how inexpensive these automated attacks are and argued that defenders should limit agent permissions and monitor activity.; related: t02
- t08: 2026-12-23 13:35 IST, Microsoft Threat Intelligence Podcast

## Blogs

Posts already included in 2026-W51 are excluded (see Gaps).
| id | date (IST) | blog | title | theme | summary | asset |
|---|---|---|---|---|---|---|
| b01 | 2026-12-21 11:03 | Core Infrastructure and Security Blog (Tech Community) | [Automating Purview Custom Sensitive Information Type Creation from CSV with PowerShell](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/automating-purview-custom-sensitive-information-type-creation/ba-p/4584050) | Data security | Provides a PowerShell workflow that creates and imports Purview sensitive information types from a CSV file. | [png](assets/blog-automating-purview-custom-sensitive-information-type-creation-fro.png) |
| b02 | 2026-12-21 11:45 | Core Infrastructure and Security Blog (Tech Community) | [Creating an App ID-Scoped Purview DLP Policy and Rule with PowerShell](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/creating-an-app-id-scoped-purview-dlp-policy-and-rule-with/ba-p/4584058) | Data security | Walks through PowerShell creation of a Purview DLP policy limited to a specific application. | [png](assets/blog-creating-an-app-id-scoped-purview-dlp-policy-and-rule-with-powers.png) |
| b03 | 2026-12-21 22:30 | Microsoft Defender Blog (Tech Community) | [Best practices: Hunt for data loss prevention behaviors in Microsoft Defender](https://techcommunity.microsoft.com/t5/microsoft-defender-blog/best-practices-hunt-for-data-loss-prevention-behaviors-in/ba-p/4573838) | Data security | Describes a Defender default change that records Purview DLP matches as behaviors, and explains how analysts hunt for data-loss activity. | [png](assets/blog-best-practices-hunt-for-data-loss-prevention-behaviors-in-microso.png) |
| b04 | 2026-12-21 23:30 | Microsoft Security Community Blog (Tech Community) | [Your container isn't a cage: Securing AI agents on Kubernetes](https://techcommunity.microsoft.com/t5/microsoft-security-community/your-container-isn-t-a-cage-securing-ai-agents-on-kubernetes/ba-p/4583709) | AI & agent security | Explains why container boundaries alone may not contain AI agents on Kubernetes and why runtime monitoring and external policy enforcement are needed. | [png](assets/blog-your-container-isn-t-a-cage-securing-ai-agents-on-kubernetes.png) |
| b05 | 2026-12-22 04:43 | Microsoft Entra Blog (Tech Community) | [Holiday how-to, Part 2: Swap your VPN for Zero Trust access with Microsoft Entra Suite](https://techcommunity.microsoft.com/t5/microsoft-entra-blog/holiday-how-to-part-2-swap-your-vpn-for-zero-trust-access-with/ba-p/4583091) | Identity | Demonstrates replacing VPN access to a private application with Entra Private Access, phishing-resistant Conditional Access and real-time revocation. | [png](assets/blog-holiday-how-to-part-2-swap-your-vpn-for-zero-trust-access-with-mi.png) |
| b06 | 2026-12-22 23:27 | Microsoft Security Community Blog (Tech Community) | [Build real-world security skills with new Security Skilling Sessions](https://techcommunity.microsoft.com/t5/microsoft-security-community/build-real-world-security-skills-with-new-security-skilling/ba-p/4583015) | Security operations | Announces seven on-demand training sessions covering Sentinel, identity, data protection and other security operations tasks. | [png](assets/blog-build-real-world-security-skills-with-new-security-skilling-sessi.png) |
| b07 | 2026-12-23 08:13 | Microsoft Security Blog | [Defending against a critical JSON.parse vulnerability in Node.js](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/) | Vulnerability management | Microsoft explains defenses for critical Node.js flaw CVE-2026-143945 and urges upgrades; it had not observed exploitation as of 22 December. | [png](assets/blog-defending-against-a-critical-json-parse-vulnerability-in-node-js.png) |

Blog screenshots (top of each post, 1200x630):

**b01: Automating Purview Custom Sensitive Information Type Creation from CSV with PowerShell**

![b01](assets/blog-automating-purview-custom-sensitive-information-type-creation-fro.png)

**b02: Creating an App ID-Scoped Purview DLP Policy and Rule with PowerShell**

![b02](assets/blog-creating-an-app-id-scoped-purview-dlp-policy-and-rule-with-powers.png)

**b03: Best practices: Hunt for data loss prevention behaviors in Microsoft Defender**

![b03](assets/blog-best-practices-hunt-for-data-loss-prevention-behaviors-in-microso.png)

**b04: Your container isn't a cage: Securing AI agents on Kubernetes**

![b04](assets/blog-your-container-isn-t-a-cage-securing-ai-agents-on-kubernetes.png)

**b05: Holiday how-to, Part 2: Swap your VPN for Zero Trust access with Microsoft Entra Suite**

![b05](assets/blog-holiday-how-to-part-2-swap-your-vpn-for-zero-trust-access-with-mi.png)

**b06: Build real-world security skills with new Security Skilling Sessions**

![b06](assets/blog-build-real-world-security-skills-with-new-security-skilling-sessi.png)

**b07: Defending against a critical JSON.parse vulnerability in Node.js**

![b07](assets/blog-defending-against-a-critical-json-parse-vulnerability-in-node-js.png)

- b01: related: b02, b03
- b02: related: b01
- b03: change: default change; related: b01
- b07: related: x04

## What's new on Learn

Latest heading on each Step 5 product's official Learn page, with every entry under it. In-window is yes only for an exact day inside 21-27 Dec 2026 IST or a week whose Mon-Sun equals 21-27 Dec 2026.


### Microsoft Entra ID

Latest heading: **November 2026**. Screenshot: [png](assets/learn-microsoft-entra-id.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l01 | Public Preview - Hard deletion protection | 2026-11-01 (month) | Preview | - | Preview: stops critical Entra objects, such as Agent IDs, from being permanently deleted, leaving time to restore them. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---hard-deletion-protection) | no |
| l02 | Public Preview - Role-enabled group synchronization | 2026-11-01 (month) | Preview | - | Preview: cross-tenant sync can copy role-assignable security groups between Entra tenants without rebuilding them. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---role-enabled-group-synchronization) | no |
| l03 | Public Preview - Microsoft Entra Backup and Recovery Premium | 2026-11-01 (month) | Preview | - | Preview: Premium keeps daily identity backups for up to 30 days, versus 7 days on Standard, through Microsoft 365 Backup. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---microsoft-entra-backup-and-recovery-premium) | no |
| l07 | General Availability - Prevent unauthorized changes to Active Directory users and groups | 2026-11-01 (month) | GA | - | Generally available: designated Active Directory group membership can be changed only through Entra provisioning. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---prevent-unauthorized-changes-to-active-directory-users-and-groups) | no |
| l09 | Public Preview - PIM-only mode for Azure RBAC | 2026-11-01 (month) | Preview | - | Preview: Azure role assignments can be restricted so they are managed only through Privileged Identity Management. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---pim-only-mode-for-azure-rbac) | no |
| l10 | Public Preview - Activate eligible roles and connect to Azure resources from My Access | 2026-11-01 (month) | Preview | - | Preview: My Access lists active and eligible Azure resource roles and can open those resources through Cloud Shell. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---activate-eligible-roles-and-connect-to-azure-resources-from-my-access) | no |
| l11 | Public Preview - New PIM admin experience | 2026-11-01 (month) | Preview | - | Preview: PIM admin updates add a role-assignment blade, Bastion session recording and combined audit logs. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---new-pim-admin-experience) | no |
| l12 | Public Preview - Least-privilege role activation and role recommendations in PIM | 2026-11-01 (month) | Preview | - | Preview: users can activate a lower Azure role when policy allows, and can ask Security Copilot for a role recommendation. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---least-privilege-role-activation-and-role-recommendations-in-pim) | no |
| l13 | Public Preview - Just-in-time Azure resource access for agents and agent identities in PIM | 2026-11-01 (month) | Preview | - | Preview: agents can hold eligible Azure resource roles and activate them only when needed. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---just-in-time-azure-resource-access-for-agents-and-agent-identities-in-pim) | no |
| l14 | Public Preview - PIM for app roles | 2026-11-01 (month) | Preview | - | Preview: Privileged Identity Management extends to app roles defined in app registrations. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---pim-for-app-roles) | no |
| l15 | General Availability - PIM custom extensions | 2026-11-01 (month) | GA | - | Generally available: a custom REST API can check tickets or compliance rules during PIM activation, before or after approval. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---pim-custom-extensions) | no |
| l16 | Public Preview - Conditional Access policy plans | 2026-11-01 (month) | Preview | - | Preview: policy plans hold shared assignments and conditions, with rules for each access requirement, including agent templates. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---conditional-access-policy-plans) | no |
| l17 | Public Preview - Tenant governance relationship enhancements | 2026-11-01 (month) | Preview | - | Preview: tenant governance relationships can expire, renew, span multiple tiers, and be switched through delegated access. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---tenant-governance-relationship-enhancements) | no |
| l18 | Public Preview - Cross-tenant drift reporting | 2026-11-01 (month) | Preview | - | Preview: admins get one view of configuration drift across the tenants they govern. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---cross-tenant-drift-reporting) | no |
| l19 | Public Preview - Configuration deployments in Tenant Governance | 2026-11-01 (month) | Preview | - | Preview: a configuration baseline can be deployed to the home tenant or to governed tenants. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---configuration-deployments-in-tenant-governance) | no |
| l20 | Public Preview - Multitenant agent management with Microsoft Entra Tenant Governance | 2026-11-01 (month) | Preview | - | Preview: from the Microsoft 365 admin center, admins can inventory, add, block and review agents across governed tenants. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---multitenant-agent-management-with-microsoft-entra-tenant-governance) | no |
| l21 | Public Preview - Conditional Access support for account recovery and onboarding | 2026-11-01 (month) | Preview | - | Preview: Conditional Access can cover account recovery and identity-verified onboarding in Lifecycle Workflows. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---conditional-access-support-for-account-recovery-and-onboarding) | no |
| l22 | Public Preview - Require identity verification with Conditional Access | 2026-11-01 (month) | Preview | - | Preview: a Conditional Access grant can require a Verified ID credential and Face Check before access. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---require-identity-verification-with-conditional-access) | no |
| l23 | Public Preview - Government ID-based onboarding in Lifecycle Workflows | 2026-11-01 (month) | Preview | - | Preview: joiner workflows can check a new user's government ID through a verification partner before onboarding. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---government-id-based-onboarding-in-lifecycle-workflows) | no |
| l24 | Public Preview - Identity verification for risk remediation | 2026-11-01 (month) | Preview | - | Preview: risky users can be asked to complete identity verification, which can clear the risk. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---identity-verification-for-risk-remediation) | no |
| l25 | Public Preview - Credential provenance and identity verification status | 2026-11-01 (month) | Preview | - | Preview: admins can see whether a user's identity was verified and how supported credentials were registered. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---credential-provenance-and-identity-verification-status) | no |
| l26 | Public Preview - Register a passkey during account recovery | 2026-11-01 (month) | Preview | - | Preview: after identity verification, users can register a passkey in the same recovery session. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---register-a-passkey-during-account-recovery) | no |
| l30 | Public Preview - Native Authentication API version 2 and SDKs | 2026-11-01 (month) | Preview | - | Preview: Native Authentication API v2 and SDKs simplify building sign-up and sign-in into mobile and single-page apps. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---native-authentication-api-version-2-and-sdks) | no |
| l31 | Public Preview - Bring your own UX authentication | 2026-11-01 (month) | Preview | - | Preview: customers can host their own sign-in pages while External ID still enforces authentication and single sign-on. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---bring-your-own-ux-authentication) | no |
| l32 | Public Preview - Time-based one-time passcodes for external users | 2026-11-01 (month) | Preview | - | Preview: external tenants can use time-based one-time passcodes from Authenticator or another app as a second factor. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---time-based-one-time-passcodes-for-external-users) | no |
| l33 | Public Preview - External ID AI agent toolkit | 2026-11-01 (month) | Preview | - | Preview: skills for coding agents help onboard an app to External ID or move it to Native Authentication API v2. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---external-id-ai-agent-toolkit) | no |
| l34 | Public Preview - Self-service credential management APIs | 2026-11-01 (month) | Preview | - | Preview: signed-in customers can register passkeys and change passwords inside an app with delegated permissions. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---self-service-credential-management-apis) | no |
| l38 | General Availability - Microsoft MCP Server for IT Admins | 2026-11-01 (month) | GA | - | Generally available: AI agents can read and manage Entra data, and read Intune data, through natural language. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---microsoft-mcp-server-for-it-admins) | no |

### Entra ID Governance

Latest heading: **November 2026**. Screenshot: [png](assets/learn-microsoft-entra-id.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l04 | General Availability - Guest lifecycle policies in Lifecycle Workflows | 2026-11-01 (month) | GA | - | Generally available: tenant policies can disable or remove guest accounts that fail attestation, inactivity, access or sponsor checks. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---guest-lifecycle-policies-in-lifecycle-workflows) | no |
| l05 | General Availability - Guest sponsorship in My Account | 2026-11-01 (month) | GA | - | Generally available: sponsors can see and manage the guests they sponsor from My Account. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---guest-sponsorship-in-my-account) | no |
| l06 | Public Preview - User-centric access reviews for access packages | 2026-11-01 (month) | Preview | - | Preview: one user-centric review can cover access packages together with groups and apps, and a deny removes the assignment. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---user-centric-access-reviews-for-access-packages) | no |
| l08 | General Availability - Detect drift in access package entitlements | 2026-11-01 (month) | GA | - | Generally available: daily drift reports show where access-package entitlements differ from policy, and can realign them. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---detect-drift-in-access-package-entitlements) | no |
| l35 | Public Preview - MemberOf Next and Transitive Reports To in dynamic membership groups | 2026-11-01 (month) | Preview | - | Preview: dynamic groups can include members of other groups, or a manager's full reporting chain. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---memberof-next-and-transitive-reports-to-in-dynamic-membership-groups) | no |
| l36 | General Availability - Relative time-based triggers in Lifecycle Workflows | 2026-11-01 (month) | GA | - | Generally available: workflows can run a set time before or after lifecycle milestones. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---relative-time-based-triggers-in-lifecycle-workflows) | no |
| l39 | Public Preview - Dynamic permissions for permission remediation | 2026-11-01 (month) | Preview | - | Preview: Governance can flag agent identities with excess permissions in connected apps and suggest a fix. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---dynamic-permissions-for-permission-remediation) | no |
| l40 | General Availability - Automated lifecycle management of agent identities | 2026-11-01 (month) | GA | - | Generally available: agent lifecycle policies notify sponsors and can disable agents inactive for 60 days. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---automated-lifecycle-management-of-agent-identities) | no |
| l41 | Public Preview - Access packages for digital teammates | 2026-11-01 (month) | Preview | - | Preview: access packages can be assigned to digital teammates, with approval and time limits. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---access-packages-for-digital-teammates) | no |

### Global Secure Access

Latest heading: **November 2026**. Screenshot: [png](assets/learn-microsoft-entra-id.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l27 | Public Preview - Pre-logon device connectivity | 2026-11-01 (month) | Preview | - | Preview: Windows devices can reach approved private resources, such as domain controllers, before sign-in. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---pre-logon-device-connectivity) | no |
| l28 | Public Preview - Secure enterprise browser for BYOD with Microsoft Edge for Business | 2026-11-01 (month) | Preview | - | Preview: a work profile in Edge for Business can reach private web apps through Private Access without the Global Secure Access client. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---secure-enterprise-browser-for-byod-with-microsoft-edge-for-business) | no |
| l29 | Public Preview - Require sign-in every time for Private Access apps | 2026-11-01 (month) | Preview | - | Preview: Private Access can force a fresh Conditional Access check on every new connection to a sensitive app. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---require-sign-in-every-time-for-private-access-apps) | no |
| l37 | General Availability - Private network connector enhancements | 2026-11-01 (month) | GA | - | Generally available: private network connectors get better load balancing plus health and diagnostic reporting. | [Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---private-network-connector-enhancements) | no |

### Defender XDR

Latest heading: **December 2026**. Screenshot: [png](assets/learn-defender-xdr.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l42 | The new SOCHealth table in advanced hunting brings health records from supported Microsoft Defender workloads into one place | 2026-12-01 (month) | Preview | - | Preview: a new advanced hunting table records the health of Microsoft Defender automation actions and playbooks. | [Learn](https://learn.microsoft.com/en-us/defender-xdr/whats-new#december-2026) | no |
| l43 | The DisruptionAndResponseEvents table in advanced hunting now records the outcome of each automatic attack disruption action request (succeeded, failed or skipped) and links it to the alert that triggered the action | 2026-12-01 (month) | Preview | - | Preview: the DisruptionAndResponseEvents advanced hunting table now shows whether each automatic attack disruption action succeeded, failed or was skipped, and links it to the triggering alert. | [Learn](https://learn.microsoft.com/en-us/defender-xdr/whats-new#december-2026) | no |

### Defender for Endpoint

Latest heading: **December 2026**. Screenshot: [png](assets/learn-defender-for-endpoint.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l45 | Remote Registry Hardening | 2026-12-01 (month) | Preview | - | Preview: predictive shielding gains the option to stop remote saves of the registry on Windows devices exposed to credential theft; changes made locally are not affected. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |
| l46 | New network protection feature for Microsoft Defender for Endpoint on Linux | 2026-12-01 (month) | Preview | - | Preview: Defender for Endpoint on Linux gains network protection that records outbound connections and DNS lookups with the responsible process, and raises alerts for suspicious traffic. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |
| l47 | Local AI agent discovery on Linux and WSL | 2026-12-01 (month) | Preview | - | Preview: Defender can discover supported local AI agents, and their configured MCP servers, on onboarded Linux and WSL devices for the agent inventory and hunting. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |
| l48 | Build 101.26102.0009 | 2026-12-01 (month) | GA | - | Defender for Endpoint on macOS build 101.26102.0009 (version 20.126102.9.0) is released; its changes are listed on the releases page. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |
| l49 | Microsoft Defender support for Linux Desktops | 2026-12-01 (month) | GA | - | Generally available: Defender for Endpoint now supports Linux desktops, on the same distributions and with the same deployment methods as Linux servers. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |
| l50 | Tamper protection in audit mode for Linux | 2026-12-01 (month) | GA | default change | Generally available: tamper protection in audit mode on Linux alerts on unauthorised changes to Defender, including by root, without blocking them; it turns on by default from early December 2026. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |
| l51 | Memory scan for Linux | 2026-12-01 (month) | GA | - | Generally available: memory scan on Linux inspects process memory for known malicious behaviour and in-memory threats that leave little on disk. | [Learn](https://learn.microsoft.com/en-us/defender-endpoint/whats-new-in-microsoft-defender-endpoint#december-2026) | no |

### Defender for Office 365

Latest heading: **December 2026**. Screenshot: [png](assets/learn-defender-for-office-365.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l44 | Continue your investigation in Advanced Hunting | 2026-12-01 (month) | - | - | Email investigations started in Threat Explorer or Campaigns can now continue in Advanced Hunting with the investigation context already in the query. | [Learn](https://learn.microsoft.com/en-us/defender-office-365/defender-for-office-365-whats-new#december-2026) | no |

### Defender for Identity

Latest heading: **November 2026**. Screenshot: [png](assets/learn-defender-for-identity.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l52 | Sensor v3.x activation without Defender for Endpoint is now supported in government clouds | 2026-11-01 (month) | - | - | Government cloud tenants can now activate the Defender for Identity v3.x sensor without Defender for Endpoint, resolving a limitation announced in October 2026. | [Learn](https://learn.microsoft.com/en-us/defender-for-identity/whats-new#sensor-v3x-activation-without-defender-for-endpoint-is-now-supported-in-government-clouds) | no |

### Defender for Cloud Apps

Latest heading: **December 2026**. Screenshot: [png](assets/learn-defender-for-cloud-apps.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l53 | SSPM enabled by default for supported app connectors | 2026-12-01 (month) | - | 2026-12 (default change) | From December 2026, Defender for Cloud Apps turns on SaaS security posture management by default for supported app connectors, new and existing, surfacing recommendations in Secure Score. | [Learn](https://learn.microsoft.com/en-us/defender-cloud-apps/release-notes#sspm-enabled-by-default-for-supported-app-connectors) | no |
| l54 | App governance supports unified RBAC (Preview) | 2026-12-01 (month) | Preview | - | Preview: app governance supports Defender unified RBAC, so custom roles can delegate app governance access alongside supported Entra roles. | [Learn](https://learn.microsoft.com/en-us/defender-cloud-apps/release-notes#app-governance-supports-unified-rbac-preview) | no |

### Defender for Cloud

Latest heading: **December 2026**. Screenshot: [png](assets/learn-defender-for-cloud.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l55 | Defender for SQL on Machines protection based on Microsoft Monitoring Agent (MMA) retirement | 2026-12-23 (day) | Retirement | 2027-02-23 (retirement) | MMA-based Defender for SQL on Machines protection retires on 23 February 2027; non-Azure servers must first connect to Azure Arc. | [Learn](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#defender-for-sql-on-machines-protection-based-on-microsoft-monitoring-agent-mma-retirement) | yes |

### Defender Vulnerability Management

Shares the Defender for Endpoint What's new page. No entries under the latest heading (December 2026) mention Defender Vulnerability Management.


### Defender Threat Intelligence

No official Learn What's new or release-notes page found (recorded under Gaps).


### Security Exposure Management

Latest heading: **December 2026**. Screenshot: [png](assets/learn-security-exposure-management.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l59 | Effective business roles and departments for users (limited public preview) | 2026-12-21 (day) | Preview | - | Limited preview: AI-inferred business roles and departments are added as properties on user nodes in the enterprise exposure graph, queryable in advanced hunting. | [Learn](https://learn.microsoft.com/en-us/security-exposure-management/whats-new#effective-business-roles-and-departments-for-users-limited-public-preview) | yes |

### Sentinel

Latest heading: **December 2026**. Screenshot: [png](assets/learn-sentinel.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l56 | Export Lower Defender data costs recommendations to Excel | 2026-12-01 (month) | - | - | Sentinel's Lower Defender data costs recommendations can be exported to one Excel file listing dependent rules, workbooks and playbooks with migration status. | [Learn](https://learn.microsoft.com/en-us/azure/sentinel/whats-new#export-lower-defender-data-costs-recommendations-to-excel) | no |
| l57 | Stop duplicate ingestion one Defender XDR table at a time | 2026-12-01 (month) | - | - | A single Defender XDR table can stop streaming to Log Analytics once the content that depends on it is updated, without waiting for every table. | [Learn](https://learn.microsoft.com/en-us/azure/sentinel/whats-new#stop-duplicate-ingestion-one-defender-xdr-table-at-a-time) | no |

### Purview

Latest heading: **October 2026**. Screenshot: [png](assets/learn-purview.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l60 | Endpoint data loss prevention (DLP) can now monitor sensitive data transferred over FTP and SFTP and apply restrictive actions based on your organization’s requirements | 2026-10-01 (month) | GA | - | Endpoint DLP can watch FTP and SFTP transfers and apply restrictive actions once those activities are added to a policy. | [Learn](https://learn.microsoft.com/en-us/purview/whats-new#data-loss-prevention) | no |

### Intune

Latest heading: **Week of December 14, 2026**. Screenshot: [png](assets/learn-intune.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l61 | Report tenant-wide eSIM profile status with Microsoft Graph (beta) | 2026-12-14 (week) | - | - | Microsoft Graph beta can list read-only eSIM profile status across an Intune tenant for Windows devices, including installation state and errors. | [Learn](https://learn.microsoft.com/en-us/intune/whats-new/#report-tenant-wide-esim-profile-status-with-microsoft-graph-beta-) | no |

### Security Copilot

Latest heading: **April 2026**. Screenshot: [png](assets/learn-security-copilot.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l58 | Security Analyst Agent - Public preview | 2026-04-01 (month) | Preview | - | The Security Analyst Agent runs multi-step investigations across Defender and Sentinel data and returns prioritised risks with reasoning and evidence. | [Learn](https://learn.microsoft.com/en-us/copilot/security/whats-new-copilot-security#security-analyst-agent---public-preview) | no |

### Azure network security (Firewall, WAF, DDoS)

Latest heading: **Preview features**. Screenshot: [png](assets/learn-azure-network-security-firewall-waf-ddos.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l82 | Dual-stack support (preview) | 2026-12-29 (captured) | Preview | - | Azure Firewall and Firewall Policy can run in dual-stack mode, filtering IPv6 network rules and proxying DNS alongside IPv4. | [Learn](https://learn.microsoft.com/en-us/azure/firewall/firewall-preview#dual-stack-support-preview) | no |
| l83 | AI Security add-on (preview) | 2026-12-29 (captured) | Preview | - | An optional AI Security add-on for Firewall Premium adds prompt and malware threat protection, network DLP with Purview, and Policy Advisor. | [Learn](https://learn.microsoft.com/en-us/azure/firewall/firewall-preview#ai-security-add-on-preview) | no |
| l84 | Change tracking (preview) | 2026-12-29 (captured) | Preview | - | Change tracking uses Azure Resource Graph to show what changed in Firewall rule collection groups, for audit and troubleshooting. | [Learn](https://learn.microsoft.com/en-us/azure/firewall/firewall-preview#change-tracking-preview) | no |
| l85 | Customer provided public IP address support in secured hubs (preview) | 2026-12-29 (captured) | Preview | - | New Secured Hub firewalls in Virtual WAN can use public IP addresses from the customer tenant; existing hubs need a redeploy. | [Learn](https://learn.microsoft.com/en-us/azure/firewall/firewall-preview#customer-provided-public-ip-address-support-in-secured-hubs-preview) | no |

### Windows security

Latest heading: **November 2026 (Ignite 2026)**. Screenshot: [png](assets/learn-windows-security.png).

| id | title | date (precision) | status | change date | summary | link | in window |
|---|---|---|---|---|---|---|---|
| l62 | Administrator protection | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l63 | Agent governance | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l64 | Agent identity | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l65 | Declared configuration resource access | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l66 | Driver Quality Initiative | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l67 | Malicious and vulnerable driver blocklists | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l68 | Microsoft Execution Containers (MXC) | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l69 | Remote lock | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l70 | Windows baseline protection | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l71 | Windows endpoint security platform | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#new-capabilities) | no |
| l72 | Windows Hello for Business | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l73 | Configure Windows Hello for Business | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l74 | FIDO2 security keys | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l75 | Post-quantum cryptography | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l76 | Reduced reliance on NTLM with new Kerberos functionality | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l77 | VBS and HVCI on upgraded systems | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l78 | Web sign-in | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l79 | Wi-Fi protection (WPA3, OWE, Wi-Fi 7) | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l80 | Windows Autopatch | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |
| l81 | Windows Hello (PIN, face, fingerprint) | 2026-11-01 (month) | - | - |  | [Learn](https://learn.microsoft.com/en-us/windows/security/whats-new#expanded-capabilities) | no |

### Perception

No official Learn What's new or release-notes page found (recorded under Gaps).


### MDASH

Shared with the Security Exposure Management What's new page. No entries under its latest heading (December 2026) name MDASH.


## Coming soon

Worldwide commercial roadmap items whose rollout month starts within 90 days after 27 Dec 2026 (Dec 2026 through Mar 2027), plus Intune In development entries on Learn. Per-product tag counts: Purview: 45, Intune: 13, Defender: 5, Entra: 4, Windows: 3.

| id | product | title | status | rollout | also_ids | summary |
|---|---|---|---|---|---|---|
| rm01 | Purview | [Microsoft Purview: Data Loss Prevention-Protect sensitive files in Cowork prompts and web search](https://www.microsoft.com/microsoft-365/roadmap?id=580459) | In development | March CY2027 | - | Purview DLP for Cowork will check files used in prompts for sensitive data, block their processing and keep them out of web search. |
| rm02 | Purview | [Microsoft Purview: Information Protection - Auth Consent Page for Recurring Classification in Purview](https://www.microsoft.com/microsoft-365/roadmap?id=582702) | In development | January CY2027 | - | Customers will grant consent so recurring classification can keep existing content labels current. |
| rm03 | Purview | [Microsoft Purview: Data Loss Prevention - Restrict Cowork grounding on content with pre-classified sensitive info types](https://www.microsoft.com/microsoft-365/roadmap?id=582559) | In development | February CY2027 | - | Cowork DLP can stop Cowork from grounding on files and mail already classified with chosen sensitive information types. |
| rm04 | Purview | [Microsoft Purview: Improved Microsoft Purview built-in classifiers](https://www.microsoft.com/microsoft-365/roadmap?id=579195) | In development | January CY2027 | - | Microsoft's built-in classifiers will be improved on an ongoing basis to identify sensitive data more precisely and reliably. |
| rm05 | Purview | [Microsoft Purview: Endpoint Data Loss Prevention-Protect sensitive data across agent-to-human and agent-to-tool interactions with expanded DLP controls across local agents](https://www.microsoft.com/microsoft-365/roadmap?id=577862) | In development | March CY2027 | - | Endpoint DLP will cover supported local AI agents, including prompts, files and tool interactions. |
| rm06 | Purview | [Microsoft Purview: Endpoint Data Loss Prevention-Extend Purview data security to the network layer through integration with Azure Firewall](https://www.microsoft.com/microsoft-365/roadmap?id=577828) | In development | March CY2027 | - | Purview will inspect supported network traffic through Azure Firewall, including server and background-service traffic. |
| rm07 | Purview | [Microsoft Purview: Data Lifecycle Management-Enable version trimming for data covered by retention policies in OneDrive and SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=575284) | In development | February CY2027 | - | Admins can trim file versions piled up by retention in OneDrive and SharePoint without breaking compliance holds. |
| rm08 | Purview | [Microsoft Purview: Introducing IRM Alert classification](https://www.microsoft.com/microsoft-365/roadmap?id=576710) | In development | January CY2027 | - | Insider risk analysts can label alerts true positive, benign or false positive. |
| rm09 | Purview | [Microsoft Purview: Endpoint Data Loss Prevention-View-only access to device onboarding with the View-Only Device Management role](https://www.microsoft.com/microsoft-365/roadmap?id=577187) | In development | January CY2027 | - | A View-Only Device Management role gives read access to Endpoint DLP device onboarding without broad admin rights. |
| rm10 | Purview, Entra | [Microsoft Purview: Data Loss Prevention-Apply Purview network data security DLP policies to all websites, or all websites except specific cloud apps, through Entra GSA Internet Access integration](https://www.microsoft.com/microsoft-365/roadmap?id=575285) | In development | March CY2027 | - | Network DLP tied to Entra Global Secure Access can cover all websites, or all except named cloud apps. |
| rm11 | Purview | [Microsoft Purview: Data Lifecycle Management-Legacy Teams retention policies covering Copilot will be treated as Teams-only](https://www.microsoft.com/microsoft-365/roadmap?id=571306) | In development | January CY2027 | - | Legacy Teams retention policies that also covered Copilot interactions will be treated as Teams-only. |
| rm12 | Purview, Entra | [Microsoft Purview: Data Loss Prevention-Upgraded inline protection for Microsoft Entra-managed apps in Edge for Business](https://www.microsoft.com/microsoft-365/roadmap?id=571397) | In development | March CY2027 | - | Inline protection for Entra-managed apps in Edge for Business will add a Conditional Access grant and more flexible rules. |
| rm13 | Purview | [Microsoft Purview: Data Loss Prevention-Expanded inline protection for unmanaged apps in Edge for Business](https://www.microsoft.com/microsoft-365/roadmap?id=571396) | In development | February CY2027 | - | Edge for Business browser inline protection will cover many more unmanaged generative AI apps under Purview DLP. |
| rm14 | Purview | [Microsoft Purview: DSPM-Copilot Readiness and Data Explorer](https://www.microsoft.com/microsoft-365/roadmap?id=571157) | In development | March CY2027 | - | Purview DSPM will add a Copilot readiness view and a data explorer for exposed or unprotected data. |
| rm15 | Purview | [Microsoft Purview: Unified Classification Management Experience](https://www.microsoft.com/microsoft-365/roadmap?id=570844) | In development | January CY2027 | - | One classification workspace will manage sensitive information types, exact data match, fingerprints and trainable classifiers. |
| rm16 | Entra | [Microsoft 365: Entra ID Backup & Recovery](https://www.microsoft.com/microsoft-365/roadmap?id=567885) | In development | December CY2026 | - | Entra objects can be backed up for 30 days and restored to a point in time through Microsoft 365 Backup. |
| rm17 | Purview | [Microsoft Purview: Adaptive Scope evaluation control with recipient and site owner lifecycle status](https://www.microsoft.com/microsoft-365/roadmap?id=568785) | In development | January CY2027 | 572676 (GCC/GCC High/DoD) | Adaptive scopes in Purview will let admins decide how recipient and site-owner lifecycle states affect scope membership. |
| rm18 | Purview | [Microsoft Purview: Data Loss Prevention - SLA Based Alert Reporting Dashboard](https://www.microsoft.com/microsoft-365/roadmap?id=568372) | In development | January CY2027 | - | A built-in DLP dashboard tracks alert response times against customizable service levels. |
| rm19 | Purview | [Microsoft Purview: Data Loss Prevention - Rule-based tagging and auto-resolution of alerts based on business needs of the customer.](https://www.microsoft.com/microsoft-365/roadmap?id=568371) | In development | March CY2027 | - | DLP rules can tag or auto-resolve predictable alerts as they arrive, such as low-severity mail to trusted partners. |
| rm20 | Purview, Entra | [Microsoft Purview: Information Protection - Sensitivity Labels for Microsoft Entra Security Groups](https://www.microsoft.com/microsoft-365/roadmap?id=568217) | In development | January CY2027 | - | Sensitivity labels can be applied to Entra cloud security groups, as they already are for Microsoft 365 groups. |
| rm21 | Purview | [Microsoft Purview: Data Loss Prevention - Data Security for non-Microsoft connected apps](https://www.microsoft.com/microsoft-365/roadmap?id=568075) | In development | March CY2027 | 575286 (GCC/GCC High/DoD) | Purview DLP and auto-labeling will extend to non-Microsoft connected apps such as Google Workspace, Box and Salesforce. |
| rm22 | Purview, Defender | [Microsoft Purview: Insider Risk Management - DS Triage Agent for IRM available in Defender](https://www.microsoft.com/microsoft-365/roadmap?id=567472) | In development | January CY2027 | - | Insider Risk Management triage-agent summaries will appear in the Defender alert queue. |
| rm23 | Purview, Intune | [Microsoft Purview: Data Loss Prevention - Collection and DLP Policies for Intune-Policy Managed Apps](https://www.microsoft.com/microsoft-365/roadmap?id=567311) | In development | February CY2027 | - | Purview DLP will cover Intune MAM-protected mobile apps, controlling clipboard actions and other sensitive data movements. |
| rm24 | Purview | [Microsoft Purview: Data Loss Prevention - Endpoint DLP now detects sensitivity labels on files inside archives](https://www.microsoft.com/microsoft-365/roadmap?id=566617) | In development | January CY2027 | - | Endpoint DLP will detect sensitivity labels on files inside archives such as zip files, with finer admin control. |
| rm25 | Purview | [Microsoft Purview: Data Lifecycle Management - Ensure regulatory compliance by deleting inactive OneDrives and mailboxes for departing employees](https://www.microsoft.com/microsoft-365/roadmap?id=566527) | In development | March CY2027 | 569721 (GCC/GCC High/DoD) | Admins will be able to delete content and containers for departed users' inactive OneDrives and mailboxes at scale. |
| rm26 | Purview | [Microsoft Purview: eDiscovery - In-product diagnostics to troubleshoot common challenges](https://www.microsoft.com/microsoft-365/roadmap?id=565222) | In development | December CY2026 | - | eDiscovery gains self-service diagnostics that flag case permission, security filter and policy status problems. |
| rm27 | Purview | [Microsoft Purview: Information Protection - Rights Management connector – Certificate-based authentication](https://www.microsoft.com/microsoft-365/roadmap?id=564617) | In development | February CY2027 | - | The Rights Management connector moves from shared secrets to certificate-based authentication through the admin's own Entra app registration. |
| rm28 | Purview | [Microsoft Purview: Data Loss Prevention - AI Powered Data Loss Prevention Policy Optimizer](https://www.microsoft.com/microsoft-365/roadmap?id=564616) | In development | January CY2027 | - | An AI-powered DLP Policy Optimizer finds overlapping or redundant rules and suggests improvements. |
| rm29 | Purview | [Microsoft Purview: Endpoint Data Loss Prevention – Ability to protect files stored in the excluded folders in Windows](https://www.microsoft.com/microsoft-365/roadmap?id=562992) | In development | February CY2027 | - | Endpoint DLP extends protection to files in commonly excluded Windows folders such as Temp and AppData. |
| rm30 | Purview | [Microsoft Purview: Data Loss Prevention - Count of Labelled Documents Condition](https://www.microsoft.com/microsoft-365/roadmap?id=562342) | In development | December CY2026 | - | A new Exchange DLP condition triggers when an email carries more than a set number of attachments with a matching sensitivity label. |
| rm31 | Purview | [Microsoft Purview: Data Lifecycle Management - DLM Meter Change](https://www.microsoft.com/microsoft-365/roadmap?id=560324) | In development | March CY2027 | - | Data Lifecycle Management billing will be based on the volume of retained data. |
| rm32 | Purview | [Microsoft Purview: Data Loss Prevention - Reusable Global List for Exchange Online](https://www.microsoft.com/microsoft-365/roadmap?id=561919) | In development | January CY2027 | - | Exchange DLP gets reusable global lists of keywords, domains and addresses shared across rules. |
| rm33 | Purview | [Microsoft Purview: Information Protection- File Labeler and File Viewer for MacOS](https://www.microsoft.com/microsoft-365/roadmap?id=561327) | In development | January CY2027 | - | Information Protection File Labeler and File Viewer come to macOS, with core functions available. |
| rm34 | Purview | [Microsoft Purview: Data Lifecycle Management – Archive SharePoint files under retention](https://www.microsoft.com/microsoft-365/roadmap?id=561208) | Rolling out | December CY2026 | 562345 (GCC/GCC High/DoD) | SharePoint retention policies can archive files, not just keep or delete them. |
| rm35 | Purview | [Microsoft Purview: Insider Risk Management – Policy Recommendation Panel in IRM](https://www.microsoft.com/microsoft-365/roadmap?id=560600) | In development | February CY2027 | - | Insider Risk Management adds a panel that recommends policies where coverage could be broadened. |
| rm36 | Purview | [Microsoft Purview: Data Lifecycle Management– Hard delete capability for OneDrive and SharePoint through secure priority cleanup workflows](https://www.microsoft.com/microsoft-365/roadmap?id=558343) | In development | January CY2027 | 561034 (GCC/GCC High/DoD) | A secured cleanup workflow lets compliance admins hard-delete OneDrive and SharePoint content that retention would normally keep. |
| rm37 | Purview | [Microsoft Purview: eDiscovery- CMK (Customer managed key) for eDiscovery direct export](https://www.microsoft.com/microsoft-365/roadmap?id=557684) | In development | December CY2026 | 565373 (GCC/GCC High/DoD) | eDiscovery direct export can use customer-managed encryption keys. |
| rm38 | Purview | [Microsoft Purview: Data Lifecycle Management- Azure PST Import](https://www.microsoft.com/microsoft-365/roadmap?id=557559) | In development | March CY2027 | 565865 (GCC/GCC High/DoD) | PST files in Azure Blob Storage will be imported into Exchange Online through a two-step migration. |
| rm39 | Purview | [Microsoft Purview: Data Loss Prevention- Adaptive Scopes for DLP for SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=549288) | In development | January CY2027 | - | DLP policies for SharePoint can target sites dynamically using attributes such as URL, name or metadata. |
| rm40 | Purview | [Microsoft Purview: Purview SDK embedded in Agent Framework SDK](https://www.microsoft.com/microsoft-365/roadmap?id=534609) | In development | March CY2027 | - | The Purview SDK inside the Agent Framework SDK will let developers add classification and data protection to agents. |
| rm41 | Purview | [Microsoft Purview compliance portal: Scanner data export for custom reporting](https://www.microsoft.com/microsoft-365/roadmap?id=494839) | In development | January CY2027 | - | The information protection scanner exports label and classification results to SQL tables for custom reports. |
| rm42 | Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Introduction of secure workflow to bypass legal holds and retention policies](https://www.microsoft.com/microsoft-365/roadmap?id=392838) | In development | January CY2027 | 473493 (GCC/GCC High/DoD) | A priority cleanup workflow lets admins delete Exchange items that a broader retention policy or legal hold would keep, under a separate role. |
| rm43 | Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Retention based on Last Accessed for files in OneDrive and SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=472030) | In development | March CY2027 | 565866 (GCC/GCC High/DoD) | Retention can be applied to OneDrive and SharePoint items based on when they were last accessed. |
| rm44 | Purview | [Microsoft Purview compliance portal: Communication Compliance - Ability to set a retention period for a policy](https://www.microsoft.com/microsoft-365/roadmap?id=68688) | In development | February CY2027 | - | Communication Compliance policies can set how long captured content is kept. |
| rm45 | Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Automatic data preservation for high-risk users](https://www.microsoft.com/microsoft-365/roadmap?id=392839) | In development | January CY2027 | 566324 (GCC/GCC High/DoD) | Adaptive Protection risk levels can trigger automatic data preservation for high-risk users. |
| rm46 | Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Bulk replacement or removal of a retention label](https://www.microsoft.com/microsoft-365/roadmap?id=392456) | In development | December CY2026 | 392457 (GCC/GCC High/DoD) | Admins can replace or remove a retention label in bulk, tenant-wide or scoped with KQL and adaptive or static scopes. |
| rm47 | Intune | [Scope tags support for Endpoint Privilege Management reports](https://learn.microsoft.com/en-us/intune/whats-new/in-development#scope-tags-support-for-endpoint-privilege-management-reports) | In development | - | - | Endpoint Privilege Management reports will honour a viewer's scope tags and show only the users and devices they may manage. |
| rm48 | Intune | [Support for the KEYENCE OEMConfig app on Android Enterprise](https://learn.microsoft.com/en-us/intune/whats-new/in-development#support-for-the-keyence-oemconfig-app-on-android-enterprise-) | In development | - | - | Intune will support the KEYENCE OEMConfig app on Android Enterprise so its settings can be configured through OEMConfig. |
| rm49 | Intune | [Disable MAC address randomization on macOS Wi-Fi profiles](https://learn.microsoft.com/en-us/intune/whats-new/in-development#disable-mac-address-randomization-on-macos-wi-fi-profiles) | In development | - | - | macOS Wi-Fi profiles will gain a setting to turn off MAC address randomization on managed Macs. |
| rm50 | Intune | [Updated minimum supported version for macOS](https://learn.microsoft.com/en-us/intune/whats-new/in-development#updated-minimum-supported-version-for-macos) | In development | - | - | After Apple ships macOS 27, Intune will support macOS 15 and later; older enrolled Macs stay enrolled but new ones cannot enroll. |
| rm51 | Intune, Windows | [Device query for multiple devices for app inventory on Windows](https://learn.microsoft.com/en-us/intune/whats-new/in-development#device-query-for-multiple-devices-for-app-inventory-on-windows) | In development | - | - | Multi-device query will cover Windows app inventory, so KQL can find installed apps across the fleet. |
| rm52 | Intune, Defender | [New endpoint security template for Microsoft Defender for Endpoint safe deployment settings](https://learn.microsoft.com/en-us/intune/whats-new/in-development#new-endpoint-security-template-for-microsoft-defender-for-endpoint-safe-deployment-settings) | In development | - | - | A new endpoint security template will manage how Defender for Endpoint updates roll out across Windows devices. |
| rm53 | Intune, Defender | [Controlled Configuration for Microsoft Defender Antivirus on Windows](https://learn.microsoft.com/en-us/intune/whats-new/in-development#controlled-configuration-for-microsoft-defender-antivirus-on-windows) | In development | - | - | Antivirus settings from Intune or Defender security settings management will override conflicting local or Group Policy settings. |
| rm54 | Intune, Windows | [Configure Quality Update approvals and policies for Quick Machine Recovery (QMR)](https://learn.microsoft.com/en-us/intune/whats-new/in-development#configure-quality-update-approvals-and-policies-for-quick-machine-recovery-qmr) | In development | - | - | Admins will approve specific quality updates and set separate deployment schedules, including for Quick Machine Recovery. |
| rm55 | Intune, Defender | [New Linux antivirus settings for Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/intune/whats-new/in-development#new-linux-antivirus-settings-for-microsoft-defender-for-endpoint) | In development | - | - | A Defender Updates template for Linux adds four settings controlling the Defender agent's auto-update behaviour. |
| rm56 | Intune, Windows | [Mark Windows devices noncompliant when prohibited AI agents are discovered](https://learn.microsoft.com/en-us/intune/whats-new/in-development#mark-windows-devices-noncompliant-when-prohibited-ai-agents-are-discovered) | In development | - | - | Windows compliance policies will mark a device noncompliant when a prohibited local AI agent from an admin list is found. |
| rm57 | Intune, Defender | [Support for Intune Device control policy for devices managed by Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/intune/whats-new/in-development#support-for-intune-device-control-policy-for-devices-managed-by-microsoft-defender-for-endpoint) | In development | - | - | The Device control attack surface reduction policy will work for devices managed through Defender for Endpoint security settings management. |
| rm58 | Intune | [JIT registration reminder during Apple MDM push certificate renewal for iOS and iPadOS](https://learn.microsoft.com/en-us/intune/whats-new/in-development#jit-registration-reminder-during-apple-mdm-push-certificate-renewal-for-ios-and-ipados-) | In development | November 2026 release | - | From the November 2026 release, renewing an Apple MDM push certificate shows a reminder to set up JIT registration. |

## Retiring and changing soon

| id | product | title | change_type | change_date | summary |
|---|---|---|---|---|---|
| ch01 | Intune | [Plan for Change: Intune is moving to support iOS/iPadOS 18 and later](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-intune-is-moving-to-support-iosipados-18-and-later) | deprecation | - | Once Apple ships iOS/iPadOS 27, Intune, Company Portal and app protection drop support for older iPhone and iPad versions; check device reports. |
| ch02 | Intune | [Plan for change: Intune is moving to support macOS 15 and higher later this year](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-intune-is-moving-to-support-macos-15-and-higher-later-this-year) | deprecation | - | Soon after macOS 27 arrives, new Macs on macOS 14 or older cannot enroll; devices already enrolled remain managed. |
| ch03 | Intune | [Plan for Change: New settings for Apple AI features; Genmojis, Writing tools, Screen capture](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-new-settings-for-apple-ai-features-genmojis-writing-tools-screen-capture) | enforcement | - | App protection gets separate switches for blocking screen capture, Genmoji and Writing Tools; tenants that restrict data sharing start with all three blocked. |
| ch04 | Intune | [Plan for change: User alerts on iOS for when screen capture actions are blocked](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-user-alerts-on-ios-for-when-screen-capture-actions-are-blocked) | enforcement | - | Newer iOS SDK builds will tell users when a protected app blocks a screenshot, recording or mirroring attempt. |
| ch05 | Intune | [Plan for Change: Blocking screen capture in the latest Intune App SDK for iOS and Intune App Wrapping Tool for iOS](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-blocking-screen-capture-in-the-latest-intune-app-sdk-for-ios-and-intune-app-wrapping-tool-for-ios) | enforcement | - | Apps rebuilt with the new iOS SDK or wrapper block screen capture whenever data sharing is restricted, unless an app setting re-allows it. |
| ch06 | Intune | [Update to the latest Intune App SDK and Intune App Wrapper for Android 15 support](https://learn.microsoft.com/en-us/intune/whats-new/in-development#update-to-the-latest-intune-app-sdk-and-intune-app-wrapper-for-android-15-support) | enforcement | - | Apps targeting Android 15 (API 35) must move to Intune App SDK 11.0.0 or the matching wrapper build. |
| ch07 | Entra | [Upcoming change - Enhanced admin authorization for Microsoft Entra Connect Sync configuration changes](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#upcoming-change---enhanced-admin-authorization-for-microsoft-entra-connect-sync-configuration-changes) | enforcement | - | Changing Entra Connect Sync settings through the wizard or PowerShell will need an interactive sign-in by an authorised cloud admin. |
| ch08 | Entra | [Upcoming Change - Migrate from Microsoft Entra Connect Sync to Microsoft Entra Cloud Sync](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#upcoming-change---migrate-from-microsoft-entra-connect-sync-to-microsoft-entra-cloud-sync) | enforcement | - | Tenants will be moved from Connect Sync to Cloud Sync in phases, each notified of its own transition timeline. |
| ch09 | Entra | [Plan for change - Update SCIM provisioning applications to use modern authentication](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#plan-for-change---update-scim-provisioning-applications-to-use-modern-authentication) | enforcement | - | SCIM provisioning apps using the OAuth authorization code grant must change to client credentials or workload identity; some gallery apps may be affected. |
| ch10 | Defender | [Classic Defender for SQL APIs retirement](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#classic-defender-for-sql-apis-retirement) | retirement | 2027-08-16 | The classic Defender for SQL vulnerability assessment and threat protection APIs will be shut down; move integrations to the supported setup. |
| ch11 | Defender | [Breaking change: Unused actions no longer included in AWS and GCP overprovisioned identity assessments](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#breaking-change-unused-actions-no-longer-included-in-aws-and-gcp-overprovisioned-identity-assessments) | deprecation | - | Overprovisioned identity findings for AWS and GCP will stop using unused actions; check permission usage with the cloud provider instead. |
| ch12 | Sentinel | [Updated date: Microsoft Sentinel in the Azure portal to be retired March 2027](https://learn.microsoft.com/en-us/azure/sentinel/whats-new#updated-date-microsoft-sentinel-in-the-azure-portal-to-be-retired-march-2027) | retirement | 2027-03-31 | After the Azure portal experience for Sentinel ends, it will be supported only in the Defender portal; start planning the move. |
| ch13 | Defender, Purview | [File policies retiring January 6, 2027](https://learn.microsoft.com/en-us/defender-cloud-apps/release-notes#file-policies-retiring-january-6-2027) | retirement | 2027-01-06 | Defender for Cloud Apps file policies retire on 6 January 2027 as file protection moves to Purview; recreate them as Purview DLP or auto-labeling policies. |
| ch14 | Defender | [Defender for SQL on Machines protection based on Microsoft Monitoring Agent (MMA) retirement](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#defender-for-sql-on-machines-protection-based-on-microsoft-monitoring-agent-mma-retirement) | retirement | 2027-02-23 | MMA-based protection for Defender for SQL on Machines retires on 23 February 2027; migrate non-Azure SQL servers to Azure Arc beforehand. |

## Community

Top community threads of the week by upvotes discussing Microsoft security, from r/DefenderATP, r/AzureSentinel, r/entra, r/Intune and r/sysadmin (community discussions, not Microsoft official statements; no commenter usernames).
| id | subreddit | date (IST) | upvotes | title | summary | asset |
|---|---|---|---|---|---|---|
| r01 | r/sysadmin (community, not Microsoft) | 2026-12-23 23:20 | 87 | [Tool for scanning for IIS CVE‑2026‑142748, 105519, 145705](https://www.reddit.com/r/sysadmin/comments/1yrzi6a/tool_for_scanning_for_iis_cve2026142748_105519/) | An admin asks for a faster way to confirm that IIS servers are protected against recent CVEs after security scans kept reporting them as vulnerable. | [png](assets/reddit-sysadmin-1yrzi6a.png) |
| r02 | r/sysadmin (community, not Microsoft) | 2026-12-26 06:43 | 75 | [KB5143899 0x800f081f Error - How I resolved it (Windows 11 26H2)](https://www.reddit.com/r/sysadmin/comments/1ytoiod/kb5143899_0x800f081f_error_how_i_resolved_it/) | A user reports resolving KB5143899 installation error 0x800f081f on one Windows 11 device by removing Graphics Tools and installing updates manually. | [png](assets/reddit-sysadmin-1ytoiod.png) |
| r03 | r/sysadmin (community, not Microsoft) | 2026-12-23 20:50 | 62 | [Server 2025 for Domain Controllers?](https://www.reddit.com/r/sysadmin/comments/1yrvuem/server_2025_for_domain_controllers/) | An admin asks whether promoting Windows Server 2025 domain controllers still causes login problems in mixed-version Active Directory forests. | [png](assets/reddit-sysadmin-1yrvuem.png) |
| r04 | r/sysadmin (community, not Microsoft) | 2026-12-22 19:32 | 56 | [Email security shortlist down to 4, which would you pick?](https://www.reddit.com/r/sysadmin/comments/1yr11tz/email_security_shortlist_down_to_4_which_would/) | A small security team serving over 1,500 Microsoft 365 users compares additional email-security products because Defender misses business email compromise and QR-code phishing. | [png](assets/reddit-sysadmin-1yr11tz.png) |
| r05 | r/sysadmin (community, not Microsoft) | 2026-12-24 04:24 | 55 | [MS ending SMS MFA - good instructions for users for switching to Authenticator?](https://www.reddit.com/r/sysadmin/comments/1ys6gae/ms_ending_sms_mfa_good_instructions_for_users_for/) | An admin seeks consistent user instructions for moving from SMS authentication to Authenticator, citing differing enrollment screens. | [png](assets/reddit-sysadmin-1ys6gae.png) |

- r01 related: CVE-2026-142748, CVE-2026-105519

## Themes

### Research: Agent-driven attacks and stolen application credentials

Microsoft Security Research examined hundreds of exposed servers where attackers ran groups of AI agents. These agents shared information and changed tactics with little human supervision. A separate investigation found that Storm-3429 used credentials stolen through Ivanti integrations to explore Entra tenants and search mailboxes. Microsoft also published defenses for a Critical Node.js vulnerability. These findings matter because automated attackers can reuse legitimate application access and force defenders to detect unusual identity, mail and network activity quickly.

Supporting items: t02, t01, b07, t07, t04, t05, t06, x04

### Exploited December vulnerabilities and update verification

MSRC lists four Critical December vulnerabilities as exploited, affecting .NET Framework, IIS, Azure API Management and Exchange Server. Microsoft corrected an issue on 23 December that had prevented December updates from reaching Hyper-V systems. Several IIS-related Windows updates also have known issues listed on their support pages. Community discussions report difficulty verifying IIS fixes and installing certain Windows updates. Administrators need to verify installation and restarts, and to rotate exposed credentials where patching alone does not remove access.

Supporting items: CVE-2026-142748, CVE-2026-139934, CVE-2026-145693, CVE-2026-105519, CVE-2026-130196, r01, r02

### Governing and containing AI agents

Microsoft published videos and posts on discovering, monitoring and restricting AI agents used inside organizations. Agent 365, Defender, Entra and Intune provide inventory, access policies and containment controls for local and cloud agents. Another post describes why containers alone may not keep Kubernetes agents within their intended boundaries. Organizations adopting agents therefore need a clear owner for each one and access limited to what its tasks require, with controls enforced outside the agent itself.

Supporting items: v02, v06, v09, b04, x05, x07, x09, x11, v03

### Identity access and credential-based defenses

Microsoft described ways to replace broad VPN access with application-specific access through Entra Private Access and Conditional Access. Other Microsoft Mechanics posts covered revoking access after token theft and filtering sensitive prompts sent to AI platforms. In the community, an administrator reported inconsistent screens while moving users from SMS authentication to Authenticator. Identity remains a central control point, so organizations should plan user migrations early and regularly review which applications hold persistent credentials.

Supporting items: b05, x06, x08, x10, r05, v09

### Data protection changes and upcoming retirements

Microsoft changed Defender so that Purview data-loss matches are recorded as behaviors by default, and published guidance for hunting those signals. Two technical posts show how to automate Purview configuration with PowerShell. Defender for Cloud Apps file policies retire on 6 January 2027, and legacy monitoring-agent protection for Defender for SQL on Machines ends on 23 February 2027. Teams should confirm that data-protection alerts still reach analysts and schedule these migrations before the stated dates.

Supporting items: b01, b02, b03, ch13, ch14


## Gaps

- **Third-party CVEs excluded:** 2,992 non-Microsoft CVEs in the December 2026 MSRC CVRF (`2026-Dec`) were excluded per policy.
- **W51 exclusions:** five blog posts already included in 2026-W51 were not repeated: the two ARTEX Microsoft Security Blog posts dated 21 December, the Perception red team agents post, Entra Holiday how-to Part 1, and the Defender and Perception post on agentic offensive frameworks.
- **Older blog posts:** the Azure Network Security post on CVE-2026-105519 (published 11 December IST) and the Perception benchmarking post (published 17 November) appeared in this week's feeds because they were updated; both were excluded.
- **X handle @MicrosoftEntra:** does not exist / returned no user record on X.
- **X replies and practitioner posts:** further X connector reads were stopped by rate limits and then by a requirement for owner approval. Replies were retrieved for only some posts; the practitioner search returned no posts with at least 100 likes before the remaining X reads stopped. The X API does not support the min_faves operator.
- **YouTube:** the Microsoft 365 channel's public feed was empty and its channel listing returned no videos, so no Microsoft 365 videos could be checked.
- **Tech Community:** the Defender for Endpoint Tech Community RSS board returned 'Resource Not Found'; Defender XDR content was collected from the Microsoft Defender Blog feed.
- **Learn pages missing:** Defender Threat Intelligence and Perception have no official Learn What's new or release-notes page (404); Azure WAF and DDoS have no separate What's new pages, so Azure network security covers the Azure Firewall preview-features page.
- **Video GIFs:** opening GIFs for the top 3 videos by views could not be captured because video download and browser playback did not provide playable video.
- **Reddit:** public Reddit JSON endpoints returned 403, so public subreddit pages and public embeds were read in a headless browser without signing in. r/AzureSentinel showed no posts; no Patch Tuesday megathread from this window was found in r/sysadmin. Screenshots were taken from the public reddit.com thread pages.
