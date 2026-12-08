# Results on one page

For clinicians. The primary analysis used 30 virtual patients. A separate analysis used recorded glucose traces with simulated compression.

## What we asked

Pressure on a continuous glucose monitor (CGM) during sleep can produce a low reading, called a compression low. We asked how much compression adds to the false alarm rate, which alarms are most affected, and whether insulin and carbohydrate records reduce that rate. [Sleeping-position study](https://doi.org/10.1177/193229681300700408).

We simulated each virtual patient for 14 days, 5 times. We added faults to the sensor readings and kept the simulated glucose trace as the reference. Parentheses give 95% confidence intervals across virtual patients.

## Where false alarms come from

![False alarms per day by cause, with a compression low every night](../results/figures/rq1_pisa_sweep__false_alarms_by_cause.png)

*Each bar is one alarm design; blue is compression. For `threshold` and `trend` (defined in the table below), sensor noise (grey) and other faults (orange) each cause more false alarms than compression. For `floor_only`, compression is the largest cause.*

## The three basic alarms, with a compression low every night

| Alarm | False alarms per day | Attributed to compression per day | Severe lows caught | Median warning for caught lows (min) and share missed |
|---|---|---|---|---|
| Floor only (55 mg/dL or below) | 0.21 (0.17–0.24) | 0.10 (0.08–0.12) | 36% (28%–44%) | -9 (-11 to -7); missed 64% |
| Threshold (below 70 mg/dL) | 1.36 (1.14–1.61) | 0.25 (0.21–0.30) | 86% (80%–91%) | 3 (1 to 5); missed 14% |
| Trend (predicts glucose below 55 mg/dL in 20 min) | 1.54 (1.33–1.77) | 0.33 (0.31–0.37) | 90% (85%–93%) | 7 (3 to 16); missed 10% |

Here, “severe low” refers to a level 2 event: simulated glucose below 54 mg/dL for 15 minutes. Negative warning time means the alarm fired after onset.

## What we found

- **Attribution and added alarms.** An active compression artifact accounted for about 22% of the trend alarm’s false alarms under the attribution rule. Some would have occurred anyway. Comparing the same runs with and without compression put the added share at about 18%.
- **Trend versus threshold.** Moving from no compressed nights to compression every night added 0.09 (0.07–0.11) more false alarms per day to the trend alarm than to the threshold alarm, about one extra every 12 days.
- **Insulin and carbohydrate records.** No alarm met the pre-registered 25% reduction in compression false alarms. The lowest rate ratio (with records divided by without) was 0.82 (0.75–0.90) for gradient boosting on the standard mix. That comparison was inconclusive.
- **Compression detectors (post hoc).** Published detectors reduced compression false alarms only at the cost of missing severe lows. At the first clear reduction for the Baysal 2014 detector, the rate ratio against its original setting was 0.89 (0.80–0.98) and the alarm missed 11 more of 249 severe lows. A gate is a detector that can suppress the trend alarm. No published gate gave fewer total false alarms than the retuned trend alarm at any estimable point; the isolation-forest and Baysal gates gave more at most (6 of 8 and 2 of 3). Comparisons are at matched held-out sensitivity (an oracle, not a deployable operating point), cover 19 of 60 planned points, are uncorrected for multiplicity and say nothing about the standard mix. The matched-filter gate could not be compared.
- **Kalman filter (exploratory).** A filter that modelled compression as a separate sensor state had a false alarm rate ratio of 0.94 (0.81–1.09) against the best learned alarm and 1.00 (0.84–1.20) against the filter without that state. Both intervals include equal rates. The earlier estimate against the learned alarm was 0.88 (0.80–0.98), before the correction to state switching (A18).
- **Recorded glucose traces.** On overnight records with injected compression, each confidence interval for the effect of adding insulin and carbohydrate records included no effect.

## What this does and does not mean

These results describe a simulator, not patients. Simulated lows are its weakest part, because the model lacks the body's own defence against lows. No clinician has reviewed the thresholds or the cost of a missed low; they are literature-anchored assumptions, not clinically validated ([CLINICAL_REVIEW.md](CLINICAL_REVIEW.md)). In a post hoc analysis of the default mix, the H2 conclusion held for a minimum benefit of about 20% or more. At a 10% threshold the interpretation changed.

Simulation research by undergraduate students. Not medical advice. **Not a medical device. Not for treatment decisions.** If a reading looks wrong, confirm with a fingerstick and follow your care team's advice.

## Next

- [Clinical assumptions and literature sign-offs](CLINICAL_REVIEW.md)
- [Every limitation](reference/RESEARCH.md#6-known-limitations-to-state-up-front)
- [Every result](../results/README.md)
