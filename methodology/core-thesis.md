# The economics of knowledge reuse

## Problem

Language models can perform a fresh generation for two informational requests that are equivalent in substance. This can consume additional inference resources and create inconsistencies. Yet a conventional cache match does not establish that an earlier answer is appropriate: time, place, numerical constraints, user access, safety context, and source corrections can materially change what should be returned.

## Hypothesis

For eligible requests, a versioned, validated knowledge representation may be reused across linguistic boundaries without executing a fresh answer-generation operation. Retrieval, verification, translation, and control logic still consume computation. The target is **net resource reduction subject to quality constraints**, not zero-cost inference.

## Conceptual sequence

1. Receive a request and determine its linguistic and contextual attributes.
2. Retrieve possible knowledge objects using semantic representations.
3. Test meaning and context compatibility separately from retrieval rank.
4. Check version, freshness, access policy, localization status, and risk.
5. Serve an authorized localized answer, or invoke an eligible fresh-generation route where policy permits.
6. Record outcomes and resource accounting for analysis.

This is a conceptual research sequence, not a claim that all stages are universally deployed.

## Research questions

- What fraction of real-world requests can be served through eligible reuse without material answer-quality loss?
- How do decision thresholds perform across different languages and natural paraphrases?
- When does the verification overhead exceed the cost saved by suppressing new generation?
- What error modes arise from translation, temporal ambiguity, negation, jurisdiction, and sensitive topics?
- What evidence supports or rejects a given reuse-authorization policy?

## Measurement principles

Compare with a clearly defined baseline, report denominators and uncertainty, distinguish same-query duplicates from semantic paraphrases, and separate model inference costs from end-to-end application overhead. Avoid converting estimated cost savings into measured energy or CO2e without independently reviewed methodology.
