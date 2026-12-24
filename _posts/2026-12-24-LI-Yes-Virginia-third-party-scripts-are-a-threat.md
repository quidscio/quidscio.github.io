---
layout: default
title: '"Yes, Virginia, third-party scripts are a threat."'
date: 2026-12-24
categories: security
image: /assets/images/LI-Yes-Virginia-third-party-scripts-are-a-threat/cover.jpg
description: "Just ask customers of dozens of retailers, including Fandango, Gap, Spectrum, Lowe's, and Barnes & Noble."
---

# \"Yes, Virginia, third-party scripts are a threat.\"

![The World Wide Post shows Santa eyeing his laptop, credit card in hand, beside an editorial about third-party scripts.]({{ "/assets/images/LI-Yes-Virginia-third-party-scripts-are-a-threat/cover.jpg" | relative_url }})

*Illustration generated with ChatGPT, inspired by The New York Sun's "Yes, Virginia" editorial.*

Just ask customers of dozens of retailers, including Fandango, Gap, Spectrum, Lowe\'s, and Barnes & Noble. In one QuickFetch attack version, a highly trusted (by necessity, not necessarily by choice) consent management platform vendor, [clarip.ip](http://clarip.ip), dynamically inserts scripts into your retail site. Somehow, malicious actors insert code to skim payment info and transmit via WebRTC. Suddenly, your customer\'s payment details or anything else are pwned.

I had raised this earlier as a problem: [They Opened the Gate. Malicious JavaScript Rode In.]({% post_url 2026-11-23-LI-They-Opened-the-Gate-Malicious-JavaScript-Rode-In %}) One associate reached out: \"Doesn\'t happen all that often, though.\" That may have been true. Under our new extreme velocity of automated attacks, one of my 2027 predictions is that this sort of attack will become much more common. Why?
{: style="overflow-wrap: anywhere;"}

Because the inputs are dynamic. There are times scripts really do need to run in your DOM\'s root. And the vendor will insist on hosting and frequently updating their scripts. In that case, you\'d better tighten up your CSP directives and monitoring.

Just sayin\'.

Happy New Year!

Refs (@Sansec and @BleepingComputer):<br>
<https://sansec.io/research/quickfetch-supply-chain-attacks><br>
<https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards>
{: style="overflow-wrap: anywhere;"}

#Cybersecurity #AppSec #SoftwareSupplyChain #ThirdPartyRisk #WebSecurity
