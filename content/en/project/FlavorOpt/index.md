---
title: "FlavorOpt"
subtitle: "Finding a preferred flavor by comparing each bite with the memory of the last"
date: 2026-12-18T18:34:08+09:00
tags: [Food, Fabrication]
authors:
  - Yamato Miyatake
  - Yuki Koyama
  - Parinya Punpongsanon
venue_label: "Accepted at"
presented: ["ACM CHI 2027 (Paper)"]
image:
  alt_text: "A star-shaped bite of mashed potato on the print bed beneath the seasoning nozzles."
---

Once you eat a sample, tasting it again requires another portion. **FlavorOpt** asks whether you can find a flavor you prefer by comparing each new bite with your memory of the preceding one.

A 3D food printer prepares a bite of mashed potato about every three minutes. Starting with the second bite, you tell FlavorOpt whether you preferred that bite or the one before it. FlavorOpt uses preferential Bayesian optimization to adjust the balance of sweetness, saltiness, sourness, bitterness, and umami for the next bite.

![A participant uses a phone to choose between the current bite and the previous one.](preference.webp)

In a blind tasting immediately after the session, **14 of 18 participants** preferred the final recipe to the one they had chosen at the start. A follow-up could not establish whether that preference lasted.

[Accepted to ACM CHI 2027]({{< relref "/news/flavoropt-chi-2027" >}})
