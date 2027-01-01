---
layout: post
title: "Does attribution matter"
categories: analysis
---

One thing that I come across time and time again in my work and research is attribution - that is, *who* is doing the bad thing that is being done. A recent example being the fridges incident in my previous post - there were lots of outlets hypothesising it was Russia or Iran or *insert actor X here*. But, more often than not, I read these reports and think "OK, great, it's those guys... now what?" Does that attribution really mean anything outside of media clickbait, finger-pointing, and name-blaming? Is there any material significance to it? Do I really care? (*Hint: the answer is usually no*).

## Types of attribution

Google/Mandiant put out [a pretty good blog post](https://cloud.google.com/blog/topics/threat-intelligence/trade-offs-attribution) a few years ago outlining the different types of attribution and what they mean. To summarise:
* **Tactical attribution** - clustering related indicators (IP addresses, domain names etc.)
* **Operational profiling** - extrapolating characteristics from the tactical attribution clusters (“a loosely-affiliated group of mostly amateur individuals” or “a coordinated group of criminals with access to sophisticated tools”)
* **Strategic attribution** - actual identity of the threat actor(s) (name/country etc.)

They also provided a handy diagram for a more visual explanation:

![Attribution tier pyramid](/assets/images/google-attribution-pyramid.png)
Source: https://cloud.google.com/blog/topics/threat-intelligence/trade-offs-attribution

The post then goes on to explain the differences in challenges and resources required for each tier, and the potential tradeoffs of each. While this is clearly aimed at organisations, it is still an interesting read as it discusses confidence levels of intelligence and how public threat intelligence reporting is affected by it (*although clearly low confidence levels don't stop mainstream media spreading any inklings of attribution to the masses*).

## What do we gain from attribution?

In my opinion, not much. It sells clicks.

Individuals or even organisations can't affect or influence the intent of the threat actor, so knowing who it is doesn't really give us much to do. 

One caveat to this, admittedly, is that different countries *typically* use different tactics in cyber attacks, so knowing which country is conducting an attack can allow us to bolster specific defenses against those tactics. I've made a nifty table below of the big four and their typical fingerprints:

|             | Russia | China | North Korea | Iran |
| ------------ | ------ | ----- | -----| ----- | 
| **Primary goal**| Coercion, political leverage, loud disruption | Strategic intelligence, long-term espionage, supply-chain/tech advantage | Regime financing, sanctions evasion, and stealth espionage | Asymmetric retaliation, regional deterrence, and military targeting support |
| **Signature tactics** | Grid/infrastructure attacks, leak-and-disrupt ops | "Living off the land" persistence, telecom/supply-chain access | Crypto heists, ransomware, front companies, overseas IT deployments | Wipers, exposed critical infrastructure exploitation, hack-and-leak, DDoS swarms |

So, for example, if an attack has been attributed to Russia, we would expect noisy activity as they don't really care about being stealthy, so we can look in activity logs for said noisy activity. From a governmental perspective, we can also rapidly deploy countermeasures on important critical infrastructure to limit exposure and impact.

The problem with this, however, is the keyword "*typically*". Just because different regions have used their techniques previously, doesn't necessarily mean they will follow the same patterns going forwards. Sure, we often see tried and tested methods per region because it works for them, and if it ain't broke, don't fix it. But that's not really reliable - all it takes is one of them to do things slightly differently and this all comes falling down.

## Attribution in the age of AI

I stumbled upon [this research paper by Shaunt Der-Grigorian](https://www.sans.edu/cyber-research/operational-value-adversary-attribution-intelligence-evaluating-effectiveness-against-static-adaptive-threats) on the value of attribution against static/adaptive (AI) threats. They set up a lab environment with some adversary emulation and an AI framework on the attacker side, and a dedicated Security Operations Center (SOC) on the defender side, alongside some attribution-informed detection rules based on tactics used by the adversary being emulated as seen in public reporting.

Der-Grigorian found that, with attribution-informed detections enabled, and in a static (non-AI) attack, significant improvements were seen from the baseline, consistently reducing the time-to-detect and time-to-respond while also reducing adversary impact.

However, in the adaptive (AI) attack, while time-to-detect and time-to-respond were still reduced, the adversary was still able to carry out its objectives by using techniques outside the scope of the public reporting, exposing limitations when the actor moves away from the *typical*.

## What does this mean?

Like I've said before, the **who** isn't nearly as important as the **how**. 

If threat actors are attacking vulnerable devices exposed to the internet, why would it matter who's behind it? Patch the devices, and it defends against anyone, not one particular actor.

If a threat actor is targeting you via phishing/social engineering, it doesn't matter who it is, all that matters is your response - if you don't engage, the attack fails, problem solved.

Ultimately, obsessing over the nameplate of an attack, fueled largely by news cycles looking for a headline, is an expensive distraction. Stop worrying about who the media says is knocking on the door, and just make sure your locks work.

If you are able to protect yourself, your business, your whatever, against **all** threats, why would particular threats matter?
