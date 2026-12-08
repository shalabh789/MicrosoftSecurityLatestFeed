# Microsoft security digest: 30 November-6 December 2026 (IST), 2026-W49

Window: **2026-11-30 00:00 to 2026-12-06 23:59:59 IST (UTC+05:30)**. CVEs: December 2026 (current calendar month). MSRC currently publishes this as "December 2026 Early Security Updates"; the full 8 December Patch Tuesday release was not out when this was built. Generated 2026-12-08T03:31:03+00:00.

## Leadership summary

- Rotate exposed secrets on classic Azure API Management (CVE-2026-139934) and apply the Exchange emergency mitigation for the exploited spoofing flaw (CVE-2026-145693). Neither has a downloadable KB. (CVE-2026-139934, CVE-2026-145693)
- Two Microsoft Threat Intelligence reports this week cover tampered SoftwareOK installers that leave a backdoor after uninstall, and a fast Linux intrusion linked to CyberStrikeAI. (t02, t03, t04, t05)
- Mechanics and Entra updates push High Assurance checks: Verified ID plus Face Check for sensitive apps, Teams meetings and account recovery. Decide where to require them. (v01, v03, v07, v10, v12, b04)
- Perception's Triage Agent proposes alert verdicts with reasoning for analysts. Ask the SOC how those verdicts will be reviewed before they change triage. (x04, b03, v09)
- Sentinel in the Azure portal is still set to retire after 31 March 2027. Assign an owner and a migration date to the Defender portal. (ch02)

## Key dates

Next 60 days (7 Dec 2026 to 4 Feb 2027).

- 2026-12-08: [Patch Tuesday](https://msrc.microsoft.com/update-guide/)
- 2026-12-15: [Microsoft Entra deep dives webinar series, 15-17 December 2026](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/whats-new-in-microsoft-entra-december-2026/4556459)
- 2027-01-12: [Patch Tuesday](https://msrc.microsoft.com/update-guide/)

## TL;DR

- **Research: supply-chain RATs and AI-assisted Linux intrusions.** Microsoft Threat Intelligence published two research posts this week. One unpacks tampered SoftwareOK installers for Q-Dir and DesktopOK, which installed a Python remote access trojan while the expected utility still ran; persistence sat outside those utilities, so uninstalling them did not remove the backdoor. The other examines a rapid intrusion at an internet service provider and links the infrastructure to a CyberStrikeAI console. Microsoft says AI likely assisted parts of that operation but does not claim full autonomy. Defenders should hunt persistence and rotate exposed credentials rather than stopping at uninstalling a utility.
- **High Assurance identity checks in Entra.** Microsoft Mechanics released a series of clips on High Assurance credentials in Entra. The clips show Verified ID paired with Face Check for onboarding, access to sensitive apps, confidential Teams meetings and self-service account recovery with a government ID and a new passkey. Entra's November Learn release notes list related public previews, including Conditional Access support for identity verification and passkey registration during recovery. The December Entra blog also stresses phishing-resistant authentication. Identity teams should decide which apps, meetings and recovery paths should require this stronger proof.
- **December early security updates before Patch Tuesday.** MSRC's December document is titled December 2026 Early Security Updates and is not in the monthly updates index. It contains four Microsoft-assigned CVEs. Two are exploited and still need customer action: rotating exposed secrets on classic Azure API Management, and applying an Exchange emergency mitigation for spoofing in Outlook on the web. The other two, in Azure Center for SAP Solutions and Microsoft Copilot, are Critical cloud issues that Microsoft says are already mitigated. The full 8 December Patch Tuesday release was not published when this digest was built, so these four are what MSRC had for December.
- **Perception triage and integrated SOC recognition.** Microsoft promoted Perception's Triage Agent, which proposes verdicts on supported alerts and explains its reasoning for analyst review. The December security roundup describes that agent alongside investigation and detection playbooks. A separate blog says Gartner named Microsoft a Leader in its first Magic Quadrant for Integrated Security Operations Center Systems, linking ISOC in Defender with Perception. Replies on X welcomed proposed verdicts but said analysts must still be able to challenge them. SOC leaders should set review rules before automated verdicts change how alerts are closed.
- **Purview roadmap and planned product changes.** The Microsoft 365 Roadmap has a large set of Purview items with rollout months from December 2026 through March 2027, mostly data loss prevention and retention. New entries include consent for recurring classification, limits on Cowork grounding, and DLP for local agents and network traffic. Planned changes still on Learn include Sentinel leaving the Azure portal after 31 March 2027. A Defender for Cloud notice about a vulnerability-assessment recommendation, dated 14 December, is no longer on the release-notes page, so it is not carried forward. Each remaining change needs an owner.

## Videos

| id | date (IST) | channel | title | views | summary | asset |
|---|---|---|---|---|---|---|
| v01 | 2026-12-01 21:30 | Microsoft Mechanics | [New High Assurance Account Lifecycle in Microsoft Entra](https://www.youtube.com/watch?v=KERTOu4xTzM) | 9040 | Mechanics shows High Assurance credentials in Entra: Verified ID plus Face Check for onboarding, sensitive apps, Teams and account recovery. | [thumbnail](assets/yt-new-high-assurance-account-lifecycle-entra.jpg) |
| v02 | 2026-12-02 00:55 | Microsoft Security Community | [Scale secure, adaptive access without the policy sprawl](https://www.youtube.com/watch?v=B-VjzzklOFg) | 0 | Community session on using Entra Conditional Access for granular, adaptive access without piling up policies. | [thumbnail](assets/yt-scale-secure-adaptive-access.jpg) |
| v03 | 2026-12-03 00:53 | Microsoft Mechanics | [Microsoft Teams High Assurance Meeting Verification](https://www.youtube.com/watch?v=Si3IN8SZa2U) | 2017 | Mechanics clip: Teams organizers can require High Assurance verification so attendees prove they are real before joining. | [thumbnail](assets/yt-teams-high-assurance-meeting-verification.jpg) |
| v04 | 2026-12-03 05:25 | Microsoft Security | [Exposure Management for the AI Era](https://www.youtube.com/watch?v=-o4XX1FEDjc) | 649 | Microsoft Security clip on Exposure Management: find attack paths and rank the exposures that matter before attackers use them. | [thumbnail](assets/yt-exposure-management-for-the-ai-era.jpg) |
| v05 | 2026-12-03 05:40 | Microsoft Security Community | [Strengthen governance, privileged access, and resilience across every identity and tenant](https://www.youtube.com/watch?v=J0mqqj2IVyI) | 0 | Demo of Entra identity governance, PIM, tenant governance and recovery, with lifecycle and group examples. | [thumbnail](assets/yt-strengthen-governance-privileged-access.jpg) |
| v06 | 2026-12-03 13:46 | Microsoft Security Community | [AMA: What’s new in Microsoft Entra: Ask the experts](https://www.youtube.com/watch?v=6e3kYIIeiVM) | 764 | Live Entra Ask Microsoft Anything on Ignite announcements: unified access, governance, resilience and agent security. | [thumbnail](assets/yt-ama-whats-new-entra.jpg) |
| v07 | 2026-12-03 20:45 | Microsoft Mechanics | [Entra Self-Service Account Recovery With Passkey](https://www.youtube.com/watch?v=4lXlxPbl9r8) | 1037 | Mechanics clip: after a Face Check, users share a Verified ID and register a new passkey without a help-desk ticket. | [thumbnail](assets/yt-entra-self-service-account-recovery-passkey.jpg) |
| v08 | 2026-12-04 01:10 | Microsoft Security Community | [Secure identity and access for every agent, local or cloud](https://www.youtube.com/watch?v=uTOJQjUABpc) | 0 | Community session on how Entra secures AI agent identities and access on local devices and in the cloud. | [thumbnail](assets/yt-secure-identity-access-every-agent.jpg) |
| v09 | 2026-12-04 04:37 | Microsoft Security | [Agents for patching, triage, and custom detections in action \| Microsoft Perception demo at Ignite](https://www.youtube.com/watch?v=XEaDbKoeEWI) | 1340 | Ignite demo: Perception agents handle protection of the estate and detection and response, shown by David Weston. | [thumbnail](assets/yt-agents-for-patching-triage-and-custom-detections-perception.jpg) |
| v10 | 2026-12-04 20:45 | Microsoft Mechanics | [Microsoft Entra Step-Up Verification With Face Check](https://www.youtube.com/watch?v=VLnGwbmFRXM) | 579 | Mechanics clip: step-up in Entra asks for a verified ID and Face Check with liveness before a sensitive app opens. | [thumbnail](assets/yt-entra-step-up-verification-face-check.jpg) |
| v11 | 2026-12-05 21:30 | Microsoft Mechanics | [Audit High Assurance Sign-Ins in Microsoft Entra](https://www.youtube.com/watch?v=rDE_cM70d1A) | 743 | Mechanics clip: admins can audit each High Assurance verification step in the Entra admin center. | [thumbnail](assets/yt-audit-high-assurance-sign-ins-entra.jpg) |
| v12 | 2026-12-05 22:15 | Microsoft Mechanics | [Microsoft Entra Account Recovery With Government ID](https://www.youtube.com/watch?v=oLn1XMhZ5CM) | 2156 | Mechanics clip: users recover an Entra account with a driver's license through IDEMIA and a face comparison. | [thumbnail](assets/yt-entra-account-recovery-government-id.jpg) |
| v13 | 2026-12-05 23:31 | Microsoft Security Community | [How do you secure AI agents? 🤖](https://www.youtube.com/watch?v=yw-hpKLfSk0) | 277 | Short interview: a security practitioner from Danish banks on the AI-agent security questions raised at Ignite. | [thumbnail](assets/yt-how-do-you-secure-ai-agents.jpg) |

Top 5 videos by views:

**v01: New High Assurance Account Lifecycle in Microsoft Entra**

![v01](assets/yt-new-high-assurance-account-lifecycle-entra.jpg)

**v12: Microsoft Entra Account Recovery With Government ID**

![v12](assets/yt-entra-account-recovery-government-id.jpg)

**v03: Microsoft Teams High Assurance Meeting Verification**

![v03](assets/yt-teams-high-assurance-meeting-verification.jpg)

**v09: Agents for patching, triage, and custom detections in action \| Microsoft Perception demo at Ignite**

![v09](assets/yt-agents-for-patching-triage-and-custom-detections-perception.jpg)

**v07: Entra Self-Service Account Recovery With Passkey**

![v07](assets/yt-entra-self-service-account-recovery-passkey.jpg)

Short GIFs for the top 3 by views:

**v01**: no GIF. The signed-out YouTube page showed a bot check ("Sign in to confirm you're not a bot"), so no playback was recorded (see Gaps).

**v12**: no GIF. The signed-out YouTube page showed a bot check ("Sign in to confirm you're not a bot"), so no playback was recorded (see Gaps).

**v03**: no GIF. The signed-out YouTube page showed a bot check ("Sign in to confirm you're not a bot"), so no playback was recorded (see Gaps).

## X

Official handles checked: @msftsecurity, @MsftSecIntel, @msftsecresponse, @Microsoft, @MSFTMechanics. @MicrosoftEntra does not exist on X (see Gaps). Only security-related posts are listed. Threat-intelligence posts appear under Threat intelligence instead. Reply notes are paraphrased and repliers are not named.

### x01: @msftsecresponse, 2026-12-01 00:54 IST

- Link: https://x.com/msftsecresponse/status/2127484005146935512
- Summary: MSRC says the Azure and Identity bounty awards tables now group by root-cause category, and both programs have updated scope.
- Engagement: 55 likes, 3 replies, 6 reposts, 5 quotes, 18885 views
- What replies say: Replies were not reviewed for this post.
- Related: t01
- Asset: [png](assets/x-msftsecresponse-2127484005146935512.png) (public embed, post only)

### x02: @msftsecurity, 2026-12-01 22:30 IST

- Link: https://x.com/msftsecurity/status/2127809954950140324
- Summary: Microsoft Security shares a Nationwide story: threat-intel investigation time fell from four weeks to four hours.
- Engagement: 10 likes, 0 replies, 1 reposts, 0 quotes, 5091 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftsecurity-2127809954950140324.png) (public embed, post only)

### x03: @msftsecurity, 2026-12-03 01:30 IST

- Link: https://x.com/msftsecurity/status/2128217642607481249
- Summary: Microsoft Security says Gartner named Microsoft a Leader in the first Magic Quadrant for Integrated Security Operations Center Systems.
- Engagement: 118 likes, 6 replies, 27 reposts, 1 quotes, 16692 views
- What replies say: Replies are mostly unrelated promotion.
- Related: b01
- Asset: [png](assets/x-msftsecurity-2128217642607481249.png) (public embed, post only)

### x04: @msftsecurity, 2026-12-03 22:45 IST

- Link: https://x.com/msftsecurity/status/2128538505416495522
- Summary: Microsoft Security says Perception's new Triage Agent proposes verdicts on supported alerts and explains its reasoning for analysts.
- Engagement: 15 likes, 3 replies, 4 reposts, 1 quotes, 6306 views
- What replies say: Replies welcome proposed verdicts but warn analysts must be able to challenge them, and that attackers may craft benign-looking logs.
- Related: b03
- Asset: [png](assets/x-msftsecurity-2128538505416495522.png) (public embed, post only)

### x05: @MSFTMechanics, 2026-12-04 11:21 IST

- Link: https://x.com/MSFTMechanics/status/2128728792151490803
- Summary: Mechanics clip on setting up High Assurance credentials: pick a verification partner, match names to HR data, and enforce onboarding or recovery.
- Engagement: 5 likes, 0 replies, 2 reposts, 0 quotes, 1629 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2128728792151490803.png) (public embed, post only)

### x06: @msftsecresponse, 2026-12-04 22:14 IST

- Link: https://x.com/msftsecresponse/status/2128893321808695395
- Summary: MSRC says Microsoft 365 Copilot chat and code experiences are now in scope for the Copilot (AI) Bounty Program, with a revised award table.
- Engagement: 103 likes, 5 replies, 14 reposts, 0 quotes, 12883 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftsecresponse-2128893321808695395.png) (public embed, post only)

### x07: @msftsecurity, 2026-12-04 22:30 IST

- Link: https://x.com/msftsecurity/status/2128897119335469416
- Summary: Microsoft Security promotes free Perception training on how red, blue and green team agents work as one workflow under team control.
- Engagement: 104 likes, 3 replies, 26 reposts, 1 quotes, 10393 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftsecurity-2128897119335469416.png) (public embed, post only)

### x08: @MSFTMechanics, 2026-12-05 10:17 IST

- Link: https://x.com/MSFTMechanics/status/2129075040947749085
- Summary: Mechanics clip: step-up in Entra protects patent files and other critical resources after identity and Face Check succeed.
- Engagement: 1 likes, 0 replies, 0 reposts, 0 quotes, 2191 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2129075040947749085.png) (public embed, post only)

### x09: @MSFTMechanics, 2026-12-05 11:21 IST

- Link: https://x.com/MSFTMechanics/status/2129091147075084505
- Summary: Mechanics clip: Entra pairs verified IDs with face checks to reduce deepfake risk in onboarding, recovery and sensitive apps.
- Engagement: 0 likes, 1 replies, 0 reposts, 0 quotes, 1658 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2129091147075084505.png) (public embed, post only)

### x10: @MSFTMechanics, 2026-12-05 12:25 IST

- Link: https://x.com/MSFTMechanics/status/2129107295208390693
- Summary: Mechanics clip: recover an Entra account with a government ID and face check, then register a passkey, without a help-desk ticket.
- Engagement: 5 likes, 0 replies, 0 reposts, 0 quotes, 1914 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2129107295208390693.png) (public embed, post only)

### x11: @MSFTMechanics, 2026-12-05 13:29 IST

- Link: https://x.com/MSFTMechanics/status/2129123359153598468
- Summary: Mechanics clip: create Verified ID verification profiles, choose a partner such as Entrust, and enforce them for onboarding or recovery.
- Engagement: 2 likes, 0 replies, 0 reposts, 0 quotes, 1679 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2129123359153598468.png) (public embed, post only)

### x12: @msftsecresponse, 2026-12-06 05:32 IST

- Link: https://x.com/msftsecresponse/status/2129365862893457518
- Summary: MSRC says BlueHat Silicon Valley registration is open for 29-30 April 2027, the first time the event is held there.
- Engagement: 34 likes, 0 replies, 3 reposts, 0 quotes, 5314 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftsecresponse-2129365862893457518.png) (public embed, post only)

### x13: @MSFTMechanics, 2026-12-06 12:20 IST

- Link: https://x.com/MSFTMechanics/status/2129468416666882181
- Summary: Mechanics clip: require High Assurance verification so Teams meeting attendees pass a Verified ID face check before joining.
- Engagement: 14 likes, 0 replies, 2 reposts, 0 quotes, 2323 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2129468416666882181.png) (public embed, post only)

### x14: @MSFTMechanics, 2026-12-06 13:24 IST

- Link: https://x.com/MSFTMechanics/status/2129484488472215845
- Summary: Mechanics clip: use Conditional Access to require identity verification and a face check before anyone opens sensitive apps.
- Engagement: 4 likes, 1 replies, 2 reposts, 0 quotes, 2826 views
- What replies say: Replies were not reviewed for this post.
- Asset: [png](assets/x-msftmechanics-2129484488472215845.png) (public embed, post only)

## CVEs this month

Source: MSRC CVRF `2026-Dec`, document title "December 2026 Early Security Updates" (https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec). Initial release 2026-12-03, current release 2026-12-08. This ID is not listed in the CVRF updates index. Listed: 4 CVEs assigned by Microsoft (4 Critical, 2 exploited). The same document carries 494 third-party CVEs, which are not listed (see Gaps). Sorted by CVSS, highest first. Severity is as MSRC publishes it.

| CVE | title | product | CVSS | severity | exploited | disclosed | link |
|---|---|---|---|---|---|---|---|
| CVE-2026-133300 | Azure Center for SAP Solutions Remote Code Execution Vulnerability | Azure Center for SAP Solutions | 10.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133300) |
| CVE-2026-139934 | Azure API Management Elevation of Privilege Vulnerability | Azure API Management (APIM) | 9.8 | Critical | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) |
| CVE-2026-118743 | Microsoft Copilot Elevation of Privilege Vulnerability | Microsoft Copilot | 9.6 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743) |
| CVE-2026-145693 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server Subscription Edition RTM | 9.3 | Critical | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) |

Key CVEs:

- Two December Microsoft CVEs are marked exploited and still need customer action: CVE-2026-139934 (Azure API Management, rotate exposed secrets) and CVE-2026-145693 (Exchange Server spoofing, emergency mitigation).
- CVE-2026-133300 (Azure Center for SAP Solutions, CVSS 10.0) and CVE-2026-118743 (Microsoft Copilot, CVSS 9.6) are Critical, but Microsoft says both are already mitigated in the service.
- The spotlight has four entries, not five, because only four Microsoft-CNA CVEs are in the December early document. November CVEs were not used to fill a fifth place.

## CVE spotlight

Four December 2026 Microsoft CVEs (five are required by the feed format; see Gaps). Ranked from MSRC CVRF data for December 2026 Microsoft-CNA CVEs: exploited first; then CVEs where MSRC marks Customer Action Required = Yes (a patch, update or configuration change), ahead of those MSRC says are fixed in the service with no customer action; then MSRC severity, Critical before Important (a CVE rated differently per product counts at its highest severity); then highest CVSS base score. MSRC's own severity rating leads CVSS because this feed follows Microsoft's assessment. Ties are broken by MSRC exploitability assessment (Exploitation Detected, then More Likely, then Less Likely, then none), then having a downloadable security update, then the lower CVE number. All facts (CVSS, vector, severity, exploited, disclosed, exploitability, impact, products) are from the MSRC CVRF.

### 1. CVE-2026-139934: Exploited APIM flaw needs credential rotation

Azure API Management Elevation of Privilege Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), severity Critical, impact Elevation of Privilege, customer action required yes, exploited yes, publicly disclosed no, MSRC exploitability: Exploitation Detected.

This elevation-of-privilege bug affects Azure API Management classic tiers. Microsoft marks it exploited, and says an unauthenticated attacker could send crafted requests and perform administrative operations, including secrets management. The platform issue was remediated on 19 November 2026, but that fix does not cancel credentials that were already exposed. Customers on classic Developer, Basic, Standard or Premium tiers still need to check exposure and rotate secrets.

Why it matters:
- Microsoft has detected exploitation, and customer action is still required after the platform fix.
- Exposed secrets can open other systems those credentials reach.
- Classic APIM tiers are widely used; v2 and Consumption tiers are not affected.

What to do (Microsoft guidance):
- Review the Azure Service Health notices for tracking ID MZK9-GH0 (21 and 24 November 2026) for exposure criteria and the actions Microsoft recommends.
- For exposed classic instances, rotate credentials and secrets stored in APIM, and rotate Key Vault secrets that APIM references.
- Investigate unexpected activity on systems those credentials can access. Secrets already rotated after those Service Health notices do not need another rotation.
- No downloadable security update is listed. No KB is recommended, so no KB known-issues check applies.

Affected products: Azure API Management (APIM)

Fix: none to install (no downloadable KB listed)

Sources: [MSRC Security Update Guide: CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)

Items: CVE-2026-139934

### 2. CVE-2026-145693: Exploited Exchange spoofing via Outlook on the web

Microsoft Exchange Server Spoofing Vulnerability. CVSS 9.3 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N/E:F/RL:O/RC:C`), severity Critical, impact Spoofing, customer action required yes, exploited yes, publicly disclosed no, MSRC exploitability: Exploitation Detected.

This is a cross-site scripting spoofing bug in Microsoft Exchange Server Subscription Edition. Microsoft marks it exploited. An unauthenticated attacker can send a crafted email, and when a user views it in Outlook on the web the script can run in that user's session. The attacker could then read or send mail as that user. Microsoft offers an emergency mitigation, not a permanent security update.

Why it matters:
- Microsoft has detected exploitation, and customer action is required.
- The attack can let someone act as the mailbox user from Outlook on the web.
- The mitigation does not cover Internet Explorer or Edge in IE mode.

What to do (Microsoft guidance):
- Use the Exchange Emergency Mitigation Service on Exchange Server Subscription Edition updated to June 2026 or later, and confirm the mitigation with Exchange Health Checker.
- If the EM Service cannot be used, apply the Exchange On-premises Mitigation Tool and specify CVE-2026-42897, which is the same mitigation.
- Treat this as an emergency mitigation, not a permanent fix. It does not protect OWA in Internet Explorer or Edge IE mode.
- MSRC lists no KB for this CVE, so no KB known-issues check applies.

Affected products: Microsoft Exchange Server Subscription Edition RTM

Fix: none to install (no downloadable KB listed)

Sources: [MSRC Security Update Guide: CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)

Items: CVE-2026-145693

### 3. CVE-2026-133300: SAP cloud service RCE already fixed by Microsoft

Azure Center for SAP Solutions Remote Code Execution Vulnerability. CVSS 10.0 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H/E:U/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required no, exploited no, publicly disclosed no, MSRC exploitability: null (none published).

Incorrect authorization in Azure Center for SAP Solutions could let an unauthenticated attacker execute code over a network. Microsoft rates it Critical with CVSS 10.0. MSRC says the vulnerability is already fully mitigated by Microsoft, and users of the service have no action to take. The CVE is published for transparency about a cloud service fix. It is not marked exploited or publicly disclosed.

Why it matters:
- Highest CVSS in the December Microsoft set, at 10.0, and rated Critical.
- Microsoft says no customer action is required because the service is already mitigated.

What to do (Microsoft guidance):
- No customer action is required; Microsoft says the issue is already fully mitigated in the service.
- No downloadable update or KB is listed, so no KB known-issues check applies.

Affected products: Azure Center for SAP Solutions

Fix: none to install (no downloadable KB listed)

Sources: [MSRC Security Update Guide: CVE-2026-133300](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133300)

Items: CVE-2026-133300

### 4. CVE-2026-118743: Copilot SSRF already mitigated in the service

Microsoft Copilot Elevation of Privilege Vulnerability. CVSS 9.6 (`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N/E:U/RL:O/RC:C`), severity Critical, impact Elevation of Privilege, customer action required no, exploited no, publicly disclosed no, MSRC exploitability: Exploitation More Likely.

Server-side request forgery in Microsoft Copilot could let an authorized attacker elevate privileges over a network. Microsoft rates it Critical, CVSS 9.6, and says exploitation is more likely, but it is not marked exploited. MSRC says Microsoft has already fully mitigated the issue and users have nothing to do. The CVE exists to give transparency about a cloud-service fix.

Why it matters:
- Critical, CVSS 9.6, and MSRC rates exploitation more likely even though exploitation is not marked detected.
- Microsoft says the service is already mitigated, so there is no customer patch.

What to do (Microsoft guidance):
- No customer action is required; Microsoft says this Copilot issue is already fully mitigated.
- No downloadable update or KB is listed, so no KB known-issues check applies.

Affected products: Microsoft Copilot

Fix: none to install (no downloadable KB listed)

Sources: [MSRC Security Update Guide: CVE-2026-118743](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743)

Items: CVE-2026-118743


## Threat intelligence

Sources checked for 30 Nov-6 Dec: Microsoft Threat Intelligence posts on the Security Blog, @MsftSecIntel on X, and the MSRC blog category page (https://www.microsoft.com/en-us/msrc/blog/category?cat=MSRC).

| id | cves | summary | link |
|---|---|---|---|
| t01 | - | MSRC updated the Azure and Identity bounty programs: awards now follow vulnerability root cause, scope is refreshed, and out-of-scope cases are spelled out. | [link](https://www.microsoft.com/en-us/msrc/blog/2026/11/evolving-the-microsoft-azure-identity-bounty-programs) |
| t02 | - | Microsoft ties a rapid ISP intrusion on Linux to a CyberStrikeAI console and says AI likely assisted parts of it, without proof of full autonomy. Seven similar intrusions could not be tied to a known AI console. | [link](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/) |
| t03 | - | Microsoft Threat Intelligence links an ISP intrusion to a CyberStrikeAI console and says AI likely assisted parts of the fast, adaptive activity. | [link](https://x.com/MsftSecIntel/status/2127899681858478393) |
| t04 | - | Tampered SoftwareOK installers for Q-Dir and DesktopOK installed a Python RAT called DeviceSync. Persistence lived outside the utilities, and some devices got a second native backdoor. | [link](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/) |
| t05 | - | Microsoft Threat Intelligence describes tampered Q-Dir and DesktopOK installers that dropped a Python RAT, and says persistence sat outside those utilities. | [link](https://x.com/MsftSecIntel/status/2128319121188147678) |

Details:

- t01: 2026-11-30 IST, Microsoft Security Response Center Blog; screenshot: [png](assets/blog-evolving-azure-identity-bounty-programs.png); related: x01
- t02: 2026-12-02 04:04 IST, Microsoft Security Blog (Microsoft Threat Intelligence); screenshot: [png](assets/blog-threat-actors-ai-assisted-linux-cyberstrike.png); related: t03
- t03: 2026-12-02 04:26 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2127899681858478393.png); what replies say: A reply thread in Chinese restates the speed of the intrusion and notes the console was later swapped for a modified ARTEX. Repliers are not named.; related: t02
- t04: 2026-12-03 08:04 IST, Microsoft Security Blog (Microsoft Threat Intelligence); screenshot: [png](assets/blog-unpacking-the-softwareok-attack-chain.png); related: t05
- t05: 2026-12-03 08:13 IST, @MsftSecIntel; screenshot: [png](assets/x-msftsecintel-2128319121188147678.png); what replies say: Replies stress that uninstalling the utility does not remove the backdoor, and point to persistence artefacts to hunt.; related: t04

## Blogs

| id | date (IST) | blog | title | theme | summary | asset |
|---|---|---|---|---|---|---|
| b01 | 2026-12-01 22:30 | Microsoft Security Blog | [Microsoft named a Leader in the first-ever Gartner® Magic Quadrant™ for Integrated Security Operations Center Systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/microsoft-named-a-leader-in-the-first-ever-gartner-magic-quadrant-for-integrated-security-operations-center-systems/) | Analyst recognition | Microsoft says it is a Leader in Gartner's first Magic Quadrant for Integrated Security Operations Center Systems, and ties that to ISOC in Defender and Perception. | [png](assets/blog-microsoft-named-a-leader-gartner-isoc.png) |
| b02 | 2026-12-02 00:32 | Microsoft Security Community Blog | [Sign up to join Security Circles](https://techcommunity.microsoft.com/blog/microsoft-security-blog/sign-up-to-join-security-circles/4576741) | Community | Microsoft Security Community invites practitioners to Security Circles, a mentoring pilot of four sessions around one career or business goal. | [png](assets/blog-sign-up-to-join-security-circles.png) |
| b03 | 2026-12-03 22:30 | Microsoft Security Blog | [What’s new in Microsoft Security: December 2026](https://www.microsoft.com/en-us/security/blog/2026/12/03/whats-new-in-microsoft-security-december-2026/) | Product roundup | December roundup of security updates for endpoint and identity teams, including Perception triage, Defender protection for local agents, Intune policy and Entra agent governance. | [png](assets/blog-whats-new-in-microsoft-security-december-2026.png) |
| b04 | 2026-12-04 05:30 | Microsoft Entra Blog | [What's new in Microsoft Entra: December 2026](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/whats-new-in-microsoft-entra-december-2026/4556459) | Product roundup | Monthly Entra roundup organised around identity foundations, agent access and network access, including the Identity Risk Reduction Agent in public preview. | [png](assets/blog-whats-new-in-microsoft-entra-december-2026.png) |

Blog screenshots (top of each post, 1200x630):

**b01: Microsoft named a Leader in the first-ever Gartner® Magic Quadrant™ for Integrated Security Operations Center Systems**

![b01](assets/blog-microsoft-named-a-leader-gartner-isoc.png)

**b02: Sign up to join Security Circles**

![b02](assets/blog-sign-up-to-join-security-circles.png)

**b03: What’s new in Microsoft Security: December 2026**

![b03](assets/blog-whats-new-in-microsoft-security-december-2026.png)

**b04: What's new in Microsoft Entra: December 2026**

![b04](assets/blog-whats-new-in-microsoft-entra-december-2026.png)

## What's new on Learn

Latest heading on each product's source, with every entry under it. Sentinel, Perception and Agent 365 use official Tech Community blog posts. In-window is yes only for a day inside 30 Nov-6 Dec 2026 IST, or a week whose Monday-Sunday is exactly that window.

### Microsoft Sentinel

Source used: Microsoft Sentinel Blog on Tech Community: the newest post that lists new features, "Ignite 2026: What's new in Microsoft Sentinel" (17 Nov 2026). The latest post titled by month is "What's new in Microsoft Sentinel: October 2026" (30 Oct 2026); the Ignite post is newer and covers November, so it was used.  
Latest heading: **Ignite 2026: What's new in Microsoft Sentinel (published November 17, 2026)**  
Screenshot: [png](assets/learn-microsoft-sentinel.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l01 | Integrated Security Operations Center (ISOC) expands to Microsoft Sentinel customers | 2026-11-17 (day) | - | Sentinel customers on M365 E5, E7 or Defender Suite can opt in to ISOC in Defender from 17 November, gaining 90-day retention and cheaper ingestion. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/ignite-2026-what-s-new-in-microsoft-sentinel/ba-p/4571174#community-4571174-toc-hId--1546787465) |
| l02 | More visibility into automation | 2026-11-17 (day) | Preview | Defender portal audit logs now record who created, edited, switched on or off, or deleted automation rules and generated playbooks. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/ignite-2026-what-s-new-in-microsoft-sentinel/ba-p/4571174#community-4571174-toc-hId-940725368) |
| l03 | Expand security visibility for stronger protection | 2026-11-17 (day) | - | The connector catalogue passes 500, adding sources such as Edge for Business, CrowdStrike, Wiz and OpenAI audit logs, with multi-instance support. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/ignite-2026-what-s-new-in-microsoft-sentinel/ba-p/4571174#community-4571174-toc-hId-1620783738) |
| l04 | Analyze security data together with ingest-time data normalization | 2026-11-17 (day) | - | Microsoft-managed parsers will normalise selected logs into standard schemas as they arrive; public preview is planned for December 2026. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/ignite-2026-what-s-new-in-microsoft-sentinel/ba-p/4571174#community-4571174-toc-hId--186670725) |
| l05 | Build Microsoft Sentinel connectors faster with AI in VS code | 2026-11-17 (day) | - | An AI agent in VS Code that drafts, checks and deploys Sentinel connectors is due to reach general availability by the end of November. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/ignite-2026-what-s-new-in-microsoft-sentinel/ba-p/4571174#community-4571174-toc-hId-493387645) |
| l06 | Monitor connector health and data ingestion | 2026-11-17 (day) | Preview | A Data & Connectors Overview tab in Defender shows connector health, ingestion volume and latency across the analytics and data lake tiers. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/ignite-2026-what-s-new-in-microsoft-sentinel/ba-p/4571174#community-4571174-toc-hId--1314066818) |

### Intune

Source used: https://learn.microsoft.com/en-us/intune/whats-new/ (as given).  
Latest heading: **Week of November 30, 2026**  
Screenshot: [png](assets/learn-intune.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l07 | Install available declarative VPP and LOB apps in Company Portal | 2026-11-30 (week) | - | The iOS and iPadOS Company Portal can offer declarative VPP and line-of-business apps marked Available, if Company Portal itself is DDM-managed. | yes | [link](https://learn.microsoft.com/en-us/intune/whats-new/#install-available-declarative-vpp-and-lob-apps-in-company-portal) |

### Defender XDR

Source used: https://learn.microsoft.com/en-us/defender-xdr/whats-new (as given).  
Latest heading: **November 2026**  
Screenshot: [png](assets/learn-defender-xdr.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l08 | Domain filter in device inventory portal | 2026-11 (month) | - | Device inventory gains an Active Directory domain filter, so investigators can narrow the list to one domain's machines. | no | [link](https://learn.microsoft.com/en-us/defender-xdr/whats-new#november-2026) |
| l09 | Expanded identity activity visibility in advanced hunting | 2026-11 (month) | - | Advanced hunting adds more Active Directory events to the identity tables, covering directory replication, GPO updates, LDAP searches and Kerberos binds. | no | [link](https://learn.microsoft.com/en-us/defender-xdr/whats-new#november-2026) |
| l10 | Alert grouping for custom detection rules | 2026-11 (month) | Preview | From 17 November, custom detection rules can merge related alerts from one rule into a single incident using a time frame and matching criteria. | no | [link](https://learn.microsoft.com/en-us/defender-xdr/whats-new#november-2026) |
| l11 | Protect AI assets from trusted-identity attacks | 2026-11 (month) | Preview | New coverage detects and disrupts device code phishing aimed at GitHub Copilot CLI; best results need the GitHub connector at Enterprise level. | no | [link](https://learn.microsoft.com/en-us/defender-xdr/whats-new#november-2026) |
| l12 | New navigation | 2026-11 (month) | Preview | The Defender portal menu is reorganised so Sentinel pages sit where they are used; ISOC tenants get new paths and others keep the old ones. | no | [link](https://learn.microsoft.com/en-us/defender-xdr/whats-new#november-2026) |
| l13 | Entity mapping enhancements for custom detection rules | 2026-11 (month) | Preview | From 17 November, custom detections can map up to four identifiers per entity and repeat an entity type, with more identifiers supported. | no | [link](https://learn.microsoft.com/en-us/defender-xdr/whats-new#november-2026) |

### Purview

Source used: https://learn.microsoft.com/en-us/purview/whats-new (as given); the first heading, "What's planned for Microsoft Purview", is a forward-looking list, so the latest dated heading was used.  
Latest heading: **October 2026**  
Screenshot: [png](assets/learn-purview.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l14 | Endpoint data loss prevention (DLP) can now monitor sensitive data transferred over FTP and SFTP | 2026-10 (month) | GA | Endpoint DLP can watch FTP and SFTP transfers and apply restrictive actions once those activities are added to a policy. | no | [link](https://learn.microsoft.com/en-us/purview/whats-new#data-loss-prevention) |

### Microsoft Entra

Source used: https://learn.microsoft.com/en-us/entra/fundamentals/whats-new (dated release notes; switched from /whats-new-overview, which has no dated entries, per Shalabh's t18u decision).  
Latest heading: **November 2026**  
Screenshot: [png](assets/learn-entra.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l15 | Public Preview - Hard deletion protection | 2026-11 (month) | Preview | Preview: stops critical Entra objects, such as Agent IDs, from being permanently deleted, leaving time to restore them. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---hard-deletion-protection) |
| l16 | Public Preview - Role-enabled group synchronization | 2026-11 (month) | Preview | Preview: cross-tenant sync can copy role-assignable security groups between Entra tenants without rebuilding them. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---role-enabled-group-synchronization) |
| l17 | Public Preview - Microsoft Entra Backup and Recovery Premium | 2026-11 (month) | Preview | Preview: Premium keeps daily identity backups for up to 30 days, versus 7 days on Standard, through Microsoft 365 Backup. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---microsoft-entra-backup-and-recovery-premium) |
| l18 | General Availability - Guest lifecycle policies in Lifecycle Workflows | 2026-11 (month) | GA | Generally available: tenant policies can disable or remove guest accounts that fail attestation, inactivity, access or sponsor checks. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---guest-lifecycle-policies-in-lifecycle-workflows) |
| l19 | General Availability - Guest sponsorship in My Account | 2026-11 (month) | GA | Generally available: sponsors can see and manage the guests they sponsor from My Account. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---guest-sponsorship-in-my-account) |
| l20 | Public Preview - User-centric access reviews for access packages | 2026-11 (month) | Preview | Preview: one user-centric review can cover access packages together with groups and apps, and a deny removes the assignment. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---user-centric-access-reviews-for-access-packages) |
| l21 | General Availability - Prevent unauthorized changes to Active Directory users and groups | 2026-11 (month) | GA | Generally available: designated Active Directory group membership can be changed only through Entra provisioning. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---prevent-unauthorized-changes-to-active-directory-users-and-groups) |
| l22 | General Availability - Detect drift in access package entitlements | 2026-11 (month) | GA | Generally available: daily drift reports show where access-package entitlements differ from policy, and can realign them. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---detect-drift-in-access-package-entitlements) |
| l23 | Public Preview - PIM-only mode for Azure RBAC | 2026-11 (month) | Preview | Preview: Azure role assignments can be restricted so they are managed only through Privileged Identity Management. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---pim-only-mode-for-azure-rbac) |
| l24 | Public Preview - Activate eligible roles and connect to Azure resources from My Access | 2026-11 (month) | Preview | Preview: My Access lists active and eligible Azure resource roles and can open those resources through Cloud Shell. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---activate-eligible-roles-and-connect-to-azure-resources-from-my-access) |
| l25 | Public Preview - New PIM admin experience | 2026-11 (month) | Preview | Preview: PIM admin updates add a role-assignment blade, Bastion session recording and combined audit logs. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---new-pim-admin-experience) |
| l26 | Public Preview - Least-privilege role activation and role recommendations in PIM | 2026-11 (month) | Preview | Preview: users can activate a lower Azure role when policy allows, and can ask Security Copilot for a role recommendation. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---least-privilege-role-activation-and-role-recommendations-in-pim) |
| l27 | Public Preview - Just-in-time Azure resource access for agents and agent identities in PIM | 2026-11 (month) | Preview | Preview: agents can hold eligible Azure resource roles and activate them only when needed. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---just-in-time-azure-resource-access-for-agents-and-agent-identities-in-pim) |
| l28 | Public Preview - PIM for app roles | 2026-11 (month) | Preview | Preview: Privileged Identity Management extends to app roles defined in app registrations. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---pim-for-app-roles) |
| l29 | General Availability - PIM custom extensions | 2026-11 (month) | GA | Generally available: a custom REST API can check tickets or compliance rules during PIM activation, before or after approval. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---pim-custom-extensions) |
| l30 | Public Preview - Conditional Access policy plans | 2026-11 (month) | Preview | Preview: policy plans hold shared assignments and conditions, with rules for each access requirement, including agent templates. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---conditional-access-policy-plans) |
| l31 | Public Preview - Tenant governance relationship enhancements | 2026-11 (month) | Preview | Preview: tenant governance relationships can expire, renew, span multiple tiers, and be switched through delegated access. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---tenant-governance-relationship-enhancements) |
| l32 | Public Preview - Cross-tenant drift reporting | 2026-11 (month) | Preview | Preview: admins get one view of configuration drift across the tenants they govern. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---cross-tenant-drift-reporting) |
| l33 | Public Preview - Configuration deployments in Tenant Governance | 2026-11 (month) | Preview | Preview: a configuration baseline can be deployed to the home tenant or to governed tenants. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---configuration-deployments-in-tenant-governance) |
| l34 | Public Preview - Multitenant agent management with Microsoft Entra Tenant Governance | 2026-11 (month) | Preview | Preview: from the Microsoft 365 admin center, admins can inventory, add, block and review agents across governed tenants. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---multitenant-agent-management-with-microsoft-entra-tenant-governance) |
| l35 | Public Preview - Conditional Access support for account recovery and onboarding | 2026-11 (month) | Preview | Preview: Conditional Access can cover account recovery and identity-verified onboarding in Lifecycle Workflows. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---conditional-access-support-for-account-recovery-and-onboarding) |
| l36 | Public Preview - Require identity verification with Conditional Access | 2026-11 (month) | Preview | Preview: a Conditional Access grant can require a Verified ID credential and Face Check before access. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---require-identity-verification-with-conditional-access) |
| l37 | Public Preview - Government ID-based onboarding in Lifecycle Workflows | 2026-11 (month) | Preview | Preview: joiner workflows can check a new user's government ID through a verification partner before onboarding. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---government-id-based-onboarding-in-lifecycle-workflows) |
| l38 | Public Preview - Identity verification for risk remediation | 2026-11 (month) | Preview | Preview: risky users can be asked to complete identity verification, which can clear the risk. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---identity-verification-for-risk-remediation) |
| l39 | Public Preview - Credential provenance and identity verification status | 2026-11 (month) | Preview | Preview: admins can see whether a user's identity was verified and how supported credentials were registered. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---credential-provenance-and-identity-verification-status) |
| l40 | Public Preview - Register a passkey during account recovery | 2026-11 (month) | Preview | Preview: after identity verification, users can register a passkey in the same recovery session. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---register-a-passkey-during-account-recovery) |
| l41 | Public Preview - Pre-logon device connectivity | 2026-11 (month) | Preview | Preview: Windows devices can reach approved private resources, such as domain controllers, before sign-in. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---pre-logon-device-connectivity) |
| l42 | Public Preview - Secure enterprise browser for BYOD with Microsoft Edge for Business | 2026-11 (month) | Preview | Preview: a work profile in Edge for Business can reach private web apps through Private Access without the Global Secure Access client. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---secure-enterprise-browser-for-byod-with-microsoft-edge-for-business) |
| l43 | Public Preview - Require sign-in every time for Private Access apps | 2026-11 (month) | Preview | Preview: Private Access can force a fresh Conditional Access check on every new connection to a sensitive app. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---require-sign-in-every-time-for-private-access-apps) |
| l44 | Public Preview - Native Authentication API version 2 and SDKs | 2026-11 (month) | Preview | Preview: Native Authentication API v2 and SDKs simplify building sign-up and sign-in into mobile and single-page apps. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---native-authentication-api-version-2-and-sdks) |
| l45 | Public Preview - Bring your own UX authentication | 2026-11 (month) | Preview | Preview: customers can host their own sign-in pages while External ID still enforces authentication and single sign-on. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---bring-your-own-ux-authentication) |
| l46 | Public Preview - Time-based one-time passcodes for external users | 2026-11 (month) | Preview | Preview: external tenants can use time-based one-time passcodes from Authenticator or another app as a second factor. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---time-based-one-time-passcodes-for-external-users) |
| l47 | Public Preview - External ID AI agent toolkit | 2026-11 (month) | Preview | Preview: skills for coding agents help onboard an app to External ID or move it to Native Authentication API v2. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---external-id-ai-agent-toolkit) |
| l48 | Public Preview - Self-service credential management APIs | 2026-11 (month) | Preview | Preview: signed-in customers can register passkeys and change passwords inside an app with delegated permissions. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---self-service-credential-management-apis) |
| l49 | Public Preview - MemberOf Next and Transitive Reports To in dynamic membership groups | 2026-11 (month) | Preview | Preview: dynamic groups can include members of other groups, or a manager's full reporting chain. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---memberof-next-and-transitive-reports-to-in-dynamic-membership-groups) |
| l50 | General Availability - Relative time-based triggers in Lifecycle Workflows | 2026-11 (month) | GA | Generally available: workflows can run a set time before or after lifecycle milestones. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---relative-time-based-triggers-in-lifecycle-workflows) |
| l51 | General Availability - Private network connector enhancements | 2026-11 (month) | GA | Generally available: private network connectors get better load balancing plus health and diagnostic reporting. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---private-network-connector-enhancements) |
| l52 | General Availability - Microsoft MCP Server for IT Admins | 2026-11 (month) | GA | Generally available: AI agents can read and manage Entra data, and read Intune data, through natural language. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---microsoft-mcp-server-for-it-admins) |
| l53 | Public Preview - Dynamic permissions for permission remediation | 2026-11 (month) | Preview | Preview: Governance can flag agent identities with excess permissions in connected apps and suggest a fix. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---dynamic-permissions-for-permission-remediation) |
| l54 | General Availability - Automated lifecycle management of agent identities | 2026-11 (month) | GA | Generally available: agent lifecycle policies notify sponsors and can disable agents inactive for 60 days. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#general-availability---automated-lifecycle-management-of-agent-identities) |
| l55 | Public Preview - Access packages for digital teammates | 2026-11 (month) | Preview | Preview: access packages can be assigned to digital teammates, with approval and time limits. | no | [link](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#public-preview---access-packages-for-digital-teammates) |

### Defender for Cloud

Source used: https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes (as given).  
Latest heading: **November 2026**  
Screenshot: [png](assets/learn-defender-for-cloud.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l56 | Arc proxy support for Defender for SQL Servers on Machines | 2026-11-04 (day) | - | Defender for SQL Servers on Machines now works for Arc-enabled SQL Server behind an Arc proxy, starting from extension 2.0.3585.403. | no | [link](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#arc-proxy-support-for-defender-for-sql-servers-on-machines) |

### Microsoft Perception

Source used: No What's new or release-notes page on Learn (/security/agentic-security/whats-new and /release-notes return 404; the Perception docs table of contents has no such page). Used the official Microsoft Perception Blog on Tech Community: "What's new with Microsoft Perception at Ignite 2026" (17 Nov 2026).  
Latest heading: **What's new with Microsoft Perception at Ignite 2026 (published November 17, 2026)**  
Screenshot: [png](assets/learn-microsoft-perception.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l57 | A cyber stack built for agentic security | 2026-11-17 (day) | - | Microsoft frames Perception as the orchestration layer of a three-part cyber stack, feeding signals and context to specialised models and agent teams. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId--1130952451) |
| l58 | Microsoft Perception is now generally available | 2026-11-17 (day) | GA | Project Perception is now generally available as Microsoft Perception, with red, blue and green agent teams run through reviewable playbooks. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId-1356560382) |
| l59 | Stop threats at machine speed | 2026-11-17 (day) | - | The Triage Agent handles roughly 80% of a typical Defender alert queue, and the Attack Investigation Agent rebuilds timelines for confirmed threats. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId--450894081) |
| l60 | Think like an attacker with advanced code scanning | 2026-11-17 (day) | - | A web pen test playbook lets an agent probe authorised apps, with MDASH code-scanning findings validated and newer MAI-Cyber models supported. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId--1578290174) |
| l61 | Shrink your attack surface | 2026-11-17 (day) | - | AI Readiness Initiatives group exposure fixes into programmes, and a Risk Reduction Agent can patch through Intune or shield a flaw until patching. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId-909222659) |
| l62 | Secure your AI and agents | 2026-11-17 (day) | - | With Microsoft 365 E7, Perception gives one view of AI agents' access and behaviour, and playbooks drive remediation of risky agents. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId--898231804) |
| l63 | Put agentic security to work, and stay in control | 2026-11-17 (day) | - | APIs and MCP let ITSM, SIEM or SOAR tools start Perception playbooks, and new usage dashboards and a cost calculator track agent spend. | no | [link](https://techcommunity.microsoft.com/t5/microsoft-perception-blog/what-s-new-with-microsoft-perception-at-ignite-2026/ba-p/4571834#community-4571834-toc-hId-1589281029) |

### Security Copilot

Source used: Learn page found: https://learn.microsoft.com/en-us/copilot/security/whats-new-copilot-security.  
Latest heading: **April 2026**  
Screenshot: [png](assets/learn-security-copilot.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l64 | Security Analyst Agent - Public preview | 2026-04 (month) | Preview | The Security Analyst Agent runs multi-step investigations across Defender and Sentinel data and returns prioritised risks with reasoning and evidence. | no | [link](https://learn.microsoft.com/en-us/copilot/security/whats-new-copilot-security#security-analyst-agent---public-preview) |

### Agent 365

Source used: No What's new or release-notes page on Learn (/microsoft-agent-365/whats-new returns 404; the Agent 365 docs table of contents has no such page). Used the official Agent 365 Blog on Tech Community: "What's new in Microsoft Agent 365: Ignite 2026" (17 Nov 2026).  
Latest heading: **What's new in Microsoft Agent 365: Ignite 2026 (published November 17, 2026)**  
Screenshot: [png](assets/learn-agent-365.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l65 | Connect your agent estate across platforms | 2026-11-17 (day) | - | Connected platforms bring agents built in tools such as Agentforce, Databricks Genie or Bedrock into one Agent 365 view for IT and security. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-2057624060) |
| l66 | Local and shadow agent discovery | 2026-11-17 (day) | - | Defender (now GA) and Global Secure Access (preview) find over 60 local agents, like Claude Code and Copilot CLI, plus their MCP servers. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-250169597) |
| l67 | Secure local agents with Entra Agent ID | 2026-11-17 (day) | Preview | Entra Agent ID gives discovered local agents, starting with GitHub Copilot CLI and Claude Code, their own identity so access rules can target them. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--1557284866) |
| l68 | Extend Entra Agent ID to Microsoft Autopilot | 2026-11-17 (day) | Preview | Entra Agent ID support extends to agents in Microsoft Autopilot, alongside Copilot Studio and Foundry agents. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-930227967) |
| l69 | Export Agent Activity | 2026-11-17 (day) | - | Admins can stream agent traces from Agent 365 into their own Azure Monitor and Application Insights, choosing which prompts and responses go along. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--877226496) |
| l70 | Tools Registry | 2026-11-17 (day) | - | A tools registry (GA) lists the tools and connections agents use and flags risky ones; linking outside catalogues enters private preview in December. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-1610286337) |
| l71 | Agent Map Use Cases | 2026-11-17 (day) | Preview | Agent map use cases sort agent sessions by type of work, helping admins spot duplicate agents and adoption patterns. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--197168126) |
| l72 | Manage agents across multiple tenants at scale | 2026-11-17 (day) | Preview | Partners and multi-tenant organisations get one Agent 365 view of agents across the tenants they manage, in the Microsoft 365 admin center. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--2004622589) |
| l73 | Expand usage insights for Microsoft agents to Agent 365 core users | 2026-11-17 (day) | GA | Users with qualifying Microsoft 365 subscriptions gain Agent 365 usage and activity insights for Microsoft-built and Microsoft-platform agents. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-482890244) |
| l74 | Plugins, skills, and MCP server governance | 2026-11-17 (day) | - | Plugin and skill governance for Copilot and Copilot Cowork is GA; MCP servers from Azure AI Gateway and LiteLLM join in preview. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-467785135) |
| l75 | Local and shadow agent governance | 2026-11-17 (day) | Preview | Admins can review discovered local agents and block unapproved ones with Intune, Defender and Global Secure Access controls. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--1339669328) |
| l76 | Copilot Cowork with Agent 365 plugin | 2026-11-17 (day) | Preview | An Agent 365 plugin for Copilot Cowork lets admins inspect and govern their AI estate by describing the outcome they want in plain language. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-1147843505) |
| l77 | Action center | 2026-11-17 (day) | - | Action center collects governance tasks, starting with inactive agents and agents that have no owner. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--659610958) |
| l78 | Dynamic agent risk | 2026-11-17 (day) | Preview | Each agent gets one risk level built from runtime signals and exposure, updated as it acts, shown across Agent 365, Defender and other consoles. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-20447412) |
| l79 | Identity and access controls that adapt to risk | 2026-11-17 (day) | - | Conditional Access can now re-check policy at the moment an agent acts and set separate rules for agents acting on a user's behalf. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--1787007051) |
| l80 | Data security for Microsoft and local agents | 2026-11-17 (day) | Preview | Purview DLP can stop sensitive data reaching Microsoft agents and local agents such as Claude Code and GitHub Copilot tools. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-700505782) |
| l81 | Runtime protection for local agents | 2026-11-17 (day) | GA | Defender runtime protection for local agents on Windows is now GA, blocking malicious instructions mid-loop for agents like Claude Code and OpenClaw. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--1106948681) |
| l82 | Security posture for third-party agents and tools | 2026-11-17 (day) | Preview | Defender posture assessment now covers agents on Amazon Bedrock, Google Gemini and Vertex AI, and Anthropic Claude, in the shared AI agent inventory. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-2078726093) |
| l83 | Endpoint and network controls for local agents | 2026-11-17 (day) | Preview | Intune policies set file and network limits that Microsoft Execution Containers enforce on Windows, outside the agent's own control. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-271271630) |
| l84 | Agent 365 Business Analytics | 2026-11-17 (day) | - | Business Analytics puts AI spend, usage and value across Microsoft and other providers in one place for business leaders. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId-951330000) |
| l85 | Agent 365 Cost Management | 2026-11-17 (day) | - | Cost Management tracks AI consumption by user, service, agent and model, with spending limits and alerts at several levels. | no | [link](https://techcommunity.microsoft.com/t5/agent-365-blog/what-s-new-in-microsoft-agent-365-ignite-2026/ba-p/4571753#community-4571753-toc-hId--856124463) |

### MDASH

Source used: No separate MDASH page on Learn (/security-exposure-management/mdash/whats-new returns 404). MDASH updates are published on the Microsoft Security Exposure Management What's new page (https://learn.microsoft.com/en-us/security-exposure-management/whats-new); only entries under its latest heading that name Codename MDASH are listed.  
Latest heading: **November 2026**  
Screenshot: [png](assets/learn-mdash.png)

| id | title | date | status | summary | in window | link |
|---|---|---|---|---|---|---|
| l86 | Codename MDASH - Finding validation and scan improvements | 2026-11-20 (day) | - | MDASH code-scanning findings can feed a Perception web pen test playbook, with cheaper scans, fewer duplicate findings and a lower model requirement. | no | [link](https://learn.microsoft.com/en-us/security-exposure-management/whats-new#codename-mdash---finding-validation-and-scan-improvements) |


## Coming soon

Official Microsoft 365 Roadmap items for security products whose rollout month is December 2026 through March 2027 (rollout month starts within 90 days after the window end, 6 Dec 2026). Launched and US-Government-only items are left out. Worldwide ID is primary; matching US Government IDs are under also ids. Intune "In development" entries on Learn are included and have no Roadmap ID.

Items per product: Microsoft Purview 48, Microsoft Intune 14, Microsoft 365 1, Microsoft 365 admin center 1, Microsoft Entra 1, Microsoft Copilot (Microsoft 365) 1. Total 63 items (an item tagged to several products is counted under each).

| id | product | title | status | rollout | added / last modified | also ids | summary |
|---|---|---|---|---|---|---|---|
| rm01 | Microsoft Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Bulk replacement or removal of a retention label](https://www.microsoft.com/microsoft-365/roadmap?id=392456) | In development | December CY2026 | 2024-04-12 / 2026-04-03 | 392457 (GCC/GCC High/DoD) | Admins can replace or remove a retention label in bulk, tenant-wide or scoped with KQL and adaptive or static scopes. |
| rm02 | Microsoft Purview | [Microsoft Purview compliance portal: eDiscovery - Advanced Review Set Explorer](https://www.microsoft.com/microsoft-365/roadmap?id=484086) | In development | December CY2026 | 2025-03-07 / 2026-08-14 | 565372 (GCC/GCC High/DoD) | Review set analytics in eDiscovery add Kusto-style exploration to see item types, patterns and trends. |
| rm03 | Microsoft Purview | [Microsoft Purview: eDiscovery- CMK (Customer managed key) for eDiscovery direct export](https://www.microsoft.com/microsoft-365/roadmap?id=557684) | In development | December CY2026 | 2026-02-25 / 2026-08-17 | 565373 (GCC/GCC High/DoD) | eDiscovery direct export can use customer-managed encryption keys. |
| rm04 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management – Archive SharePoint files under retention](https://www.microsoft.com/microsoft-365/roadmap?id=561208) | Rolling out | December CY2026 | 2026-05-05 / 2026-12-04 | 562345 (GCC/GCC High/DoD) | SharePoint retention policies can archive files, not just keep or delete them. |
| rm05 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Count of Labelled Documents Condition](https://www.microsoft.com/microsoft-365/roadmap?id=562342) | In development | December CY2026 | 2026-05-15 / 2026-08-11 | - | A new Exchange DLP condition triggers when an email carries more than a set number of attachments with a matching sensitivity label. |
| rm06 | Microsoft Purview | [Microsoft Purview: Endpoint Data Loss Prevention - Allow customer to scope JIT Audit to specific user or user group](https://www.microsoft.com/microsoft-365/roadmap?id=562991) | In development | December CY2026 | 2026-05-26 / 2026-09-14 | - | Endpoint DLP just-in-time audit can be limited to chosen users or groups. |
| rm07 | Microsoft Purview | [Endpoint Data Loss Prevention — Endpoint DLP now supports a pre curated list of file extensions for the file extension condition](https://www.microsoft.com/microsoft-365/roadmap?id=562993) | In development | December CY2026 | 2026-05-27 / 2026-09-18 | - | Endpoint DLP gets a curated list of file extensions for its extension condition, replacing free-text entry. |
| rm08 | Microsoft Purview | [Microsoft Purview: eDiscovery - In-product diagnostics to troubleshoot common challenges](https://www.microsoft.com/microsoft-365/roadmap?id=565222) | In development | December CY2026 | 2026-06-05 / 2026-11-04 | - | eDiscovery gains self-service diagnostics that flag case permission, security filter and policy status problems. |
| rm09 | Microsoft Purview | [Microsoft Purview: Insider Risk Management - DS Triage Agent for IRM available in Defender](https://www.microsoft.com/microsoft-365/roadmap?id=567472) | In development | December CY2026 | 2026-07-09 / 2026-07-09 | - | Insider Risk Management triage-agent summaries will appear in the Defender alert queue. |
| rm10 | Microsoft 365, Microsoft 365 admin center, Microsoft Entra | [Microsoft 365: Entra ID Backup & Recovery](https://www.microsoft.com/microsoft-365/roadmap?id=567885) | In development | December CY2026 | 2026-09-01 / 2026-09-01 | - | Entra objects can be backed up for 30 days and restored to a point in time through Microsoft 365 Backup. |
| rm11 | Microsoft Purview | [Microsoft Purview: Information Protection-Auto-labeling for legacy Office files](https://www.microsoft.com/microsoft-365/roadmap?id=574363) | In development | December CY2026 | 2026-10-13 / 2026-11-25 | 578872 (GCC/GCC High/DoD) | Server-side auto-labeling will evaluate and label older Word, Excel and PowerPoint files in SharePoint and OneDrive. |
| rm12 | Microsoft Purview | [Microsoft Purview compliance portal:  eDiscovery (Premium) – Hold reports](https://www.microsoft.com/microsoft-365/roadmap?id=93268) | In development | January CY2027 | 2022-06-02 / 2026-08-17 | 93269 (GCC/GCC High/DoD) | Built-in eDiscovery Premium reports list every legal hold across cases, with sorting, filtering and download. |
| rm13 | Microsoft Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Introduction of secure workflow to bypass legal holds and retention policies](https://www.microsoft.com/microsoft-365/roadmap?id=392838) | In development | January CY2027 | 2024-05-22 / 2026-11-17 | 473493 (GCC/GCC High/DoD) | A priority cleanup workflow lets admins delete Exchange items that a broader retention policy or legal hold would keep, under a separate role. |
| rm14 | Microsoft Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Automatic data preservation for high-risk users](https://www.microsoft.com/microsoft-365/roadmap?id=392839) | In development | January CY2027 | 2024-05-06 / 2026-11-17 | 566324 (GCC/GCC High/DoD) | Adaptive Protection risk levels can trigger automatic data preservation for high-risk users. |
| rm15 | Microsoft Purview | [Microsoft Purview compliance portal: Scanner data export for custom reporting](https://www.microsoft.com/microsoft-365/roadmap?id=494839) | In development | January CY2027 | 2025-05-22 / 2026-10-29 | - | The information protection scanner exports label and classification results to SQL tables for custom reports. |
| rm16 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention- Adaptive Scopes for DLP for SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=549288) | In development | January CY2027 | 2026-01-21 / 2026-08-27 | - | DLP policies for SharePoint can target sites dynamically using attributes such as URL, name or metadata. |
| rm17 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management– Hard delete capability for OneDrive and SharePoint through secure priority cleanup workflows](https://www.microsoft.com/microsoft-365/roadmap?id=558343) | In development | January CY2027 | 2026-03-09 / 2026-12-01 | 561034 (GCC/GCC High/DoD) | A secured cleanup workflow lets compliance admins hard-delete OneDrive and SharePoint content that retention would normally keep. |
| rm18 | Microsoft Purview | [Microsoft Purview: Information Protection- File Labeler and File Viewer for MacOS](https://www.microsoft.com/microsoft-365/roadmap?id=561327) | In development | January CY2027 | 2026-05-07 / 2026-10-13 | - | Information Protection File Labeler and File Viewer come to macOS, with core functions available. |
| rm19 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Reusable Global List for Exchange Online](https://www.microsoft.com/microsoft-365/roadmap?id=561919) | In development | January CY2027 | 2026-05-13 / 2026-08-11 | - | Exchange DLP gets reusable global lists of keywords, domains and addresses shared across rules. |
| rm20 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - AI Powered Data Loss Prevention Policy Optimizer](https://www.microsoft.com/microsoft-365/roadmap?id=564616) | In development | January CY2027 | 2026-06-02 / 2026-07-15 | - | An AI-powered DLP Policy Optimizer finds overlapping or redundant rules and suggests improvements. |
| rm21 | Microsoft Purview | [Microsoft Purview: Information Protection - Rights Management connector – Certificate-based authentication](https://www.microsoft.com/microsoft-365/roadmap?id=564617) | In development | January CY2027 | 2026-06-03 / 2026-11-24 | - | The Rights Management connector moves from shared secrets to certificate-based authentication through the admin's own Entra app registration. |
| rm22 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Endpoint DLP now detects sensitivity labels on files inside archives](https://www.microsoft.com/microsoft-365/roadmap?id=566617) | In development | January CY2027 | 2026-06-25 / 2026-07-06 | - | Endpoint DLP will detect sensitivity labels on files inside archives such as zip files, with finer admin control. |
| rm23 | Microsoft Purview | [Microsoft Purview: Information Protection - Sensitivity Labels for Microsoft Entra Security Groups](https://www.microsoft.com/microsoft-365/roadmap?id=568217) | In development | January CY2027 | 2026-07-28 / 2026-11-17 | - | Sensitivity labels can be applied to Entra cloud security groups, as they already are for Microsoft 365 groups. |
| rm24 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - SLA Based Alert Reporting Dashboard](https://www.microsoft.com/microsoft-365/roadmap?id=568372) | In development | January CY2027 | 2026-07-28 / 2026-10-21 | - | A built-in DLP dashboard tracks alert response times against customizable service levels. |
| rm25 | Microsoft Purview | [Microsoft Purview: Unified Classification Management Experience](https://www.microsoft.com/microsoft-365/roadmap?id=570844) | In development | January CY2027 | 2026-09-15 / 2026-12-01 | - | One classification workspace will manage sensitive information types, exact data match, fingerprints and trainable classifiers. |
| rm26 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management-Legacy Teams retention policies covering Copilot will be treated as Teams-only](https://www.microsoft.com/microsoft-365/roadmap?id=571306) | In development | January CY2027 | 2026-09-18 / 2026-10-28 | - | Legacy Teams retention policies that also covered Copilot interactions will be treated as Teams-only. |
| rm27 | Microsoft Purview | [Microsoft Purview: Introducing IRM Alert classification](https://www.microsoft.com/microsoft-365/roadmap?id=576710) | In development | January CY2027 | 2026-10-22 / 2026-11-19 | - | Insider risk analysts can label alerts true positive, benign or false positive. |
| rm28 | Microsoft Purview | [Microsoft Purview: Endpoint Data Loss Prevention-View-only access to device onboarding with the View-Only Device Management role](https://www.microsoft.com/microsoft-365/roadmap?id=577187) | In development | January CY2027 | 2026-10-20 / 2026-11-11 | - | A View-Only Device Management role gives read access to Endpoint DLP device onboarding without broad admin rights. |
| rm29 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Restrict Cowork grounding on content with pre-classified sensitive info types](https://www.microsoft.com/microsoft-365/roadmap?id=582559) | In development | January CY2027 | 2026-12-04 / 2026-12-04 | - | Cowork DLP can stop Cowork from grounding on files and mail already classified with chosen sensitive information types. |
| rm30 | Microsoft Purview | [Microsoft Purview: Information Protection - Auth Consent Page for Recurring Classification in Purview](https://www.microsoft.com/microsoft-365/roadmap?id=582702) | In development | January CY2027 | 2026-12-04 / 2026-12-04 | - | Customers will grant consent so recurring classification can keep existing content labels current. |
| rm31 | Microsoft Purview | [Microsoft Purview compliance portal: Communication Compliance - Ability to set a retention period for a policy](https://www.microsoft.com/microsoft-365/roadmap?id=68688) | In development | February CY2027 | 2020-09-14 / 2026-12-01 | - | Communication Compliance policies can set how long captured content is kept. |
| rm32 | Microsoft Purview | [Microsoft Purview: Insider Risk Management – Policy Recommendation Panel in IRM](https://www.microsoft.com/microsoft-365/roadmap?id=560600) | In development | February CY2027 | 2026-04-28 / 2026-12-08 | - | Insider Risk Management adds a panel that recommends policies where coverage could be broadened. |
| rm33 | Microsoft Purview | [Microsoft Purview: Endpoint Data Loss Prevention – Ability to protect files stored in the excluded folders in Windows](https://www.microsoft.com/microsoft-365/roadmap?id=562992) | In development | February CY2027 | 2026-05-26 / 2026-10-28 | - | Endpoint DLP extends protection to files in commonly excluded Windows folders such as Temp and AppData. |
| rm34 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Collection and DLP Policies for Intune-Policy Managed Apps](https://www.microsoft.com/microsoft-365/roadmap?id=567311) | In development | February CY2027 | 2026-07-08 / 2026-10-06 | - | Purview DLP will cover Intune MAM-protected mobile apps, controlling clipboard actions and other sensitive data movements. |
| rm35 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Rule-based tagging and auto-resolution of alerts based on business needs of the customer.](https://www.microsoft.com/microsoft-365/roadmap?id=568371) | In development | February CY2027 | 2026-07-28 / 2026-10-12 | - | DLP rules can tag or auto-resolve predictable alerts as they arrive, such as low-severity mail to trusted partners. |
| rm36 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention-Expanded inline protection for unmanaged apps in Edge for Business](https://www.microsoft.com/microsoft-365/roadmap?id=571396) | In development | February CY2027 | 2026-09-15 / 2026-11-06 | - | Edge for Business browser inline protection will cover many more unmanaged generative AI apps under Purview DLP. |
| rm37 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management-Enable version trimming for data covered by retention policies in OneDrive and SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=575284) | In development | February CY2027 | 2026-11-05 / 2026-11-30 | - | Admins can trim file versions piled up by retention in OneDrive and SharePoint without breaking compliance holds. |
| rm38 | Microsoft Copilot (Microsoft 365), Microsoft Purview | [Microsoft Purview compliance portal: Data Lifecycle Management - Retention based on Last Accessed for files in OneDrive and SharePoint](https://www.microsoft.com/microsoft-365/roadmap?id=472030) | In development | March CY2027 | 2024-12-11 / 2026-12-01 | 565866 (GCC/GCC High/DoD) | Retention can be applied to OneDrive and SharePoint items based on when they were last accessed. |
| rm39 | Microsoft Purview | [Microsoft Purview: Purview SDK embedded in Agent Framework SDK](https://www.microsoft.com/microsoft-365/roadmap?id=534609) | In development | March CY2027 | 2025-11-26 / 2026-10-19 | - | The Purview SDK inside the Agent Framework SDK will let developers add classification and data protection to agents. |
| rm40 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management- Azure PST Import](https://www.microsoft.com/microsoft-365/roadmap?id=557559) | In development | March CY2027 | 2026-02-20 / 2026-11-17 | 565865 (GCC/GCC High/DoD) | PST files in Azure Blob Storage will be imported into Exchange Online through a two-step migration. |
| rm41 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management - DLM Meter Change](https://www.microsoft.com/microsoft-365/roadmap?id=560324) | In development | March CY2027 | 2026-05-15 / 2026-11-17 | - | Data Lifecycle Management billing will be based on the volume of retained data. |
| rm42 | Microsoft Purview | [Microsoft Purview: Data Lifecycle Management - Ensure regulatory compliance by deleting inactive OneDrives and mailboxes for departing employees](https://www.microsoft.com/microsoft-365/roadmap?id=566527) | In development | March CY2027 | 2026-06-25 / 2026-11-24 | 569721 (GCC/GCC High/DoD) | Admins will be able to delete content and containers for departed users' inactive OneDrives and mailboxes at scale. |
| rm43 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention - Data Security for non-Microsoft connected apps](https://www.microsoft.com/microsoft-365/roadmap?id=568075) | In development | March CY2027 | 2026-07-21 / 2026-11-19 | - | Purview DLP and auto-labeling will extend to non-Microsoft connected apps such as Google Workspace, Box and Salesforce. |
| rm44 | Microsoft Purview | [Microsoft Purview: DSPM-Copilot Readiness and Data Explorer](https://www.microsoft.com/microsoft-365/roadmap?id=571157) | In development | March CY2027 | 2026-09-15 / 2026-11-11 | - | Purview DSPM will add a Copilot readiness view and a data explorer for exposed or unprotected data. |
| rm45 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention-Upgraded inline protection for Microsoft Entra-managed apps in Edge for Business](https://www.microsoft.com/microsoft-365/roadmap?id=571397) | In development | March CY2027 | 2026-09-15 / 2026-10-06 | - | Inline protection for Entra-managed apps in Edge for Business will add a Conditional Access grant and more flexible rules. |
| rm46 | Microsoft Purview | [Microsoft Purview: Data Loss Prevention-Apply Purview network data security DLP policies to all websites, or all websites except specific cloud apps, through Entra GSA Internet Access integration](https://www.microsoft.com/microsoft-365/roadmap?id=575285) | In development | March CY2027 | 2026-10-12 / 2026-11-24 | - | Network DLP tied to Entra Global Secure Access can cover all websites, or all except named cloud apps. |
| rm47 | Microsoft Purview | [Microsoft Purview: Endpoint Data Loss Prevention-Extend Purview data security to the network layer through integration with Azure Firewall](https://www.microsoft.com/microsoft-365/roadmap?id=577828) | In development | March CY2027 | 2026-11-17 / 2026-11-17 | - | Purview will inspect supported network traffic through Azure Firewall, including server and background-service traffic. |
| rm48 | Microsoft Purview | [Microsoft Purview: Endpoint Data Loss Prevention-Protect sensitive data across agent-to-human and agent-to-tool interactions with expanded DLP controls across local agents](https://www.microsoft.com/microsoft-365/roadmap?id=577862) | In development | March CY2027 | 2026-11-17 / 2026-11-17 | - | Endpoint DLP will cover supported local AI agents, including prompts, files and tool interactions. |
| rm49 | Microsoft Purview | [Microsoft Purview: Information Protection - Improved sensitive information types](https://www.microsoft.com/microsoft-365/roadmap?id=579195) | In development | March CY2027 | 2026-11-17 / 2026-11-17 | - | Microsoft's built-in sensitive information types will be tuned to spot sensitive data more precisely. |
| rm50 | Microsoft Intune | [Scope tags support for Endpoint Privilege Management reports](https://learn.microsoft.com/en-us/intune/whats-new/in-development#scope-tags-support-for-endpoint-privilege-management-reports) | In development | not stated | - (Learn) | - | Endpoint Privilege Management reports will honour a viewer's scope tags and show only the users and devices they may manage. |
| rm51 | Microsoft Intune | [View eSIM profiles and deployment status for Windows devices](https://learn.microsoft.com/en-us/intune/whats-new/in-development#view-esim-profiles-and-deployment-status-for-windows-devices-) | In development | not stated | - (Learn) | - | Windows eSIM profile details and deployment status will show in the Properties Catalog so admins can find devices needing follow-up. |
| rm52 | Microsoft Intune | [Support for the KEYENCE OEMConfig app on Android Enterprise](https://learn.microsoft.com/en-us/intune/whats-new/in-development#support-for-the-keyence-oemconfig-app-on-android-enterprise-) | In development | not stated | - (Learn) | - | Intune will support the KEYENCE OEMConfig app on Android Enterprise so its settings can be configured through OEMConfig. |
| rm53 | Microsoft Intune | [Disable MAC address randomization on macOS Wi-Fi profiles](https://learn.microsoft.com/en-us/intune/whats-new/in-development#disable-mac-address-randomization-on-macos-wi-fi-profiles) | In development | not stated | - (Learn) | - | macOS Wi-Fi profiles will gain a setting to turn off MAC address randomization on managed Macs. |
| rm54 | Microsoft Intune | [Just-in-time registration automatically enabled for eligible iOS/iPadOS tenants](https://learn.microsoft.com/en-us/intune/whats-new/in-development#just-in-time-registration-automatically-enabled-for-eligible-iosipados-tenants-) | In development | 2611 release | - (Learn) | - | Just-in-time registration will switch on automatically for eligible iOS and iPadOS tenants in the 2611 release. |
| rm55 | Microsoft Intune | [Updated minimum supported version for macOS](https://learn.microsoft.com/en-us/intune/whats-new/in-development#updated-minimum-supported-version-for-macos) | In development | not stated | - (Learn) | - | After Apple ships macOS 27, Intune will support macOS 15 and later; older enrolled Macs stay enrolled but new ones cannot enroll. |
| rm56 | Microsoft Intune | [Device query for multiple devices for app inventory on Windows](https://learn.microsoft.com/en-us/intune/whats-new/in-development#device-query-for-multiple-devices-for-app-inventory-on-windows) | In development | not stated | - (Learn) | - | Multi-device query will cover Windows app inventory, so KQL can find installed apps across the fleet. |
| rm57 | Microsoft Intune | [New endpoint security template for Microsoft Defender for Endpoint safe deployment settings](https://learn.microsoft.com/en-us/intune/whats-new/in-development#new-endpoint-security-template-for-microsoft-defender-for-endpoint-safe-deployment-settings) | In development | not stated | - (Learn) | - | A new endpoint security template will manage how Defender for Endpoint updates roll out across Windows devices. |
| rm58 | Microsoft Intune | [Controlled Configuration for Microsoft Defender Antivirus on Windows](https://learn.microsoft.com/en-us/intune/whats-new/in-development#controlled-configuration-for-microsoft-defender-antivirus-on-windows) | In development | not stated | - (Learn) | - | Antivirus settings from Intune or Defender security settings management will override conflicting local or Group Policy settings. |
| rm59 | Microsoft Intune | [Configure Quality Update approvals and policies for Quick Machine Recovery (QMR)](https://learn.microsoft.com/en-us/intune/whats-new/in-development#configure-quality-update-approvals-and-policies-for-quick-machine-recovery-qmr) | In development | not stated | - (Learn) | - | Admins will approve specific quality updates and set separate deployment schedules, including for Quick Machine Recovery. |
| rm60 | Microsoft Intune | [New Linux antivirus settings for Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/intune/whats-new/in-development#new-linux-antivirus-settings-for-microsoft-defender-for-endpoint) | In development | not stated | - (Learn) | - | A Defender Updates template for Linux adds four settings controlling the Defender agent's auto-update behaviour. |
| rm61 | Microsoft Intune | [Mark Windows devices noncompliant when prohibited AI agents are discovered](https://learn.microsoft.com/en-us/intune/whats-new/in-development#mark-windows-devices-noncompliant-when-prohibited-ai-agents-are-discovered) | In development | not stated | - (Learn) | - | Windows compliance policies will mark a device noncompliant when a prohibited local AI agent from an admin list is found. |
| rm62 | Microsoft Intune | [Support for Intune Device control policy for devices managed by Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/intune/whats-new/in-development#support-for-intune-device-control-policy-for-devices-managed-by-microsoft-defender-for-endpoint) | In development | not stated | - (Learn) | - | The Device control attack surface reduction policy will work for devices managed through Defender for Endpoint security settings management. |
| rm63 | Microsoft Intune | [JIT registration reminder during Apple MDM push certificate renewal for iOS and iPadOS](https://learn.microsoft.com/en-us/intune/whats-new/in-development#jit-registration-reminder-during-apple-mdm-push-certificate-renewal-for-ios-and-ipados-) | In development | November 2026 release | - (Learn) | - | From the November 2026 release, renewing an Apple MDM push certificate shows a reminder to set up JIT registration. |

## Retiring and changing soon

Change notices still on the change-notice sources. The Defender for Cloud notice "Upcoming deprecation of the Machines should have a vulnerability assessment solution recommendation" (14 December 2026) is no longer on the release-notes page and is not listed.

| id | product | title | change_type | change_date | summary |
|---|---|---|---|---|---|
| ch01 | Microsoft Entra ID | [Plan for change - Switch from basic auth to workload identity based auth for SAP SuccessFactors provisioning integrations](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#plan-for-change---switch-from-basic-auth-to-workload-identity-based-auth-for-sap-successfactors-provisioning-integrations) | deprecation | 2026-11 | SAP is retiring basic auth for SuccessFactors APIs, so Entra provisioning to and from SuccessFactors must use workload identity. |
| ch02 | Microsoft Sentinel | [Updated date: Microsoft Sentinel in the Azure portal to be retired March 2027](https://learn.microsoft.com/en-us/azure/sentinel/whats-new#updated-date-microsoft-sentinel-in-the-azure-portal-to-be-retired-march-2027) | retirement | 2027-03-31 | After the Azure portal experience for Sentinel ends, it will be supported only in the Defender portal; start planning the move. |
| ch03 | Defender for Cloud | [Classic Defender for SQL APIs retirement](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#classic-defender-for-sql-apis-retirement) | retirement | 2027-08-16 | The classic Defender for SQL vulnerability assessment and threat protection APIs will be shut down; move integrations to the supported setup. |
| ch04 | Microsoft Intune | [Plan for Change: Intune is moving to support iOS/iPadOS 18 and later](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-intune-is-moving-to-support-iosipados-18-and-later) | deprecation | not stated | Once Apple ships iOS/iPadOS 27, Intune, Company Portal and app protection drop support for older iPhone and iPad versions; check device reports. |
| ch05 | Microsoft Intune | [Plan for change: Intune is moving to support macOS 15 and higher later this year](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-intune-is-moving-to-support-macos-15-and-higher-later-this-year) | deprecation | not stated | Soon after macOS 27 arrives, new Macs on macOS 14 or older cannot enroll; devices already enrolled remain managed. |
| ch06 | Microsoft Intune | [Plan for Change: New settings for Apple AI features; Genmojis, Writing tools, Screen capture](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-new-settings-for-apple-ai-features-genmojis-writing-tools-screen-capture) | enforcement | not stated | App protection gets separate switches for blocking screen capture, Genmoji and Writing Tools; tenants that restrict data sharing start with all three blocked. |
| ch07 | Microsoft Intune | [Plan for change: User alerts on iOS for when screen capture actions are blocked](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-user-alerts-on-ios-for-when-screen-capture-actions-are-blocked) | enforcement | not stated | Newer iOS SDK builds will tell users when a protected app blocks a screenshot, recording or mirroring attempt. |
| ch08 | Microsoft Intune | [Plan for Change: Blocking screen capture in the latest Intune App SDK for iOS and Intune App Wrapping Tool for iOS](https://learn.microsoft.com/en-us/intune/whats-new/in-development#plan-for-change-blocking-screen-capture-in-the-latest-intune-app-sdk-for-ios-and-intune-app-wrapping-tool-for-ios) | enforcement | not stated | Apps rebuilt with the new iOS SDK or wrapper block screen capture whenever data sharing is restricted, unless an app setting re-allows it. |
| ch09 | Microsoft Intune | [Update to the latest Intune App SDK and Intune App Wrapper for Android 15 support](https://learn.microsoft.com/en-us/intune/whats-new/in-development#update-to-the-latest-intune-app-sdk-and-intune-app-wrapper-for-android-15-support) | enforcement | not stated | Apps targeting Android 15 (API 35) must move to Intune App SDK 11.0.0 or the matching wrapper build. |
| ch10 | Microsoft Entra ID | [Upcoming change - Enhanced admin authorization for Microsoft Entra Connect Sync configuration changes](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#upcoming-change---enhanced-admin-authorization-for-microsoft-entra-connect-sync-configuration-changes) | enforcement | not stated | Changing Entra Connect Sync settings through the wizard or PowerShell will need an interactive sign-in by an authorised cloud admin. |
| ch11 | Microsoft Entra ID | [Upcoming Change - Migrate from Microsoft Entra Connect Sync to Microsoft Entra Cloud Sync](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#upcoming-change---migrate-from-microsoft-entra-connect-sync-to-microsoft-entra-cloud-sync) | enforcement | not stated | Tenants will be moved from Connect Sync to Cloud Sync in phases, each notified of its own transition timeline. |
| ch12 | Microsoft Entra ID | [Plan for change - Update SCIM provisioning applications to use modern authentication](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new#plan-for-change---update-scim-provisioning-applications-to-use-modern-authentication) | enforcement | not stated | SCIM provisioning apps using the OAuth authorization code grant must change to client credentials or workload identity; some gallery apps may be affected. |
| ch13 | Defender for Cloud | [Breaking change: Unused actions no longer included in AWS and GCP overprovisioned identity assessments](https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes#breaking-change-unused-actions-no-longer-included-in-aws-and-gcp-overprovisioned-identity-assessments) | deprecation | not stated | Overprovisioned identity findings for AWS and GCP will stop using unused actions; check permission usage with the cloud provider instead. |

## Community

Community discussion only, not Microsoft. Source: public Reddit pages. Commenters are not named.

| id | subreddit | title | upvotes | comments | date (IST) | what it is about | asset |
|---|---|---|---|---|---|---|---|
| r01 | r/sysadmin | [Microsoft is adding new Entra ID protections against MFA fraud.](https://www.reddit.com/r/sysadmin/comments/1ya1taj/) | 67 | 38 | 2026-12-01 17:45 | A sysadmin post says Microsoft is rolling out more Entra ID protections against automated fraud on phone-based MFA, and wonders how long SMS MFA stays practical. | [png](assets/reddit-sysadmin-1ya1taj.png) |
| r02 | r/DefenderATP | [I built a free PowerShell GUI that compares a Defender tenant with your own defined JSON blueprints and applies only what you approve](https://www.reddit.com/r/DefenderATP/comments/1ybpnpo/) | 22 | 2 | 2026-12-03 14:48 | A Defender community member shares a free PowerShell GUI that compares a tenant with JSON blueprints and applies only approved differences. | [png](assets/reddit-DefenderATP-1ybpnpo.png) |
| r03 | r/entra | [For anyone wondering about GSA updates in Windows](https://www.reddit.com/r/entra/comments/1ybwl7z/) | 15 | 5 | 2026-12-03 20:46 | An Entra community post points to updated Microsoft documentation on Global Secure Access updates in Windows. | [png](assets/reddit-entra-1ybwl7z.png) |
| r04 | r/sysadmin | [How does your Defender secure score look like?](https://www.reddit.com/r/sysadmin/comments/1ycwqrp/) | 29 | 36 | 2026-12-05 00:46 | A sysadmin with about 1,000 devices says Defender secure score rose from 80 to 97 after applying recommendations, and asks how others review them. | [png](assets/reddit-sysadmin-1ycwqrp.png) |
| r05 | r/DefenderATP | [AI agent runtime protection is silently bypassed for Claude Code when Claude server-managed settings exist](https://www.reddit.com/r/DefenderATP/comments/1yecjpg/) | 18 | 1 | 2026-12-06 20:53 | A Defender community post says AI agent runtime protection is bypassed for Claude Code when Claude server-managed settings exist, unless merge mode is set, and says the Defender UI does not show the gap. | [png](assets/reddit-DefenderATP-1yecjpg.png) |

## Themes

1. **Research: supply-chain RATs and AI-assisted Linux intrusions**: Microsoft Threat Intelligence published two research posts this week. One unpacks tampered SoftwareOK installers for Q-Dir and DesktopOK, which installed a Python remote access trojan while the expected utility still ran; persistence sat outside those utilities, so uninstalling them did not remove the backdoor. The other examines a rapid intrusion at an internet service provider and links the infrastructure to a CyberStrikeAI console. Microsoft says AI likely assisted parts of that operation but does not claim full autonomy. Defenders should hunt persistence and rotate exposed credentials rather than stopping at uninstalling a utility.
   Items: t02, t03, t04, t05
2. **High Assurance identity checks in Entra**: Microsoft Mechanics released a series of clips on High Assurance credentials in Entra. The clips show Verified ID paired with Face Check for onboarding, access to sensitive apps, confidential Teams meetings and self-service account recovery with a government ID and a new passkey. Entra's November Learn release notes list related public previews, including Conditional Access support for identity verification and passkey registration during recovery. The December Entra blog also stresses phishing-resistant authentication. Identity teams should decide which apps, meetings and recovery paths should require this stronger proof.
   Items: v01, v03, v07, v10, v11, v12, x05, x08, x09, x10, x13, x14, b04
3. **December early security updates before Patch Tuesday**: MSRC's December document is titled December 2026 Early Security Updates and is not in the monthly updates index. It contains four Microsoft-assigned CVEs. Two are exploited and still need customer action: rotating exposed secrets on classic Azure API Management, and applying an Exchange emergency mitigation for spoofing in Outlook on the web. The other two, in Azure Center for SAP Solutions and Microsoft Copilot, are Critical cloud issues that Microsoft says are already mitigated. The full 8 December Patch Tuesday release was not published when this digest was built, so these four are what MSRC had for December.
   Items: CVE-2026-139934, CVE-2026-145693, CVE-2026-133300, CVE-2026-118743
4. **Perception triage and integrated SOC recognition**: Microsoft promoted Perception's Triage Agent, which proposes verdicts on supported alerts and explains its reasoning for analyst review. The December security roundup describes that agent alongside investigation and detection playbooks. A separate blog says Gartner named Microsoft a Leader in its first Magic Quadrant for Integrated Security Operations Center Systems, linking ISOC in Defender with Perception. Replies on X welcomed proposed verdicts but said analysts must still be able to challenge them. SOC leaders should set review rules before automated verdicts change how alerts are closed.
   Items: x04, x07, b03, b01, x03, v09
5. **Purview roadmap and planned product changes**: The Microsoft 365 Roadmap has a large set of Purview items with rollout months from December 2026 through March 2027, mostly data loss prevention and retention. New entries include consent for recurring classification, limits on Cowork grounding, and DLP for local agents and network traffic. Planned changes still on Learn include Sentinel leaving the Azure portal after 31 March 2027. A Defender for Cloud notice about a vulnerability-assessment recommendation, dated 14 December, is no longer on the release-notes page, so it is not carried forward. Each remaining change needs an owner.
   Items: rm29, rm30, rm48, ch02

## Gaps

- MSRC: the December 2026 document available from the CVRF API is titled "December 2026 Early Security Updates" (ID 2026-Dec). It is not listed in the updates index. It was first released 2026-12-03 and last revised 2026-12-08T08:00:00 (13:30 IST). It has 498 vulnerabilities, of which 4 are Microsoft-CNA and 494 are third-party (Linux 353, VulnCheck 54, GitHub_M 47, Red Hat 20, Linaro 7, DSF 7, elastic 2, icscert 2, openssl 1, one with no CNA). The full December Patch Tuesday release (8 Dec 2026) was not published at check time (8 Dec 2026, 09:03 IST). The CVE list and spotlight use this early document, consistent with "current calendar month".
- CVE spotlight: the format requires exactly 5 entries. Only 4 Microsoft-CNA CVEs exist in the December early document, so the spotlight has 4. November CVEs were not added to make five. Decision for Shalabh.
- Accepted for this week: the CVE spotlight has 4 entries because, when this run was made, MSRC had published only the December 2026 Early Security Updates, which list 4 Microsoft CVEs. Shalabh accepted 4 entries for this week.
- KB known issues: none of the four spotlight CVEs recommends a KB. APIM has no downloadable update; Exchange uses an emergency mitigation identified as CVE-2026-42897; the two cloud CVEs are mitigated by Microsoft. No KB support page was checked because no KB is recommended.
- MSRC blog: the category page https://www.microsoft.com/en-us/msrc/blog/category?cat=MSRC was readable after rendering. One post is in the window: "Evolving the Microsoft Azure and Identity Bounty Programs to focus research and strengthen customer protection" (30 Nov 2026), included as t01. It is a bounty-program update, not actor research, so the Research theme is built from the two Microsoft Threat Intelligence Security Blog posts and the matching @MsftSecIntel posts.
- X: @MicrosoftEntra does not exist. Repeated Mechanics High Assurance clips with the same opening line were reduced to the latest post of each distinct opening. Non-security Mechanics posts (AI spend, Azure SQL, Autopilot, Copilot Code) were left out. X screenshots are public embeds.
- Videos: career and community videos on Microsoft Security Community, and non-security Mechanics videos (Copilot Code Apps, Copilot Managed Runtime), are left out. Three community videos show 0 views in the feed.
- Video GIFs: recordings of the top 3 videos by views (v01, v12, v03) hit YouTube's signed-out bot check, so no GIF is included.
- Blogs: Tech Community feed dates that republished older posts were checked against page datePublished. Left out as older: Entra AMA (published 24 Nov, already W48), CIS Entra Connect source anchor (14 Nov), Sentinel SAP RISE (16 Nov), Security Community Purview DLP vs IRM (17 Nov). Purview "Managing Classification Exceptions in Exchange DLP" is 8 Dec, after the window. Security Circles (b02) is a mentoring pilot on the Microsoft Security Community Blog and is included; decision for Shalabh if community mentoring should be excluded.
- Learn: Intune's latest heading is the week of 30 November 2026 (1 entry, in window). Entra's latest heading is November 2026 (41 entries, month precision, not in window). Other Learn products match last week's latest headings.
- Roadmap window: December 2026 through March 2027. November 2026 rollout items from W48 are past and are not included. 14 Intune Learn in-development features remain after dropping two that left that page.
- Change notices: 13 kept. Dropped the Defender for Cloud 14 December 2026 vulnerability-assessment recommendation because it is gone from the release notes. The Entra SAP notice says SAP plans to deprecate basic authentication "by November 2026" and also "before November 2026"; it is kept with change_date 2026-11, as in W48.
- Reddit: JSON listing returned 403; top posts came from a signed-out scrape of www.reddit.com. Screenshots use embed.reddit.com. r/AzureSentinel returned no posts.
- Learn, Microsoft Sentinel: source used: Microsoft Sentinel Blog on Tech Community: the newest post that lists new features, "Ignite 2026: What's new in Microsoft Sentinel" (17 Nov 2026). The latest post titled by month is "What's new in Microsoft Sentinel: October 2026" (30 Oct 2026); the Ignite post is newer and covers November, so it was used.
- Learn, Intune: source used: https://learn.microsoft.com/en-us/intune/whats-new/ (as given).
- Learn, Defender XDR: source used: https://learn.microsoft.com/en-us/defender-xdr/whats-new (as given).
- Learn, Purview: source used: https://learn.microsoft.com/en-us/purview/whats-new (as given); the first heading, "What's planned for Microsoft Purview", is a forward-looking list, so the latest dated heading was used.
- Learn, Microsoft Entra: source used: https://learn.microsoft.com/en-us/entra/fundamentals/whats-new (dated release notes; switched from /whats-new-overview, which has no dated entries, per Shalabh's t18u decision).
- Learn, Defender for Cloud: source used: https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes (as given).
- Learn, Microsoft Perception: source used: No What's new or release-notes page on Learn (/security/agentic-security/whats-new and /release-notes return 404; the Perception docs table of contents has no such page). Used the official Microsoft Perception Blog on Tech Community: "What's new with Microsoft Perception at Ignite 2026" (17 Nov 2026).
- Learn, Security Copilot: source used: Learn page found: https://learn.microsoft.com/en-us/copilot/security/whats-new-copilot-security.
- Learn, Agent 365: source used: No What's new or release-notes page on Learn (/microsoft-agent-365/whats-new returns 404; the Agent 365 docs table of contents has no such page). Used the official Agent 365 Blog on Tech Community: "What's new in Microsoft Agent 365: Ignite 2026" (17 Nov 2026).
- Learn, MDASH: source used: No separate MDASH page on Learn (/security-exposure-management/mdash/whats-new returns 404). MDASH updates are published on the Microsoft Security Exposure Management What's new page (https://learn.microsoft.com/en-us/security-exposure-management/whats-new); only entries under its latest heading that name Codename MDASH are listed.
