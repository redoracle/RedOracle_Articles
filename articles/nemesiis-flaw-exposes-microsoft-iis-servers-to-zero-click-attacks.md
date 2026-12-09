---
title: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
date: "2026-12-09"
description: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
tags: ["nemesiis", "2026", "142748", "microsoft", "flaw", "exploited", "windows", "server", "vulnerability", "logic"]
schema-type: "NewsArticle"
---

![NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://storage.googleapis.com/red_articles/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.avif)

## At a glance

The cybersecurity community is currently navigating a critical situation involving a vulnerability in Microsoft Internet Information Services (IIS) and the ASP.NET Framework. This flaw, tracked as [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) and dubbed NemesIIS, represents a significant threat to the global server landscape. Microsoft has assigned it a critical severity score of 9.8, reflecting its potential for severe impact [[1](#ref-1)], [[5](#ref-5)].

Remote code execution (RCE) flaws are generally categorized by their complexity and the prerequisites for exploitation. NemesIIS is particularly concerning because it is a zero‑click, pre‑authentication vulnerability [[1](#ref-1)]. An unauthenticated attacker can execute code on a target server by sending a single, specially crafted HTTP request [[5](#ref-5)]. Most notably, this is a logic‑based flaw that does not rely on traditional memory corruption methods such as buffer overflows or use‑after‑free conditions [[1](#ref-1)], [[2](#ref-2)].

Researcher Adam Kues of Searchlight Cyber discovered the vulnerability, using OpenAI Daybreak models to assist in the identification process [[1](#ref-1)], [[6](#ref-6)]. Because the flaw resides in the default configuration of the ASP.NET runtime compilation pipeline, the barrier to entry for attackers is remarkably low [[3](#ref-3)], [[5](#ref-5)].

## Affected systems

The scope of NemesIIS is extensive, covering nearly the entire modern history of Windows Server. The vulnerability affects all current versions of Windows Server from 2012 through 2025 [[1](#ref-1)], [[6](#ref-6)]. This broad reach is due to the flaw residing in the "classic" ASP.NET Framework, specifically the System.Web stack [[2](#ref-2)], [[4](#ref-4)].

Shodan data indicates that approximately 2.8 million systems running IIS and ASP.NET are currently exposed to the internet [[7](#ref-7)]. The vulnerability is present in.NET Framework versions 3.5 through 4.8.1 [[6](#ref-6)]. Crucially, the vulnerability does not depend on a specific application or a non‑default configuration [[2](#ref-2)]. Researchers confirmed the flaw on fresh Windows installations where IIS and ASP.NET were enabled but the default website configuration remained unchanged [[5](#ref-5)], [[7](#ref-7)]. This means a server does not need to host a custom or complex website to be at risk; the mere presence of the framework is enough to create an attack surface [[5](#ref-5)].

Microsoft has confirmed that.NET Core and modern versions of.NET (version 5 and later) are not affected by this specific issue [[4](#ref-4)], [[5](#ref-5)]. However, for the millions of legacy and current production environments still relying on the.NET Framework, the exposure is immediate. The defect is located within the.NET Framework runtime compilation pipeline rather than in IIS alone, meaning third‑party applications and web frameworks utilizing that same pipeline are also vulnerable [[5](#ref-5)].

## Vulnerability details

NemesIIS is technically classified as a code injection bug (CWE‑94), specifically involving improper control of code generation [[5](#ref-5)]. For analysts who spend time examining exploit primitives, the logic‑based nature of this flaw is its most interesting characteristic. Unlike memory corruption vulnerabilities that might require complex heap grooming or bypasses for Address Space Layout Randomization (ASLR), NemesIIS provides a straightforward path to code execution through the ASP.NET runtime compilation pipeline [[2](#ref-2)], [[3](#ref-3)].

The issue exists in how the platform handles requests that trigger runtime compilation. An unauthenticated attacker can send a request that manipulates this pipeline, allowing them to execute arbitrary code with the permissions of the affected web application [[3](#ref-3)], [[5](#ref-5)]. In certain environments, such as those running Microsoft Exchange, this can result in the attacker obtaining NT AUTHORITY\SYSTEM privileges, which is the highest privilege level on a Windows system [[1](#ref-1)], [[4](#ref-4)].

Technical analysis suggests that exploitation may involve a "length trick" related to the maxUrlLength setting in IIS, which defaults to 260 characters [[4](#ref-4)]. Servers configured with a higher limit or those with longer website paths may be easier for attackers to target [[4](#ref-4)]. Because the vulnerability is entirely logic‑based, it is highly reliable. The discovery by Adam Kues highlights a shift in vulnerability research, as the use of frontier AI models like OpenAI Daybreak helped identify a chain of logic bugs that might have otherwise remained hidden in the complex System.Web stack [[1](#ref-1)], [[7](#ref-7)].

## Exploitation status

The timeline from disclosure to active exploitation was incredibly short. Threat actors began targeting the NemesIIS vulnerability within hours of Microsoft releasing the fix during the December 2026 Patch Tuesday [[3](#ref-3)], [[7](#ref-7)]. This rapid turnaround was likely accelerated by the publication of full technical details and proof‑of‑concept (PoC) code shortly after the advisory went live [[1](#ref-1)], [[4](#ref-4)].

Currently, a full exploit chain is publicly available, making it accessible to a wide range of threat actors [[4](#ref-4)]. Monitoring services like GreyNoise have already detected active exploitation attempts in the wild [[6](#ref-6)]. Companies are observing an increasing number of malicious requests as attackers attempt to capitalize on the window between the patch release and widespread implementation [[1](#ref-1)].

The impact of successful exploitation is severe. In a demonstration by Previdian, code was shown running on Microsoft Exchange Outlook on the web with SYSTEM privileges [[4](#ref-4)]. This underscores the danger for organizations running critical infrastructure like Exchange, SharePoint, or RD Web Access [[1](#ref-1)], [[2](#ref-2)]. Because the vulnerability is pre‑authentication and requires no user interaction, it is a prime candidate for automated scanning and mass exploitation by botnets or groups sponsored by a state.

## Mitigation and detection

The primary and most effective mitigation for NemesIIS is the application of the.NET Framework security update provided by Microsoft [[2](#ref-2)]. After applying the update, it is essential to restart the affected servers to ensure the changes take effect in the runtime environment [[2](#ref-2)], [[3](#ref-3)]. Microsoft strongly recommends that administrators prioritize internet‑facing hosts but eventually patch all systems across the Windows estate, as the flaw resides in the framework itself rather than specific IIS hosts [[2](#ref-2)], [[5](#ref-5)].

For environments where immediate patching is not possible, there are secondary layers of defense. Web Application Firewall (WAF) providers, including Azure, Akamai, and Cloudflare, have developed rules to block the specific HTTP requests used to exploit NemesIIS [[2](#ref-2)], [[7](#ref-7)]. Engineers should also review application configurations. Ensuring that.NET Framework applications explicitly target version 4.6.2 or higher can help disable legacy path handling, which may mitigate some exploitation vectors [[7](#ref-7)].

From a detection standpoint, standard security controls remain effective. Good Endpoint Detection and Response (EDR) tools should be able to identify exploitation attempts by monitoring for known indicators of post‑compromise activity [[2](#ref-2)]. Look for abnormal subprocess spawns originating from IIS processes, the creation of webshells, or suspicious DLL loads [[2](#ref-2)]. While the vulnerability itself is sophisticated, the resulting behavior on the system often triggers traditional alerts. Specialized AI tooling is not necessarily required; rather, rigorous monitoring of IIS web servers and rapid response to alerts are essential [[2](#ref-2)].
## References

1. <a id="ref-1"></a>[NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/), bleepingcomputer.com
2. <a id="ref-2"></a>[Microsoft fixes NemesIIS, a one-request RCE hitting IIS, SharePoint and Exchange (CVE-2026-142748)](https://www.helpnetsecurity.com/2026/12/09/nemesiis-cve-2026-142748-december-2026-patch-tuesday/), helpnetsecurity.com
3. <a id="ref-3"></a>[Microsoft ‘NemesIIS’ Vulnerability Exploited Within Hours of Disclosure](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/), securityweek.com
4. <a id="ref-4"></a>[NemesIIS IIS Flaw CVE-2026-142748 Now Exploited as Full Exploit Chain Goes Public](https://www.cyberkendra.com/2026/12/cve-2026-142748-nemesiis-iis-aspnet-rce.html), cyberkendra.com
5. <a id="ref-5"></a>[Critical Microsoft IIS Flaw Lets Hackers Execute Code Without Login Using One HTTP Request](https://cyberpress.org/critical-microsoft-iis-flaw/), cyberpress.org
6. <a id="ref-6"></a>[“NemesIIS” and “iis2bleed”: Admins must patch Microsoft IIS](https://www.heise.de/en/news/NemesIIS-and-iis2bleed-Admins-must-patch-Microsoft-IIS-11554196.html), heise.de
7. <a id="ref-7"></a>[Default pre-auth RCE in any app running .NET? NemesIIS is now getting exploited](https://www.thestack.technology/patch-tuesday-default-pre-auth-rce-in-any-app-running-net/), thestack.technology

## Related articles

- [CISA Warns of Microsoft Azure API Authorization Vulnerability Exploited in Attacks](https://redoracle.com/News/cisa-warns-of-microsoft-azure-api-authorization-vulnerability-exploited.html)
- [Microsoft 365 phishing alert 2026: Hackers send fake outage emails, warn users of 24-hour deadline](https://redoracle.com/News/microsoft-365-phishing-alert-2026-hackers-send-fake-outage-emails-warn.html)
- [Microsoft Warns of Active Password Stealing Attack Exploiting the Microsoft 365 Service Disruption](https://redoracle.com/News/microsoft-warns-of-active-password-stealing-attack-exploiting-the.html)
- [Microsoft confirms Outlook outage across the Americas, potentially the globe, amid U.S. Cyber Security Agency’s discovery of Outlook vulnerability](https://redoracle.com/News/microsoft-confirms-outlook-outage-across-the-americas-potentially-the.html)
- [CVE-2026-96940: Microsoft Fixes Exchange Server Flaw For Which Exploitation Is More Likely](https://redoracle.com/News/cve-2026-96940-microsoft-fixes-exchange-server-flaw-for-which.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks",
  "datePublished": "2026-12-09",
  "author": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "publisher": {
    "@type": "Organization",
    "name": "RedOracle"
  }
}
</script>
