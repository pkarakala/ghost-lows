---
title: 'Ghost Lows: an open benchmark for real-time CGM low-glucose alarms under sensor faults'
tags:
  - Python
  - continuous glucose monitoring
  - hypoglycaemia alarms
  - compression artifacts
  - benchmark
  - type 1 diabetes
authors:
  - name: Pranav Reddy
    orcid: 0009-0007-5767-5438
    equal-contrib: true
    affiliation: 1
  - name: Cohen Ferrari
    orcid: 0009-0003-8060-9907
    equal-contrib: true
    affiliation: 1
affiliations:
  - name: University of California, Santa Barbara, United States
    index: 1
date: 18 October 2026
bibliography: paper.bib
---

# Summary

Ghost Lows is a Python benchmark for real-time low-glucose alarms. A continuous glucose monitor (CGM) can show a low reading when pressure is applied to the sensor during sleep. This is called pressure-induced sensor attenuation (PISA), or a compression low [@Mensh2013; @Facchinetti2016]. False alarms contribute to alarm fatigue [@Shivers2013] and can trigger unnecessary insulin suspension in automated delivery systems [@Baysal2014]. Ghost Lows measures how often alarms catch lows, how many false alarms they raise per day, and how much warning they give.

# Statement of need

Researchers developing alarms need to distinguish an artifact that resembles a low from a low that an alarm should catch. A detector can flag compression accurately yet suppress an alarm during a low. Ghost Lows lets researchers score both outcomes on the same traces, with and without insulin and carbohydrate records. A separate browser report computes consensus CGM metrics [@Battelino2019] and flags a *possible compression artifact* in Dexcom Clarity or LibreView exports. The file stays in the browser.

# State of the field

Published methods detect compression from CGM readings [@Baysal2014; @Idi2023; @Idi2024]. A retrospective detector can use samples collected after a dip. A real-time alarm must decide from the samples available at that instant. GlucoBench evaluates glucose forecasts [@GlucoBench2024]. Alarm comparison requires a reference event, a rule for matching alarms to events and a record of which faults were active. Ghost Lows reuses the UVA/Padova 2008 model [@Kovatchev2009] through simglucose [@simglucose] and adds those scoring rules and fault records.

# Software design

The simulator records plasma glucose separately from the sensor measurement. The simulated CGM combines interstitial glucose with autocorrelated sensor error [@Breton2008]. We inject compression using a published model [@Facchinetti2016], alongside dropouts, stale readings, drift and spikes. Only the observed signal changes. Repeating a run with compression disabled distinguishes alarms attributed to compression from alarms that compression added. The semi-synthetic track injects artifacts into recorded CGM traces [@Weinstock2016; @GlucoBench2024; @AZT1D2025].

The benchmark includes 30 pre-registered reference alarms, including threshold and trend rules, gated alarms and learned models with different inputs. An exploratory multiple-model Kalman filter adds an explicit compressed state [after @Facchinetti2013; @Turksoy2017]. A plug-in uses the same scoring procedure. Tests check that changing future samples cannot change earlier scores. Each alarm retains a refractory period and an urgent-low threshold that a compression detector cannot suppress.

Training and test folds contain different patients. Threshold selection minimises false alarms on training patients while retaining at least the trend alarm’s sensitivity to severe lows on those patients. Thresholds use in-sample training scores. Intervals use bootstrap samples of patients. The primary intervals use a t multiplier and the bootstrap standard error. The post hoc matched-sensitivity comparisons retain percentile intervals (A18). Hypotheses and estimands were frozen before the full run. Dated amendments explain later changes, including one exploratory Kalman change recorded retrospectively (A9). Reporting follows the ADEMP simulation-study framework [@Morris2019].

# Research impact statement

Researchers can run a new alarm against the reference alarms using the same patients, faults and outcome definitions. The [results tables](https://github.com/pkarakala/ghost-lows/tree/7fe2db7657a439b65efbf557c1a42bbc356f2571/results) report the pre-registered H1 and H2 tests separately from post hoc trade-off curves (A11 and A13) and exploratory comparisons. In the default mix, adding nightly compression increased the trend alarm’s false alarm rate by 0.27 (0.25–0.29) per day in paired runs. The attribution rule assigned 0.33 (0.31–0.37) per day to compression. The two estimates answer different questions even with known simulated glucose.

Seeded configurations and checksummed inputs support reproduction with `make data data-azt1d` and `make results`. A clean checkout reproduced an earlier headline sweep exactly from the cached cohort. This check did not cover the full pipeline from a clean clone. Releases from v0.2.3 are archived on Zenodo [@GhostLows].

# Limitations

This is simulation research by undergraduate students, not medical advice. The 95% confidence intervals describe 30 virtual patients with one smooth sensor-noise model. Severe lows here are glucose below 54 mg/dL for 15 minutes. The 2008 simulator lacks the 2013 model’s hypoglycaemia nonlinearity and glucagon counter-regulation [@DallaMan2014]. Untreated lows persist until insulin action subsides. A fixed treatment rule drawn from public-health advice shapes their depth and duration. Simulated sensor noise varies more smoothly than real sensor noise. Real overnight records provide a check, but no public dataset labels compression artifacts. Reference lows on that track come from the same CGM that the alarms read, so sensitivity is near-circular.

The PISA time constant is the published median of 9.1 min [@Facchinetti2016]. Robustness analyses used 5 and 20 min and a time constant drawn per event. Published frequencies range from about one artifact per 127 sensor-hours [@Facchinetti2016] to one deep artifact per 74.8 sensor-hours [@Lobo2026]. Sensors, sites and labelling methods differ. The alarm comparisons depend on the assumed frequency and shape. The H2 reduction threshold has no published anchor. On the default mix its interpretation held at 20% or more and changed at 10% (post hoc, A21). No clinician reviewed the operating point, minimum effect, treatment rule or upload wording. Each has a literature anchor where available and a sensitivity analysis where the protocol permits. The software is a research tool, not a medical device, and must not be used to decide whether to treat a low.

# AI usage disclosure

Co-authors: Pranav Reddy and Cohen Ferrari. Research question, study direction, interpretation and review of results: Pranav Reddy and Cohen Ferrari (equal). Manuscript: Cohen Ferrari. Literature review and clinical-claim sign-offs: Cohen Ferrari. Software and documentation were developed with AI coding agents (Claude, Anthropic) under the authors' direction; design decisions and amendments are logged in docs/reference/DECISIONS.md, and all code was reviewed by Pranav Reddy. Clinical review: none; clinical assumptions are literature-anchored, not clinically validated (RESEARCH.md §6).

# Acknowledgements

Independent project by UCSB students; not funded or endorsed by UCSB. We thank the Jaeb Center for Health Research and the Weinstock study authors [@Weinstock2016], the GlucoBench curators [@GlucoBench2024], the AZT1D authors [@AZT1Ddata] and the author of simglucose [@simglucose] for making their data and software available.

# References
