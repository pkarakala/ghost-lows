# Ghost Lows

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23573707.svg)](https://doi.org/10.5281/zenodo.23573707)

Ghost Lows tests how well real-time alarms detect low glucose when a continuous glucose monitor (CGM) gives a faulty reading. For example, pressure on a sensor during sleep can make glucose appear to fall (a compression low). The benchmark measures lows caught, false alarms per day by cause, and minutes of warning. Researchers can compare the same alarm with and without insulin and carbohydrate records. [Sensor study](https://doi.org/10.1177/193229681300700408).

**Simulation finding (unreleased rerun).** With compression every night in 30 virtual patients, the trend alarm caught 90% (85–93%) of severe lows (simulated glucose below 54 mg/dL for 15 minutes). Compared with the same runs without compression, it gave 0.27 (0.25–0.29) additional false alarms per day, out of 1.54 (1.33–1.77) in total (95% confidence intervals). No alarm met the pre-registered 25% reduction in compression false alarms with insulin and carbohydrate records. The closest estimate was inconclusive. In a post hoc analysis, published compression detectors reduced compression false alarms only at the cost of missing severe lows.

**Limits.** The simulator lacks counter-regulation (the body's defence against lows). No public dataset labels real compression lows. Real-data checks use the same CGM as the reference, so they are near-circular. [All limitations](docs/reference/RESEARCH.md#6-known-limitations-to-state-up-front).

## Run it

- [Upload report](https://pkarakala.github.io/ghost-lows/): files stay in your browser.
- Reproduce every result (hours): `uv sync`, then `make data data-azt1d` and `make results`.
- Library: `pip install git+https://github.com/pkarakala/ghost-lows` ([full example](examples/quickstart.py)):

```python
import ghostlows as gl
trace = gl.load_clarity(gl.sample_export()).dropna(subset=["glucose"])
observed, faults = gl.apply_faults(trace, gl.FaultConfig(pisa_fraction=1.0), seed=1)
print(gl.score_alarm(gl.TrendAlarm(), observed, gl.low_events(trace), faults))
```

## Cite

Cite the concept DOI [10.5281/zenodo.23573707](https://doi.org/10.5281/zenodo.23573707) and report the benchmark version, `ghostlows-bench v1`. The DOI resolves to the latest release. For unreleased results, also identify the commit. [Citation metadata](CITATION.cff).

## Read next

- [One-page results](docs/SUMMARY.md) and [clinical assumptions](docs/CLINICAL_REVIEW.md)
- [Full results](results/README.md), [specifications](docs/reference/README.md) and [release history](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md) and [build records](docs/development/README.md)

## How this was made

Independent project by UCSB students; not funded or endorsed by UCSB. Co-authors: Pranav Reddy and Cohen Ferrari. Research question, study direction, interpretation and review of results: Pranav Reddy and Cohen Ferrari (equal). Manuscript: Cohen Ferrari. Literature review and clinical-claim sign-offs: Cohen Ferrari. Software and documentation were developed with AI coding agents (Claude, Anthropic) under the authors' direction; design decisions and amendments are logged in docs/reference/DECISIONS.md, and all code was reviewed by Pranav Reddy. Clinical review: none; clinical assumptions are literature-anchored, not clinically validated (RESEARCH.md §6).

## License

MIT ([LICENSE](LICENSE)). Simulation research by undergraduate students. Not medical advice. **Not a medical device. Not for treatment decisions.** If a reading looks wrong, confirm with a fingerstick and follow your care team's advice.
