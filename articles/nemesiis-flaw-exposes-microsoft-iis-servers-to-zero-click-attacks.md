---
title: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
date: "2026-12-14"
lastUpdated: "2026-12-14"
dateModified: "2026-12-14"
description: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
tags: ["breached", "entities", "microsoft", "2026", "hackers", "nasa", "142748", "among", "nearly", "government"]
schema-type: "NewsArticle"
---

![NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://storage.googleapis.com/red_articles/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.avif)

## At a glance

A critical vulnerability in Microsoft Internet Information Services (IIS), identified as [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) (NemesIIS), has been exploited by AI-powered hackers to breach nearly 80 U.S. federal, state, and local government bodies. Victims include NASA and the Department of Energy. The attackers utilized an agentic offensive framework called ARTEX to orchestrate these attacks with speed and efficiency.

## Affected systems

The vulnerability impacts various government websites and online services powered by IIS servers. The list of victims comprises high-profile agencies such as NASA, the Department of Energy, the U.S. Patent Office, the National Park Service, Oak Ridge National Laboratory, and the Nevada National Security Site. Maryland declared a state of emergency due to the cyberattack on its unemployment insurance portal.

## Vulnerability details

[CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748), also known as NemesIIS, is a code-injection flaw in classic ASP.NET on.NET Framework. This vulnerability allows an unauthenticated remote attacker to execute arbitrary code on affected servers. Microsoft patched the flaw on December 8, 2026. A public proof of concept appeared on GitHub the following day, enabling widespread exploitation.

## Exploitation status

Active exploitation began immediately after disclosure, with attackers using AI tools to accelerate intrusions. Exposed records from hacker logs indicate that credentials and mailbox files have been stolen from NASA. The full extent of the breaches across other agencies remains unclear.

## Mitigation and detection

Organizations should apply the Microsoft security update addressing [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) immediately. Use Microsoft Defender Vulnerability Management to identify and remediate affected devices. Implement web application firewalls (WAFs) and content delivery networks (CDNs) to protect against exploitation attempts. Monitor server logs for suspicious activity or unauthorized access attempts. Consider disabling classic ASP.NET on IIS servers if it is not required for business operations. These steps reduce exposure to the NemesIIS vulnerability and help prevent potential breaches.
## References

1. <a id="ref-1"></a>[Microsoft IIS Flaw Let AI Hackers Breach NASA And U.S. Nuclear Lab](https://hothardware.com/news/microsoft-iis-flaw-let-ai-hackers-breach-nasa-and-us-nuclear-lab), hothardware.com
2. <a id="ref-2"></a>[AI-Powered Cyberattacks Hit Nearly 80 US Government Bodies: Report](https://www.outlookindia.com/international/ai-hacking-wave-nasa-us-government-microsoft-iis-cyberattack), outlookindia.com
3. <a id="ref-3"></a>[Hackers Breach NASA and Nearly 80 More US Agencies](https://www.altcoinbuzz.io/hackers-nasa-microsoft-iis-flaw), altcoinbuzz.io
4. <a id="ref-4"></a>[How AI helped hackers target NASA and 80 other US govt agencies](https://invezz.com/news/2026/12/14/how-ai-helped-hackers-target-nasa-and-80-other-us-govt-agencies/), invezz.com
5. <a id="ref-5"></a>[Scores of US Government Sites Compromised by NemesIIS and ARTEX](https://www.infosecurity-magazine.com/news/us-govt-sites-compromised-nemesiis/), infosecurity-magazine.com
6. <a id="ref-6"></a>[Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/), microsoft.com

## Related articles

- [Microsoft issues urgent guidance after critical IIS vulnerability comes under active exploitation](https://redoracle.com/News/microsoft-issues-urgent-guidance-after-critical-iis-vulnerability-comes.html)
- [NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://redoracle.com/News/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.html)
- [How to Mitigate the Exchange Zero-Day CVE-2026-145693 Before Microsoft’s Patch](https://redoracle.com/News/how-to-mitigate-the-exchange-zero-day-cve-2026-145693-before-microsofts.html)
- [CISA Warns of Microsoft Azure API Authorization Vulnerability Exploited in Attacks](https://redoracle.com/News/cisa-warns-of-microsoft-azure-api-authorization-vulnerability-exploited.html)
- [CVE-2026-96940: Microsoft Fixes Exchange Server Flaw For Which Exploitation Is More Likely](https://redoracle.com/News/cve-2026-96940-microsoft-fixes-exchange-server-flaw-for-which.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks",
  "datePublished": "2026-12-14",
  "author": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "publisher": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "dateModified": "2026-12-14"
}
</script>
