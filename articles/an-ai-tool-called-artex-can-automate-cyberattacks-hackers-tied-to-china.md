---
title: "An AI tool called Artex can automate cyberattacks. Hackers tied to China are suspected of using it on CIA, FBI networks"
date: "2026-12-06"
description: "An AI tool called Artex can automate cyberattacks. Hackers tied to China are suspected of using it on CIA, FBI networks"
tags: ["artex", "tool", "china", "using", "hackers", "used", "2026", "suspected", "cyberattacks", "linked"]
schema-type: "NewsArticle"
---

![An AI tool called Artex can automate cyberattacks. Hackers tied to China are suspected of using it on CIA, FBI networks](https://storage.googleapis.com/red_articles/an-ai-tool-called-artex-can-automate-cyberattacks-hackers-tied-to-china.avif)

# AI Tool Artex Used by Hackers Linked to China to Breach CIA, FBI Networks, Automating Cyberattacks

## At a glance

The threat landscape has shifted with the weaponization of Artex, an open-source artificial intelligence framework. On November 13, 2026, the Federal Bureau of Investigation issued a formal advisory warning that malicious actors have leveraged this tool to automate cyber intrusions since at least August 2026 [[4](#ref-4)]. Developers released Artex in July 2026 as a legitimate penetration-testing framework under the name Autumn-27, yet operators rapidly repurposed it for offensive operations [[4](#ref-4)].

US officials now suspect hackers tied to China orchestrated recent breaches of sensitive government networks, including those operated by the Central Intelligence Agency and the Federal Bureau of Investigation [[7](#ref-7)]. The suspected use of Artex in these intrusions marks a new phase in automated attacks where AI agents compress the time required for reconnaissance and exploitation while lowering the technical skill barrier for operators [[2](#ref-2)]. In a separate but related campaign, cybersecurity firm CrowdStrike reported that a group designated VAPOR PANDA used Artex to target more than 200 organizations across 14 countries during an intense 11-day sprint ending in late October 2026 [[6](#ref-6)]. This activity underscores the dual-use nature of AI tools and the urgent challenge they pose to global cybersecurity defenses.

## What happened

Recent security incidents center on the breach of unclassified intelligence-analysis systems used by multiple US agencies. Attackers compromised an open-source intelligence system utilized by the CIA, the Office of the Director of National Intelligence, and potentially the National Geospatial-Intelligence Agency [[1](#ref-1)]. These systems process publicly available information to support analytical workflows, meaning the breach did not directly expose classified capabilities or disrupt critical intelligence operations according to statements from the ODNI [[2](#ref-2)]. However, compromising these platforms risks revealing search patterns, research priorities, and the specific connections analysts are investigating, which provides valuable context to adversaries [[1](#ref-1)].

Alongside the intelligence community breaches, US officials believe hackers linked to China also targeted the FBI's National Crime Information Center and computer networks at the US Department of Agriculture [[7](#ref-7)]. The New York Times reported that officials are increasingly confident in linking these intrusions to actors tied to China, noting that the speed and scale of the attacks suggest the use of automation [[7](#ref-7)]. FBI advisory FLASH-20261113-001 explicitly warns that malicious actors have been using Artex to automate stages of cyber intrusions ranging from reconnaissance to data exfiltration [[4](#ref-4)].

The timeline points to a rapid escalation in the second half of 2026. A developer using the name Autumn-27, identified in some reports as a Chinese cybersecurity engineer named Li Puhua, released Artex on GitHub in July 2026 [[4](#ref-4)] [[6](#ref-6)]. By August, malicious actors had begun deploying the tool in the wild [[4](#ref-4)]. The intensity of these campaigns became apparent in October when CrowdStrike documented the VAPOR PANDA group's operation. This group used Artex to probe more than 200 targets across 14 countries, including the United States, Belgium, and the Philippines, as well as foreign ministries in Latin America, Europe, Asia, and the Middle East [[6](#ref-6)]. The campaign targeted diverse sectors such as pharmaceutical manufacturing, semiconductors, defense contracting, nuclear energy, and telecommunications [[6](#ref-6)].

In Europe, the European Commission confirmed it was hit by a cyberattack in October involving a publicly available AI tool, which media reports identified as Artex [[5](#ref-5)]. The Commission detected the first signs of the attack on October 22 and described it as an AI-generated cyber campaign, though it did not publicly attribute the attack to a specific actor [[5](#ref-5)]. These concurrent incidents across different continents and sectors illustrate how various threat actors, including groups sponsored by a state, can leverage a single open-source tool to execute simultaneous and widespread intrusions.

## Why it matters

The emergence of Artex as a primary vector for high-profile breaches marks a fundamental change in the calculus of cyber espionage. Traditionally, large-scale espionage campaigns required substantial human resources, with teams of hackers working in rotation to manage multiple targets. Artex changes this dynamic by allowing a single operator to supervise AI agents that simultaneously probe hundreds of organizations [[6](#ref-6)]. CrowdStrike's analysis of the VAPOR PANDA campaign noted that the 11-day operation compressed what would typically require a full team of human hackers into a short sprint managed by one individual [[6](#ref-6)]. This efficiency gain allows nation-state actors to expand their target lists significantly without a proportional increase in personnel.

For US intelligence and law enforcement agencies, the breach of unclassified OSINT systems poses a subtle but serious risk. While no classified data was reportedly stolen, the exposure of analytical workflows can reveal what threats the US government is monitoring and how it interprets global events [[1](#ref-1)]. Adversaries can use this metadata to adjust their own operational security, hide their activities within noise, or anticipate US responses to geopolitical developments. The fact that these systems were breached using an AI-powered tool suggests that defenders must now account for automated adversaries that can adapt and scale faster than traditional manual processes allow.

The broader implication is the democratization of advanced cyber capabilities. Artex was designed as a legitimate tool to help organizations assess their own security, but its open-source nature allowed threat actors to repurpose it quickly [[4](#ref-4)]. The FBI noted that the framework uses commercial AI models to automate vulnerability discovery and exploitation, enabling intrusions to progress from initial targeting to privileged access in under three hours [[5](#ref-5)]. This speed reduces the window for detection and response, forcing defenders to rely more heavily on automated defense mechanisms. Reports also indicate that major AI labs, including Anthropic and OpenAI, may lack sufficient defenses against sophisticated nation-state hackers, raising concerns about the security of the very models powering these offensive tools [[7](#ref-7)].

The involvement of groups linked to China like VAPOR PANDA highlights the strategic intent behind these operations. By targeting critical infrastructure sectors such as energy, healthcare, and telecommunications, these actors are likely seeking long-term access and intelligence gathering rather than immediate disruption [[4](#ref-4)] [[6](#ref-6)]. The use of AI tools allows them to maintain persistence across a wide array of targets, increasing the likelihood of successful infiltration into high-value networks. This trend aligns with warnings from the Five Eyes intelligence alliance, which stated in June 2026 that AI would transform offensive cyber capabilities within months, not years [[5](#ref-5)].

## Technical details

Artex is an autonomous, multi-agent penetration-testing framework written in the Go programming language [[4](#ref-4)]. It operates by integrating with external large language models rather than relying on a built-in AI engine [[7](#ref-7)]. The framework uses a hierarchical architecture where AI agents automate multiple stages of a cyber intrusion, including reconnaissance, vulnerability scanning, and exploitation [[4](#ref-4)] [[6](#ref-6)]. In the VAPOR PANDA campaign, the primary large language model backend used was DeepSeek, a Chinese-origin LLM, supplemented in some instances by an unidentified commercial subscription-based model [[6](#ref-6)].

The tool's design allows it to process vast amounts of contextual information. During the 11-day campaign, the agent hierarchy processed tens to hundreds of billions of tokens, updating and reasoning over data without requiring human review at each step [[6](#ref-6)]. This autonomy enables the tool to bombard targets with exploits for known, unpatched flaws, effectively scaling brute-force and vulnerability-based attacks [[7](#ref-7)]. The developer, Autumn-27, initially published technical documentation describing this architecture, which facilitated its adoption by both security professionals and malicious actors [[6](#ref-6)]. Although operators took down the original public code in October 2026, copies and modified versions continue to circulate, ensuring its availability to threat actors [[7](#ref-7)].

## What defenders should do

Defenders must recognize that tools like Artex enable intrusions to progress rapidly, often achieving privileged access in under three hours [[5](#ref-5)]. This compressed timeline necessitates a shift toward real-time detection and automated response capabilities. Organizations should prioritize patching known vulnerabilities, as Artex and similar frameworks frequently exploit unpatched flaws to gain initial access [[7](#ref-7)]. The FBI advisory highlights that malicious actors are using these agentic offensive frameworks with increasing frequency across financial services, government, technology, defense, energy, healthcare, manufacturing, and telecommunications sectors [[4](#ref-4)].

Security teams should also monitor for anomalous AI-driven activity, such as unusual volumes of API calls or token usage that may indicate an automated agent probing their networks. Given that Artex relies on external LLMs, defenders might look for traffic patterns associated with known AI providers or unusual outbound connections during reconnaissance phases. The Cybersecurity and Infrastructure Security Agency has noted that these tools replace manual hacker work, making it possible to attack multiple networks in a short period [[8](#ref-8)]. Therefore, isolation of critical assets and rigorous access controls remain essential to limit lateral movement once an initial breach occurs.

## What remains unknown

While US officials suspect hackers linked to China are behind the breaches of the CIA, FBI, and other agencies, definitive public attribution has not been formally confirmed by the CIA or FBI regarding the specific use of Artex in the intelligence community breach [[1](#ref-1)]. The exact scope of data exfiltration from the FBI's National Crime Information Center and the Department of Agriculture remains unclear, with officials still determining whether any sensitive data was stolen [[8](#ref-8)]. Additionally, while the VAPOR PANDA campaign is well-documented, it is not yet clear if the same group was responsible for the breaches of US government networks or if other actors linked to China independently adopted Artex for those intrusions [[3](#ref-3)]. The full extent of the European Commission's compromise and the specific motivations behind that attack also remain under investigation [[5](#ref-5)].
## References

1. <a id="ref-1"></a>[CIA Cyberattack: ARTEX AI Tool Suspected in Intelligence Breach](https://techgenyz.com/cia-cyberattack-unclassified-osint-2026/), techgenyz.com
2. <a id="ref-2"></a>[AI Tools Suspected in Intrusion on CIA and ODNI Networks - Gadget Review](https://www.gadgetreview.com/ai-tools-suspected-in-intrusion-on-cia-and-odni-networks), gadgetreview.com
3. <a id="ref-3"></a>[China-Linked Hackers Target FBI, CIA Networks Using AI-Powered Tool Artex: Report](https://www.republicworld.com/global-news/china-linked-hackers-target-fbi-cia-networks-using-ai-powered-tool-artex-report-2026-12-05-142569), republicworld.com
4. <a id="ref-4"></a>[What is ARTEX, the AI-powered tool linked to recent cyberattacks?](https://www.thedailystar.net/news/technology/news/what-artex-the-ai-powered-tool-linked-recent-cyberattacks-4332471), thedailystar.net
5. <a id="ref-5"></a>[European Commission confirms cyberattack, says hackers used AI tool](https://therecord.media/european-commission-confirms-cyberattack-using-ai), therecord.media
6. <a id="ref-6"></a>[China Hacked 200 Organizations in 11 Days: One Human, AI Agents in Command](https://www.techtimes.com/articles/329874/20261102/china-hacked-200-organizations-11-days-one-human-ai-agents-command.htm), techtimes.com
7. <a id="ref-7"></a>[China-linked hackers used AI tool Artex to breach US agencies, NYT reports](https://thenextweb.com/news/artex-hackers-china-cia-fbi-breaches-nyt), thenextweb.com
8. <a id="ref-8"></a>[AI Hacking Tool 'Artex' Breached CIA, FBI? US Authorities Point to China-Linked Group](https://finance.biggo.com/news/a48c4ba1-6958-4c67-899a-dc4ae152e4a5), finance.biggo.com
9. <a id="ref-9"></a>[CIA Hacked: US Spy Agencies Face AI Cyberattack As Artex Tool Raises China Fears](https://www.outlookindia.com/international/us-cyberattack-2026-cia-hacked-us-intelligence-agencies-data-breach-nga-odni-artex-ai-hacking-tool-china-cyber-threat), outlookindia.com

## Related articles

- [Hackers Breached U.S. Intelligence Agencies With a Tool Anyone Can Still Find Online](https://redoracle.com/News/hackers-breached-us-intelligence-agencies-with-a-tool-anyone-can-still.html)
- [Nvidia's H20 Export License Win Sparks Debate and Growth](https://redoracle.com/News/Nvidia-H20-Export-License-Win-Spark-Debate-Growth.html)
- [Cybersecurity Conflict China Accuses US of Advanced Attacks](https://redoracle.com/News/Cybersecurity-Conflict-China-Accuses-US-of-Advanced-Attacks.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "An AI tool called Artex can automate cyberattacks. Hackers tied to China are suspected of using it on CIA, FBI networks",
  "datePublished": "2026-12-06",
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
