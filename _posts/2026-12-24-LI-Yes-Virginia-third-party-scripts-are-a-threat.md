---
layout: default
title: "Yes, Virginia, third-party scripts are a threat."
date: 2026-12-24
categories: security
image: /assets/images/LI-Yes-Virginia-third-party-scripts-are-a-threat/cover.jpg
description: "QuickFetch tampered with a script Barnes & Noble trusted. Who approves the version your customer's browser runs tomorrow?"
---

# Yes, Virginia, third-party scripts are a threat.

![The World Wide Post shows Santa eyeing his laptop, credit card in hand, beside an editorial about third-party scripts.]({{ "/assets/images/LI-Yes-Virginia-third-party-scripts-are-a-threat/cover.jpg" | relative_url }})

*Illustration generated with ChatGPT, inspired by The New York Sun's "Yes, Virginia" editorial.*

Just ask Fandango, Gap, Spectrum, Lowe's, and Barnes & Noble. They're among the dozens of businesses QuickFetch has targeted.

Take Barnes & Noble. Its website loads JavaScript from Clarip, a highly trusted (by necessity, not necessarily by choice) consent management vendor. On December 21, QuickFetch tampered with two scripts hosted by Clarip. Barnes & Noble used one of them.

The group's skimmers can grab payment details at checkout and send them out via WebRTC. Suddenly, your customer's credit card could be pwned.

I raised this issue last month in [They Opened the Gate. Malicious JavaScript Rode In.]({% post_url 2026-11-23-LI-They-Opened-the-Gate-Malicious-JavaScript-Rode-In %})

One associate reached out.

> "Doesn't happen all that often, though."

That may have been true.

One of my 2027 predictions? Given the speed of automated attacks, this sort of attack will become much more common.

Why?

Because the inputs are dynamic. There are times third-party scripts really do need to run in your page's execution context. And the vendor will insist on hosting and frequently updating those scripts.

You reviewed the script yesterday. Who reviewed the one your customer's browser just ran?

You'd better tighten up your Content Security Policy (CSP) and monitor what those scripts do at checkout. CSP's `connect-src` directive doesn't block WebRTC. If you're only watching HTTP requests, you could miss the theft.

Just sayin'.

Happy New Year!

## References

- [Sansec, QuickFetch supply chain attacks, December 22, 2026](https://sansec.io/research/quickfetch-supply-chain-attacks)
- [BleepingComputer, QuickFetch and payment card theft, December 23, 2026](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)

#Cybersecurity #AppSec #SoftwareSupplyChain #ThirdPartyRisk #WebSecurity
