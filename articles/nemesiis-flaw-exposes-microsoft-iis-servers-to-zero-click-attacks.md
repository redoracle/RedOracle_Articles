---
title: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
date: "2026-12-10"
lastUpdated: "2026-12-10"
dateModified: "2026-12-10"
description: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
tags: ["vulnerability", "microsoft", "code", "2026", "142748", "injection", "allow", "unauthenticated", "remote", "execution"]
schema-type: "NewsArticle"
---

![NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://storage.googleapis.com/red_articles/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.avif)

## At a glance

A critical security vulnerability impacting Microsoft.NET Framework and ASP.NET on Internet Information Services (IIS) servers requires immediate attention [[1](#ref-1)]. Tracked as [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) and known as NemesIIS, the flaw carries a high severity rating and enables unauthenticated remote code execution [[1](#ref-1)], [[2](#ref-2)]. Threat actors can exploit the defect by sending a specially crafted HTTP request to an affected IIS or ASP.NET server [[1](#ref-1)].

## What happened

Security researchers and government agencies observed active exploitation of [CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748) in the wild [[2](#ref-2)], [[3](#ref-3)]. Exploitation began shortly after Microsoft rolled out patches and public disclosures were made [[2](#ref-2)]. Organizations, including UK firms advised by the National Cyber Security Centre, were urged to take immediate action as agencies monitored active exploitation [[1](#ref-1)], [[3](#ref-3)].

## Why it matters

The vulnerability poses a severe operational risk because successful exploitation allows unauthenticated attackers to achieve remote code execution on target infrastructure [[1](#ref-1)]. This capability allows cyber threat actors to steal sensitive data and cause significant disruptions to online services [[1](#ref-1)]. Because the defect affects default applications and standard IIS configurations, a wide surface area of servers facing the internet remains at risk [[1](#ref-1)].

## Technical details

The Microsoft.NET vulnerability ([CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748)) is a code injection vulnerability that can allow unauthenticated remote code execution by sending a specially crafted HTTP request to an affected IIS or ASP.NET server [[1](#ref-1)]. The security defect impacts ASP.NET hosted on the Microsoft.NET Framework across Internet Information Services environments [[1](#ref-1)].

## What defenders should do

Defenders must apply the available Microsoft security updates and restart affected systems immediately, prioritizing IIS servers exposed to the internet and hosts running default configurations [[1](#ref-1)]. Because attackers can still target systems that have not been updated, patching and system restarts remain critical mitigation steps for any affected IIS or ASP.NET server [[1](#ref-1)].
## References

1. <a id="ref-1"></a>[Critical Vulnerability Impacting ASP.NET and .NET Framework Requires Immediate Patching](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching), cisa.gov
2. <a id="ref-2"></a>[Microsoft ‘NemesIIS’ Vulnerability Exploited Within Hours of Disclosure](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/), securityweek.com
3. <a id="ref-3"></a>[Microsoft warning over 'critical vulnerability' as UK firms urged to take 'immediate action'](https://www.mirror.co.uk/news/uk-news/microsoft-uk-vulnerability-security-warning-37961496), mirror.co.uk

## Related articles

- [NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://redoracle.com/News/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks.html)
- [How to Mitigate the Exchange Zero-Day CVE-2026-145693 Before Microsoft’s Patch](https://redoracle.com/News/how-to-mitigate-the-exchange-zero-day-cve-2026-145693-before-microsofts.html)
- [CISA Warns of Microsoft Azure API Authorization Vulnerability Exploited in Attacks](https://redoracle.com/News/cisa-warns-of-microsoft-azure-api-authorization-vulnerability-exploited.html)
- [Microsoft 365 phishing alert 2026: Hackers send fake outage emails, warn users of 24-hour deadline](https://redoracle.com/News/microsoft-365-phishing-alert-2026-hackers-send-fake-outage-emails-warn.html)
- [CVE-2026-96940: Microsoft Fixes Exchange Server Flaw For Which Exploitation Is More Likely](https://redoracle.com/News/cve-2026-96940-microsoft-fixes-exchange-server-flaw-for-which.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks",
  "datePublished": "2026-12-10",
  "author": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "publisher": {
    "@type": "Organization",
    "name": "RedOracle"
  },
  "dateModified": "2026-12-10"
}
</script>
