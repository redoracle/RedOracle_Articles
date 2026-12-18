---
title: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
date: "2026-12-18"
lastUpdated: "2026-12-18"
dateModified: "2026-12-18"
description: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
tags: ["system", "alert", "justice", "department", "emergency", "hackers", "breach", "powered", "cyberattack", "flaw"]
schema-type: "NewsArticle"
---

![NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://storage.googleapis.com/red_articles/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.avif)

# Hackers Breach US Justice Department Emergency Alert System in AI-Powered Cyberattack

## At a glance

Hackers breached the United States Department of Justice emergency communications system using an attack framework driven by artificial intelligence. This incident marks a significant escalation in threats targeting federal infrastructure, as adversaries leveraged automated tools to exploit a critical vulnerability in Microsoft web software [[1](#ref-1)]. The breach potentially exposed sensitive data belonging to government employees and federal law enforcement personnel, including phone numbers and text message communications [[1](#ref-1)]. Researchers at the Israeli cybersecurity firm Gambit Security discovered the intrusion after attackers inadvertently left their operation logs exposed on a server running an AI-powered penetration testing tool known as ARTEX [[1](#ref-1)]. Following this discovery, the Justice Department confirmed the incident involved a legacy system already in the process of being decommissioned and stated that the affected infrastructure has been taken offline [[3](#ref-3)]. While the department reports no significant service disruptions at this time, the event underscores a growing wave of cyberattacks utilizing AI to automate the exploitation of vulnerabilities across US government agencies [[1](#ref-1)].

## What happened

The sequence of events began with a coordinated campaign targeting various government entities, during which threat actors focused on the Department of Justice crisis-communications platform. This specific system, operated by the DOJ Office of the Chief Information Officer, serves a critical function by distributing emergency alerts to department personnel during crises [[1](#ref-1)]. The compromise occurred over the course of the week leading up to December 16, 2026, when the breach came to light through external research rather than internal detection mechanisms [[3](#ref-3)]. According to reports, the attackers utilized an agentic offensive framework called Artex to orchestrate the intrusion, harnessing multiple AI models to automate the exploitation process [[4](#ref-4)].

The turning point in this incident was an operational security failure by the attackers themselves. Eyal Sela, the cybersecurity research lead at Gambit Security, identified the breach after discovering that the hackers had left their attack logs accessible on a server running the Artex framework [[5](#ref-5)]. These logs provided a clear window into the operation, revealing that the intruders had accessed databases containing government employee phone numbers and text communications [[1](#ref-1)]. A source familiar with the incident confirmed to Forbes that there was evidence indicating the theft of data belonging specifically to federal law enforcement personnel [[1](#ref-1)].

Upon receiving notification from Gambit Security late last week, the Justice Department took immediate action to isolate the threat. The affected server, which was hosted on an Amazon Web Services GovCloud instance managed by the DOJ, was taken offline to prevent further access [[4](#ref-4)]. Verification by Forbes indicated that the server was unreachable as of December 13, confirming the effectiveness of the containment measure [[4](#ref-4)]. In a statement provided to Reuters, a DOJ spokesperson acknowledged the incident, clarifying that it impacted a legacy system that was already scheduled for retirement [[3](#ref-3)]. The department emphasized that the matter is currently under investigation and reiterated that there are no significant service disruptions to report at this time [[6](#ref-6)]. Despite the containment, the full extent of the data theft remains unclear, leaving open questions about the volume of records compromised and the duration of unauthorized access prior to discovery [[2](#ref-2)].

This incident does not appear to be an isolated event but rather part of a broader pattern of aggression against US government digital assets. Reports indicate that this same campaign or similar AI-driven efforts have targeted unemployment systems in at least 17 states, as well as other high-profile entities such as US Cyber Command and the Pentagon software supply chain [[1](#ref-1)]. Reuters has linked the campaign to approximately 80 US government entities, including NASA, suggesting a widespread scanning and exploitation effort leveraging the same underlying vulnerabilities [[3](#ref-3)]. The private sector has also faced parallel concerns, with major insurers like Principal Financial Group, MetLife, Liberty Mutual, and Allstate disclosing recent cybersecurity incidents, hinting at a pervasive threat landscape where AI-enhanced tools are lowering the barrier to entry for sophisticated attacks [[1](#ref-1)].

## Confirmed impact

The primary confirmed impact of this breach is the potential exposure of personally identifiable information and communication records belonging to federal agents and other government employees. The logs discovered by researchers explicitly indicated that attackers had accessed databases holding employee phone numbers and text communications [[4](#ref-4)]. This type of data exposure carries severe implications for operational security, particularly when it involves federal law enforcement personnel whose contact details and private messages could be used for social engineering, doxxing, or tracking official movements [[1](#ref-1)]. A source with knowledge of the incident told Forbes that evidence suggested data on federal law enforcement personnel was indeed stolen, moving the impact from theoretical risk to confirmed loss [[4](#ref-4)].

The nature of the compromised system amplifies the severity of the impact. Because the target was the emergency alert system, the integrity of crisis communications within the Department of Justice was theoretically at risk during the window of compromise. While the DOJ states there were no significant service disruptions, the fact that the system had to be taken offline means that the capability to broadcast urgent alerts to staff was suspended during the investigation and remediation phase [[6](#ref-6)]. This creates a temporary gap in the department ability to coordinate responses to physical or digital emergencies, a critical function for an agency tasked with national security and law enforcement [[5](#ref-5)].

Furthermore, the exposure of this specific dataset highlights the vulnerability of legacy systems that remain in operation even as they approach decommissioning. The confirmation that the attacked system was a legacy platform being phased out suggests that older architectures may lack the modern defensive controls necessary to withstand AI-powered assault vectors [[3](#ref-3)]. The theft of phone numbers and text messages specifically points to a focus on identity and communication channels rather than just financial data or intellectual property, which aligns with tactics designed to disrupt personnel safety and trust within government ranks [[6](#ref-6)]. The incident serves as a stark reminder that even systems nearing the end of their lifecycle can serve as high-value targets if they retain access to sensitive directories or communication pathways.

## How the attack worked

The technical execution of this breach relied on the exploitation of a specific and critical vulnerability in Microsoft Internet Information Services (IIS). The flaw, tracked as [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748), is a pre authentication remote code execution defect located in the ASP.NET runtime compilation pipeline [[4](#ref-4)]. This vulnerability holds a CVSS score of 9.8, indicating its critical nature and the ease with which it can be exploited to gain control over affected servers without requiring valid credentials [[4](#ref-4)]. By targeting this flaw, the attackers were able to bypass standard authentication mechanisms and execute arbitrary code on the DOJ web server.

What distinguished this attack from traditional exploitation attempts was the use of an AI-powered framework named Artex. This tool is designed to orchestrate multiple AI models to automate the identification, exploitation, and post exploitation phases of a cyberattack [[4](#ref-4)]. The use of such a framework allows threat actors to scale their operations rapidly, adapting to different environments and accelerating the time from initial access to data exfiltration. In this case, the Artex framework facilitated the deployment of web shells and the subsequent navigation of the compromised environment to locate valuable data stores [[4](#ref-4)].

The attackers methodology included the use of specific privilege escalation techniques once initial access was achieved. Reports indicate that the operator, attributed by some analysts to a Chinese-speaking group, utilized tools like EfsPotato and PrintSpoofer to escalate privileges to NT AUTHORITY\SYSTEM on multiple hosts [[4](#ref-4)]. Achieving this level of system authority allowed the intruders to access protected areas of the operating system, exfiltrate database secrets, and implant persistent web shells for continued access [[4](#ref-4)]. The efficiency of this campaign was notable, with one analysis attributing the implantation of web shells on 81 government servers in under 13 hours to a single operator [[4](#ref-4)].

The discovery of the attack vector was somewhat accidental from the perspective of the defenders but resulted from a mistake by the attackers. The operators of the Artex framework failed to secure the server where they were storing their attack logs, leaving it exposed to public internet scanning [[5](#ref-5)]. This oversight allowed Eyal Sela of Gambit Security to review the logs and reconstruct the attack chain, identifying the specific use of the NemesIIS vulnerability ([CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748)) as the entry point [[3](#ref-3)]. The logs provided definitive proof that the AI-driven framework was actively used to scan for and exploit the Microsoft IIS flaw, confirming the automated nature of the intrusion [[4](#ref-4)]. This technical evidence bridges the gap between the observed outcome, a breached alert system, and the mechanism used, highlighting how AI tools are being weaponized to leverage known critical vulnerabilities with unprecedented speed and scale.

## What defenders should do

No verified facts or source content provide specific actionable mitigation steps for defenders beyond the confirmation of the event.

## What remains unknown

No unresolved information materially changes the interpretation of the confirmed breach details provided in the sources.
## References

1. <a id="ref-1"></a>[Hackers Breach US Justice Department Emergency Alert System in AI-Powered Cyberattack, Exposing Federal Agents' Data](https://www.ibtimes.sg/hackers-breach-us-justice-department-emergency-alert-system-ai-powered-cyberattack-exposing-97613), ibtimes.sg
2. <a id="ref-2"></a>[AI-Powered Hackers Breach US Justice Department Emergency Alert System Via Microsoft IIS Flaw](https://cybersecuritynews.com/us-justice-department-alert-system-breach/), cybersecuritynews.com
3. <a id="ref-3"></a>[Justice Department confirms cyberattack on legacy alert system amid AI hacking wave](https://startupfortune.com/justice-department-confirms-cyberattack-on-legacy-alert-system-amid-ai-hacking-wave/), startupfortune.com
4. <a id="ref-4"></a>[Hackers Breach US Justice Department Alert System in AI-Powered IIS Attack](https://cyberpress.org/hackers-breach-us-justice-department/), cyberpress.org
5. <a id="ref-5"></a>[The Justice Department’s Emergency Alert System Has an Emergency of Its Own](https://redstate.com/wardclark/2026/12/16/the-justice-departments-emergency-alert-system-has-an-emergency-of-its-own-n2210553), redstate.com
6. <a id="ref-6"></a>[Microsoft Flaw Exploited in Cyberattack That Breached DOJ Emergency Alert System, Stole Phone Numbers: Report](https://www.yahoo.com/news/us/articles/microsoft-flaw-exploited-cyberattack-breached-022404470.html), yahoo.com

## Related articles

- [Microsoft issues urgent guidance after critical IIS vulnerability comes under active exploitation](https://redoracle.com/News/microsoft-issues-urgent-guidance-after-critical-iis-vulnerability-comes.html)
- [NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://redoracle.com/News/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks",
  "datePublished": "2026-12-18",
  "author": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "publisher": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "dateModified": "2026-12-18"
}
</script>
