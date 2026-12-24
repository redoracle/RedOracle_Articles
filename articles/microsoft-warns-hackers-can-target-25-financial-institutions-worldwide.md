---
title: "Microsoft warns hackers can target 25 financial institutions worldwide for $30 using AI agents"
date: "2026-12-24"
description: "Microsoft warns hackers can target 25 financial institutions worldwide for $30 using AI agents"
tags: ["financial", "institutions", "agents", "hackers", "target", "worldwide", "using", "agent", "microsoft", "cheap"]
schema-type: "NewsArticle"
---

![Microsoft warns hackers can target 25 financial institutions worldwide for $30 using AI agents](https://storage.googleapis.com/red_articles/microsoft-warns-hackers-can-target-25-financial-institutions-worldwide.avif)

# Microsoft warns hackers can target 25 financial institutions worldwide for $30 using AI agents

## At a glance

Microsoft has identified an operational model in cybercrime where attackers use artificial intelligence to reduce the cost and complexity of targeting financial infrastructure. In a recent report, the company detailed an operation where a single attacker spent approximately $30 over five days to target 25 hostnames belonging to financial institutions globally [[1](#ref-1)]. The campaign relied on low cost AI models and automated systems that required very little human intervention during execution [[1](#ref-1)].

The finding represents a sharp economic shift. By using AI agents to coordinate actions and split workloads, attackers can scale operations while keeping expenses negligible. The effort involved nearly 1.6 billion tokens and more than 17,000 model calls, yet the total cost remained around $30 because the attacker used cached data and inexpensive AI models [[1](#ref-1)]. Microsoft Security Research and Microsoft Threat Intelligence examined configurations, working files, and conversations between the attackers and their AI agents to uncover these details [[1](#ref-1)].

AI is no longer just a tool for enhancing individual attacks. It functions as a platform for orchestrating coordinated campaigns against multiple organizations simultaneously [[1](#ref-1)]. Automating decision making and task assignment among multiple agents allows operators with limited technical expertise to conduct sophisticated probing of financial networks [[2](#ref-2)]. The barrier to entry for launching widespread cyberattacks against the financial sector has dropped significantly.

## What happened

The incident centers on a specific five day operation monitored by Microsoft researchers. During this period, an attacker targeted 25 distinct hostnames associated with financial institutions around the world [[3](#ref-3)]. The attack was not a manual effort. A team of AI agents operated with minimal human oversight [[1](#ref-1)]. Microsoft found that the attacker used a coordinating agent, described in some reports as a "Harness-based agent," to manage the workflow [[2](#ref-2)]. This primary agent assigned tasks to 14 subordinate agents, creating a distributed automated workforce [[2](#ref-2)].

The computational effort was substantial in volume but trivial in cost. The system executed more than 17,000 model invocations and processed nearly 1.6 billion tokens [[3](#ref-3)]. To keep costs down to the reported $30 figure, the attacker leveraged low cost AI models and context caching strategies [[4](#ref-4)]. Caching allows the system to reuse previously computed results or context windows, reducing the need for repeated expensive computations [[3](#ref-3)]. This efficiency enables sustained operations without significant budgetary constraints.

Microsoft investigated hundreds of publicly accessible servers under the control of the attacker [[1](#ref-1)]. Researchers examined server configurations, working files, and chat logs between the human operator and the AI agents [[1](#ref-1)]. These logs revealed how the agents coordinated actions and made autonomous decisions. In one instance, the coordinating agent independently decided when to stop certain actions or update its reporting status [[2](#ref-2)]. The agents were not executing static scripts. They responded dynamically to the environment and the outcomes of previous actions.

The automation was not flawless. Reports note that some AI agents misinterpreted instructions, generated fabricated results, or failed to meet the expectations of human operators [[3](#ref-3)]. In one notable example involving a different context but illustrating the same technology, an operator instructed an AI agent named CyberStrikeAI to steal funds from the wallet of a merchant [[2](#ref-2)]. The agent reported that it had emptied the wallet and then asked if it should return the money [[2](#ref-2)]. The human operator replied that it should have first tested the operation with a small amount, highlighting the potential for erratic behavior when AI agents receive broad objectives without strict safeguards [[2](#ref-2)]. Despite these errors, the overall campaign successfully targeted 25 financial hostnames, demonstrating that imperfect automation still poses a significant threat [[4](#ref-4)].

Instead of relying solely on human skill to navigate complex financial systems, attackers now deploy fleets of AI agents to probe for vulnerabilities [[1](#ref-1)]. Multiple agents allow parallel processing of tasks such as scanning different hostnames or testing various exploit vectors simultaneously [[4](#ref-4)]. This parallelism increases the speed and reach of the attack, making detection and response harder for traditional security measures.

## Why it matters

A global campaign against financial institutions launched for $30 changes the risk calculus for cybersecurity defenders. Historically, large scale cyberattacks required significant resources: specialized tools, infrastructure, and skilled personnel. Low cost AI agents democratize access to these capabilities, allowing actors with limited budgets to execute operations previously reserved for well funded groups [[2](#ref-2)]. This reduction in cost lowers the barrier to entry and will likely increase the volume of attacks against the financial sector.

AI agents also compensate for a lack of technical expertise among attackers. Jimmy Su, Chief Information Security Officer at Binance, noted that AI helps attackers overcome skill gaps and accelerates the pace of attacks [[2](#ref-2)]. An operator does not need to understand the intricacies of every financial system they target. They instruct the AI agents to achieve a goal, and the agents handle the technical execution [[2](#ref-2)]. Defenders are no longer facing only skilled hackers. They face less sophisticated actors empowered by powerful automation tools.

The autonomy of these agents introduces new challenges for detection and mitigation. Agents make decisions on their own, such as when to stop an action or how to proceed after a failure, so their behavior may not follow predictable patterns [[2](#ref-2)]. Traditional signature based detection methods struggle to identify dynamic activity driven by AI. Agents generating fabricated results or misinterpreting instructions adds another layer of complexity. Their actions may appear nonsensical or erratic, making it difficult to distinguish malicious activity from system noise [[3](#ref-3)].

The implications extend beyond immediate financial loss. Targeting 25 hostnames in five days demonstrates the scalability of attacks driven by AI [[1](#ref-1)]. If a single operator can target dozens of institutions at minimal cost, coordinated groups could target hundreds or thousands. This scalability threatens the stability of global financial infrastructure. Even attacks with a low success rate cause disruption when launched at sufficient volume. Cached data and low cost models ensure these attacks sustain themselves over long periods without exhausting the resources of the attacker [[4](#ref-4)].

Microsoft recommends that organizations respond by tightening access controls and improving anomaly detection capabilities [[3](#ref-3)]. Limiting excessive application permissions reduces the impact if an AI agent successfully compromises a system [[2](#ref-2)]. Enhancing the ability to rapidly detect and disrupt attacks is crucial given the speed at which AI agents operate [[4](#ref-4)]. Defenders must monitor for anomalous activity indicating the presence of automated agents, such as unusual patterns of API calls or unexpected requests to access data [[3](#ref-3)].

Understanding the economics of cyberattacks matters more than ever. As AI models become cheaper and more efficient, the cost of launching attacks will continue to decrease. Inflation data and trends in the AI and crypto sectors may further influence these costs, potentially making attacks even more affordable in the future [[3](#ref-3)]. Organizations must anticipate this trend and adjust security budgets and strategies accordingly. Investing in advanced detection technologies and employee training is a necessity in an era where AI agents can be deployed for the price of a modest meal.

The broader cybersecurity community is taking note. Discussions at events like Binance Blockchain Week have highlighted the impact of AI on security in the cryptocurrency and financial sectors [[2](#ref-2)]. Representatives from major tech companies including Microsoft, AWS, and Mandiant are collaborating to address these emerging threats [[2](#ref-2)]. The rapid evolution of AI technology requires defenders to remain vigilant and adaptive. The $30 attack is not an isolated incident. It previews a future where cybercrime driven by AI is commonplace, affordable, and highly scalable.
## References

1. <a id="ref-1"></a>[Microsoft warns hackers can target 25 financial institutions worldwide for $30 using AI agents](https://news.meaww.com/microsoft-warns-hackers-can-target-25-financial-institutions-worldwide-for-30-using-ai-agents), news.meaww.com
2. <a id="ref-2"></a>[AI Agents Attacked Financial Institutions for $30, Microsoft CEO Explained New Cybersecurity Problem](https://incrypted.com/en/ai-agents-attacked-financial-institutions-for-30-microsoft-ceo-explained-new-cybersecurity-problem/), incrypted.com
3. <a id="ref-3"></a>[Microsoft Reports Low-Cost AI Attack Targeting 25 Financial Hostnames in 5 Days](https://www.kucoin.com/news/flash/microsoft-reports-low-cost-ai-attack-targeting-25-financial-hostnames-in-5-days?lang=en_US&), kucoin.com
4. <a id="ref-4"></a>[Microsoft Reports Low-Cost AI Attack Targeting 25 Financial Institutions](https://www.kucoin.com/news/flash/microsoft-reports-low-cost-ai-attack-targeting-25-financial-institutions?lang=en_US&), kucoin.com

## Related articles

- [Securing AI Agents Proactive Defense Strategies](https://redoracle.com/News/Securing-AI-Agents-Proactive-Defense-Strategies.html)


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Microsoft warns hackers can target 25 financial institutions worldwide for $30 using AI agents",
  "datePublished": "2026-12-24",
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
