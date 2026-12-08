# Reference

Use these specifications to reproduce or audit the benchmark. The frozen protocol is tagged [`protocol-v1`](https://github.com/pkarakala/ghost-lows/tree/protocol-v1). Read it alongside the [dated amendments](DECISIONS.md#amendments).

- [RESEARCH.md](RESEARCH.md): research questions, pre-registered hypotheses, novelty claim, known limitations (§6).
- [BENCHMARK.md](BENCHMARK.md): alarms, ground truth, metrics, operating point, statistics.
- [SIMULATION.md](SIMULATION.md): virtual cohort, controller, scenarios, fault suite.
- [SIMULATION_NOTES.md](SIMULATION_NOTES.md): what the simulator does in practice, and the cohort as built.
- [DATA.md](DATA.md): datasets, download script, common schema, export formats.
- [DECISIONS.md](DECISIONS.md): design decisions, dated amendments, proposals.
- [ENGINEERING.md](ENGINEERING.md): hard rules in full, code markers, stack, layout, test suites, how to add an alarm or a fault.
- [UPLOAD_REPORT.md](UPLOAD_REPORT.md): how the upload report applies the privacy and safety rules, and its regulatory context.

For the unreleased rerun, use the [results summary](../../results/README.md#summary). It reports 19 of 60 planned gate comparisons. Earlier counts remain in the historical limitations and decision record. Amendments A14–A15 document the full-text checks of the compression model. The [source register](../CITATIONS.md) records the literature behind the specifications.

**Citing.** Cite the software with [`CITATION.cff`](../../CITATION.cff). Results should name the benchmark version (`ghostlows-bench v1`); every run records it in `benchmark_version.txt`. Datasets keep their own licences ([DATA.md](DATA.md)); none is redistributed here.
