# Initial multilingual verification findings (December 2026)

**Status: exploratory pilot; not independently replicated or production-certified.**

These internally reported early findings motivated subsequent research. They were obtained under a small experimental budget and should not be generalized to all languages, subjects, or deployments.

| Measure | Initial observation | Interpretation |
| --- | ---: | --- |
| Name-check false alarms | 145 → 27 | Approximately 81% lower in this test |
| Known-error detection | 49 / 51 | Promising targeted detection on this set |
| Translations without material errors | ~97% | Below the program's target |
| Material errors blocked in blind assessment | 3 / 3 | Very small sample; weak generalization |
| Acceptable translations rejected | 72% | Major usability and coverage problem |
| Sensitive-topic classifier recall | 10% | **Not ready for automatic clearance** |

## Interpretation

A high error-blocking result on three examples cannot support a broad reliability claim. Similarly, high rejection of acceptable translations can erase possible reuse savings, even when safety improves. Multilingual sensitive-topic detection needs substantial improvement before it can justify automatic release.

## Missing evidence

This summary does not provide full dataset definitions, confidence intervals, complete per-language error matrices, model versions, independently audited costs, or a reproducible artifact set. Those limitations prevent treating these observations as a definitive benchmark.

## Follow-up experiments

- Larger blinded and human-reviewed multilingual samples.
- Separate error-detection sensitivity from unnecessary rejection.
- Stratify by language, domain, risk class, and natural paraphrase.
- Compare against clearly defined generation and semantic-cache baselines.
- Measure added verification costs and system latency alongside avoided model calls.

No confirmed energy or carbon reductions are inferred from these observations.
