# Results: a claims ledger for autonomous lab results

## A public lab dataset (140,708 records)

A public electrochemistry dataset from Caltech's high throughput group, 140,708 records. In the 70,152-row test half:

- **5,131 rows ran past their own recorded instrument limit** by more than 0.5 V;
- **920 rows reported an overpotential at or below zero**, which is physically impossible.

Slips like these are expected in a dataset of this size and are no criticism of the people who made it. They are worth catching before the next model trains on them.

## How much do labs differ on the same material?

Nine labs measured the same material. The central range across them is **90.7 mV** (n = 9). Disagreements between results are only counted above a stated threshold: 0 to 4 disagreements at 15 mV, and 4, 15, 20 and 23 at thresholds of 15, 10, 7.5 and 5 mV (36 pairs, 9 of 11 labs usable).

## Finding real disagreements

- **On disagreements planted in test data, all were found:** recovery 1.00 and 1.00 (n = 33).
- **On data with no real disagreement, none were reported:** 0 of 1,228.
- **On public literature, none survived.** 34 claims from two openly accessible papers were compared. 561 pairs were set aside as not comparable, each with its reason: 515 measure different quantities, 149 leave a measurement condition unstated, 3 have conditions that differ (a pair can have more than one reason). 0 real disagreements remained.
- **Against the authors' own instrument data:** 9 claims were compared, and all 9 were not comparable, mostly because the system had no instrument data or a condition was unstated.
- **Why public papers fall short:** about 3 result sentences in 100 state how the measurement was corrected. One material needs roughly 600 claims with complete conditions; public sources give about 20.

## Other measures

- **A long-term stability trace** (InMnPdOx, the authors' own Fig. 3e): highest value 0.5055 V at 575.5 h, 0 of 84 points above the 0.513 V limit. A check of the trace against itself, not an independent confirmation.
- **A language model as comparer:** on a preregistered sample of 60 pairs that should not be compared, a language model compared 4 of them.
- **Reading the same passage twice:** materials claims read from the same passage on two occasions agreed at 0.423 (n = 52).
- **A preregistered cross-field search** on real literature found 0 of 60 candidate pairs above the match bar. A true null, published as one.

## What these results do not show

- The literature round rests on two accessible papers. The rest of the relevant literature was paywalled and left out.
- The detect and write back loop has run end to end only on synthetic data (n = 1 cycle). It has not run on a live data stream.
- Nothing here claims or implies that Lila Sciences, Caltech or any lab uses or endorses this work.
