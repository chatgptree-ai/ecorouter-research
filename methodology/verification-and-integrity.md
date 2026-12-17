# Verification, blinding, and knowledge integrity

## Heterogeneous verification

One research architecture separates localization, factual/semantic verification, and independent assessment across different model configurations or providers. A blinded assessor does not receive designated prior verification conclusions before making its judgment. Human reviewers may resolve ambiguities and supply reference labels.

Provider diversity does **not** guarantee independent error distributions. Its value must be measured empirically.

## Version dependencies

Localized representations are tied to a versioned canonical object. When a source is corrected, withdrawn, or invalidated, dependent representations may need suspension or revalidation. An earlier translation approval should not automatically transfer to an updated canonical version.

## Safety and release policy

Automatic clearance should be withheld where evaluation is inadequate. Distinct policies may be needed for high-risk and sensitive topics, including conservative fallbacks and human escalation.

## Failure cases to test

- numerical drift, swapped quantities, and lost negation;
- missing citations or altered qualification;
- time- and jurisdiction-sensitive answers;
- translation fluency masking factual error;
- approval leakage into supposedly blinded assessments;
- unsafe clearance caused by inadequate multilingual sensitivity detection.

See [pilot findings](../benchmarks/initial-findings-2026.md). Pilot measurements do not establish production safety.
