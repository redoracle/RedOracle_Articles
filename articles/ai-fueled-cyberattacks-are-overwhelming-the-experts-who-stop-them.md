---
title: "AI-fueled cyberattacks are overwhelming the experts who stop them"
date: "2026-12-19"
description: "AI-fueled cyberattacks are overwhelming the experts who stop them"
tags: ["hackers", "speed", "artex", "machine", "cyberattacks", "2026", "attacks", "specific", "automated", "enables"]
schema-type: "NewsArticle"
---

![AI-fueled cyberattacks are overwhelming the experts who stop them](https://storage.googleapis.com/red_articles/ai-fueled-cyberattacks-are-overwhelming-the-experts-who-stop-them.avif)

# AI fueled cyberattacks overwhelm defenders as intrusion speed drops to seconds

## At a glance

The cybersecurity landscape shifted dramatically in the latter half of 2026, marked by an unprecedented acceleration in how quickly adversaries compromise enterprise environments. The industry witnessed a 91 fold growth in AI enabled cyber intrusions between July and November 2026 alone [[3](#ref-3)]. This surge represents more than a volume increase; it signals a fundamental change in operational velocity. The average time required for a cybercriminal to access a target collapsed from 29 minutes in 2025 to just 27 seconds in 2026 [[3](#ref-3)]. In specific instances involving AI assistance, the entire campaign, from initial target selection to gaining high level administrative access, now takes less than three hours [[3](#ref-3)]. These metrics indicate that human led defense teams face an operational environment where the window to detect, decide, and respond has narrowed beyond the capacity of traditional workflows.

## What happened

Between July and November 2026, the industry observed a massive spike in the usage of artificial intelligence to automate offensive operations. This was not a theoretical increase in capability but a realized shift in active campaigns targeting critical sectors. According to data from CrowdStrike, AI enabled cyber intrusions grew 91 fold during this five month period [[3](#ref-3)]. Sophisticated frameworks designed to operate with minimal human intervention drive this explosion. One such framework, known as ARTEX, has become a primary tool for these accelerated attacks. Hackers use ARTEX to automate complex sequences against enterprise networks, cloud platforms, and identity systems [[1](#ref-1)]. Unlike legacy tools that require an operator to manually select and execute each step of an attack chain, ARTEX employs multiple AI agents to investigate targets, run security tools, interpret results, and autonomously determine the next course of action [[1](#ref-1)].

The impact of this automation appears in the drastic reduction of attack timelines. In 2025, an attacker typically needed 29 minutes to move from initial contact to accessing a target. By 2026, that average dropped to 27 seconds [[3](#ref-3)]. AI agents working at machine speed drive this compression of time, executing tasks far faster than any human analyst could match. Some AI assisted attacks have been documented to complete the full cycle from target selection to high level access in under three hours [[3](#ref-3)]. This speed allows threat actors to bypass traditional detection windows that rely on human analysis or slower, rule based automated responses.

Research published by the Google Threat Intelligence Group and Mandiant in late October 2026 provided concrete evidence of these capabilities in the wild. They identified ARTEX being used for Active Directory attacks, privilege escalation, cloud infrastructure reconnaissance, lateral movement, and preparation for data exfiltration [[1](#ref-1)]. Microsoft separately linked this framework to Storm 0940, a threat actor aligned with the Chinese state, noting its use in accelerating attacks involving compromised ConnectWise application credentials [[1](#ref-1)]. The framework enables attackers to move from stolen credentials to cloud privilege escalation and data theft in minutes, effectively stitching together disparate vulnerabilities into a coherent attack path without pause [[1](#ref-1)].

The scope of these activities extends across various high value targets. The FBI has warned that these tools help attackers target organizations worldwide, including banks, government agencies, and healthcare providers [[4](#ref-4)]. Specific incidents have included attacks against South Korean financial institutions and breaches linked to the ConnectWise Cloud Backup supply chain attack [[5](#ref-5)]. Automation allows adversaries to try several ways into a network simultaneously, increasing the probability of success even if individual vectors are partially defended [[4](#ref-4)]. When one request fails, AI agents can quickly adjust their approach and utilize newly discovered credentials within the same intrusion session [[5](#ref-5)].

Google's analysis highlights that while these tools currently trade some stealth for speed, leaving behind noisy traffic and clear code traces, they still achieve their objectives [[2](#ref-2)]. The agency noted that attackers use AI to shorten attack timelines and grow their operations, reaching a "critical inflection point" in cybercrime and espionage [[2](#ref-2)]. For the first time, investigators found attackers using AI to find and exploit flaws with no human in the loop, such as an "exploit_agent" that compares web software code before and after patches to write and run exploits autonomously [[2](#ref-2)]. This evolution suggests that the specific incidents seen today are merely the early stages of a broader trend toward fully autonomous offensive systems.

## Why it matters

The operational impact on cybersecurity professionals is severe. The core issue is an asymmetry in speed and scale that human defenders cannot overcome with current staffing levels and manual processes. Shane Buckley, CEO of Gigamon, described the situation as akin to bringing a knife to a gunfight [[3](#ref-3)]. Previously, the dynamic involved smart humans attacking networks and smart humans defending them, creating a reasonably fair fight where reaction times were comparable [[3](#ref-3)]. Today, hackers launch machine speed attacks against humans trying to protect the internet, creating a disparity that favors the aggressor [[3](#ref-3)]. As Buckley noted, this asymmetry means the side with the superior frontier model will win [[3](#ref-3)].

A global shortage of skilled personnel exacerbates this imbalance. A survey of more than 17,000 cybersecurity professionals revealed that nearly two thirds of organizations face a shortage of staff required to prevent and troubleshoot security issues [[3](#ref-3)]. There simply are not enough experts on the planet to manually monitor and respond to the volume and speed of AI driven intrusions [[3](#ref-3)]. When an attack unfolds in 27 seconds, a human analyst cannot realistically investigate the first alert before the attacker has already escalated privileges and moved laterally through the network [[1](#ref-1)]. The window to detect, decide, and respond has narrowed so dramatically that disruptions occur more frequently [[3](#ref-3)].

The FBI has recognized this threat and issued urgent warnings to the sector. In a December 2026 advisory, the bureau stated that AI assisted campaigns have targeted organizations worldwide since at least October, including government agencies, law enforcement, and operators of critical infrastructure [[5](#ref-5)]. The agency emphasizes that the speed at which automated agents connect these weaknesses changes the nature of the defense required [[1](#ref-1)]. A vulnerable public facing application might expose a credential, which an automated agent can immediately use to access a database or cloud storage account, find additional secrets, and grant access to administrative systems, all in a fraction of the time it takes a human to read a log entry [[1](#ref-1)].

To counter this, the FBI urges organizations to automate parts of their incident response. The bureau recommends setting up security tools to automatically revoke compromised credentials and isolate affected systems, rather than waiting for human approval [[5](#ref-5)]. This shift toward automated containment is necessary because human in the loop processes are too slow to stop machine speed attacks. The advisory also suggests replacing long lived credentials with short lived tokens and restricting access to admin panels to reduce the attack surface that AI agents can exploit [[5](#ref-5)]. Without these automated defenses, organizations risk being overwhelmed by the sheer velocity of modern intrusions. The consensus among experts is that the traditional model of human led defense is insufficient against adversaries who can scan, break in, and move through networks with very little human input [[2](#ref-2)].
## References

1. <a id="ref-1"></a>[Hackers Use ARTEX AI to Automate Enterprise Attacks at Machine Speed, Insights for Defenders](https://cybersecuritynews.com/artex-ai-automate-enterprise-attacks/), cybersecuritynews.com
2. <a id="ref-2"></a>[Google Reveals How Hackers Are Using AI Agents to Automate Real-World Cyberattacks](https://cybersecuritynews.com/fully-automated-ai-attacks/), cybersecuritynews.com
3. <a id="ref-3"></a>[Cybersecurity pros can't keep up with AI-powered attacks: "Like bringing a knife to a gunfight"](https://www.cbsnews.com/news/ai-cyberattacks-cybersecurity-experts-overwhelmed/), cbsnews.com
4. <a id="ref-4"></a>[Hackers Are Using AI to Speed Through Cyberattacks, FBI Warns](https://www.cnet.com/tech/services-and-software/hackers-artex-ai-cyberattacks-fbi-warning/), cnet.com
5. <a id="ref-5"></a>[FBI urges automated defenses against AI cyberattacks](https://www.bitdefender.com/en-us/blog/hotforsecurity/fbi-urges-businesses-to-automate-defenses-as-ai-speeds-up-cyberattacks), bitdefender.com


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "AI-fueled cyberattacks are overwhelming the experts who stop them",
  "datePublished": "2026-12-19",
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
