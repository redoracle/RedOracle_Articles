---
title: "Israeli Spyware Firm Used AI to Hack WeChat Users, Report Says"
date: "2026-12-17"
description: "Israeli Spyware Firm Used AI to Hack WeChat Users, Report Says"
tags: ["wechat", "exploit", "candiru", "server", "2026", "tencent", "injection", "citizen", "zero", "click"]
schema-type: "NewsArticle"
---

![Israeli Spyware Firm Used AI to Hack WeChat Users, Report Says](https://storage.googleapis.com/red_articles/israeli-spyware-firm-used-ai-to-hack-wechat-users-report-says.avif)

## At a glance

Security researchers have uncovered a sophisticated zero click exploit chain targeting Android users of the messaging platform WeChat [1, 2]. Developed by the Israeli mercenary spyware firm Candiru, the multi stage exploit chain is tracked under the name BADFRIEND [2, 3]. The exploit leverages the friend request system of the application to execute arbitrary code and gain full privileges on a target device [2, 3]. Traditional attacks require user interaction, such as clicking a link or downloading a malicious attachment. In contrast, the BADFRIEND exploit executes silently when a user simply opens or brings the WeChat application to the foreground [2, 3].

The exploit chain consists of six sequentially connected vulnerabilities that span both the server infrastructure and the local Android application [2, 3]. These vulnerabilities include:
- A URL validation bug on WeChat servers [[2](#ref-2)].
- An XML attribute injection bug on WeChat servers [[2](#ref-2)].
- An SQL injection in the friend request flow of WeChat [[2](#ref-2)].
- An SQL injection in the bundled SQLCipher database library, tracked as [CVE-2026-51936](https://www.cve.org/CVERecord?id=CVE-2026-51936) [2, 3].
- A path traversal vulnerability within the download code of WeChat [[2](#ref-2)].
- A hash verification logic bug in the WeChat Android application [[2](#ref-2)].

By chaining these flaws together, an attacker could achieve complete remote code execution within the security context of the WeChat application [2, 3]. Given that WeChat and Weixin, its counterpart in mainland China, have a combined monthly active user base exceeding 1.4 billion, the potential exposure of this zero click chain was massive [1, 4].

## What happened

The discovery of the BADFRIEND exploit chain occurred during an investigation by Citizen Lab, a research group at the University of Toronto's Munk School of Global Affairs and Public Policy [2, 4]. While mapping out infrastructure linked to Candiru's operations, researchers located an exposed server hosting a control panel [3, 4]. This panel was titled "Panel: WeChat Server" and featured publicly accessible logs alongside an interactive interface [[3](#ref-3)].

The design and layout of the panel suggested it had been constructed using AI tools [[4](#ref-4)]. Analysts noted that the control panel appeared to be vibe coded, a development methodology where programmers use natural, conversational language to prompt generative artificial intelligence models to write and assemble functional code [4, 6]. This represents one of the first documented cases of a commercial spyware company utilizing artificial intelligence tools to deploy zero click exploits [[1](#ref-1)].

The exposed interface was functional, appearing capable of launching the BADFRIEND exploit against specified phone numbers [[3](#ref-3)]. However, the researchers did not test this capability [2, 6]. Analysis of the exposed logs revealed that the server recorded attempts targeting phone numbers located in Israel, Finland, China, and Yemen [2, 3]. Based on the configuration, the open nature of the server, and the small number of recorded targets, Citizen Lab assessed that this specific server instance was likely not used by a Candiru customer for active operations [2, 4]. Instead, the server was likely dedicated to development work, testing procedures, or product demonstrations for potential government buyers [2, 4].

## Why it matters

The BADFRIEND exploit chain highlights several persistent trends in modern offensive security (most notably the risks associated with outdated software dependencies) [[2](#ref-2)]. The fourth link in the exploit chain relies on [CVE-2026-51936](https://www.cve.org/CVERecord?id=CVE-2026-51936), an SQL injection vulnerability located in the SQLCipher library [2, 3]. SQLCipher is a widely used library designed to provide secure, encrypted database services for mobile applications.

The developer of SQLCipher addressed this specific vulnerability and released a patch in version 4.15.0 on April 28, 2026 [2, 3]. However, even after the upstream patch became available, WeChat continued to bundle and distribute an older, vulnerable version of the library within its Android application [[3](#ref-3)]. This delay in updating libraries from a third party meant that hundreds of millions of active installations remained vulnerable to an exploit that had already been resolved by the library maintainers [3, 4].

The use of AI tools to build offensive infrastructure marks a notable shift in the mercenary spyware industry [2, 6]. While cybersecurity experts have debated the potential for generative AI to assist in offensive operations, the discovery of a vibe coded control interface linked to Candiru demonstrates that AI is being integrated into development workflows [4, 6]. By using large language models to quickly generate functional user interfaces, spyware developers can compress development cycles, reduce engineering overhead, and prototype administrative interfaces with minimal manual coding [[2](#ref-2)].

## Technical details

The technical architecture of the BADFRIEND chain demonstrates how minor semantic and logical flaws can be combined to bypass modern mobile operating system protections [2, 3]. The chain proceeds through six distinct stages:

1. **URL Validation Bug:** The attacker initiates the exploit by setting a specially crafted profile photo URL on their own WeChat profile [[3](#ref-3)]. This URL contains unsanitized quotation marks [[3](#ref-3)]. The server side logic of WeChat fails to validate the input safely, allowing the malicious URL to be stored [[3](#ref-3)].
2. **XML Attribute Injection:** When the attacker sends a friend request to the target, the server of WeChat generates an XML notification message [[3](#ref-3)]. Because the profile photo URL contains unvalidated quotation marks, it breaks out of its intended field [[3](#ref-3)]. This allows the attacker to execute an XML attribute injection and insert a replacement username attribute into the payload [[3](#ref-3)].
3. **Friend Request Flow SQL Injection:** When the device of the victim receives the friend request and processes the injected XML notification, WeChat inserts the malicious username attribute into its local SQLite database [[3](#ref-3)]. The Android application fails to escape this value properly, leading to an SQL injection vulnerability in the friend request handling flow [[3](#ref-3)].
4. **SQLCipher SQL Injection ([CVE-2026-51936](https://www.cve.org/CVERecord?id=CVE-2026-51936)):** Using the initial SQL injection, the attacker executes arbitrary database commands [[3](#ref-3)]. They then exploit a secondary SQL injection vulnerability within the `sqlcipher_export` function of the SQLCipher library [[3](#ref-3)]. This allows the attacker to alter critical database records that govern the internal file download manager of WeChat [[3](#ref-3)].
5. **Path Traversal:** By rewriting the records of the download manager, the attacker forces the application to request an update or file from an attacker controlled server. A path traversal vulnerability in the WeChat download logic enables the application to write the downloaded file to an arbitrary location within the private directory of the application instead of the designated download folder [[2](#ref-2)].
6. **Hash Verification Bypass:** To ensure that downloaded updates or files are legitimate, WeChat performs a hash verification check. However, a logical flaw in the hash verification code of the Android application allows the downloaded file of the attacker to bypass validation [[2](#ref-2)]. Once the verification check is bypassed, the application executes the downloaded malicious file, granting the attacker arbitrary code execution with the full permissions of the WeChat application [2, 3].

Because the initial triggers are processed automatically when the application receives the friend request notification, the victim does not need to accept the request or tap any links [3, 4]. The final steps of the exploit complete as soon as the application is opened or run in the foreground [2, 3].

## What defenders should do

Tencent has implemented comprehensive fixes to address the vulnerabilities exploited by the BADFRIEND chain [1, 2]. Following a disclosure by Citizen Lab in October 2026, Tencent deployed server side mitigations by October 10, 2026, blocking the initial URL validation and XML injection steps of the attack [1, 4].

Tencent released full client side fixes in the WeChat 8.0.80 family of releases [[3](#ref-3)]. To secure devices against this threat, defenders and individual users should take the following actions:

- **Update WeChat immediately:** Android users should ensure they are running WeChat version 8.0.80 or higher [[3](#ref-3)]. This update patches client side vulnerabilities, including the SQL injection, the path traversal flaw, and the bug in hash verification [2, 3].
- **Audit third party dependencies:** Development teams should review their applications for bundled instances of SQLCipher [[2](#ref-2)]. Any build utilizing a version of SQLCipher older than 4.15.0 should be updated to a secure version to prevent exploitation of [CVE-2026-51936](https://www.cve.org/CVERecord?id=CVE-2026-51936) [2, 3].
- **Implement dependency monitoring:** Organizations should utilize Software Bill of Materials (SBOM) tools to track and automatically flag outdated libraries embedded within their proprietary or deployed applications [[2](#ref-2)].
## References

1. <a id="ref-1"></a>[Citizen Lab Links Candiru to AI-Assisted WeChat Zero-Click Exploit](https://letsdatascience.com/news/citizen-lab-links-candiru-to-ai-assisted-wechat-zero-click-e-e69a0341), letsdatascience.com
2. <a id="ref-2"></a>[A Look at Candiru’s In-the-Wild Zero-Click Exploit Against Android WeChat Users](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/), citizenlab.ca
3. <a id="ref-3"></a>[Candiru Spyware Uses Zero-Click RCE Exploit to Hack Android WeChat Users](https://cybersecuritynews.com/candiru-android-zero-click-exploit/), cybersecuritynews.com
4. <a id="ref-4"></a>[A Zero-Click Spyware Attack Could Use Friend Requests to Hack Your WeChat](https://www.wired.com/story/a-malicious-friend-request-could-hack-wechat-accounts-with-zero-clicks/), wired.com
5. <a id="ref-5"></a>[Candiru Used AI to Mount Zero-Click WeChat Exploit, Citizen Lab Says](https://www.briefs.co/news/candiru-used-ai-to-mount-zero-click-wechat-exploit-citizen-l/), briefs.co
6. <a id="ref-6"></a>[U of T researchers uncover tool from spyware maker that uses WeChat friend requests to infect devices](https://www.theglobeandmail.com/business/technology/article-u-of-t-researchers-uncover-tool-from-spyware-maker-that-uses-wechat/), theglobeandmail.com

## Related articles

- [CISA Warns of Critical VMware vCenter Vulnerability Exploited in Attacks](https://redoracle.com/News/cisa-warns-of-critical-vmware-vcenter-vulnerability-exploited-in-attacks.html)
- [Uncovering Paragon's WhatsApp Spyware Saga](https://redoracle.com/News/Uncovering-Paragons-WhatsApp-Spyware-Saga.html)
- [Safeguarding Democracy from Spyware Threats](https://redoracle.com/News/Safeguarding-Democracy-from-Spyware-Threats.html)
- [Cyber Threats Roundup](https://redoracle.com/News/Cyber-Threats-Roundup.html)
- [Apple's Zero-Click Spyware Fix](https://redoracle.com/News/Apples-Zero-Click-Spyware-Fix.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Israeli Spyware Firm Used AI to Hack WeChat Users, Report Says",
  "datePublished": "2026-12-17",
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
