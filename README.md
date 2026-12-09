# A claims ledger for autonomous lab results

Consilience is a verifier for AI generated scientific claims. This repository publishes the results of a claims ledger for autonomous and high throughput labs: results from papers, databases and run logs, compared only when their measurement conditions make the comparison fair, with every refusal and its reason published.

**Independent work, not affiliated with or endorsed by Lila Sciences.**

Autonomous labs produce results faster than anyone can check them, and "same material, different numbers" disputes burn weeks.

## Results at a glance

- **A public lab dataset of 140,708 records.** In the 70,152-row test half, 5,131 rows ran past their own recorded instrument limit by more than 0.5 V, and 920 rows reported a physically impossible overpotential.
- **How much labs differ.** Nine labs measured the same material; the central range across them is 90.7 mV. A disagreement only counts above a stated threshold.
- **Finding real disagreements.** On disagreements planted in test data, all were found (n = 33). On data with no real disagreement, none were reported (0 of 1,228).
- **Public literature.** 34 claims from two openly accessible papers: 561 pairs set aside as not comparable, each with its reason, and 0 real disagreements left. About 3 result sentences in 100 state how the measurement was corrected, which is why public papers fall short.
- **A preregistered cross-field search** found 0 of 60 candidate pairs above the match bar. A true null, published as one.

Every result, with its n: [`results/RESULTS.md`](results/RESULTS.md).

## What this does not show

- The literature round rests on two accessible papers; the rest was paywalled.
- The full loop has run end to end only on synthetic data. It has not run on a live data stream.
- A refusal to compare is a published result, never a silent failure.

## Licence

Copyright (c) 2026 Anuja Khatri. All rights reserved. See [`LICENSE`](LICENSE). The authors' instrument data was never committed here.

Built with an AI coding assistant under the direction of Anuja Khatri, who reviewed and confirmed each decision.

Part of [Consilience](https://theconsilience.io), a verifier for AI generated scientific claims.
