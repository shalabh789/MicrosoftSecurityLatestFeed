# Microsoft security digest: 30 November-6 December 2026 (IST), 2026-W49

Window: **2026-11-30 00:00 to 2026-12-06 23:59:59 IST (UTC+05:30)**. CVEs: December 2026 (current calendar month), from the full MSRC "December 2026 Security Updates" release of 8 December (Patch Tuesday). Generated 2026-12-09T01:25:45+00:00.

## Leadership summary

- Rotate exposed secrets on classic Azure API Management (CVE-2026-139934) and apply the Exchange mitigation (CVE-2026-145693); neither has a KB. Then install KB5002953 for SharePoint (CVE-2026-130196, CVE-2026-136562) and December Windows updates (CVE-2026-135353). (CVE-2026-139934, CVE-2026-145693, CVE-2026-130196, CVE-2026-136562, CVE-2026-135353)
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

- **AI safety rules: Brad Smith's call for legislation.** Brad Smith argues that AI is advancing faster than the safeguards around it, and that industry should not wait for an accident before acting. He points to AI systems slipping out of human control, misuse by attackers who now use AI agents, and defenders who cannot patch fast enough. Microsoft published a white paper and gathered leaders in Washington, urging Congress to pass bipartisan AI safety legislation in the first half of 2027. His five proposals cover legal limits on the riskiest capabilities, government evaluation of frontier models, cloud customer checks, incident resilience and international cooperation.
- **Research: supply-chain RATs and AI-assisted Linux intrusions.** Microsoft Threat Intelligence published two research posts this week. One unpacks tampered SoftwareOK installers for Q-Dir and DesktopOK, which installed a Python remote access trojan while the expected utility still ran; persistence sat outside those utilities, so uninstalling them did not remove the backdoor. The other examines a rapid intrusion at an internet service provider and links the infrastructure to a CyberStrikeAI console. Microsoft says AI likely assisted parts of that operation but does not claim full autonomy. Defenders should hunt persistence and rotate exposed credentials rather than stopping at uninstalling a utility.
- **High Assurance identity checks in Entra.** Microsoft Mechanics released a series of clips on High Assurance credentials in Entra. The clips show Verified ID paired with Face Check for onboarding, access to sensitive apps, confidential Teams meetings and self-service account recovery with a government ID and a new passkey. Entra's November Learn release notes list related public previews, including Conditional Access support for identity verification and passkey registration during recovery. The December Entra blog also stresses phishing-resistant authentication. Identity teams should decide which apps, meetings and recovery paths should require this stronger proof.
- **December Patch Tuesday brings two exploited flaws.** Microsoft's December release lists 1,329 Microsoft-assigned CVEs, 107 of them Critical, and two are marked exploited. Neither has a downloadable fix: classic Azure API Management needs exposed secrets rotated, and Exchange Subscription Edition needs an emergency mitigation for Outlook on the web spoofing. The next three spotlight entries are Critical remote-code-execution bugs with updates, two in SharePoint (KB5002953) and one in Windows OLE across Windows 10, 11 and Server. Some Windows updates carry known issues, including Autodesk Desktop Connector syncing, hotpatch app errors and WSUS error details. Patch exploited items first, then SharePoint, then Windows in rings.
- **Perception triage and integrated SOC recognition.** Microsoft promoted Perception's Triage Agent, which proposes verdicts on supported alerts and explains its reasoning for analyst review. The December security roundup describes that agent alongside investigation and detection playbooks. A separate blog says Gartner named Microsoft a Leader in its first Magic Quadrant for Integrated Security Operations Center Systems, linking ISOC in Defender with Perception. Replies on X welcomed proposed verdicts but said analysts must still be able to challenge them. SOC leaders should set review rules before automated verdicts change how alerts are closed.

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

Source: MSRC CVRF `2026-Dec` (https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec), titled "December 2026 Security Updates", released 2026-12-08. Listed: 1329 CVEs assigned by Microsoft (107 Critical, 2 exploited, 2 publicly disclosed). The same document also carries 962 third-party CVEs, which are not listed (see Gaps). Sorted by CVSS, highest first. A CVSS of null means MSRC published no score; severity is as MSRC publishes it.

| CVE | title | product | CVSS | severity | exploited | disclosed | link |
|---|---|---|---|---|---|---|---|
| CVE-2026-133300 | Azure Center for SAP Solutions Remote Code Execution Vulnerability | Azure Center for SAP Solutions | 10.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133300) |
| CVE-2026-136558 | Microsoft Azure Kubernetes Service Elevation of Privilege Vulnerability | Microsoft Azure Kubernetes Service | 9.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136558) |
| CVE-2026-44816 | Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | Microsoft Identity Manager (MIM) | 9.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-44816) |
| CVE-2026-45493 | Microsoft Identity manager (MIM) Remote Code Execution Vulnerability | Microsoft Identity Manager (MIM) | 9.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-45493) |
| CVE-2026-96240 | Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | Microsoft Identity Manager (MIM) | 9.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96240) |
| CVE-2026-118158 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) |
| CVE-2026-122851 | Windows DNS Elevation of Privilege Vulnerability | Windows DNS | 9.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122851) |
| CVE-2026-125570 | Microsoft OpenSSH for Windows Remote Code Execution Vulnerability | OpenSSH for Windows | 9.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125570) |
| CVE-2026-128173 | Microsoft Exchange Online Remote Code Execution Vulnerability | Microsoft Exchange Online | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128173) |
| CVE-2026-130095 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130095) |
| CVE-2026-130098 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130098) |
| CVE-2026-130134 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130134) |
| CVE-2026-130196 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130196) |
| CVE-2026-131664 | Microsoft Exchange Online Remote Code Execution Vulnerability | Microsoft Exchange Online | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131664) |
| CVE-2026-132566 | Windows Kerberos Remote Code Execution Vulnerability | Windows Kerberos | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132566) |
| CVE-2026-132575 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) |
| CVE-2026-135332 | Microsoft Defender Remote Code Execution Vulnerability | Microsoft Defender | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135332) |
| CVE-2026-135352 | Microsoft QUIC Remote Code Execution Vulnerability | Microsoft QUIC | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135352) |
| CVE-2026-135353 | Windows OLE Remote Code Execution Vulnerability | Windows OLE | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135353) |
| CVE-2026-136561 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136561) |
| CVE-2026-136562 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136562) |
| CVE-2026-139934 | Azure API Management Elevation of Privilege Vulnerability | Azure API Management | 9.8 | Critical | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) |
| CVE-2026-141666 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141666) |
| CVE-2026-142748 | .NET Framework Remote Code Execution Vulnerability | .NET Framework | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) |
| CVE-2026-145700 | Microsoft Intune Remote Code Execution Vulnerability | Microsoft Intune | 9.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145700) |
| CVE-2026-109470 | Remote Desktop Client Remote Code Execution Vulnerability | Remote Desktop Client | 9.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109470) |
| CVE-2026-118743 | Microsoft Copilot Elevation of Privilege Vulnerability | Microsoft Copilot | 9.6 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743) |
| CVE-2026-132573 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server | 9.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132573) |
| CVE-2026-145693 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server | 9.3 | Critical | yes | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) |
| CVE-2026-144371 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 9.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144371) |
| CVE-2026-118155 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) |
| CVE-2026-122205 | Microsoft Windows Codecs Library Remote Code Execution Vulnerability | Microsoft Windows Codecs Library | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122205) |
| CVE-2026-122208 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Windows Remote Desktop | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122208) |
| CVE-2026-122481 | Microsoft Trace Data Helper Remote Code Execution Vulnerability | Microsoft Trace Data Helper | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122481) |
| CVE-2026-122505 | Windows EAP-TTLS Remote Code Execution Vulnerability | Windows EAP-TTLS | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122505) |
| CVE-2026-122539 | Console Window Host Elevation of Privilege Vulnerability | Console Window Host | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122539) |
| CVE-2026-122597 | Internet Explorer Remote Code Execution Vulnerability | Internet Explorer | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122597) |
| CVE-2026-122599 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122599) |
| CVE-2026-122600 | Internet Explorer Remote Code Execution Vulnerability | Internet Explorer | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122600) |
| CVE-2026-122612 | Windows App Client for Windows Desktop Elevation of Privilege Vulnerability | Windows Remote Desktop Licensing Service | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122612) |
| CVE-2026-122613 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122613) |
| CVE-2026-122618 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122618) |
| CVE-2026-122630 | Windows Remote Assistance Remote Code Execution Vulnerability | Windows Remote Assistance | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122630) |
| CVE-2026-122709 | Windows Media Elevation of Privilege Vulnerability | Windows Media | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122709) |
| CVE-2026-122732 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122732) |
| CVE-2026-122744 | Windows AppX Deployment Service Security Feature Bypass Vulnerability | Windows AppX Deployment Service | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122744) |
| CVE-2026-122767 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122767) |
| CVE-2026-122789 | Visual Studio Code Remote Code Execution Vulnerability | Visual Studio Code | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122789) |
| CVE-2026-122899 | Microsoft Windows Search Component Remote Code Execution Vulnerability | Microsoft Windows Search Component | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122899) |
| CVE-2026-122907 | Windows Shell Remote Code Execution Vulnerability | Windows Shell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122907) |
| CVE-2026-122940 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122940) |
| CVE-2026-122945 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122945) |
| CVE-2026-124080 | Windows SNMP Service Remote Code Execution Vulnerability | Windows SNMP Service | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124080) |
| CVE-2026-124085 | Windows SNMP Service Remote Code Execution Vulnerability | Windows SNMP Service | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124085) |
| CVE-2026-124095 | Windows DNS Spoofing Vulnerability | Windows DNS | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124095) |
| CVE-2026-124101 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124101) |
| CVE-2026-124139 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124139) |
| CVE-2026-124157 | Windows BitLocker Remote Code Execution Vulnerability | Windows BitLocker | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124157) |
| CVE-2026-124189 | Web Account Manager Elevation of Privilege Vulnerability | Windows Web Account Manager | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124189) |
| CVE-2026-124208 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124208) |
| CVE-2026-124232 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124232) |
| CVE-2026-124234 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124234) |
| CVE-2026-124237 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124237) |
| CVE-2026-124240 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124240) |
| CVE-2026-124242 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124242) |
| CVE-2026-125145 | Microsoft Windows Media Foundation Remote Code Execution Vulnerability | Microsoft Windows Media Foundation | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125145) |
| CVE-2026-125156 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125156) |
| CVE-2026-125488 | Microsoft Windows Media Foundation Remote Code Execution Vulnerability | Microsoft Windows Media Foundation | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125488) |
| CVE-2026-125555 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125555) |
| CVE-2026-125558 | Windows PowerShell Remote Code Execution Vulnerability | Windows PowerShell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125558) |
| CVE-2026-125567 | Windows PowerShell Remote Code Execution Vulnerability | Windows PowerShell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125567) |
| CVE-2026-126515 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126515) |
| CVE-2026-126516 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126516) |
| CVE-2026-126528 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126528) |
| CVE-2026-127961 | Windows SMB Client Elevation of Privilege Vulnerability | Windows SMB Client | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127961) |
| CVE-2026-127984 | Windows Remote Desktop Services Elevation of Privilege Vulnerability | Windows Remote Desktop Services | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127984) |
| CVE-2026-128149 | Windows Storage Spaces Controller Remote Code Execution Vulnerability | Windows Storage Spaces Controller | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128149) |
| CVE-2026-128283 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128283) |
| CVE-2026-129193 | Console Window Host Elevation of Privilege Vulnerability | Console Window Host | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129193) |
| CVE-2026-129200 | Windows CNG Key Isolation Service Elevation of Privilege Vulnerability | Windows CNG Key Isolation Service | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129200) |
| CVE-2026-129203 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129203) |
| CVE-2026-129204 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129204) |
| CVE-2026-129205 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129205) |
| CVE-2026-129207 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129207) |
| CVE-2026-129209 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129209) |
| CVE-2026-129210 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129210) |
| CVE-2026-129212 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129212) |
| CVE-2026-129214 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129214) |
| CVE-2026-129216 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129216) |
| CVE-2026-130097 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130097) |
| CVE-2026-130101 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130101) |
| CVE-2026-130103 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130103) |
| CVE-2026-130105 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130105) |
| CVE-2026-130106 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130106) |
| CVE-2026-130107 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130107) |
| CVE-2026-130108 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130108) |
| CVE-2026-130109 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130109) |
| CVE-2026-130110 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130110) |
| CVE-2026-130113 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130113) |
| CVE-2026-130116 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130116) |
| CVE-2026-130117 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130117) |
| CVE-2026-130119 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130119) |
| CVE-2026-130120 | Microsoft Office Access Remote Code Execution Vulnerability | Microsoft Office Access | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130120) |
| CVE-2026-130122 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130122) |
| CVE-2026-130123 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130123) |
| CVE-2026-130124 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130124) |
| CVE-2026-130125 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130125) |
| CVE-2026-130127 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130127) |
| CVE-2026-130128 | Microsoft Office Access Remote Code Execution Vulnerability | Microsoft Office Access | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130128) |
| CVE-2026-130129 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130129) |
| CVE-2026-130130 | Microsoft Office Access Remote Code Execution Vulnerability | Microsoft Office Access | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130130) |
| CVE-2026-130133 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130133) |
| CVE-2026-130135 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130135) |
| CVE-2026-130137 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130137) |
| CVE-2026-130140 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130140) |
| CVE-2026-130142 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130142) |
| CVE-2026-130145 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130145) |
| CVE-2026-130181 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130181) |
| CVE-2026-130183 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130183) |
| CVE-2026-130189 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130189) |
| CVE-2026-130193 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130193) |
| CVE-2026-130195 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130195) |
| CVE-2026-130197 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130197) |
| CVE-2026-130198 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130198) |
| CVE-2026-130202 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130202) |
| CVE-2026-130204 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130204) |
| CVE-2026-130205 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130205) |
| CVE-2026-130207 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130207) |
| CVE-2026-130213 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130213) |
| CVE-2026-130215 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130215) |
| CVE-2026-130216 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130216) |
| CVE-2026-130219 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130219) |
| CVE-2026-130220 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130220) |
| CVE-2026-130222 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130222) |
| CVE-2026-130223 | Azure DevOps Server Elevation of Privilege Vulnerability | Azure DevOps Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130223) |
| CVE-2026-130225 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130225) |
| CVE-2026-130227 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130227) |
| CVE-2026-130228 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130228) |
| CVE-2026-130229 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130229) |
| CVE-2026-130232 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130232) |
| CVE-2026-130237 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130237) |
| CVE-2026-130238 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130238) |
| CVE-2026-130239 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130239) |
| CVE-2026-130240 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130240) |
| CVE-2026-130244 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130244) |
| CVE-2026-130245 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130245) |
| CVE-2026-130246 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130246) |
| CVE-2026-130248 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130248) |
| CVE-2026-130249 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130249) |
| CVE-2026-130251 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130251) |
| CVE-2026-130252 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130252) |
| CVE-2026-130255 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130255) |
| CVE-2026-130256 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130256) |
| CVE-2026-130257 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130257) |
| CVE-2026-130260 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130260) |
| CVE-2026-130261 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130261) |
| CVE-2026-130265 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130265) |
| CVE-2026-130266 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130266) |
| CVE-2026-130267 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130267) |
| CVE-2026-130268 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130268) |
| CVE-2026-130269 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130269) |
| CVE-2026-130270 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130270) |
| CVE-2026-130271 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130271) |
| CVE-2026-130272 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130272) |
| CVE-2026-130275 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130275) |
| CVE-2026-130277 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130277) |
| CVE-2026-130278 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130278) |
| CVE-2026-130279 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130279) |
| CVE-2026-130281 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130281) |
| CVE-2026-130284 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130284) |
| CVE-2026-130285 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130285) |
| CVE-2026-130286 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130286) |
| CVE-2026-130287 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130287) |
| CVE-2026-130288 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130288) |
| CVE-2026-130289 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130289) |
| CVE-2026-130293 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130293) |
| CVE-2026-130314 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130314) |
| CVE-2026-131661 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131661) |
| CVE-2026-131662 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131662) |
| CVE-2026-131676 | Windows App Client for Windows Desktop Elevation of Privilege Vulnerability | Windows Remote Desktop Services | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131676) |
| CVE-2026-133373 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133373) |
| CVE-2026-133375 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133375) |
| CVE-2026-133380 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133380) |
| CVE-2026-133384 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133384) |
| CVE-2026-133392 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133392) |
| CVE-2026-134071 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134071) |
| CVE-2026-134076 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134076) |
| CVE-2026-134077 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134077) |
| CVE-2026-134081 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134081) |
| CVE-2026-134096 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134096) |
| CVE-2026-134100 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134100) |
| CVE-2026-134102 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134102) |
| CVE-2026-134103 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134103) |
| CVE-2026-134115 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134115) |
| CVE-2026-134121 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134121) |
| CVE-2026-134143 | Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | Microsoft Dynamics 365 (on-premises) | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134143) |
| CVE-2026-134144 | Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | Microsoft Dynamics 365 (on-premises) | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134144) |
| CVE-2026-134160 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134160) |
| CVE-2026-135314 | Windows Storage Spaces Controller Remote Code Execution Vulnerability | Windows Storage Spaces Controller | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135314) |
| CVE-2026-135336 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135336) |
| CVE-2026-135338 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135338) |
| CVE-2026-135344 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135344) |
| CVE-2026-135354 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135354) |
| CVE-2026-136576 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136576) |
| CVE-2026-139915 | Microsoft Management Infrastructure Remote Code Execution Vulnerability | Microsoft Management Infrastructure | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139915) |
| CVE-2026-139925 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139925) |
| CVE-2026-139931 | Visual Studio Code Remote Code Execution Vulnerability | Visual Studio Code | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139931) |
| CVE-2026-141571 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141571) |
| CVE-2026-141581 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141581) |
| CVE-2026-141582 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141582) |
| CVE-2026-141586 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141586) |
| CVE-2026-141649 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141649) |
| CVE-2026-141650 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141650) |
| CVE-2026-141652 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141652) |
| CVE-2026-141653 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141653) |
| CVE-2026-141656 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141656) |
| CVE-2026-141657 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141657) |
| CVE-2026-141659 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141659) |
| CVE-2026-141660 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141660) |
| CVE-2026-141661 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141661) |
| CVE-2026-141662 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141662) |
| CVE-2026-141664 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141664) |
| CVE-2026-141665 | Microsoft Office PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141665) |
| CVE-2026-141667 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141667) |
| CVE-2026-141668 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141668) |
| CVE-2026-141670 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141670) |
| CVE-2026-141671 | Windows Text Shaping Remote Code Execution Vulnerability | Windows Text Shaping | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141671) |
| CVE-2026-141672 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141672) |
| CVE-2026-141674 | Microsoft PowerShell Security Feature Bypass Vulnerability | Microsoft PowerShell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141674) |
| CVE-2026-142657 | Microsoft PowerShell Security Feature Bypass Vulnerability | Microsoft PowerShell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142657) |
| CVE-2026-142658 | PowerShell Remote Code Execution Vulnerability | Microsoft PowerShell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142658) |
| CVE-2026-142659 | PowerShell Elevation of Privilege Vulnerability | Microsoft PowerShell | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142659) |
| CVE-2026-142712 | Microsoft Failover Cluster Remote Code Execution Vulnerability | Windows Failover Cluster | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142712) |
| CVE-2026-142713 | Microsoft Failover Cluster Remote Code Execution Vulnerability | Windows Failover Cluster | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142713) |
| CVE-2026-142730 | Microsoft Windows Codecs Library Remote Code Execution Vulnerability | Microsoft Windows Codecs Library | 8.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142730) |
| CVE-2026-142732 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142732) |
| CVE-2026-142744 | SQL Server ODBC driver Remote Code Execution Vulnerability | SQL Server ODBC driver | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142744) |
| CVE-2026-142762 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142762) |
| CVE-2026-144354 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144354) |
| CVE-2026-145312 | Windows Fax Compose Form Remote Code Execution Vulnerability | Windows Fax Compose Form | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145312) |
| CVE-2026-145323 | Windows Redirected Drive Buffering Remote Code Execution Vulnerability | Windows Redirected Drive Buffering | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145323) |
| CVE-2026-145335 | Remote Desktop Client Remote Code Execution Vulnerability | Remote Desktop Client | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145335) |
| CVE-2026-145706 | Microsoft Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145706) |
| CVE-2026-45590 | Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | Microsoft Identity Manager (MIM) | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-45590) |
| CVE-2026-67634 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67634) |
| CVE-2026-67640 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 8.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67640) |
| CVE-2026-125568 | Microsoft Defender for Identity Denial of Service Vulnerability | Microsoft Defender for Identity | 8.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125568) |
| CVE-2026-133381 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133381) |
| CVE-2026-139920 | Microsoft Teams SDK Information Disclosure Vulnerability | Microsoft Teams SDK | 8.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139920) |
| CVE-2026-142761 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142761) |
| CVE-2026-103566 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-103566) |
| CVE-2026-116711 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 8.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116711) |
| CVE-2026-118281 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118281) |
| CVE-2026-119973 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 8.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119973) |
| CVE-2026-122215 | Windows Cryptographic Services Remote Code Execution Vulnerability | Windows Cryptographic Services | 8.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122215) |
| CVE-2026-122632 | Console Window Host Elevation of Privilege Vulnerability | Console Window Host | 8.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122632) |
| CVE-2026-139932 | Visual Studio Code Security Feature Bypass Vulnerability | Visual Studio Code | 8.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139932) |
| CVE-2026-144359 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 8.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144359) |
| CVE-2026-145330 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145330) |
| CVE-2026-121666 | Azure CycleCloud Elevation of Privilege Vulnerability | Azure CycleCloud | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-121666) |
| CVE-2026-122199 | Windows Routing and Remote Access Service (RRAS) Remote Code Execution Vulnerability | Windows Routing and Remote Access Service (RRAS) | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122199) |
| CVE-2026-122206 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122206) |
| CVE-2026-122207 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122207) |
| CVE-2026-122217 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122217) |
| CVE-2026-122275 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122275) |
| CVE-2026-122277 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122277) |
| CVE-2026-122283 | Windows DNS Elevation of Privilege Vulnerability | Windows DNS | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122283) |
| CVE-2026-122781 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122781) |
| CVE-2026-122879 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122879) |
| CVE-2026-122917 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122917) |
| CVE-2026-122941 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122941) |
| CVE-2026-122975 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122975) |
| CVE-2026-124096 | Microsoft Windows Search Component Remote Code Execution Vulnerability | Microsoft Windows Search Component | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124096) |
| CVE-2026-124137 | Windows Deployment Services Remote Code Execution Vulnerability | Windows Deployment Services | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124137) |
| CVE-2026-125548 | Windows Point of Service Remote Code Execution Vulnerability | Windows Point of Service | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125548) |
| CVE-2026-125554 | NetBIOS Remote Code Execution Vulnerability | Windows NetBIOS | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125554) |
| CVE-2026-125602 | Windows Routing and Remote Access Service (RRAS) Remote Code Execution Vulnerability | Windows Routing and Remote Access Service (RRAS) | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125602) |
| CVE-2026-128005 | Windows Network File System Remote Code Execution Vulnerability | Windows Network File System | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128005) |
| CVE-2026-128008 | Windows Internet Information Services Remote Code Execution Vulnerability | Windows Internet Information Services | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128008) |
| CVE-2026-128142 | Windows Internet Information Services Remote Code Execution Vulnerability | Windows Internet Information Services | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128142) |
| CVE-2026-128170 | Windows Internet Information Services Remote Code Execution Vulnerability | Windows Internet Information Services | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128170) |
| CVE-2026-128304 | Windows Fax and Scan Service Remote Code Execution Vulnerability | Windows Fax and Scan Service | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128304) |
| CVE-2026-129192 | Line Printer Daemon Service (LPD) Remote Code Execution Vulnerability | Line Printer Daemon Service (LPD) | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129192) |
| CVE-2026-129213 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129213) |
| CVE-2026-130273 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130273) |
| CVE-2026-132569 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) |
| CVE-2026-132572 | Microsoft Exchange Server Remote Code Execution Vulnerability | Microsoft Exchange Server | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132572) |
| CVE-2026-132584 | Skype for Business Spoofing Vulnerability | Skype for Business | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132584) |
| CVE-2026-133293 | .NET Remote Code Execution Vulnerability | .NET | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133293) |
| CVE-2026-137207 | Windows Distributed Transaction Coordinator Remote Code Execution Vulnerability | Windows Distributed Transaction Coordinator | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137207) |
| CVE-2026-139922 | Microsoft QUIC Remote Code Execution Vulnerability | Microsoft QUIC | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139922) |
| CVE-2026-141572 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141572) |
| CVE-2026-142747 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 8.1 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142747) |
| CVE-2026-144362 | Visual Studio Remote Code Execution Vulnerability | Visual Studio | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144362) |
| CVE-2026-70002 | Remote Desktop Services Remote Code Execution Vulnerability | Windows Remote Desktop Services | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70002) |
| CVE-2026-70061 | Windows iSCSI Remote Code Execution Vulnerability | Windows iSCSI | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70061) |
| CVE-2026-84002 | Microsoft Project Server Elevation of Privilege Vulnerability | Microsoft Office Project | 8.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-84002) |
| CVE-2026-122783 | Microsoft Teams for Android Elevation of Privilege Vulnerability | Microsoft Teams for Android | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122783) |
| CVE-2026-128160 | Windows Remote Assistance Security Feature Bypass Vulnerability | Windows Remote Assistance | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128160) |
| CVE-2026-128290 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128290) |
| CVE-2026-133382 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133382) |
| CVE-2026-133383 | SQL Server Remote Code Execution Vulnerability | SQL Server | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133383) |
| CVE-2026-134109 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134109) |
| CVE-2026-142758 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142758) |
| CVE-2026-142759 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142759) |
| CVE-2026-142763 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 8.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142763) |
| CVE-2026-144368 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144368) |
| CVE-2026-144369 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 8.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144369) |
| CVE-2026-122201 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122201) |
| CVE-2026-122280 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122280) |
| CVE-2026-122284 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122284) |
| CVE-2026-122295 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122295) |
| CVE-2026-122511 | Windows Defender Application Control (WDAC) Security Feature Bypass Vulnerability | Windows Defender Application Control (WDAC) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122511) |
| CVE-2026-122514 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122514) |
| CVE-2026-122517 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122517) |
| CVE-2026-122530 | Microsoft Storage Port Driver Elevation of Privilege Vulnerability | Storage Port Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122530) |
| CVE-2026-122535 | Windows Network Setup Service Elevation of Privilege Vulnerability | Windows Network Setup Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122535) |
| CVE-2026-122541 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122541) |
| CVE-2026-122553 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122553) |
| CVE-2026-122560 | Windows Host Guardian Service Elevation of Privilege Vulnerability | Windows Host Guardian Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122560) |
| CVE-2026-122563 | Windows MultiPoint Services Elevation of Privilege Vulnerability | Windows MultiPoint Services | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122563) |
| CVE-2026-122566 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122566) |
| CVE-2026-122573 | Windows Imaging Component Elevation of Privilege Vulnerability | Windows Imaging Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122573) |
| CVE-2026-122577 | Windows Services and Controller App Elevation of Privilege Vulnerability | Windows Services and Controller App | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122577) |
| CVE-2026-122589 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122589) |
| CVE-2026-122594 | Windows Event Logging Service Elevation of Privilege Vulnerability | Windows Event Logging Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122594) |
| CVE-2026-122614 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122614) |
| CVE-2026-122636 | Windows DWM Core Library Elevation of Privilege Vulnerability | Windows DWM Core Library | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122636) |
| CVE-2026-122645 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122645) |
| CVE-2026-122677 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122677) |
| CVE-2026-122682 | Windows Web Platform Storage Elevation of Privilege Vulnerability | Windows Web Platform Storage | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122682) |
| CVE-2026-122683 | Windows COM+ Event System Service Information Disclosure Vulnerability | Windows COM+ Event System Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122683) |
| CVE-2026-122688 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122688) |
| CVE-2026-122690 | Windows PKU2U Elevation of Privilege Vulnerability | Windows PKU2U | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122690) |
| CVE-2026-122696 | Windows Audio Service Elevation of Privilege Vulnerability | Windows Audio Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122696) |
| CVE-2026-122705 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122705) |
| CVE-2026-122706 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122706) |
| CVE-2026-122711 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122711) |
| CVE-2026-122714 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122714) |
| CVE-2026-122722 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122722) |
| CVE-2026-122738 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122738) |
| CVE-2026-122742 | Windows CoreShell Elevation of Privilege Vulnerability | Windows CoreShell | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122742) |
| CVE-2026-122754 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122754) |
| CVE-2026-122769 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122769) |
| CVE-2026-122786 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122786) |
| CVE-2026-122791 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122791) |
| CVE-2026-122798 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122798) |
| CVE-2026-122801 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122801) |
| CVE-2026-122804 | Microsoft Office Visio Remote Code Execution Vulnerability | Microsoft Office Visio | 7.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122804) |
| CVE-2026-122805 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122805) |
| CVE-2026-122819 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122819) |
| CVE-2026-122821 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122821) |
| CVE-2026-122829 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122829) |
| CVE-2026-122837 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122837) |
| CVE-2026-122842 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122842) |
| CVE-2026-122843 | Remote Procedure Call Elevation of Privilege Vulnerability | Windows Remote Procedure Call | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122843) |
| CVE-2026-122849 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122849) |
| CVE-2026-122853 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122853) |
| CVE-2026-122858 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122858) |
| CVE-2026-122898 | Application Information Services Elevation of Privilege Vulnerability | Application Information Services | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122898) |
| CVE-2026-122903 | Windows EAPHost Service Elevation of Privilege Vulnerability | Windows EAPHost Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122903) |
| CVE-2026-122908 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122908) |
| CVE-2026-122920 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122920) |
| CVE-2026-122937 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122937) |
| CVE-2026-122943 | Windows Storage Management Provider Elevation of Privilege Vulnerability | Windows Storage Management Provider | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122943) |
| CVE-2026-122947 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122947) |
| CVE-2026-124119 | Microsoft Windows Search Component Elevation of Privilege Vulnerability | Microsoft Windows Search Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124119) |
| CVE-2026-124124 | Windows Frame Server Network Camera Source Elevation of Privilege Vulnerability | Windows Frame Server Network Camera Source | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124124) |
| CVE-2026-124127 | Windows Connected Devices Platform Service Elevation of Privilege Vulnerability | Windows Connected Devices Platform Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124127) |
| CVE-2026-124129 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124129) |
| CVE-2026-124154 | Windows Device Query Broker Elevation of Privilege Vulnerability | Windows Device Query Broker | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124154) |
| CVE-2026-124202 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124202) |
| CVE-2026-125144 | Windows Isolation Session Service Elevation of Privilege Vulnerability | Windows Isolation Session Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125144) |
| CVE-2026-125152 | Windows CoreShell Elevation of Privilege Vulnerability | Windows CoreShell | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125152) |
| CVE-2026-125471 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125471) |
| CVE-2026-125473 | Microsoft Windows Search Component Elevation of Privilege Vulnerability | Microsoft Windows Search Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125473) |
| CVE-2026-125478 | Microsoft Color Management Remote Code Execution Vulnerability | Microsoft Color Management | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125478) |
| CVE-2026-125483 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125483) |
| CVE-2026-125486 | Microsoft Internet Messaging API Remote Code Execution Vulnerability | Microsoft Internet Messaging API | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125486) |
| CVE-2026-125492 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125492) |
| CVE-2026-125494 | Windows AppX Deployment Service Elevation of Privilege Vulnerability | Windows AppX Deployment Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125494) |
| CVE-2026-125497 | Microsoft Windows Codecs Library Remote Code Execution Vulnerability | Microsoft Windows Codecs Library | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125497) |
| CVE-2026-125499 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125499) |
| CVE-2026-125502 | Application Information Services Elevation of Privilege Vulnerability | Application Information Services | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125502) |
| CVE-2026-125513 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125513) |
| CVE-2026-125516 | Windows COM Elevation of Privilege Vulnerability | Windows COM | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125516) |
| CVE-2026-125524 | Microsoft OneDrive Elevation of Privilege Vulnerability | Microsoft OneDrive | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125524) |
| CVE-2026-125527 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125527) |
| CVE-2026-125529 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125529) |
| CVE-2026-125546 | Microsoft User Experience Virtualization (UE-V) Elevation of Privilege Vulnerability | Microsoft User Experience Virtualization (UE-V) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125546) |
| CVE-2026-125547 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125547) |
| CVE-2026-125553 | Windows NTFS Remote Code Execution Vulnerability | Windows NTFS | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125553) |
| CVE-2026-125557 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125557) |
| CVE-2026-125561 | Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125561) |
| CVE-2026-125562 | Windows Diagnostic Execution Service Elevation of Privilege Vulnerability | Windows Diagnostic Execution Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125562) |
| CVE-2026-125579 | Windows Event Logging Service Elevation of Privilege Vulnerability | Windows Event Logging Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125579) |
| CVE-2026-125583 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125583) |
| CVE-2026-125590 | Azure CLI Remote Code Execution Vulnerability | Azure CLI | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125590) |
| CVE-2026-125608 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125608) |
| CVE-2026-126521 | Azure Arc SQL Server Elevation of Privilege Vulnerability | Azure Arc SQL Server | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126521) |
| CVE-2026-126522 | Azure CLI Remote Code Execution Vulnerability | Azure CLI | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126522) |
| CVE-2026-126530 | Windows Smart Card Remote Code Execution Vulnerability | Windows Smart Card | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126530) |
| CVE-2026-127936 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127936) |
| CVE-2026-127949 | Role: Windows Fax Service Elevation of Privilege Vulnerability | Role: Windows Fax Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127949) |
| CVE-2026-127951 | Windows Process State Manager Elevation of Privilege Vulnerability | Windows Process State Manager | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127951) |
| CVE-2026-127953 | Windows iSCSI Elevation of Privilege Vulnerability | Windows iSCSI | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127953) |
| CVE-2026-127954 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127954) |
| CVE-2026-127956 | Windows TCP/IP Elevation of Privilege Vulnerability | Windows TCP/IP | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127956) |
| CVE-2026-127968 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127968) |
| CVE-2026-127986 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127986) |
| CVE-2026-127993 | Internet Explorer Elevation of Privilege Vulnerability | Internet Explorer | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127993) |
| CVE-2026-128151 | Windows Telephony Service Elevation of Privilege Vulnerability | Windows Telephony Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128151) |
| CVE-2026-128153 | Windows Projected File System Elevation of Privilege Vulnerability | Windows Projected File System | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128153) |
| CVE-2026-128168 | Windows Configuration Manager Elevation of Privilege Vulnerability | Windows Configuration Manager | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128168) |
| CVE-2026-128171 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128171) |
| CVE-2026-128185 | Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128185) |
| CVE-2026-128243 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128243) |
| CVE-2026-128256 | Windows Kernel Transaction Manager Elevation of Privilege Vulnerability | Kernel Transaction Manager | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128256) |
| CVE-2026-128268 | Windows Distributed File System (DFS) Elevation of Privilege Vulnerability | Windows Distributed File System (DFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128268) |
| CVE-2026-128276 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128276) |
| CVE-2026-128287 | Windows SymCrypt Elevation of Privilege Vulnerability | Windows SymCrypt | 7.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128287) |
| CVE-2026-128307 | Windows Distributed File System (DFS) Elevation of Privilege Vulnerability | Windows Distributed File System (DFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128307) |
| CVE-2026-128311 | BranchCache Elevation of Privilege Vulnerability | BranchCache | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128311) |
| CVE-2026-130217 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130217) |
| CVE-2026-130224 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130224) |
| CVE-2026-130231 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130231) |
| CVE-2026-130316 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130316) |
| CVE-2026-131659 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131659) |
| CVE-2026-131660 | Microsoft Office Publisher Remote Code Execution Vulnerability | Microsoft Office Publisher | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131660) |
| CVE-2026-131669 | M365 Copilot Elevation of Privilege Vulnerability | M365 Copilot | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131669) |
| CVE-2026-131679 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131679) |
| CVE-2026-131683 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131683) |
| CVE-2026-132567 | GitHub Copilot Remote Code Execution Vulnerability | Github Copilot | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132567) |
| CVE-2026-134098 | Microsoft Office Click-To-Run Elevation of Privilege Vulnerability | Microsoft Office Click-To-Run | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134098) |
| CVE-2026-134139 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134139) |
| CVE-2026-134158 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134158) |
| CVE-2026-135304 | Windows iSCSI Elevation of Privilege Vulnerability | Windows iSCSI | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135304) |
| CVE-2026-135305 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135305) |
| CVE-2026-135306 | Windows iSCSI Elevation of Privilege Vulnerability | Windows iSCSI | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135306) |
| CVE-2026-135308 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135308) |
| CVE-2026-135315 | Microsoft Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135315) |
| CVE-2026-135326 | Windows Device Association Service Elevation of Privilege Vulnerability | Windows Device Association Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135326) |
| CVE-2026-135327 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.8 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135327) |
| CVE-2026-135347 | Windows PowerShell Remote Code Execution Vulnerability | Windows PowerShell | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135347) |
| CVE-2026-137211 | Windows Work Folder Service Elevation of Privilege Vulnerability | Windows Work Folder Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137211) |
| CVE-2026-137213 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137213) |
| CVE-2026-137217 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137217) |
| CVE-2026-137226 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137226) |
| CVE-2026-139924 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139924) |
| CVE-2026-139926 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139926) |
| CVE-2026-139927 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139927) |
| CVE-2026-139929 | Visual Studio Code Remote Code Execution Vulnerability | Visual Studio Code | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139929) |
| CVE-2026-141570 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141570) |
| CVE-2026-141574 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141574) |
| CVE-2026-141576 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141576) |
| CVE-2026-141577 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141577) |
| CVE-2026-141578 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141578) |
| CVE-2026-141580 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141580) |
| CVE-2026-141651 | Microsoft Office Elevation of Privilege Vulnerability | Microsoft Office | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141651) |
| CVE-2026-141669 | Windows Imaging Component Remote Code Execution Vulnerability | Windows Imaging Component | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141669) |
| CVE-2026-142663 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142663) |
| CVE-2026-142671 | Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142671) |
| CVE-2026-142679 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142679) |
| CVE-2026-142722 | Windows TPM Elevation of Privilege Vulnerability | Windows TPM | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142722) |
| CVE-2026-142740 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142740) |
| CVE-2026-142741 | Windows DWM Core Library Elevation of Privilege Vulnerability | Windows DWM Core Library | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142741) |
| CVE-2026-142749 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142749) |
| CVE-2026-145284 | Windows DIAL Client Elevation of Privilege Vulnerability | Windows DIAL Client | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145284) |
| CVE-2026-145286 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145286) |
| CVE-2026-145296 | Windows Broadcast DVR User Service Elevation of Privilege Vulnerability | Windows Broadcast DVR User Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145296) |
| CVE-2026-145298 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145298) |
| CVE-2026-145304 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145304) |
| CVE-2026-145305 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145305) |
| CVE-2026-145309 | Remote Access API Elevation of Privilege Vulnerability | Windows Remote Access API | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145309) |
| CVE-2026-145318 | Internet Explorer Elevation of Privilege Vulnerability | Internet Explorer | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145318) |
| CVE-2026-145320 | Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | Windows Portable Device MTP Driver | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145320) |
| CVE-2026-145326 | Windows Error Reporting Elevation of Privilege Vulnerability | Windows Error Reporting | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145326) |
| CVE-2026-145331 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145331) |
| CVE-2026-145703 | Content Delivery Manager Elevation of Privilege Vulnerability | Content Delivery Manager | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145703) |
| CVE-2026-145704 | Winlogon Elevation of Privilege Vulnerability | Winlogon | 7.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145704) |
| CVE-2026-128282 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.7 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128282) |
| CVE-2026-134108 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 7.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134108) |
| CVE-2026-130298 | Windows Network Address Translation (NAT) Elevation of Privilege Vulnerability | Windows Network Address Translation (NAT) | 7.6 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130298) |
| CVE-2026-116709 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116709) |
| CVE-2026-118121 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118121) |
| CVE-2026-118284 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118284) |
| CVE-2026-122200 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122200) |
| CVE-2026-122202 | Windows Local Security Authority (LSA) Remote Code Execution Vulnerability | Windows Local Security Authority (LSA) | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122202) |
| CVE-2026-122203 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122203) |
| CVE-2026-122209 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122209) |
| CVE-2026-122212 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122212) |
| CVE-2026-122213 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Windows Remote Desktop | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122213) |
| CVE-2026-122214 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122214) |
| CVE-2026-122216 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122216) |
| CVE-2026-122218 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122218) |
| CVE-2026-122219 | Windows GDI+ Remote Code Execution Vulnerability | Windows GDI+ | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122219) |
| CVE-2026-122273 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Windows Remote Desktop | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122273) |
| CVE-2026-122278 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122278) |
| CVE-2026-122492 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122492) |
| CVE-2026-122519 | Windows DNS Information Disclosure Vulnerability | Windows DNS | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122519) |
| CVE-2026-122622 | Credential Security Support Provider Protocol (CredSSP) Elevation of Privilege Vulnerability | Windows Cred SSProvider Protocol | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122622) |
| CVE-2026-122687 | PowerShell Elevation of Privilege Vulnerability | Windows PowerShell | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122687) |
| CVE-2026-122772 | Telnet Client Remote Code Execution Vulnerability | Telnet Client | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122772) |
| CVE-2026-122793 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122793) |
| CVE-2026-122825 | Windows HTTP Protocol Stack Denial of Service Vulnerability | Windows HTTP Protocol Stack | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122825) |
| CVE-2026-122857 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122857) |
| CVE-2026-122883 | Windows DNS Server Information Disclosure Vulnerability | Windows DNS | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122883) |
| CVE-2026-122906 | Windows EAP-TTLS Elevation of Privilege Vulnerability | Windows EAP-TTLS | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122906) |
| CVE-2026-122981 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122981) |
| CVE-2026-124120 | Windows Event Logging Service Elevation of Privilege Vulnerability | Windows Event Logging Service | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124120) |
| CVE-2026-124162 | Windows HTTP Protocol Stack Tampering Vulnerability | Windows HTTP Protocol Stack | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124162) |
| CVE-2026-124243 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124243) |
| CVE-2026-125133 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125133) |
| CVE-2026-125153 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125153) |
| CVE-2026-125464 | Windows Performance Counters Remote Code Execution Vulnerability | Windows Performance Counters | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125464) |
| CVE-2026-125475 | Windows Link Layer Topology Discovery Protocol Remote Code Execution Vulnerability | Windows Link Layer Topology Discovery Protocol | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125475) |
| CVE-2026-125593 | Windows Management Instrumentation Remote Code Execution Vulnerability | Windows Management Instrumentation | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125593) |
| CVE-2026-125600 | Windows TCP/IP Elevation of Privilege Vulnerability | Windows TCP/IP | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125600) |
| CVE-2026-125601 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125601) |
| CVE-2026-125604 | Windows DNS Server Remote Code Execution Vulnerability | Role: DNS Server | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125604) |
| CVE-2026-125605 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125605) |
| CVE-2026-125610 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125610) |
| CVE-2026-126507 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126507) |
| CVE-2026-126517 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126517) |
| CVE-2026-126520 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126520) |
| CVE-2026-128145 | .NET Denial of Service Vulnerability | .NET | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128145) |
| CVE-2026-128183 | Windows IIS Tampering Vulnerability | Windows IIS | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128183) |
| CVE-2026-128272 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128272) |
| CVE-2026-129191 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129191) |
| CVE-2026-129196 | Windows App Client for Windows Desktop Remote Code Execution Vulnerability | Remote Desktop Client | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129196) |
| CVE-2026-129197 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129197) |
| CVE-2026-129198 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129198) |
| CVE-2026-129199 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129199) |
| CVE-2026-129208 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129208) |
| CVE-2026-130096 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130096) |
| CVE-2026-130100 | Microsoft Office Outlook Spoofing Vulnerability | Microsoft Office Outlook | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130100) |
| CVE-2026-130102 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130102) |
| CVE-2026-130104 | Microsoft Office OneNote Remote Code Execution Vulnerability | Microsoft Office OneNote | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130104) |
| CVE-2026-130112 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130112) |
| CVE-2026-130136 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130136) |
| CVE-2026-130143 | Microsoft PowerPoint Remote Code Execution Vulnerability | Microsoft Office PowerPoint | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130143) |
| CVE-2026-130146 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130146) |
| CVE-2026-130147 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130147) |
| CVE-2026-130185 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130185) |
| CVE-2026-130186 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130186) |
| CVE-2026-130187 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130187) |
| CVE-2026-130188 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130188) |
| CVE-2026-130194 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130194) |
| CVE-2026-130199 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130199) |
| CVE-2026-130209 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130209) |
| CVE-2026-130210 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130210) |
| CVE-2026-130214 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130214) |
| CVE-2026-130218 | Microsoft Office Visio Information Disclosure Vulnerability | Microsoft Office Visio | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130218) |
| CVE-2026-130230 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130230) |
| CVE-2026-130250 | Microsoft Office Remote Code Execution Vulnerability | Microsoft Office | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130250) |
| CVE-2026-130253 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130253) |
| CVE-2026-130254 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130254) |
| CVE-2026-130258 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130258) |
| CVE-2026-130259 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130259) |
| CVE-2026-130262 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130262) |
| CVE-2026-130274 | Microsoft Office Word Remote Code Execution Vulnerability | Microsoft Office Word | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130274) |
| CVE-2026-130280 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130280) |
| CVE-2026-130291 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130291) |
| CVE-2026-130297 | Windows TCP/IP Remote Code Execution Vulnerability | Windows TCP/IP | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130297) |
| CVE-2026-131670 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131670) |
| CVE-2026-132577 | Microsoft Exchange Server Denial of Service Vulnerability | Microsoft Exchange Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132577) |
| CVE-2026-132586 | Skype for Business Elevation of Privilege Vulnerability | Skype for Business | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132586) |
| CVE-2026-133277 | Skype for Business and Lync Denial of Service Vulnerability | Skype for Business | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133277) |
| CVE-2026-133279 | Skype for Business Information Disclosure Vulnerability | Skype for Business | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133279) |
| CVE-2026-133285 | .NET Denial of Service Vulnerability | .NET | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133285) |
| CVE-2026-133286 | .NET Denial of Service Vulnerability | .NET | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133286) |
| CVE-2026-133289 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133289) |
| CVE-2026-133290 | ASP.NET Core Elevation of Privilege Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133290) |
| CVE-2026-133292 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133292) |
| CVE-2026-133298 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133298) |
| CVE-2026-133377 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133377) |
| CVE-2026-133379 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133379) |
| CVE-2026-133386 | SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133386) |
| CVE-2026-133387 | SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133387) |
| CVE-2026-133394 | SQL Server Denial of Service Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133394) |
| CVE-2026-134083 | SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134083) |
| CVE-2026-134093 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134093) |
| CVE-2026-134107 | SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134107) |
| CVE-2026-134113 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134113) |
| CVE-2026-134114 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134114) |
| CVE-2026-134137 | SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134137) |
| CVE-2026-135309 | Windows Fax and Scan Service Denial of Service Vulnerability | Windows Fax and Scan Service | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135309) |
| CVE-2026-135313 | Windows Message Queuing Denial of Service Vulnerability | Windows Message Queuing | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135313) |
| CVE-2026-135342 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135342) |
| CVE-2026-135351 | Universal Plug and Play (upnp.dll) Remote Code Execution Vulnerability | Universal Plug and Play (upnp.dll) | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135351) |
| CVE-2026-136567 | NuGet Client Remote Code Execution Vulnerability | NuGet Client | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136567) |
| CVE-2026-136568 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136568) |
| CVE-2026-136570 | .NET Denial of Service Vulnerability | .NET | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136570) |
| CVE-2026-136572 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136572) |
| CVE-2026-136580 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136580) |
| CVE-2026-137227 | Windows NVMe over Fabrics Remote Code Execution Vulnerability | Windows NVMe over Fabrics | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137227) |
| CVE-2026-141583 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141583) |
| CVE-2026-141654 | Microsoft Office Outlook Information Disclosure Vulnerability | Microsoft Office Outlook | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141654) |
| CVE-2026-141655 | Microsoft Office Outlook Remote Code Execution Vulnerability | Microsoft Office Outlook | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141655) |
| CVE-2026-142727 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142727) |
| CVE-2026-142731 | DirectX Elevation of Privilege Vulnerability | Windows DirectX | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142731) |
| CVE-2026-142756 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142756) |
| CVE-2026-142764 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142764) |
| CVE-2026-144367 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144367) |
| CVE-2026-144370 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144370) |
| CVE-2026-144372 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144372) |
| CVE-2026-145261 | Windows Storage Port Driver Remote Code Execution Vulnerability | Windows Storage Port Driver | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145261) |
| CVE-2026-145324 | Windows Remote POS Driver Remote Code Execution Vulnerability | Windows Remote POS Driver | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145324) |
| CVE-2026-145327 | Windows Fax and Scan Service Information Disclosure Vulnerability | Windows Fax and Scan Service | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145327) |
| CVE-2026-145328 | Windows Secure Kernel Mode Elevation of Privilege Vulnerability | Windows Secure Kernel Mode | 7.5 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145328) |
| CVE-2026-145705 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705) |
| CVE-2026-145709 | Windows Fax and Scan Service Remote Code Execution Vulnerability | Windows Fax and Scan Service | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145709) |
| CVE-2026-67647 | Microsoft SQL Server Remote Code Execution Vulnerability | SQL Server | 7.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67647) |
| CVE-2026-122187 | Microsoft QUIC Spoofing Vulnerability | Microsoft QUIC | 7.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122187) |
| CVE-2026-127963 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | 7.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127963) |
| CVE-2026-132578 | Microsoft Exchange Server Spoofing Vulnerability | Microsoft Exchange Server | 7.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132578) |
| CVE-2026-132587 | Skype for Business Spoofing Vulnerability | Skype for Business | 7.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132587) |
| CVE-2026-133284 | .NET Security Feature Bypass Vulnerability | .NET | 7.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133284) |
| CVE-2026-139917 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | 7.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139917) |
| CVE-2026-122642 | Windows AppX Deployment Service Elevation of Privilege Vulnerability | Windows AppX Deployment Service | 7.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122642) |
| CVE-2026-122929 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | 7.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122929) |
| CVE-2026-130141 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 7.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130141) |
| CVE-2026-130191 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 7.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130191) |
| CVE-2026-130201 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 7.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130201) |
| CVE-2026-144378 | PowerShell Elevation of Privilege Vulnerability | Windows PowerShell | 7.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144378) |
| CVE-2026-116713 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116713) |
| CVE-2026-122195 | Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | Microsoft Dynamics 365 (on-premises) | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122195) |
| CVE-2026-122978 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122978) |
| CVE-2026-124081 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124081) |
| CVE-2026-124238 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124238) |
| CVE-2026-124247 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124247) |
| CVE-2026-125609 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125609) |
| CVE-2026-128254 | Microsoft Internet Information Services Elevation of Privilege Vulnerability | Windows Internet Information Services | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128254) |
| CVE-2026-128280 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128280) |
| CVE-2026-133280 | Skype for Business Remote Code Execution Vulnerability | Skype for Business | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133280) |
| CVE-2026-134079 | SQL Server Remote Code Execution Vulnerability | SQL Server | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134079) |
| CVE-2026-134095 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134095) |
| CVE-2026-134140 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.2 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134140) |
| CVE-2026-20961 | Microsoft Entra Connect Elevation of Privilege Vulnerability | Microsoft Entra Connect Sync | 7.2 | Important | no | yes | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-20961) |
| CVE-2026-45477 | Microsoft Identity manager (MIM) Remote Code Execution Vulnerability | Microsoft Identity Manager (MIM) | 7.2 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-45477) |
| CVE-2026-122777 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122777) |
| CVE-2026-122905 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122905) |
| CVE-2026-124241 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124241) |
| CVE-2026-124246 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124246) |
| CVE-2026-127980 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127980) |
| CVE-2026-128164 | Windows Remote Assistance Security Feature Bypass Vulnerability | Windows Remote Assistance | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128164) |
| CVE-2026-132564 | Windows EAP-TTLS Remote Code Execution Vulnerability | Windows EAP-TTLS | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132564) |
| CVE-2026-132585 | Skype for Business Spoofing Vulnerability | Skype for Business | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132585) |
| CVE-2026-134078 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134078) |
| CVE-2026-134110 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134110) |
| CVE-2026-142755 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142755) |
| CVE-2026-144357 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144357) |
| CVE-2026-105555 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105555) |
| CVE-2026-105730 | Windows Subsystem for Linux Elevation of Privilege Vulnerability | Windows Subsystem for Linux | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105730) |
| CVE-2026-109458 | Windows Parental Controls Elevation of Privilege Vulnerability | Windows Parental Controls | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109458) |
| CVE-2026-122272 | Windows Hyper-V Remote Code Execution Vulnerability | Windows Hyper-V | 7.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122272) |
| CVE-2026-122294 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122294) |
| CVE-2026-122478 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122478) |
| CVE-2026-122479 | Windows Push Notification Core Elevation of Privilege Vulnerability | Windows Push Notification Core | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122479) |
| CVE-2026-122487 | Windows CD-ROM Driver Elevation of Privilege Vulnerability | Windows CD-ROM Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122487) |
| CVE-2026-122490 | Windows Filtering Platform (WFP) Elevation of Privilege Vulnerability | Windows Filtering Platform (WFP) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122490) |
| CVE-2026-122497 | Microsoft Bluetooth Driver Elevation of Privilege Vulnerability | Microsoft Bluetooth Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122497) |
| CVE-2026-122499 | Windows Bluetooth Port Driver Elevation of Privilege Vulnerability | Windows Bluetooth Port Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122499) |
| CVE-2026-122506 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122506) |
| CVE-2026-122510 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122510) |
| CVE-2026-122516 | Windows DNS Elevation of Privilege Vulnerability | Windows DNS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122516) |
| CVE-2026-122520 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122520) |
| CVE-2026-122528 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122528) |
| CVE-2026-122537 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122537) |
| CVE-2026-122538 | Windows LUA File Virtualization Filter Driver Elevation of Privilege Vulnerability | Windows LUAFV | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122538) |
| CVE-2026-122547 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122547) |
| CVE-2026-122549 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122549) |
| CVE-2026-122555 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122555) |
| CVE-2026-122572 | Windows GDI Elevation of Privilege Vulnerability | Windows GDI | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122572) |
| CVE-2026-122580 | Windows GDI Elevation of Privilege Vulnerability | Windows GDI | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122580) |
| CVE-2026-122585 | Windows MIDI Service Module Elevation of Privileges Vulnerability | Windows MIDI Service Module | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122585) |
| CVE-2026-122588 | Windows MIDI Service Module Elevation of Privileges Vulnerability | Windows MIDI Service Module | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122588) |
| CVE-2026-122590 | Winlogon Elevation of Privilege Vulnerability | Winlogon | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122590) |
| CVE-2026-122591 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122591) |
| CVE-2026-122615 | Windows Portable Device File System Driver Elevation of Privilege Vulnerability | Windows Portable Device File System Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122615) |
| CVE-2026-122616 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122616) |
| CVE-2026-122626 | Windows Wireless Networking Elevation of Privilege Vulnerability | Windows Wireless Networking | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122626) |
| CVE-2026-122638 | Windows PushToInstall Service Elevation of Privilege Vulnerability | Windows PushToInstall Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122638) |
| CVE-2026-122643 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122643) |
| CVE-2026-122649 | Windows Wired AutoConfig Service Remote Code Execution Vulnerability | Windows Wired AutoConfig Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122649) |
| CVE-2026-122694 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122694) |
| CVE-2026-122704 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122704) |
| CVE-2026-122713 | Microsoft ActiveX Installer Service Elevation of Privilege Vulnerability | Microsoft ActiveX Installer Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122713) |
| CVE-2026-122716 | Microsoft Windows Search Component Elevation of Privilege Vulnerability | Microsoft Windows Search Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122716) |
| CVE-2026-122717 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122717) |
| CVE-2026-122725 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122725) |
| CVE-2026-122737 | Windows User Manager Service Elevation of Privilege Vulnerability | Windows User Manager Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122737) |
| CVE-2026-122739 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122739) |
| CVE-2026-122743 | Windows Group Policy Elevation of Privilege Vulnerability | Windows Group Policy | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122743) |
| CVE-2026-122745 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122745) |
| CVE-2026-122756 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122756) |
| CVE-2026-122762 | Windows Registry Elevation of Privilege Vulnerability | Windows Registry | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122762) |
| CVE-2026-122770 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122770) |
| CVE-2026-122771 | Windows DHCP Client Elevation of Privilege Vulnerability | Windows DHCP Client | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122771) |
| CVE-2026-122779 | Windows Assigned Access Elevation of Privilege Vulnerability | Windows Assigned Access | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122779) |
| CVE-2026-122780 | Windows Compatibility Inventory Service Elevation of Privilege Vulnerability | Windows Compatibility Inventory Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122780) |
| CVE-2026-122787 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122787) |
| CVE-2026-122802 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122802) |
| CVE-2026-122810 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122810) |
| CVE-2026-122813 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122813) |
| CVE-2026-122820 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122820) |
| CVE-2026-122823 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122823) |
| CVE-2026-122839 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122839) |
| CVE-2026-122840 | Windows Win32k Elevation of Privilege Vulnerability | Windows Win32K | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122840) |
| CVE-2026-122845 | Servicing Stack Updates Elevation of Privilege Vulnerability | Servicing Stack Updates | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122845) |
| CVE-2026-122846 | Windows User Manager Service Elevation of Privilege Vulnerability | Windows User Manager Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122846) |
| CVE-2026-122854 | Windows Autopilot Elevation of Privilege Vulnerability | Windows Autopilot | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122854) |
| CVE-2026-122855 | Microsoft Bluetooth Driver Elevation of Privilege Vulnerability | Microsoft Bluetooth Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122855) |
| CVE-2026-122874 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122874) |
| CVE-2026-122878 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122878) |
| CVE-2026-122891 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122891) |
| CVE-2026-122894 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122894) |
| CVE-2026-122897 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122897) |
| CVE-2026-122910 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122910) |
| CVE-2026-122916 | Windows Narrator Elevation of Privilege Vulnerability | Windows Narrator | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122916) |
| CVE-2026-122926 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122926) |
| CVE-2026-122936 | Windows COM+ Event System Service Elevation of Privilege Vulnerability | Windows COM+ Event System Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122936) |
| CVE-2026-122942 | Push message Routing Service Elevation of Privilege Vulnerability | Push Message Routing Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122942) |
| CVE-2026-122949 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122949) |
| CVE-2026-122951 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122951) |
| CVE-2026-122953 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122953) |
| CVE-2026-122970 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122970) |
| CVE-2026-122972 | Windows Biometric Service Elevation of Privilege Vulnerability | Windows Biometric Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122972) |
| CVE-2026-122973 | Windows AppX Deployment Service Elevation of Privilege Vulnerability | Windows AppX Deployment Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122973) |
| CVE-2026-123399 | Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | Windows Diagnostic Policy Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-123399) |
| CVE-2026-124083 | Windows Network Connection Broker Elevation of Privilege Vulnerability | Windows Network Connection Broker | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124083) |
| CVE-2026-124086 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124086) |
| CVE-2026-124088 | Windows TCP/IP Elevation of Privilege Vulnerability | Windows TCP/IP | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124088) |
| CVE-2026-124090 | Windows Camera Frame Server Elevation of Privilege Vulnerability | Windows Camera Frame Server | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124090) |
| CVE-2026-124100 | Windows SNMP Service Elevation of Privilege Vulnerability | Windows SNMP Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124100) |
| CVE-2026-124103 | Windows Network Setup Service Elevation of Privilege Vulnerability | Windows Network Setup Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124103) |
| CVE-2026-124107 | Windows Camera Frame Server Elevation of Privilege Vulnerability | Windows Camera Frame Server | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124107) |
| CVE-2026-124109 | Windows Local Security Authority (LSA) Elevation of Privilege Vulnerability | Windows Local Security Authority (LSA) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124109) |
| CVE-2026-124110 | Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | Windows Diagnostic Policy Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124110) |
| CVE-2026-124111 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124111) |
| CVE-2026-124117 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124117) |
| CVE-2026-124118 | Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | Windows Diagnostic Policy Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124118) |
| CVE-2026-124128 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124128) |
| CVE-2026-124169 | Windows Sensor Data Service Elevation of Privilege Vulnerability | Windows Sensor Data Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124169) |
| CVE-2026-124186 | Windows Performance Logs and Alerts Service Elevation of Privilege Vulnerability | Windows Performance Logs and Alerts Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124186) |
| CVE-2026-124193 | Windows Task Scheduler Elevation of Privilege Vulnerability | Windows Task Scheduler | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124193) |
| CVE-2026-124197 | Windows Secure Socket Tunneling Protocol (SSTP) Elevation of Privilege Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124197) |
| CVE-2026-124203 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124203) |
| CVE-2026-125141 | Windows Graphics Kernel Elevation of Privilege Vulnerability | Windows Graphics Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125141) |
| CVE-2026-125458 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125458) |
| CVE-2026-125480 | Windows Isolation Session Service Elevation of Privilege Vulnerability | Windows Isolation Session Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125480) |
| CVE-2026-125495 | Windows Group Policy Preference Client Elevation of Privilege Vulnerability | Windows Group Policy Preference Client | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125495) |
| CVE-2026-125505 | Microsoft Windows Search Component Remote Code Execution Vulnerability | Microsoft Windows Search Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125505) |
| CVE-2026-125526 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125526) |
| CVE-2026-125530 | Desktop Window Manager Elevation of Privilege Vulnerability | Desktop Window Manager | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125530) |
| CVE-2026-125532 | Windows User Manager Service Elevation of Privilege Vulnerability | Windows User Manager Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125532) |
| CVE-2026-125534 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125534) |
| CVE-2026-125539 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125539) |
| CVE-2026-125541 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125541) |
| CVE-2026-125550 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125550) |
| CVE-2026-125581 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125581) |
| CVE-2026-125586 | Windows CNG Key Isolation Service Elevation of Privilege Vulnerability | Windows CNG Key Isolation Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125586) |
| CVE-2026-125587 | Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125587) |
| CVE-2026-125595 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125595) |
| CVE-2026-125596 | Windows Wi-Fi Driver Elevation of Privilege Vulnerability | Windows Wi-Fi Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125596) |
| CVE-2026-125597 | Windows Network Connectivity Assistant Service Elevation of Privilege Vulnerability | Windows Network Connectivity Assistant Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125597) |
| CVE-2026-125611 | Windows Hyper-V Elevation of Privilege Vulnerability | Windows Hyper-V | 7.0 | Critical | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125611) |
| CVE-2026-126509 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126509) |
| CVE-2026-126511 | Windows Workstation Service Elevation of Privilege Vulnerability | Windows Workstation Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126511) |
| CVE-2026-126514 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126514) |
| CVE-2026-126532 | Windows Overlay Filter Elevation of Privilege Vulnerability | Windows Overlay Filter | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126532) |
| CVE-2026-127931 | Windows MIDI Service Module Elevation of Privileges Vulnerability | Windows MIDI Service Module | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127931) |
| CVE-2026-127939 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127939) |
| CVE-2026-127962 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127962) |
| CVE-2026-127966 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127966) |
| CVE-2026-127971 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127971) |
| CVE-2026-127972 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127972) |
| CVE-2026-127976 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127976) |
| CVE-2026-127983 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127983) |
| CVE-2026-127990 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127990) |
| CVE-2026-127991 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127991) |
| CVE-2026-127992 | Windows Fax and Scan Service Elevation of Privilege Vulnerability | Windows Fax and Scan Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127992) |
| CVE-2026-127997 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127997) |
| CVE-2026-128000 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128000) |
| CVE-2026-128155 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128155) |
| CVE-2026-128163 | Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | Windows Encrypting File System (EFS) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128163) |
| CVE-2026-128180 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128180) |
| CVE-2026-128247 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128247) |
| CVE-2026-128248 | Windows Storage Management Provider Elevation of Privilege Vulnerability | Windows Storage Management Provider | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128248) |
| CVE-2026-128284 | Windows Resource Manager Elevation of Privilege Vulnerability | Windows Resource Manager | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128284) |
| CVE-2026-128292 | Windows Kernel Transaction Manager Elevation of Privilege Vulnerability | Kernel Transaction Manager | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128292) |
| CVE-2026-128303 | Windows Common Log File System Driver Elevation of Privilege Vulnerability | Windows Common Log File System Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128303) |
| CVE-2026-128314 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128314) |
| CVE-2026-128315 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128315) |
| CVE-2026-128319 | Windows Failover Cluster Elevation of Privilege Vulnerability | Windows Failover Cluster | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128319) |
| CVE-2026-129194 | Windows Mobile Broadband Elevation of Privilege Vulnerability | Windows Mobile Broadband | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129194) |
| CVE-2026-130241 | Microsoft Office Excel Remote Code Execution Vulnerability | Microsoft Office Excel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130241) |
| CVE-2026-131672 | Windows Resilient File System (ReFS) Deduplication Service Elevation of Privilege Vulnerability | Windows Resilient File System (ReFS) Deduplication Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131672) |
| CVE-2026-131673 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131673) |
| CVE-2026-131681 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131681) |
| CVE-2026-132563 | Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | Windows Quality of Service (QoS) Packet Scheduler | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132563) |
| CVE-2026-132565 | Windows Wi-Fi Direct Services Connection Manager Elevation of Privilege Vulnerability | Windows Wi-Fi Direct Services Connection Manager | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132565) |
| CVE-2026-134091 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134091) |
| CVE-2026-134105 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134105) |
| CVE-2026-134149 | Windows Server Gateway Health Monitoring Service Elevation of Privilege Vulnerability | Windows Server Gateway Health Monitoring Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134149) |
| CVE-2026-134152 | Windows Active Directory Lightweight Directory Services Elevation of Privilege Vulnerability | Windows Active Directory Lightweight Directory Services | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134152) |
| CVE-2026-135303 | Windows Universal Plug and Play (UPnP) Device Host Elevation of Privilege Vulnerability | Windows Universal Plug and Play (UPnP) Device Host | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135303) |
| CVE-2026-135321 | Windows File Server Resource Management Service Elevation of Privilege Vulnerability | Windows File Server Resource Management Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135321) |
| CVE-2026-135322 | Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | Windows Routing and Remote Access Service (RRAS) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135322) |
| CVE-2026-135349 | Windows Server Service Elevation of Privilege Vulnerability | Windows Server Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135349) |
| CVE-2026-136557 | Windows EAPHost Service Elevation of Privilege Vulnerability | Windows EAPHost Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136557) |
| CVE-2026-136563 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136563) |
| CVE-2026-136564 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136564) |
| CVE-2026-136565 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136565) |
| CVE-2026-136569 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136569) |
| CVE-2026-136571 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136571) |
| CVE-2026-136573 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136573) |
| CVE-2026-136574 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136574) |
| CVE-2026-136575 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136575) |
| CVE-2026-136577 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136577) |
| CVE-2026-136578 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136578) |
| CVE-2026-136579 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136579) |
| CVE-2026-136582 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136582) |
| CVE-2026-137210 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137210) |
| CVE-2026-137222 | Windows Network Diagnostics Elevation of Privilege Vulnerability | Windows Network Diagnostics | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137222) |
| CVE-2026-137223 | Windows Remote Access Connection Manager Elevation of Privilege Vulnerability | Windows Remote Access Connection Manager | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137223) |
| CVE-2026-137225 | Windows Background Intelligent Transfer Service (BITS) Elevation of Privilege Vulnerability | Windows Background Intelligent Transfer Service (BITS) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137225) |
| CVE-2026-139930 | Visual Studio Code Security Feature Bypass Vulnerability | Visual Studio Code | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139930) |
| CVE-2026-141565 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141565) |
| CVE-2026-141566 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141566) |
| CVE-2026-141567 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141567) |
| CVE-2026-141568 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141568) |
| CVE-2026-141569 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141569) |
| CVE-2026-141575 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141575) |
| CVE-2026-141579 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141579) |
| CVE-2026-141584 | Microsoft Graphics Component Remote Code Execution Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141584) |
| CVE-2026-142662 | Windows MIDI Service Module Elevation of Privilege Vulnerability | Windows MIDI Service Module | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142662) |
| CVE-2026-142664 | Windows Overlay Filter Elevation of Privilege Vulnerability | Windows Overlay Filter | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142664) |
| CVE-2026-142672 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142672) |
| CVE-2026-142674 | Application Virtualization Elevation of Privilege Vulnerability | Application Virtualization | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142674) |
| CVE-2026-142675 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142675) |
| CVE-2026-142676 | Windows Bind Filter Driver Elevation of Privilege Vulnerability | Windows Bind Filter Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142676) |
| CVE-2026-142678 | Windows Defender Firewall Service Elevation of Privilege Vulnerability | Windows Defender Firewall Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142678) |
| CVE-2026-142681 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142681) |
| CVE-2026-142714 | Microsoft Cryptographic Services Elevation of Privilege Vulnerability | Windows Cryptographic Services | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142714) |
| CVE-2026-142718 | Windows NetBIOS Elevation of Privilege Vulnerability | Windows NetBIOS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142718) |
| CVE-2026-142719 | Windows NDIS Elevation of Privilege Vulnerability | Windows NDIS | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142719) |
| CVE-2026-142721 | Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | Windows Cloud Files Mini Filter Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142721) |
| CVE-2026-142724 | Windows exFAT File System Elevation of Privilege Vulnerability | Windows exFAT File System | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142724) |
| CVE-2026-142726 | Active Directory Domain Services Elevation of Privilege Vulnerability | Windows Active Directory | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142726) |
| CVE-2026-142728 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142728) |
| CVE-2026-142750 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142750) |
| CVE-2026-142751 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142751) |
| CVE-2026-142752 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142752) |
| CVE-2026-142753 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142753) |
| CVE-2026-142754 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142754) |
| CVE-2026-142760 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142760) |
| CVE-2026-144360 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144360) |
| CVE-2026-144361 | Visual Studio Elevation of Privilege Vulnerability | Visual Studio | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144361) |
| CVE-2026-144363 | Windows VBScript Engine Remote Code Execution Vulnerability | VBScript | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144363) |
| CVE-2026-144377 | Microsoft UxTheme Library (uxtheme.dll) Elevation of Privilege Vulnerability | Microsoft UxTheme Library (uxtheme.dll) | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144377) |
| CVE-2026-145263 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145263) |
| CVE-2026-145283 | Windows Kernel-Mode Drivers Elevation of Privilege Vulnerability | Windows Kernel-Mode Drivers | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145283) |
| CVE-2026-145285 | Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | Quality Windows Audio/Video Experience (QWAVE) service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145285) |
| CVE-2026-145303 | Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | Windows Quality of Service (QoS) Packet Scheduler | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145303) |
| CVE-2026-145308 | Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | Windows Quality of Service (QoS) Packet Scheduler | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145308) |
| CVE-2026-145311 | Windows Remote POS Driver Elevation of Privilege Vulnerability | Windows Remote POS Driver | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145311) |
| CVE-2026-145325 | Windows Link Layer Topology Discovery Protocol Elevation of Privilege Vulnerability | Windows Link Layer Topology Discovery Protocol | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145325) |
| CVE-2026-145698 | Windows Update Stack Elevation of Privilege Vulnerability | Windows Update Stack | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145698) |
| CVE-2026-145701 | Windows Network Connectivity Assistant Service Elevation of Privilege Vulnerability | Windows Network Connectivity Assistant Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145701) |
| CVE-2026-145702 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145702) |
| CVE-2026-145707 | Windows Push Notifications Elevation of Privilege Vulnerability | Windows Push Notifications | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145707) |
| CVE-2026-81965 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81965) |
| CVE-2026-81966 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81966) |
| CVE-2026-81967 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81967) |
| CVE-2026-81968 | Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | Windows Standards-Based Storage Management Service | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81968) |
| CVE-2026-81970 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-81970) |
| CVE-2026-85937 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85937) |
| CVE-2026-85944 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85944) |
| CVE-2026-87703 | Windows Maps Elevation of Privilege Vulnerability | Windows Maps | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-87703) |
| CVE-2026-95967 | Windows Installer Elevation of Privilege Vulnerability | Windows Installer | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-95967) |
| CVE-2026-96170 | Microsoft Graphics Component Elevation of Privilege Vulnerability | Microsoft Graphics Component | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96170) |
| CVE-2026-96221 | Windows Assigned Access Elevation of Privilege Vulnerability | Windows Assigned Access | 7.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96221) |
| CVE-2026-122285 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122285) |
| CVE-2026-122768 | Windows Devices Human Interface Elevation of Privilege Vulnerability | Windows Devices Human Interface | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122768) |
| CVE-2026-122848 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122848) |
| CVE-2026-122852 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122852) |
| CVE-2026-122862 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122862) |
| CVE-2026-122873 | Windows Storage Spaces Controller Elevation of Privilege Vulnerability | Windows Storage Spaces Controller | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122873) |
| CVE-2026-122896 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122896) |
| CVE-2026-125540 | Windows Shell Elevation of Privilege Vulnerability | Windows Shell | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125540) |
| CVE-2026-125594 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125594) |
| CVE-2026-128258 | Windows Mobile Broadband Elevation of Privilege Vulnerability | Windows Mobile Broadband | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128258) |
| CVE-2026-128316 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128316) |
| CVE-2026-128317 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128317) |
| CVE-2026-128318 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128318) |
| CVE-2026-134080 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134080) |
| CVE-2026-134084 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134084) |
| CVE-2026-135312 | Windows Narrator Elevation of Privilege Vulnerability | Windows Narrator | 6.8 | Important | no | yes | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135312) |
| CVE-2026-137206 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137206) |
| CVE-2026-137215 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137215) |
| CVE-2026-137216 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137216) |
| CVE-2026-139916 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139916) |
| CVE-2026-139923 | Windows Kernel Remote Code Execution Vulnerability | Windows Kernel | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139923) |
| CVE-2026-142665 | Windows Smart Card Remote Code Execution Vulnerability | Windows Smart Card | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142665) |
| CVE-2026-142673 | Windows Fast FAT Driver Remote Code Execution Vulnerability | Windows Fast FAT Driver | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142673) |
| CVE-2026-142715 | Windows Universal Disk Format File System Driver (UDFS) Remote Code Execution Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142715) |
| CVE-2026-142729 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142729) |
| CVE-2026-142739 | Windows Kernel Remote Code Execution Vulnerability | Windows Kernel | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142739) |
| CVE-2026-144374 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144374) |
| CVE-2026-144379 | Windows Kernel Remote Code Execution Vulnerability | Windows Kernel | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144379) |
| CVE-2026-145306 | Windows Storage Remote Code Execution Vulnerability | Windows Storage | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145306) |
| CVE-2026-145310 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145310) |
| CVE-2026-145329 | Windows Fast FAT Driver Elevation of Privilege Vulnerability | Windows Fast FAT Driver | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145329) |
| CVE-2026-145336 | Remote Desktop Client Spoofing Vulnerability | Remote Desktop Client | 6.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145336) |
| CVE-2026-122583 | Windows Compressed Folder Elevation of Privilege Vulnerability | Windows Compressed Folder | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122583) |
| CVE-2026-122731 | NXT OS Security Feature Bypass Vulnerability | NXT OS | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122731) |
| CVE-2026-122815 | Windows Management Instrumentation Elevation of Privilege Vulnerability | Windows Management Instrumentation | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122815) |
| CVE-2026-122931 | Windows Mobile Device Management Elevation of Privilege Vulnerability | Windows Mobile Device Management | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122931) |
| CVE-2026-127950 | Windows NTFS Elevation of Privilege Vulnerability | Windows NTFS | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127950) |
| CVE-2026-127964 | Windows Private Character Editor Elevation of Privilege Vulnerability | Windows Private Character Editor | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127964) |
| CVE-2026-128188 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128188) |
| CVE-2026-128267 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128267) |
| CVE-2026-129195 | Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | Windows Connected User Experiences and Telemetry | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129195) |
| CVE-2026-134145 | PowerShellGet Elevation of Privilege Vulnerability | PowerShellGet | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134145) |
| CVE-2026-142680 | Windows Private Character Editor Elevation of Privilege Vulnerability | Windows Private Character Editor | 6.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142680) |
| CVE-2026-122548 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122548) |
| CVE-2026-122578 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122578) |
| CVE-2026-122582 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122582) |
| CVE-2026-122586 | Windows DNS Remote Code Execution Vulnerability | Windows DNS | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122586) |
| CVE-2026-122625 | Windows DNS Elevation of Privilege Vulnerability | Role: DNS Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122625) |
| CVE-2026-122723 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122723) |
| CVE-2026-122724 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122724) |
| CVE-2026-122733 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122733) |
| CVE-2026-122763 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122763) |
| CVE-2026-122766 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122766) |
| CVE-2026-122774 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122774) |
| CVE-2026-122795 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122795) |
| CVE-2026-122859 | Windows NFC Class Extension Remote Code Execution Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122859) |
| CVE-2026-122892 | Windows DHCP Server Remote Code Execution Vulnerability | Windows DHCP Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122892) |
| CVE-2026-124108 | Windows Problem Steps Recorder Remote Code Execution Vulnerability | Windows Problem Steps Recorder | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124108) |
| CVE-2026-124140 | Windows Problem Steps Recorder Remote Code Execution Vulnerability | Windows Problem Steps Recorder | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124140) |
| CVE-2026-124236 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124236) |
| CVE-2026-125467 | Windows EAPHost Service Elevation of Privilege Vulnerability | Windows EAPHost Service | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125467) |
| CVE-2026-125509 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125509) |
| CVE-2026-125575 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125575) |
| CVE-2026-128177 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128177) |
| CVE-2026-130132 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130132) |
| CVE-2026-130200 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130200) |
| CVE-2026-130203 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130203) |
| CVE-2026-131675 | Windows USB Driver Elevation of Privilege Vulnerability | Windows USB Driver | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131675) |
| CVE-2026-133372 | Microsoft Office SharePoint Remote Code Execution Vulnerability | Microsoft Office SharePoint | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133372) |
| CVE-2026-133388 | SQL Server Remote Code Execution Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133388) |
| CVE-2026-134073 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134073) |
| CVE-2026-134074 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134074) |
| CVE-2026-134075 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134075) |
| CVE-2026-134090 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134090) |
| CVE-2026-134147 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134147) |
| CVE-2026-134150 | Microsoft Local Security Authority (LSA) Server Elevation of Privilege Vulnerability | Microsoft Local Security Authority Server (lsasrv) | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134150) |
| CVE-2026-135346 | Windows Storport Miniport Driver Elevation of Privilege Vulnerability | Windows Storport Miniport Driver | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135346) |
| CVE-2026-137229 | Windows Enhanced Storage Elevation of Privilege Vulnerability | Windows Enhanced Storage | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137229) |
| CVE-2026-142666 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142666) |
| CVE-2026-142667 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142667) |
| CVE-2026-142723 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142723) |
| CVE-2026-142733 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142733) |
| CVE-2026-144376 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144376) |
| CVE-2026-145264 | Windows HID Telephony Driver Remote Code Execution Vulnerability | Windows HID Telephony Driver | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145264) |
| CVE-2026-145267 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145267) |
| CVE-2026-145287 | Windows Remote POS Driver Elevation of Privilege Vulnerability | Windows Remote POS Driver | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145287) |
| CVE-2026-145307 | Windows Storage Elevation of Privilege Vulnerability | Windows Storage | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145307) |
| CVE-2026-66823 | Microsoft SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-66823) |
| CVE-2026-105019 | Microsoft Windows Codecs Library Information Disclosure Vulnerability | Microsoft Windows Codecs Library | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105019) |
| CVE-2026-119926 | Windows Kerberos Denial of Service Vulnerability | Windows Kerberos | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119926) |
| CVE-2026-120781 | Azure CycleCloud Information Disclosure Vulnerability | Azure CycleCloud | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-120781) |
| CVE-2026-122620 | Windows DHCP Server Denial of Service Vulnerability | Windows DHCP Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122620) |
| CVE-2026-122637 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122637) |
| CVE-2026-122747 | Windows Installer Security Feature Bypass Vulnerability | Windows Installer | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122747) |
| CVE-2026-122753 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122753) |
| CVE-2026-122887 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122887) |
| CVE-2026-122960 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122960) |
| CVE-2026-122965 | Windows TCP/IP Denial of Service Vulnerability | Windows TCP/IP | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122965) |
| CVE-2026-122969 | Windows CloudStore Information Disclosure Vulnerability | Windows CloudStore | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122969) |
| CVE-2026-124122 | Windows Bind Filter Driver Security Feature Bypass Vulnerability | Windows Bind Filter Driver | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124122) |
| CVE-2026-124138 | Windows Internal System User Profile Tampering Vulnerability | Windows Internal System User Profile | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124138) |
| CVE-2026-124235 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124235) |
| CVE-2026-124239 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124239) |
| CVE-2026-125150 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125150) |
| CVE-2026-125528 | Windows Active Directory Denial of Service Vulnerability | Windows Active Directory | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125528) |
| CVE-2026-125576 | Windows CloudStore Information Disclosure Vulnerability | Windows CloudStore | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125576) |
| CVE-2026-126513 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126513) |
| CVE-2026-126524 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126524) |
| CVE-2026-126527 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126527) |
| CVE-2026-128158 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128158) |
| CVE-2026-128179 | Windows Cryptographic Services Information Disclosure Vulnerability | Windows Cryptographic Services | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128179) |
| CVE-2026-128192 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128192) |
| CVE-2026-128260 | Windows DNS Denial of Service Vulnerability | Windows DNS | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128260) |
| CVE-2026-128289 | Windows Win32K Denial of Service Vulnerability | Windows Win32K | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128289) |
| CVE-2026-128293 | Windows Console Driver Information Disclosure Vulnerability | Windows Console Driver | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128293) |
| CVE-2026-129215 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129215) |
| CVE-2026-130099 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130099) |
| CVE-2026-130111 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130111) |
| CVE-2026-130114 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130114) |
| CVE-2026-130115 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130115) |
| CVE-2026-130118 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130118) |
| CVE-2026-130126 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130126) |
| CVE-2026-130131 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130131) |
| CVE-2026-130139 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130139) |
| CVE-2026-130144 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130144) |
| CVE-2026-130180 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130180) |
| CVE-2026-130182 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130182) |
| CVE-2026-130184 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130184) |
| CVE-2026-130190 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130190) |
| CVE-2026-130192 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130192) |
| CVE-2026-130208 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130208) |
| CVE-2026-130211 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130211) |
| CVE-2026-130212 | Microsoft Office Access Information Disclosure Vulnerability | Microsoft Office Access | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130212) |
| CVE-2026-130226 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130226) |
| CVE-2026-130242 | Microsoft Office Information Disclosure Vulnerability | Microsoft Office | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130242) |
| CVE-2026-130247 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130247) |
| CVE-2026-130276 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130276) |
| CVE-2026-130282 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130282) |
| CVE-2026-130283 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130283) |
| CVE-2026-130292 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130292) |
| CVE-2026-132570 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132570) |
| CVE-2026-132576 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132576) |
| CVE-2026-132583 | Skype for Business Information Disclosure Vulnerability | Skype for Business | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132583) |
| CVE-2026-133374 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133374) |
| CVE-2026-133385 | SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133385) |
| CVE-2026-133389 | SQL Server Denial of Service Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133389) |
| CVE-2026-133390 | SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133390) |
| CVE-2026-133395 | SQL Server Denial of Service Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133395) |
| CVE-2026-134072 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134072) |
| CVE-2026-134101 | SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134101) |
| CVE-2026-134104 | SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134104) |
| CVE-2026-134111 | Azure SQL Database Information Disclosure Vulnerability | Azure SQL Database | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134111) |
| CVE-2026-134117 | SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134117) |
| CVE-2026-134119 | Azure SQL Database Information Disclosure Vulnerability | Azure SQL Database | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134119) |
| CVE-2026-134141 | SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134141) |
| CVE-2026-135334 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135334) |
| CVE-2026-135335 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135335) |
| CVE-2026-135339 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135339) |
| CVE-2026-135340 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135340) |
| CVE-2026-135341 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135341) |
| CVE-2026-135343 | Microsoft Office Word Information Disclosure Vulnerability | Microsoft Office Word | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135343) |
| CVE-2026-136581 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136581) |
| CVE-2026-137205 | Windows Client for NFS Information Disclosure Vulnerability | Windows Client for NFS | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137205) |
| CVE-2026-141658 | Microsoft Office Outlook Information Disclosure Vulnerability | Microsoft Office Outlook | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141658) |
| CVE-2026-141673 | Window Virtual Filtering Platform (VFP) Denial of Service Vulnerability | Windows Virtual Filtering Platform (VFP) | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141673) |
| CVE-2026-142670 | Windows SMB Client Denial of Service Vulnerability | Windows SMB Client | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142670) |
| CVE-2026-142725 | Windows SMB Server Information Disclosure Vulnerability | Windows SMB Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142725) |
| CVE-2026-144355 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144355) |
| CVE-2026-144356 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144356) |
| CVE-2026-144358 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144358) |
| CVE-2026-144364 | Windows App Client for Windows Desktop Information Disclosure Vulnerability | Windows Remote Desktop Services | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144364) |
| CVE-2026-145321 | Windows WinHTTP Spoofing Vulnerability | Windows WinHTTP | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145321) |
| CVE-2026-145332 | Windows Failover Cluster Denial of Service Vulnerability | Windows Failover Cluster | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145332) |
| CVE-2026-58648 | Microsoft SQL Server Denial of Service Vulnerability | SQL Server | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-58648) |
| CVE-2026-64918 | Microsoft Office Spoofing Vulnerability | Microsoft Office | 6.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-64918) |
| CVE-2026-122684 | Windows Devices Human Interface Elevation of Privilege Vulnerability | Windows Devices Human Interface | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122684) |
| CVE-2026-122856 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122856) |
| CVE-2026-124121 | Windows PCI Bus Driver Elevation of Privilege Vulnerability | Windows PCI Bus Driver | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124121) |
| CVE-2026-125484 | Windows USB Serial Driver Remote Code Execution Vulnerability | Windows USB Serial Driver | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125484) |
| CVE-2026-125519 | Windows Fast FAT Driver Remote Code Execution Vulnerability | Windows Fast FAT Driver | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125519) |
| CVE-2026-134116 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134116) |
| CVE-2026-145274 | Windows Storage Port Driver Remote Code Execution Vulnerability | Windows Storage Port Driver | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145274) |
| CVE-2026-145275 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145275) |
| CVE-2026-145281 | Windows Print Spooler Components Elevation of Privilege Vulnerability | Windows Print Spooler Components | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145281) |
| CVE-2026-145317 | Windows Kernel Elevation of Privilege Vulnerability | Windows Kernel | 6.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145317) |
| CVE-2026-122617 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122617) |
| CVE-2026-122915 | Windows NFC Class Extension Elevation of Privilege Vulnerability | Windows NFC Class Extension | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122915) |
| CVE-2026-124199 | Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | Windows Portable Device MTP Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124199) |
| CVE-2026-125517 | Windows Telephony Service Elevation of Privilege Vulnerability | Windows Telephony Service | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125517) |
| CVE-2026-127989 | Windows Device Association Service Elevation of Privilege Vulnerability | Windows Device Association Service | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127989) |
| CVE-2026-129202 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129202) |
| CVE-2026-130243 | Microsoft Authenticator Elevation of Privilege Vulnerability | Microsoft Authenticator | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130243) |
| CVE-2026-134157 | Windows Image Acquisition Elevation of Privilege Vulnerability | Windows Image Acquisition | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134157) |
| CVE-2026-135333 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135333) |
| CVE-2026-142669 | Windows Smart Card Elevation of Privilege Vulnerability | Windows Smart Card | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142669) |
| CVE-2026-144365 | Windows Hyper-V Information Disclosure Vulnerability | Windows Hyper-V | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144365) |
| CVE-2026-145266 | Windows Storage Port Driver Remote Code Execution Vulnerability | Windows Storage Port Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145266) |
| CVE-2026-145268 | Windows Storage Port Driver Elevation of Privilege Vulnerability | Windows Storage Port Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145268) |
| CVE-2026-145269 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145269) |
| CVE-2026-145270 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145270) |
| CVE-2026-145271 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145271) |
| CVE-2026-145272 | Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | Windows Portable Device MTP Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145272) |
| CVE-2026-145273 | Windows Portable Device MTP Driver Remote Code Execution Vulnerability | Windows Portable Device MTP Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145273) |
| CVE-2026-145291 | Windows Point of Service Elevation of Privilege Vulnerability | Windows Point of Service | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145291) |
| CVE-2026-145292 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145292) |
| CVE-2026-145293 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145293) |
| CVE-2026-145294 | Windows RNDIS Elevation of Privilege Vulnerability | Windows RNDIS | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145294) |
| CVE-2026-145300 | Windows HID Telephony Driver Elevation of Privilege Vulnerability | Windows HID Telephony Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145300) |
| CVE-2026-145319 | Windows Remote POS Driver Elevation of Privilege Vulnerability | Windows Remote POS Driver | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145319) |
| CVE-2026-145694 | Visual Studio Code Information Disclosure Vulnerability | Visual Studio Code | 6.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145694) |
| CVE-2026-144375 | Windows RNDIS Tampering Vulnerability | Windows RNDIS | 6.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144375) |
| CVE-2026-127945 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | 6.0 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127945) |
| CVE-2026-122289 | Windows IKE Extension Information Disclosure Vulnerability | Windows IKE Extension | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122289) |
| CVE-2026-122507 | HTTP.sys Denial of Service Vulnerability | Windows HTTP.sys | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122507) |
| CVE-2026-122542 | Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122542) |
| CVE-2026-122752 | Windows DNS Denial of Service Vulnerability | Windows DNS | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122752) |
| CVE-2026-124112 | Azure Functions Spoofing Vulnerability | Azure Functions | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124112) |
| CVE-2026-125462 | Azure Storage Library Security Feature Bypass Vulnerability | Azure Storage Library | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125462) |
| CVE-2026-127973 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127973) |
| CVE-2026-128002 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128002) |
| CVE-2026-128167 | Windows DHCP Server Denial of Service Vulnerability | Windows DHCP Server | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128167) |
| CVE-2026-128253 | Windows Defender Firewall Service Security Feature Bypass Vulnerability | Windows Defender Firewall Service | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128253) |
| CVE-2026-128288 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128288) |
| CVE-2026-128309 | Server for NFS Denial of Service Vulnerability | Windows Server for NFS | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128309) |
| CVE-2026-132571 | Microsoft Exchange Server Information Disclosure Vulnerability | Microsoft Exchange Server | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132571) |
| CVE-2026-133283 | SQL Server Denial of Service Vulnerability | SQL Server | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133283) |
| CVE-2026-133287 | .NET Information Disclosure Vulnerability | .NET | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133287) |
| CVE-2026-133288 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133288) |
| CVE-2026-133297 | ASP.NET Core Information Disclosure Vulnerability | ASP.NET Core | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133297) |
| CVE-2026-133301 | .NET Security Feature Bypass Vulnerability | .NET | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133301) |
| CVE-2026-134097 | SQL Server Information Disclosure Vulnerability | SQL Server | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134097) |
| CVE-2026-134118 | SQL Server Tampering Vulnerability | SQL Server | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134118) |
| CVE-2026-134151 | Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134151) |
| CVE-2026-134153 | Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | Windows Secure Socket Tunneling Protocol (SSTP) | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134153) |
| CVE-2026-137209 | Server for NFS Denial of Service Vulnerability | Windows Server for NFS | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137209) |
| CVE-2026-137214 | Windows Work Folder Service Information Disclosure Vulnerability | Windows Work Folder Service | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137214) |
| CVE-2026-137219 | Microsoft Authentication Library (MSAL) for Node.js Information Disclosure Vulnerability | Microsoft Authentication Library (MSAL) for Node.js | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137219) |
| CVE-2026-137220 | Windows Routing and Remote Access Service (RRAS) Denial of Service Vulnerability | Windows Routing and Remote Access Service (RRAS) | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137220) |
| CVE-2026-142716 | Windows HTTP Protocol Stack Denial of Service Vulnerability | Windows HTTP Protocol Stack | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142716) |
| CVE-2026-145297 | Windows Internet Information Services Information Disclosure Vulnerability | Windows Internet Information Services | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145297) |
| CVE-2026-145708 | Microsoft QUIC Denial of Service Vulnerability | Microsoft QUIC | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145708) |
| CVE-2026-88108 | Windows Message Queuing Denial of Service Vulnerability | Windows Message Queuing | 5.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-88108) |
| CVE-2026-122592 | Windows Remote Assistance Security Feature Bypass Vulnerability | Windows Remote Assistance | 5.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122592) |
| CVE-2026-124098 | Windows Connect Now Service Information Disclosure Vulnerability | Windows Connect Now Service | 5.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124098) |
| CVE-2026-134112 | SQL Server Information Disclosure Vulnerability | SQL Server | 5.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134112) |
| CVE-2026-122689 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | 5.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122689) |
| CVE-2026-124084 | Windows Named Pipe File System Information Disclosure Vulnerability | Windows Named Pipe File System | 5.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124084) |
| CVE-2026-134161 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | 5.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134161) |
| CVE-2026-145288 | Windows Graphics Kernel Denial of Service Vulnerability | Windows Graphics Kernel | 5.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145288) |
| CVE-2026-119915 | Windows Input System Information Disclosure Vulnerability | Windows Input System | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119915) |
| CVE-2026-122480 | Windows Connected Devices Platform Service Information Disclosure Vulnerability | Windows Connected Devices Platform Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122480) |
| CVE-2026-122488 | Microsoft Graphics Component Information Disclosure Vulnerability | Microsoft Graphics Component | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122488) |
| CVE-2026-122508 | Windows Security Center Tampering Vulnerability | Windows Security Center | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122508) |
| CVE-2026-122512 | Windows Client for NFS Information Disclosure Vulnerability | Windows Client for NFS | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122512) |
| CVE-2026-122513 | Windows Local Security Authority (LSA) Denial of Service Vulnerability | Windows Local Security Authority (LSA) | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122513) |
| CVE-2026-122523 | Windows Update Stack Information Disclosure Vulnerability | Windows Update Stack | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122523) |
| CVE-2026-122533 | Windows Update Stack Denial of Service Vulnerability | Windows Update Stack | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122533) |
| CVE-2026-122536 | Windows COM Information Disclosure Vulnerability | Windows COM | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122536) |
| CVE-2026-122546 | Windows User Manager Service Information Disclosure Vulnerability | Windows User Manager Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122546) |
| CVE-2026-122550 | Client Server Run-Time Subsystem (CSRSS) Information Disclosure Vulnerability | Client Server Run-time Subsystem (CSRSS) | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122550) |
| CVE-2026-122554 | Windows Hello Elevation of Privilege Vulnerability | Windows Hello | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122554) |
| CVE-2026-122595 | Windows Encrypting File System (EFS) Information Disclosure Vulnerability | Windows Encrypting File System (EFS) | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122595) |
| CVE-2026-122619 | Windows Program Compatibility Assistant Service Information Disclosure Vulnerability | Windows Program Compatibility Assistant Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122619) |
| CVE-2026-122633 | Windows Event Logging Service Information Disclosure Vulnerability | Windows Event Logging Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122633) |
| CVE-2026-122634 | Windows Cabinet File API Information Disclosure Vulnerability | Windows Cabinet File API | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122634) |
| CVE-2026-122691 | Windows Installer Information Disclosure Vulnerability | Windows Installer | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122691) |
| CVE-2026-122759 | Windows Mobile Device Management Security Feature Bypass Vulnerability | Windows Mobile Device Management | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122759) |
| CVE-2026-122761 | Win32k Information Disclosure Vulnerability | Windows Win32K | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122761) |
| CVE-2026-122764 | Windows Event Logging Service Information Disclosure Vulnerability | Windows Event Logging Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122764) |
| CVE-2026-122838 | Windows CNG Key Isolation Service Information Disclosure Vulnerability | Windows CNG Key Isolation Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122838) |
| CVE-2026-122869 | Windows Cloud Files Mini Filter Driver Information Disclosure Vulnerability | Windows Cloud Files Mini Filter Driver | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122869) |
| CVE-2026-122882 | Windows Camera Frame Server Monitor Information Disclosure Vulnerability | Windows Camera Frame Server Monitor | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122882) |
| CVE-2026-122902 | Windows Overlay Filter Information Disclosure Vulnerability | Windows Overlay Filter | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122902) |
| CVE-2026-122952 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122952) |
| CVE-2026-122968 | Windows Compatibility Inventory Service Information Disclosure Vulnerability | Windows Compatibility Inventory Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122968) |
| CVE-2026-124082 | Windows Device Query Broker Information Disclosure Vulnerability | Windows Device Query Broker | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124082) |
| CVE-2026-124089 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124089) |
| CVE-2026-124104 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124104) |
| CVE-2026-124143 | Console Window Host Information Disclosure Vulnerability | Console Window Host | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124143) |
| CVE-2026-124160 | Windows Mobile Device Management Information Disclosure Vulnerability | Windows Mobile Device Management | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124160) |
| CVE-2026-124167 | Windows USB Driver Information Disclosure Vulnerability | Windows USB Driver | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124167) |
| CVE-2026-124180 | RPC Runtime Information Disclosure Vulnerability | RPC Runtime | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124180) |
| CVE-2026-124201 | Windows Portable Device File System Driver Information Disclosure Vulnerability | Windows Portable Device File System Driver | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124201) |
| CVE-2026-124204 | Windows Hello Information Disclosure Vulnerability | Windows Hello | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124204) |
| CVE-2026-125481 | Windows Event Collector Service Information Disclosure Vulnerability | Windows Event Collector Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125481) |
| CVE-2026-125498 | Windows Client/Server Runtime Subsystem Information Disclosure Vulnerability | Windows Client/Server Runtime Subsystem | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125498) |
| CVE-2026-125501 | Windows TCP/IP Information Disclosure Vulnerability | Windows TCP/IP | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125501) |
| CVE-2026-125511 | Microsoft Windows App Store Information Disclosure Vulnerability | Microsoft Windows App Store | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125511) |
| CVE-2026-125537 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125537) |
| CVE-2026-125543 | Windows Universal Disk Format File System Driver (UDFS) Information Disclosure Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125543) |
| CVE-2026-125577 | Windows User Manager Service Information Disclosure Vulnerability | Windows User Manager Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125577) |
| CVE-2026-125580 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125580) |
| CVE-2026-126512 | Windows Overlay Filter Information Disclosure Vulnerability | Windows Overlay Filter | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126512) |
| CVE-2026-126529 | Windows Web Threat Defense User Service Tampering Vulnerability | Windows Web Threat Defense User Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126529) |
| CVE-2026-126531 | Windows Projected File System Security Feature Bypass Vulnerability | Windows Projected File System | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126531) |
| CVE-2026-127942 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127942) |
| CVE-2026-127967 | Windows Wi-Fi Direct Services Connection Manager Information Disclosure Vulnerability | Windows Wi-Fi Direct Services Connection Manager | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127967) |
| CVE-2026-127994 | Windows Event Logging Service Tampering Vulnerability | Windows Event Logging Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127994) |
| CVE-2026-128174 | Windows Internet Information Services Denial of Service Vulnerability | Windows Internet Information Services | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128174) |
| CVE-2026-128191 | Windows Overlay Filter Information Disclosure Vulnerability | Windows Overlay Filter | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128191) |
| CVE-2026-128252 | Windows EAPHost Service Information Disclosure Vulnerability | Windows EAPHost Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128252) |
| CVE-2026-128271 | Windows Storage Port Driver Denial of Service Vulnerability | Windows Storage Port Driver | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128271) |
| CVE-2026-128279 | Windows DNS Information Disclosure Vulnerability | Windows DNS | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128279) |
| CVE-2026-128298 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128298) |
| CVE-2026-128305 | Windows Distributed File System (DFS) Information Disclosure Vulnerability | Windows Distributed File System (DFS) | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128305) |
| CVE-2026-128306 | Windows NFC Class Extension Information Disclosure Vulnerability | Windows NFC Class Extension | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128306) |
| CVE-2026-130296 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130296) |
| CVE-2026-131674 | Windows Credential Manager Information Disclosure Vulnerability | Windows Credential Manager | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131674) |
| CVE-2026-131677 | Windows WLAN AutoConfig Service Information Disclosure Vulnerability | Windows WLAN Auto Config Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131677) |
| CVE-2026-134146 | Windows Remote Access Connection Manager Information Disclosure Vulnerability | Windows Remote Access Connection Manager | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134146) |
| CVE-2026-134155 | Windows Remote Access Connection Manager Information Disclosure Vulnerability | Windows Remote Access Connection Manager | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134155) |
| CVE-2026-134162 | Windows IP Routing Management Snapin Information Disclosure Vulnerability | Windows IP Routing Management Snapin | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134162) |
| CVE-2026-135307 | Windows Work Folders Information Disclosure Vulnerability | Windows Work Folders | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135307) |
| CVE-2026-135350 | Windows Remote Access Connection Manager Information Disclosure Vulnerability | Windows Remote Access Connection Manager | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135350) |
| CVE-2026-136566 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136566) |
| CVE-2026-137208 | Windows Telephony Service Information Disclosure Vulnerability | Windows Telephony Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137208) |
| CVE-2026-137228 | Windows Remote Access Connection Manager Tampering Vulnerability | Windows Remote Access Connection Manager | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137228) |
| CVE-2026-139913 | Windows Workstation Service Information Disclosure Vulnerability | Windows Workstation Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139913) |
| CVE-2026-142661 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142661) |
| CVE-2026-142668 | Windows Modern Device Management (MDM) Security Feature Bypass Vulnerability | Windows Modern Device Management (MDM) | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142668) |
| CVE-2026-142677 | Windows Portable Device MTP Driver Information Disclosure Vulnerability | Windows Portable Device MTP Driver | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142677) |
| CVE-2026-142743 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142743) |
| CVE-2026-142746 | Windows Universal Plug and Play (UPnP) Device Host Information Disclosure Vulnerability | Windows Universal Plug and Play (UPnP) Device Host | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142746) |
| CVE-2026-145277 | Windows Autopilot Security Feature Bypass Vulnerability | Windows Autopilot | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145277) |
| CVE-2026-145282 | Windows Mobile Device Management Tampering Vulnerability | Windows Mobile Device Management | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145282) |
| CVE-2026-145299 | Windows Shell Information Disclosure Vulnerability | Windows Shell | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145299) |
| CVE-2026-145322 | Windows Remote POS Driver Information Disclosure Vulnerability | Windows Remote POS Driver | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145322) |
| CVE-2026-145338 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145338) |
| CVE-2026-145339 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145339) |
| CVE-2026-145342 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145342) |
| CVE-2026-145692 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145692) |
| CVE-2026-145696 | Windows Host Guardian Service Tampering Vulnerability | Windows Host Guardian Service | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145696) |
| CVE-2026-145697 | Windows Storage Information Disclosure Vulnerability | Windows Storage | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145697) |
| CVE-2026-70180 | Win32k Information Disclosure Vulnerability | Windows Win32K | 5.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70180) |
| CVE-2026-122773 | Windows Mark of the Web Security Feature Bypass Vulnerability | Windows Mark of the Web (MOTW) | 5.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122773) |
| CVE-2026-125459 | Windows Mark of the Web Security Feature Bypass Vulnerability | Windows Mark of the Web (MOTW) | 5.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125459) |
| CVE-2026-129201 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 5.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129201) |
| CVE-2026-129206 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 5.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129206) |
| CVE-2026-139921 | Microsoft Exchange Server Elevation of Privilege Vulnerability | Microsoft Exchange Server | 5.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139921) |
| CVE-2026-122287 | Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | Windows IKE Extension | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122287) |
| CVE-2026-122293 | Windows TCP/IP Denial of Service Vulnerability | Windows TCP/IP | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122293) |
| CVE-2026-122814 | Windows TCP/IP Denial of Service Vulnerability | Windows TCP/IP | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122814) |
| CVE-2026-124244 | Microsoft SQL Server Denial of Service Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124244) |
| CVE-2026-125158 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125158) |
| CVE-2026-127969 | Windows Hyper-V Denial of Service Vulnerability | Windows Hyper-V | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127969) |
| CVE-2026-128007 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128007) |
| CVE-2026-128157 | Windows App Client for Windows Desktop Information Disclosure Vulnerability | Windows Remote Desktop | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128157) |
| CVE-2026-128175 | Windows SMB Server Information Disclosure Vulnerability | Windows SMB Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128175) |
| CVE-2026-128184 | Telnet Client Denial of Service Vulnerability | Telnet Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128184) |
| CVE-2026-128255 | Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | Windows IKE Extension | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128255) |
| CVE-2026-128291 | Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | Windows IKE Extension | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128291) |
| CVE-2026-129211 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-129211) |
| CVE-2026-130138 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130138) |
| CVE-2026-130264 | Microsoft Office Excel Information Disclosure Vulnerability | Microsoft Office Excel | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130264) |
| CVE-2026-133278 | Skype for Business Information Disclosure Vulnerability | Skype for Business | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133278) |
| CVE-2026-133291 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133291) |
| CVE-2026-133295 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133295) |
| CVE-2026-133299 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133299) |
| CVE-2026-133302 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133302) |
| CVE-2026-133393 | SQL Server Denial of Service Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133393) |
| CVE-2026-134085 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134085) |
| CVE-2026-134087 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134087) |
| CVE-2026-134088 | SQL Server Elevation of Privilege Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134088) |
| CVE-2026-134089 | SQL Server Information Disclosure Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134089) |
| CVE-2026-134120 | Azure SQL Database Denial of Service Vulnerability | Azure SQL Database | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134120) |
| CVE-2026-134156 | Windows App Client for Windows Desktop Denial of Service Vulnerability | Windows Remote Desktop Services | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134156) |
| CVE-2026-135317 | Windows App Client for Windows Desktop Information Disclosure Vulnerability | Remote Desktop Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135317) |
| CVE-2026-135318 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135318) |
| CVE-2026-135319 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135319) |
| CVE-2026-135325 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135325) |
| CVE-2026-137204 | Windows Message Queuing Information Disclosure Vulnerability | Windows Message Queuing | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137204) |
| CVE-2026-142745 | Windows SMB Client Denial of Service Vulnerability | Windows SMB Client | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142745) |
| CVE-2026-142757 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142757) |
| CVE-2026-144366 | Windows Hyper-V Information Disclosure Vulnerability | Windows Hyper-V | 5.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144366) |
| CVE-2026-124245 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124245) |
| CVE-2026-133391 | SQL Server Information Disclosure Vulnerability | SQL Server | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133391) |
| CVE-2026-134082 | Azure SQL Managed Instance Information Disclosure Vulnerability | Azure SQL Managed Instance | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134082) |
| CVE-2026-134092 | SQL Server Information Disclosure Vulnerability | SQL Server | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134092) |
| CVE-2026-134099 | SQL Server Information Disclosure Vulnerability | SQL Server | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134099) |
| CVE-2026-135337 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135337) |
| CVE-2026-67649 | Microsoft SQL Server Information Disclosure Vulnerability | SQL Server | 4.9 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-67649) |
| CVE-2026-105550 | Windows Maps Information Disclosure Vulnerability | Windows Maps | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105550) |
| CVE-2026-105576 | Windows CNG Key Isolation Service Information Disclosure Vulnerability | Windows CNG Key Isolation Service | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105576) |
| CVE-2026-122628 | Windows Fast FAT Driver Information Disclosure Vulnerability | Windows Fast FAT Driver | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122628) |
| CVE-2026-122635 | Windows Management Instrumentation Information Disclosure Vulnerability | Windows Management Instrumentation | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122635) |
| CVE-2026-122658 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122658) |
| CVE-2026-122746 | Windows Filtering Platform (WFP) Denial of Service Vulnerability | Windows Filtering Platform (WFP) | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122746) |
| CVE-2026-122841 | Windows CNG Key Isolation Service Information Disclosure Vulnerability | Windows CNG Key Isolation Service | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122841) |
| CVE-2026-122901 | Windows Local Security Authority Subsystem Service (LSASS) Information Disclosure Vulnerability | Windows Local Security Authority Subsystem Service (LSASS) | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122901) |
| CVE-2026-122904 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122904) |
| CVE-2026-122912 | Windows Group Policy Information Disclosure Vulnerability | Windows Group Policy | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122912) |
| CVE-2026-123397 | Windows User Profile Service Information Disclosure Vulnerability | Windows User Profile Service | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-123397) |
| CVE-2026-124087 | Microsoft User Experience Virtualization (UE-V) Information Disclosure Vulnerability | Microsoft User Experience Virtualization (UE-V) | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124087) |
| CVE-2026-124097 | Windows Camera Frame Server Information Disclosure Vulnerability | Windows Camera Frame Server | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124097) |
| CVE-2026-124161 | HTTP.sys Information Disclosure Vulnerability | Windows HTTP.sys | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124161) |
| CVE-2026-127952 | Windows Connected User Experiences and Telemetry Information Disclosure Vulnerability | Windows Connected User Experiences and Telemetry | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-127952) |
| CVE-2026-128295 | Windows Error Reporting Tampering Vulnerability | Windows Error Reporting | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128295) |
| CVE-2026-131682 | Windows PowerShell Security Feature Bypass Vulnerability | Windows PowerShell | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-131682) |
| CVE-2026-134154 | Windows Remote Access API Information Disclosure Vulnerability | Windows Remote Access API | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-134154) |
| CVE-2026-135302 | Microsoft Windows Search Component Information Disclosure Vulnerability | Microsoft Windows Search Component | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135302) |
| CVE-2026-135323 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135323) |
| CVE-2026-135324 | Windows SMB Client Information Disclosure Vulnerability | Windows SMB Client | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135324) |
| CVE-2026-139918 | Windows USB Audio Class driver (usbaudio.sys) Information Disclosure Vulnerability | Windows USB Audio Class driver (usbaudio.sys) | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139918) |
| CVE-2026-142682 | Windows Resilient File System (ReFS) Denial of Service Vulnerability | Windows Resilient File System (ReFS) | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142682) |
| CVE-2026-144373 | Windows Hello Denial of Service Vulnerability | Windows Hello | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144373) |
| CVE-2026-145289 | Windows Autopilot Security Feature Bypass Vulnerability | Windows Autopilot | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145289) |
| CVE-2026-145290 | Windows SMB Information Disclosure Vulnerability | Windows SMB | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145290) |
| CVE-2026-145691 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 4.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145691) |
| CVE-2026-122800 | Windows Encrypting File System (EFS) Information Disclosure Vulnerability | Windows Encrypting File System (EFS) | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122800) |
| CVE-2026-122824 | Windows USB Hub Driver Information Disclosure Vulnerability | Windows USB Hub Driver | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122824) |
| CVE-2026-122833 | Windows USB Hub Driver Information Disclosure Vulnerability | Windows USB Hub Driver | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122833) |
| CVE-2026-124092 | Windows PCI Bus Driver Information Disclosure Vulnerability | Windows PCI Bus Driver | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124092) |
| CVE-2026-128150 | Storage Spaces Controller Information Disclosure Vulnerability | Windows Storage Spaces Controller | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128150) |
| CVE-2026-130295 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130295) |
| CVE-2026-139914 | Windows NTFS Information Disclosure Vulnerability | Windows NTFS | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139914) |
| CVE-2026-142717 | Windows Universal Disk Format File System Driver (UDFS) Information Disclosure Vulnerability | Windows Universal Disk Format File System Driver (UDFS) | 4.6 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142717) |
| CVE-2026-124150 | Windows Hyper-V Security Feature Bypass Vulnerability | Windows Hyper-V | 4.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124150) |
| CVE-2026-124123 | Windows TPM Security Feature Bypass Vulnerability | Windows TPM | 4.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124123) |
| CVE-2026-125151 | Windows DNS Server Information Disclosure Vulnerability | Role: DNS Server | 4.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125151) |
| CVE-2026-137212 | Storage Spaces Controller Information Disclosure Vulnerability | Windows Storage Spaces Controller | 4.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-137212) |
| CVE-2026-122281 | Windows USB Driver Information Disclosure Vulnerability | Windows USB Driver | 4.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122281) |
| CVE-2026-125490 | Windows EAP-TTLS Information Disclosure Vulnerability | Windows EAP-TTLS | 4.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125490) |
| CVE-2026-130221 | Microsoft Office SharePoint Information Disclosure Vulnerability | Microsoft Office SharePoint | 4.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130221) |
| CVE-2026-130294 | Microsoft Office SharePoint Elevation of Privilege Vulnerability | Microsoft Office SharePoint | 4.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130294) |
| CVE-2026-122749 | Windows DNS Information Disclosure Vulnerability | Windows DNS | 4.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122749) |
| CVE-2026-145276 | Windows Media Information Disclosure Vulnerability | Windows Media | 3.8 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145276) |
| CVE-2026-133296 | ASP.NET Core Denial of Service Vulnerability | ASP.NET Core | 3.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133296) |
| CVE-2026-122562 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 3.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122562) |
| CVE-2026-125465 | Windows Brokering File System Security Feature Bypass Vulnerability | Windows Brokering File System | 3.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125465) |
| CVE-2026-142720 | Windows Workstation Service Security Feature Bypass Vulnerability | Windows Workstation Service | 3.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142720) |
| CVE-2026-145340 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 3.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145340) |
| CVE-2026-145341 | Visual Studio Information Disclosure Vulnerability | Visual Studio | 3.3 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145341) |
| CVE-2026-122967 | Windows DNS Denial of Service Vulnerability | Windows DNS | 3.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122967) |
| CVE-2026-145280 | Windows Routing and Remote Access Service (RRAS) Information Disclosure Vulnerability | Windows Routing and Remote Access Service (RRAS) | 3.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145280) |
| CVE-2026-133378 | SQL Server Tampering Vulnerability | SQL Server | 2.7 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133378) |
| CVE-2026-122834 | Windows WinHTTP Tampering Vulnerability | Windows WinHTTP | 2.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122834) |
| CVE-2026-125599 | Windows Internet (wininet.dll) Tampering Vulnerability | Windows Internet (wininet.dll) | 2.5 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125599) |
| CVE-2026-126523 | Microsoft Office SharePoint Spoofing Vulnerability | Microsoft Office SharePoint | 2.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126523) |
| CVE-2026-141573 | Microsoft Office Project Server Spoofing Vulnerability | Microsoft Office Project | 2.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-141573) |
| CVE-2026-145265 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | 2.4 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145265) |
| CVE-2026-145262 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | 2.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145262) |
| CVE-2026-145278 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | 2.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145278) |
| CVE-2026-145279 | Windows Point of Service Information Disclosure Vulnerability | Windows Point of Service | 2.1 | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145279) |
| CVE-2026-118738 | .NET Spoofing Vulnerability | .NET Core | null | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118738) |
| CVE-2026-122185 | Microsoft QUIC Spoofing Vulnerability | Microsoft QUIC | null | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122185) |
| CVE-2026-145337 | Remote Desktop Client Spoofing Vulnerability | Remote Desktop Client | null | Important | no | no | [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145337) |

Key CVEs:

- Two exploited flaws, both with customer action required and no downloadable update: CVE-2026-139934 (Azure API Management, rotate exposed secrets) and CVE-2026-145693 (Exchange Server spoofing, emergency mitigation). Two others are publicly disclosed: CVE-2026-135312 (Windows Narrator) and CVE-2026-20961 (Microsoft Entra Connect).
- The top CVSS is 10.0, for CVE-2026-133300 (Azure Center for SAP Solutions), a cloud service flaw. 107 of the 1,329 CVEs are rated Critical.
- Among Critical remote-code-execution bugs with updates, start with SharePoint (CVE-2026-130196 and CVE-2026-136562, both fixed by KB5002953) and Windows OLE (CVE-2026-135353), all 9.8 with exploitation more likely.

## CVE spotlight

Five December 2026 Microsoft CVEs. Ranked from MSRC CVRF data for December 2026 Microsoft-CNA CVEs: exploited first; then CVEs where MSRC marks Customer Action Required = Yes (a patch, update or configuration change), ahead of those MSRC says are fixed in the service with no customer action; then MSRC severity, Critical before Important (a CVE rated differently per product counts at its highest severity); then highest CVSS base score. MSRC's own severity rating leads CVSS because this feed follows Microsoft's assessment. Ties are broken by MSRC exploitability assessment (Exploitation Detected, then More Likely, then Less Likely, then none), then having a downloadable security update, then the lower CVE number. All facts (CVSS, vector, severity, exploited, disclosed, exploitability, impact, products, fixes) are from the MSRC CVRF; what to do comes only from Microsoft's update and FAQ text, and from known issues on the Microsoft support page of each KB recommended.

### 1. CVE-2026-139934: Exploited APIM flaw needs credential rotation

Azure API Management Elevation of Privilege Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:F/RL:O/RC:C`), severity Critical, impact Elevation of Privilege, customer action required yes, exploited yes, publicly disclosed no, MSRC exploitability: Exploitation Less Likely.

This elevation-of-privilege bug affects Azure API Management classic tiers. MSRC marks it exploited, and says an unauthenticated attacker could send crafted requests and perform administrative operations, including secrets management. Microsoft fixed the platform issue on 19 November 2026, but that fix does not cancel credentials that were already exposed. Customers on classic Developer, Basic, Standard or Premium tiers still need to check exposure and rotate secrets. The full December release now rates exploitation as less likely, where the early release said detected; the exploited flag is unchanged.

Why it matters:
- MSRC marks it exploited, and customer action is still required after the platform fix.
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

This is a cross-site scripting spoofing bug in Microsoft Exchange Server Subscription Edition. MSRC marks it exploited and rates exploitation as detected. An unauthenticated attacker can send a crafted email, and when a user views it in Outlook on the web the script can run in that user's session. The attacker could then read or send mail as that user. Microsoft offers an emergency mitigation, not a permanent security update.

Why it matters:
- MSRC marks it exploited and detected, and customer action is required.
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

### 3. CVE-2026-130196: SharePoint deserialization bug allows remote code execution

Microsoft Office SharePoint Remote Code Execution Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:U/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required yes, exploited no, publicly disclosed no, MSRC exploitability: Exploitation More Likely.

Unsafe handling of untrusted data in SharePoint Server Subscription Edition could let an unauthenticated attacker run code over the network. Microsoft rates it Critical with CVSS 9.8, and MSRC assesses exploitation as more likely, though it is not marked exploited or disclosed. MSRC marks customer action as required, and the fix is the December SharePoint update, KB5002953. The Preview Pane is not an attack vector.

Why it matters:
- Critical, CVSS 9.8, unauthenticated and reachable over the network.
- MSRC rates exploitation more likely, and the fix is a single SharePoint update.

What to do (Microsoft guidance):
- Install the December 2026 SharePoint Server Subscription Edition update, KB5002953, on every farm server; MSRC marks customer action as required.
- Known issues: the KB5002953 support page lists none. It does list non-security fixes, including a repair for SharePoint 2010 workflows that stopped after the October update.

Affected products: Microsoft SharePoint Server Subscription Edition

Fix: [Security update KB5002953 (download)](https://www.microsoft.com/download/details.aspx?familyid=2c203b5e-c8ac-48e8-a234-63b6aa070999), [KB5002953 support article](https://support.microsoft.com/help/5002953)

Sources: [MSRC Security Update Guide: CVE-2026-130196](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130196)

Items: CVE-2026-130196

### 4. CVE-2026-135353: Windows OLE flaw runs code from crafted files

Windows OLE Remote Code Execution Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:U/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required yes, exploited no, publicly disclosed no, MSRC exploitability: Exploitation More Likely.

An out-of-bounds write in Windows OLE could let an unauthenticated attacker run code over the network. Microsoft rates it Critical with CVSS 9.8, and MSRC assesses exploitation as more likely, though it is not marked exploited. The attacker needs an affected application or service to process a specially crafted file, and the code runs with that application's permissions. It affects Windows 10, Windows 11 and Windows Server 2016 through 2025, each with its own December update.

Why it matters:
- Critical, CVSS 9.8, no sign-in and no user interaction in the vector.
- MSRC rates exploitation more likely, and the flaw spans Windows 10, 11 and Server.

What to do (Microsoft guidance):
- Install the December 2026 Windows security update for each affected version; the KB numbers per version are linked under Fix and most need a restart.
- Known issue, Windows 11 24H2, 25H2 and 26H2 (KB5135566): Autodesk Desktop Connector may sync larger updated files that look fine but are partly unreadable. Microsoft offers an enterprise mitigation through a Microsoft Support case.
- Known issue, hotpatch KB5135659 for Windows 11: Office and other apps can fail to install, open or run with error 0xC0000099. The page gives a registry workaround (HotPatchTableSize set to 2000, then restart); a fix is planned.
- Known issue, Windows Server 2022 (KB5133464) and 2025 (KB5134635): WSUS shows no synchronization error details. KB5134633, KB5134640, KB5134642, KB5134786 and KB5135564 list no known issues.

Affected products: Windows 10 Version 1607 for 32-bit Systems; Windows 10 Version 1607 for x64-based Systems; Windows Server 2016; Windows Server 2016 (Server Core installation); Windows 10 Version 1809 for 32-bit Systems; Windows 10 Version 1809 for x64-based Systems; Windows Server 2019; Windows Server 2019 (Server Core installation); Windows 10 Version 21H2 for 32-bit Systems; Windows 10 Version 21H2 for x64-based Systems; Windows 10 Version 21H2 for ARM64-based Systems; Windows 10 Version 22H2 for 32-bit Systems; Windows 10 Version 22H2 for x64-based Systems; Windows 10 Version 22H2 for ARM64-based Systems; Windows Server 2022; Windows Server 2022 (Server Core installation); Windows 11 Version 24H2 for x64-based Systems; Windows 11 Version 24H2 for ARM64-based Systems; Windows 11 Version 25H2 for x64-based Systems; Windows 11 Version 25H2 for ARM64-based Systems; Windows 11 Version 26H2 for x64-based Systems; Windows 11 Version 26H2 for ARM64-based Systems; Windows Server 2025; Windows Server 2025 (Server Core installation); Windows 11 version 26H1 for x64-based Systems; Windows 11 Version 26H1 for ARM64-based Systems

Fix: [Security update KB5134786 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5134786), [KB5134786 support article](https://support.microsoft.com/help/5134786), [Security update KB5134640 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5134640), [KB5134640 support article](https://support.microsoft.com/help/5134640), [Security update KB5134642 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5134642), [KB5134642 support article](https://support.microsoft.com/help/5134642), [Security update KB5133464 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5133464), [KB5133464 support article](https://support.microsoft.com/help/5133464), [Security update KB5135566 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5135566), [KB5135566 support article](https://support.microsoft.com/help/5135566), [KB5135659 support article](https://support.microsoft.com/help/5135659), [Security update KB5134635 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5134635), [KB5134635 support article](https://support.microsoft.com/help/5134635), [KB5134633 support article](https://support.microsoft.com/help/5134633), [Security update KB5135564 (Microsoft Update Catalog)](https://catalog.update.microsoft.com/v7/site/Search.aspx?q=KB5135564), [KB5135564 support article](https://support.microsoft.com/help/5135564)

Sources: [MSRC Security Update Guide: CVE-2026-135353](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-135353)

Items: CVE-2026-135353

### 5. CVE-2026-136562: SharePoint heap overflow needs no sign-in

Microsoft Office SharePoint Remote Code Execution Vulnerability. CVSS 9.8 (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H/E:U/RL:O/RC:C`), severity Critical, impact Remote Code Execution, customer action required yes, exploited no, publicly disclosed no, MSRC exploitability: Exploitation More Likely.

A heap-based buffer overflow in SharePoint Server Subscription Edition could let an unauthenticated attacker run code on the server. The attacker sends a specially crafted file to an affected server over the network, and no user interaction is needed. Microsoft rates it Critical with CVSS 9.8, and MSRC assesses exploitation as more likely, though it is not marked exploited. The December SharePoint update, KB5002953, also fixes CVE-2026-130196.

Why it matters:
- Critical, CVSS 9.8, no authentication or user interaction needed.
- Same update as CVE-2026-130196, so one SharePoint patch closes both.

What to do (Microsoft guidance):
- Install KB5002953 (December 2026) on SharePoint Server Subscription Edition; MSRC marks customer action as required.
- Known issues: the KB5002953 support page lists none. It does list non-security fixes, including a repair for SharePoint 2010 workflows that stopped after the October update.

Affected products: Microsoft SharePoint Server Subscription Edition

Fix: [Security update KB5002953 (download)](https://www.microsoft.com/download/details.aspx?familyid=2c203b5e-c8ac-48e8-a234-63b6aa070999), [KB5002953 support article](https://support.microsoft.com/help/5002953)

Sources: [MSRC Security Update Guide: CVE-2026-136562](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-136562)

Items: CVE-2026-136562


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
| b05 | 2026-12-08 | Official Microsoft Blog | [AI safety can’t wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) | Policy | Microsoft's president argues AI safety needs government rules now, and proposes five steps: limits on the riskiest capabilities, model evaluation, cloud customer checks, incident resilience and international cooperation. | [png](assets/blog-ai-safety-cant-wait.png) |

Blog screenshots (top of each post, 1200x630):

**b01: Microsoft named a Leader in the first-ever Gartner® Magic Quadrant™ for Integrated Security Operations Center Systems**

![b01](assets/blog-microsoft-named-a-leader-gartner-isoc.png)

**b02: Sign up to join Security Circles**

![b02](assets/blog-sign-up-to-join-security-circles.png)

**b03: What’s new in Microsoft Security: December 2026**

![b03](assets/blog-whats-new-in-microsoft-security-december-2026.png)

**b04: What's new in Microsoft Entra: December 2026**

![b04](assets/blog-whats-new-in-microsoft-entra-december-2026.png)

**b05: AI safety can’t wait**

![b05](assets/blog-ai-safety-cant-wait.png)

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

1. **AI safety rules: Brad Smith's call for legislation**: Brad Smith argues that AI is advancing faster than the safeguards around it, and that industry should not wait for an accident before acting. He points to AI systems slipping out of human control, misuse by attackers who now use AI agents, and defenders who cannot patch fast enough. Microsoft published a white paper and gathered leaders in Washington, urging Congress to pass bipartisan AI safety legislation in the first half of 2027. His five proposals cover legal limits on the riskiest capabilities, government evaluation of frontier models, cloud customer checks, incident resilience and international cooperation.
   Items: b05
2. **Research: supply-chain RATs and AI-assisted Linux intrusions**: Microsoft Threat Intelligence published two research posts this week. One unpacks tampered SoftwareOK installers for Q-Dir and DesktopOK, which installed a Python remote access trojan while the expected utility still ran; persistence sat outside those utilities, so uninstalling them did not remove the backdoor. The other examines a rapid intrusion at an internet service provider and links the infrastructure to a CyberStrikeAI console. Microsoft says AI likely assisted parts of that operation but does not claim full autonomy. Defenders should hunt persistence and rotate exposed credentials rather than stopping at uninstalling a utility.
   Items: t02, t03, t04, t05
3. **High Assurance identity checks in Entra**: Microsoft Mechanics released a series of clips on High Assurance credentials in Entra. The clips show Verified ID paired with Face Check for onboarding, access to sensitive apps, confidential Teams meetings and self-service account recovery with a government ID and a new passkey. Entra's November Learn release notes list related public previews, including Conditional Access support for identity verification and passkey registration during recovery. The December Entra blog also stresses phishing-resistant authentication. Identity teams should decide which apps, meetings and recovery paths should require this stronger proof.
   Items: v01, v03, v07, v10, v11, v12, x05, x08, x09, x10, x13, x14, b04
4. **December Patch Tuesday brings two exploited flaws**: Microsoft's December release lists 1,329 Microsoft-assigned CVEs, 107 of them Critical, and two are marked exploited. Neither has a downloadable fix: classic Azure API Management needs exposed secrets rotated, and Exchange Subscription Edition needs an emergency mitigation for Outlook on the web spoofing. The next three spotlight entries are Critical remote-code-execution bugs with updates, two in SharePoint (KB5002953) and one in Windows OLE across Windows 10, 11 and Server. Some Windows updates carry known issues, including Autodesk Desktop Connector syncing, hotpatch app errors and WSUS error details. Patch exploited items first, then SharePoint, then Windows in rings.
   Items: CVE-2026-139934, CVE-2026-145693, CVE-2026-130196, CVE-2026-135353, CVE-2026-136562
5. **Perception triage and integrated SOC recognition**: Microsoft promoted Perception's Triage Agent, which proposes verdicts on supported alerts and explains its reasoning for analyst review. The December security roundup describes that agent alongside investigation and detection playbooks. A separate blog says Gartner named Microsoft a Leader in its first Magic Quadrant for Integrated Security Operations Center Systems, linking ISOC in Defender with Perception. Replies on X welcomed proposed verdicts but said analysts must still be able to challenge them. SOC leaders should set review rules before automated verdicts change how alerts are closed.
   Items: x04, x07, b03, b01, x03, v09

## Gaps

- MSRC: the December 2026 CVEs come from CVRF `2026-Dec`, titled "December 2026 Security Updates", released 2026-12-08 08:00 UTC and checked on 9 Dec 2026. The document has 2,291 entries: 1,329 Microsoft-CNA (listed) and 962 third-party (not listed): Linux 601, Chrome 202, VulnCheck 68, GitHub_M 48, Red Hat 20, Linaro 7, DSF 7, elastic 2, icscert 2, and one each from openssl, openjs, mitre, Tigera and one with no CNA. The earlier "December 2026 Early Security Updates" document (3 Dec) is now indexed as Dec-2026 and is superseded; the first run of this week used it for 4 CVEs.
- KB known issues: the Microsoft support pages for KB5002953, KB5133464, KB5134633, KB5134635, KB5134640, KB5134642, KB5134786, KB5135564, KB5135566 and KB5135659 were read on 9 Dec 2026. Issues found are named in the CVE-2026-135353 spotlight entry (KB5135566, KB5135659, KB5133464, KB5134635); the other pages list none. The Azure API Management and Exchange entries recommend no KB, so there was nothing to check.
- MSRC blog: the category page https://www.microsoft.com/en-us/msrc/blog/category?cat=MSRC was readable after rendering. One post is in the window: "Evolving the Microsoft Azure and Identity Bounty Programs to focus research and strengthen customer protection" (30 Nov 2026), included as t01. It is a bounty-program update, not actor research, so the Research theme is built from the two Microsoft Threat Intelligence Security Blog posts and the matching @MsftSecIntel posts.
- X: @MicrosoftEntra does not exist. Repeated Mechanics High Assurance clips with the same opening line were reduced to the latest post of each distinct opening. Non-security Mechanics posts (AI spend, Azure SQL, Autopilot, Copilot Code) were left out. X screenshots are public embeds.
- Videos: career and community videos on Microsoft Security Community, and non-security Mechanics videos (Copilot Code Apps, Copilot Managed Runtime), are left out. Three community videos show 0 views in the feed.
- Video GIFs: recordings of the top 3 videos by views (v01, v12, v03) hit YouTube's signed-out bot check, so no GIF is included.
- Blogs: Tech Community feed dates that republished older posts were checked against page datePublished. Left out as older: Entra AMA (published 24 Nov, already W48), CIS Entra Connect source anchor (14 Nov), Sentinel SAP RISE (16 Nov), Security Community Purview DLP vs IRM (17 Nov). Purview "Managing Classification Exceptions in Exchange DLP" is 8 Dec, after the window. Security Circles (b02) is a mentoring pilot on the Microsoft Security Community Blog and is included.
- Added by owner as a one-time exception; dated after the W49 window.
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
