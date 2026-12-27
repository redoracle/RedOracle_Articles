---
title: "FBI warns hackers are using ARTEX AI tool to automate rapid cyberattacks against organisations worldwide"
date: "2026-12-27"
description: "FBI warns hackers are using ARTEX AI tool to automate rapid cyberattacks against organisations worldwide"
tags: ["artex", "2026", "tool", "warning", "cyberattacks", "connectwise", "financial", "mentions", "hackers", "using"]
schema-type: "NewsArticle"
---

![FBI warns hackers are using ARTEX AI tool to automate rapid cyberattacks against organisations worldwide](https://storage.googleapis.com/red_articles/fbi-warns-hackers-are-using-artex-ai-tool-to-automate-rapid.avif)

# FBI Warns of Global Cyberattacks Automated by ARTEX AI Tool

## At a glance

The Federal Bureau of Investigation (FBI) has issued a formal warning that threat actors are increasingly leveraging an artificial intelligence framework called ARTEX to automate and accelerate cyberattacks against organizations worldwide [[2](#ref-2)]. This advisory highlights a shift in how attackers operate, moving from manual exploitation to what the bureau describes as "agentic attacks" where AI agents handle most steps of a breach, from initial scanning to data exfiltration [[2](#ref-2)]. The tool allows individuals with minimal technical expertise to conduct complex, multi-target operations simultaneously, fundamentally increasing the speed and scale of intrusions [[3](#ref-3)].

The warning underscores that these campaigns have been active since at least October 2026, targeting US government agencies, private companies, and international entities across various sectors including finance, healthcare, and technology [[2](#ref-2)][[3](#ref-3)]. Unlike traditional malware that relies on static code, ARTEX integrates with external large language models (LLMs) to make real-time decisions during an attack, enabling it to adapt to defenses and exploit vulnerabilities rapidly [[3](#ref-3)]. The FBI's alert serves as a critical notice for defenders who must now contend with machine-speed intrusions that can compromise networks in under three hours [[4](#ref-4)].

## What happened

On December 5, 2026, the FBI published a Public Service Announcement (PSA) numbered I-120526-PSA through the Internet Crime Complaint Center, detailing the widespread misuse of the ARTEX framework [[2](#ref-2)]. The agency stated that multiple threat actors have weaponized this open-source penetration testing framework since at least August 2026 [[3](#ref-3)]. The advisory explains that ARTEX significantly reduces the time required to chain attack techniques, allowing intrusions to progress from initial targeting to privileged access in under three hours [[3](#ref-3)].

The framework is described as an autonomous penetration testing tool written in Go that uses AI agents to perform reconnaissance, discover vulnerabilities, exploit systems, escalate privileges, and steal data with little human intervention [[3](#ref-3)]. Rather than operating as a standalone chatbot or consumer product, ARTEX functions as an offensive security framework that directs automated agents to execute attacks [[1](#ref-1)]. The FBI noted that these campaigns have targeted organizations across the financial, government, technology, defense, and healthcare sectors [[3](#ref-3)].

The alert also highlighted that ARTEX-linked attacks can be "noisy," generating significant amounts of traffic and data that may trigger defensive alerts, yet the speed of the tool makes it difficult for human defenders to keep up [[4](#ref-4)]. The FBI provided a list of more than 100 IP addresses linked to this activity, urging organizations to vet them against their current network logs while noting that much of this infrastructure resides on cloud platforms where IP addresses are frequently reassigned [[2](#ref-2)]. This means an address used by an attacker one month might belong to a harmless service the next, requiring defenders to treat these indicators as a historical record rather than a permanent blocklist [[2](#ref-2)].

The warning comes amid a broader escalation in AI-powered hacks, where attackers use these tools to find easy-to-find security flaws and break into companies with relative ease [[4](#ref-4)]. The FBI emphasized that the framework enables threat actors to conduct complex operations simultaneously, expanding the operational scale of attacks beyond what was previously possible with manual methods [[3](#ref-3)].

## Why it matters

The significance of the FBI's warning lies in the proven impact of ARTEX on major global incidents and its ability to breach networks with unprecedented speed. The tool has been directly linked to several prominent cybersecurity breaches that have affected thousands of individuals and critical infrastructure providers [[3](#ref-3)]. One of the most notable incidents involves a supply chain compromise targeting ConnectWise, an American IT management company [[3](#ref-3)]. Hackers used ARTEX to break into ConnectWise's systems and gain access to the Microsoft 365 cloud environments of at least 2,250 of its customers [[4](#ref-4)]. Microsoft identified the attackers as likely being Chinese state-aligned actors, who used the tool to steal data from these environments [[4](#ref-4)].

Another significant incident involved a series of attacks on South Korean financial institutions [[4](#ref-4)]. In these cases, hackers leveraged ARTEX to exploit weak cybersecurity defenses and lacking protections, such as the absence of multi-factor authentication [[4](#ref-4)]. The attacks resulted in the theft of personal data belonging to at least 68,000 people [[4](#ref-4)]. These incidents demonstrate that ARTEX is not merely a theoretical threat but a practical tool that has already caused substantial harm to both corporate and individual victims.

The speed at which ARTEX operates is a primary concern for defenders. The FBI advisory states that some intrusions progress from initial targeting to privileged access in under three hours [[3](#ref-3)]. This rapid velocity fundamentally accelerates attack timelines, leaving security teams with a narrow window to detect and respond to threats before significant damage occurs [[3](#ref-3)]. Traditional defensive measures that rely on slower, manual investigation processes may be insufficient against such machine-speed intrusions [[2](#ref-2)].

Furthermore, the tool lowers the barrier to entry for cybercriminals. By enabling threat actors with minimal technical expertise to conduct complex, multi-target operations, ARTEX expands the pool of potential attackers [[3](#ref-3)]. This democratization of advanced hacking capabilities means that organizations must prepare for a higher volume of sophisticated attacks, even from adversaries who may not possess deep technical knowledge themselves [[3](#ref-3)]. The integration of ARTEX with widely available LLMs means that the computational power and intelligence driving these attacks are easily accessible, making the threat both persistent and scalable [[3](#ref-3)].

## Technical details

ARTEX does not have its own proprietary AI model. Instead, it functions by integrating with external large language models (LLMs) to direct its automated agents [[1](#ref-1)][[3](#ref-3)]. Attackers can connect the framework to hosted frontier LLMs from providers such as OpenAI, Anthropic, DeepSeek, GLM, Grok, and Kimi, as well as to open-source and non-US models [[3](#ref-3)][[4](#ref-4)]. This architecture allows the tool to leverage the reasoning and coding capabilities of these established models to plan and execute attack steps, such as identifying vulnerabilities and crafting exploits [[3](#ref-3)].

The tool was originally released on GitHub in July 2026 by a developer known as Autumn-27 [[1](#ref-1)]. However, the repository was removed in October 2026 [[1](#ref-1)]. Despite this removal, copies of the software continue to circulate as community forks, and a commercial version called ARTEX PRO has emerged [[1](#ref-1)]. This distribution model ensures that the tool remains available to threat actors even after the original source was taken down, highlighting the challenges of controlling the spread of open-source offensive security tools [[1](#ref-1)].

Technically, ARTEX is written in Go, a programming language known for its efficiency and concurrency features, which likely contributes to its ability to perform rapid scans and multi-threaded attacks [[3](#ref-3)]. The framework automates the entire kill chain, from reconnaissance to data exfiltration, by using AI agents to make decisions based on the target's environment [[3](#ref-3)]. For example, it can rapidly scan a victim's network to look for signs of weakness, such as exposed APIs or weak passwords, and then exploit these simple security bugs to gain a foothold [[4](#ref-4)]. Once inside, it can spread across the network to access databases, mailboxes, and other sensitive information [[4](#ref-4)].

The reliance on external LLMs means that the tool's capabilities are tied to the performance and policies of those providers. However, since attackers can choose from a variety of models, including those with fewer restrictions, they can maintain operational flexibility [[4](#ref-4)]. The FBI's warning notes that the tool's ability to chain attack techniques automatically is what makes it particularly dangerous, as it removes the need for manual intervention at each step of the breach [[3](#ref-3)].
## References

1. <a id="ref-1"></a>[What Is Artex AI? The Hacking Tool the NCSC and FBI Are Warning About](https://aroundprague.cz/en/news/technology/what-is-artex-ai-the-hacking-tool-the-ncsc-and-fbi-are-warning-about), aroundprague.cz
2. <a id="ref-2"></a>[FBI Warns Hackers Are Using ARTEX AI to Automate Cyberattacks on US Government and Businesses](https://cybersecuritynews.com/fbi-warns-artex-automated-cyberattacks/), cybersecuritynews.com
3. <a id="ref-3"></a>[FBI warns ARTEX AI hacking tool is powering global cyberattacks](https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/), bleepingcomputer.com
4. <a id="ref-4"></a>[FBI says Artex AI open source hacking tool used to breach networks in ‘under three hours’](https://techcrunch.com/2026/11/16/fbi-says-artex-ai-open-source-hacking-tool-used-to-breach-networks-in-under-three-hours/), techcrunch.com


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "FBI warns hackers are using ARTEX AI tool to automate rapid cyberattacks against organisations worldwide",
  "datePublished": "2026-12-27",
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
