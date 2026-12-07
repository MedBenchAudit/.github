# MedBench Audit — Independent, Strictly Verified Clinical AI Benchmark Integrity Observatory

**MedBench Audit** is an open-science meta-evaluation observatory auditing medical and clinical AI benchmarks across pretraining leakage resistance, clinical realism, guideline currency, judge validity, safety sensitivity, and statistical rigor.

- **Observatory Matrix & Clinical True Index:** [medbenchaudit.org/observatory/](https://medbenchaudit.org/observatory/)
- **Landing Gateway:** [medbenchaudit.org](https://medbenchaudit.org/)
- **Static JSON v1 API & Exports:** [medbenchaudit.org/api/](https://medbenchaudit.org/api/)
- **Primary Repository:** [MedBenchAudit/medbench-audit](https://github.com/MedBenchAudit/medbench-audit)

> **Independence & Disambiguation:** MedBench Audit is not affiliated with Shanghai AI Lab's MedBench benchmark suite, Microsoft's `healthcare-ai-model-evaluator`, or any AI model developer.

---

## `v1.0.0` Observatory Snapshot

| Metric | Verified Status |
| --- | --- |
| **Audited Clinical Benchmarks** | **17** active suites (**+28** queued in backlog) |
| **Tracked Frontier & Open-Weight Models** | **22** models (`2025-baseline` + `2026-frontier`) |
| **Primary-Source Verified Measurements** | **64** score records · **6** cross-harness discrepancies |
| **Verification & Scoring Gates** | **0** unverified entries (`validate --strict` enforced in CI) · **100%** line coverage on `engine/scoring.py` |

---

## Key Empirical Findings

- **Exam-Maxxing Gap:** `+29–35 pp` drop between exposed multiple-choice medical board exams (`MedQA`, `MMLU-Pro-Med`) and cleaner clinical workflows (`MedHELM`, `HealthBench`).
- **Verbosity Bias:** `-11.5 pp` length-adjustment penalty on `HealthBench Professional` (Claude Opus 5.5: `71.4%` raw vs. `59.9%` length-adjusted).
- **Harness Sensitivity:** `+37.1 pp` swing on `HealthAdminBench` when switching observation mode from screenshots to accessibility trees.

---

## Live Benchmark Integrity Badges

[![MedHELM](https://medbenchaudit.org/badges/medhelm.svg)](https://medbenchaudit.org/benchmarks/medhelm/)
[![HealthBench Professional](https://medbenchaudit.org/badges/healthbench-professional.svg)](https://medbenchaudit.org/benchmarks/healthbench-professional/)
[![PhysicianBench](https://medbenchaudit.org/badges/physicianbench.svg)](https://medbenchaudit.org/benchmarks/physicianbench/)
[![HealthAdminBench](https://medbenchaudit.org/badges/healthadminbench.svg)](https://medbenchaudit.org/benchmarks/healthadminbench/)

---

## How to Participate

For benchmark authors, clinical reviewers, and evaluation researchers:

- **Dispute an Audit Score or Flag:** [Open a Dispute Audit Issue](https://github.com/MedBenchAudit/medbench-audit/issues/new?template=dispute_audit.yml) with primary evidence URLs and conflict-of-interest disclosure.
- **Submit a Clinical AI Benchmark:** [Propose a Benchmark for 6-Axis Audit](https://github.com/MedBenchAudit/medbench-audit/issues/new?template=submit_benchmark.yml).
- **Open Licensing & Machine-Readable Data:** Code is licensed under **MIT**; registry data, exports, and badges are licensed under **CC-BY-4.0** and served directly via our zero-auth static JSON API at [`medbenchaudit.org/api/`](https://medbenchaudit.org/api/).
