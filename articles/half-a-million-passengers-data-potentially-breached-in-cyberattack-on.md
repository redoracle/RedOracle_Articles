---
title: "Half a million passengers' data potentially breached in cyberattack on budget airliners"
date: "2026-12-13"
description: "Half a million passengers' data potentially breached in cyberattack on budget airliners"
tags: ["data", "apexx", "breach", "jet2", "passengers", "over", "affected", "wizz", "airlines", "passenger"]
schema-type: "NewsArticle"
---

![Half a million passengers' data potentially breached in cyberattack on budget airliners](https://storage.googleapis.com/red_articles/half-a-million-passengers-data-potentially-breached-in-cyberattack-on.avif)

# Half a million passengers' data potentially breached in cyberattack on budget airlines

## At a glance

Three major European budget airlines have confirmed cybersecurity incidents affecting more than 575,000 passengers in total [[3](#ref-3)]. The breaches involve two distinct attack vectors targeting different parts of the airline digital ecosystem. Ryanair and Jet2 were compromised through a shared third party payment processor called APEXX Global, while Wizz Air experienced a separate intrusion involving account credentials [[1](#ref-1)]. Ryanair reported that personal details belonging to 500,000 customers were exposed [[1](#ref-1)]. Jet2 confirmed that information for 75,000 customers was affected in the same APEXX incident [[4](#ref-4)]. Wizz Air disclosed that an unauthorized party accessed customer email addresses and password hashes in an unrelated breach [[2](#ref-2)]. Payment processing through APEXX has been suspended for Ryanair transactions pending full resolution of the security incident [[1](#ref-1)]. These events occur during a period of heightened cybersecurity alerts across government and corporate sectors globally [[1](#ref-1)].

## What happened

The primary incident involves a breach at APEXX Global, a third party payment platform used by multiple carriers. Ryanair disclosed on Friday that names, contact details, and booking reference numbers for 500,000 passengers were compromised when systems at APEXX were breached [[1](#ref-1)]. The airline stated it is notifying all affected customers and implementing measures to protect bookings from unauthorized interference [[4](#ref-4)]. As an immediate containment measure, APEXX stopped processing any Ryanair payments until the security concerns are fully addressed [[2](#ref-2)]. This suspension remains in effect pending complete resolution of the incident [[1](#ref-1)].

British low cost carrier Jet2 was also impacted by the same breach at the payment processor. Information belonging to approximately 75,000 Jet2 customers was reportedly compromised [[2](#ref-2)]. While the majority of exposed data consisted of personal identifiers and booking references, payment card details were accessed in 23 specific cases [[4](#ref-4)]. APEXX acknowledged the security incident affecting part of its systems and stated that the breach had been quickly identified and contained [[2](#ref-2)]. The company did not provide further technical specifics regarding the initial access vector or the duration of unauthorized access before detection.

In a completely separate incident, Hungary based Wizz Air reported a different type of compromise. An unauthorized third party gained access to customer email addresses and password hashes associated with airline accounts [[1](#ref-1)]. Password hashes are strings of characters generated from customer passwords through cryptographic functions. Wizz Air explicitly stated that no payment information was affected in this breach [[4](#ref-4)]. The airline described the actor as an unverified third party, distinguishing this event from the APEXX related compromises affecting Ryanair and Jet2 [[4](#ref-4)].

These disclosures come amid a broader wave of cyberattacks targeting public institutions and private companies. Recent weeks have seen attacks against government departments and organizations worldwide, including entities in Canada, Greece, and the United Kingdom [[1](#ref-1)]. The governor of Maryland declared a state of emergency due to cyberattacks forcing shutdowns of government web portals across U.S. states [[1](#ref-1)]. Other major corporations, including Nestle and LG Energy Solution, have also reported cybersecurity incidents recently [[2](#ref-2)]. Nestle announced an investigation after a hacking group claimed to have stolen company data and demanded an $80 million ransom [[2](#ref-2)]. Patients of the Boots online doctor service were informed their health information may have been accessed, and UK investment platform Hargreaves Lansdown revealed a breach following similar incidents at wealth managers Rathbones and Saltus [[3](#ref-3)].

## Why it matters

The scale of these breaches highlights systemic risks inherent in modern aviation infrastructure. Airlines increasingly rely on extensive digital networks and third party service providers to handle vast volumes of sensitive passenger information [[2](#ref-2)]. When a single payment processor like APEXX serves multiple carriers, a vulnerability in that shared system creates a cascade effect. One compromise can expose data across multiple organizations simultaneously. This concentration risk is difficult to mitigate because airlines cannot easily replace critical payment infrastructure without significant operational disruption.

The distinction between the two incidents illustrates different threat profiles facing the industry. The APEXX breach exposed booking references and contact details, which could enable targeted phishing campaigns or social engineering attacks against travelers. Booking reference numbers combined with passenger names can sometimes be used to modify or cancel reservations if additional authentication controls are weak. The exposure of payment card details for 23 Jet2 customers represents direct financial fraud risk, though the limited number suggests either effective segmentation within the payment environment or partial attacker access [[4](#ref-4)].

The Wizz Air incident presents different concerns. Email addresses paired with password hashes create opportunities for credential stuffing attacks. If customers reuse passwords across services, attackers can test these hashes against other platforms. Even without plaintext passwords, the combination of email and hash confirms valid account existence and provides material for offline cracking attempts. The fact that payment data remained untouched suggests the attacker either targeted account credentials specifically or lacked access to payment systems due to network segmentation [[4](#ref-4)].

These incidents underscore growing corporate vulnerabilities in an era where artificial intelligence may accelerate attack capabilities. Governments and companies have escalated warnings about cybersecurity risks fueled by AI [[1](#ref-1)]. Cybersecurity experts warn that these tools could increase both the frequency and sophistication of attacks against critical infrastructure [[4](#ref-4)]. The aviation sector faces particular scrutiny because disruptions affect not just data confidentiality but potentially travel logistics for hundreds of thousands of people.

The timing compounds concern. Manchester Airport Group reported a cyber security incident in August affecting approximately 8.7 million customers across Manchester Airport, London Stansted, and East Midlands Airport [[3](#ref-3)]. That incident forced the company to confirm that passenger safety and aviation security had not been compromised [[3](#ref-3)]. The recurrence of breaches across multiple aviation entities within months suggests the sector remains a high value target. Fashion retailers, healthcare technology firms, supermarkets, and luxury brands have all reported breaches recently, indicating this is not isolated to aviation but part of a wider pattern of corporate compromise [[3](#ref-3)].

For affected passengers, the practical implications vary by airline and breach type. Ryanair customers should monitor communications regarding booking protection measures and remain vigilant for suspicious activity related to their reservations. Jet2 customers whose payment details were accessed face potential fraudulent charges requiring card replacement and credit monitoring. Wizz Air users should assume their password hash may be subject to offline cracking and update credentials on any service where they reused the same password. The airline's confirmation that payment data was unaffected provides some reassurance, but account takeover risk remains real.

## Technical details

The APEXX Global breach demonstrates the security challenges of integrated payment ecosystems. Third party payment processors sit between merchants and financial networks, handling transaction authorization, settlement, and tokenization. When these platforms are compromised, attackers gain access to transaction metadata even if primary account numbers are tokenized or encrypted. The exposure of booking reference numbers alongside personal identifiers suggests the breach affected application layer databases rather than isolated payment vaults. APEXX stated the incident was quickly contained, implying detection and response procedures functioned, but the company has not disclosed whether the containment involved system isolation, credential rotation, or infrastructure rebuilds [[1](#ref-1)].

Ryanair's decision to suspend all payment processing through APEXX represents a significant operational tradeoff. Payment processors are deeply integrated into booking flows, refund systems, and ancillary revenue collection. Suspending this integration protects customers from further exposure but disrupts revenue collection and customer service operations. The airline's statement that APEXX is not processing any Ryanair payments pending full resolution indicates the suspension is comprehensive rather than selective [[4](#ref-4)]. This approach prioritizes security over continuity but requires alternative payment arrangements or acceptance of transaction delays.

The Wizz Air breach involving password hashes raises questions about hashing algorithms and storage practices. Modern security standards recommend memory hard functions like Argon2 or bcrypt with appropriate work factors to resist GPU accelerated cracking. Legacy systems sometimes use faster algorithms like SHA-256 or MD5, which allow attackers to test billions of guesses per second. The source materials do not specify which algorithm Wizz Air uses or whether salts were applied correctly. The term "password hashes" indicates some form of one way transformation was applied, distinguishing this from plaintext password exposure [[1](#ref-1)]. However, hash strength varies enormously, and weak implementations can be reversed in hours using commodity hardware.

Email address exposure enables reconnaissance beyond the breached platform. Attackers can correlate emails with data from other breaches to build comprehensive victim profiles. When combined with booking references from the APEXX breach (though affecting different airlines), attackers could theoretically cross reference travel patterns with account credentials. There is no evidence in the available sources that such correlation has occurred, but the temporal proximity of these incidents creates opportunity for actors who obtain datasets from multiple breaches.

The broader context includes recent attacks against government infrastructure and critical services. The declaration of emergency in Maryland and offline status of UK welfare portals demonstrate that cyberattacks now routinely disrupt essential services [[1](#ref-1)]. Security researchers have published immigration data from multiple countries, and patients have been notified of health record exposure [[3](#ref-3)]. These incidents share common characteristics: reliance on interconnected systems, delayed detection, and cascading impact across dependent organizations. The aviation breaches fit this pattern, where third party dependencies create attack surface that individual organizations cannot fully control through internal security measures alone.

Detection and notification timelines remain unclear from available sources. Ryanair disclosed the breach on Friday, but the date of initial compromise is not specified [[1](#ref-1)]. APEXX described the incident as recently identified and quickly contained, suggesting a relatively short dwell time, but without forensic detail this characterization cannot be independently verified [[1](#ref-1)]. Wizz Air similarly lacks timeline specificity. In breach analysis, dwell time often matters more than disclosure speed for assessing actual harm. Longer unauthorized access periods typically correlate with greater data exfiltration and deeper lateral movement. The absence of this information prevents accurate risk assessment beyond the confirmed data types and victim counts.
## References

1. <a id="ref-1"></a>[Data Breach Hits 3 European Airlines, Over 500,000 Impacted; Passenger Information Compromised](https://www.timesnownews.com/world/europe/data-breach-hits-3-european-airlines-over-500000-impacted-passenger-information-compromised-article-156663634), timesnownews.com
2. <a id="ref-2"></a>[Over 5 lakh passengers hit as 3 European airlines suffer cyberattacks](https://www.nationalheraldindia.com/international/over-5-lakh-passengers-hit-as-3-european-airlines-suffer-cyberattacks), nationalheraldindia.com
3. <a id="ref-3"></a>[Ryanair and Jet2 hit by data breach involving 575,000 passengers](https://www.dailypost.co.uk/news/north-wales-news/ryanair-jet2-hit-data-breach-35047660), dailypost.co.uk
4. <a id="ref-4"></a>[Airline data breaches expose passenger information in separate cyberattacks](https://www.thenews.com.pk/latest/1427418-airline-data-breaches-expose-passenger-information-in-separate-cyberattacks), thenews.com.pk


<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NewsArticle",
  "headline": "Half a million passengers' data potentially breached in cyberattack on budget airliners",
  "datePublished": "2026-12-13",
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
