# Experimental protocol roadmap

This folder defines proposed validation approaches; it does not contain raw production user queries.

## Protocol A — Multilingual equivalence

Establish a human-adjudicated set of semantically equivalent and non-equivalent questions, including hard negatives. Report retrieval rank, precision/recall at explicit decision thresholds, and results by language and paraphrase class.

## Protocol B — Translation integrity

Construct independently reviewed translation cases with seeded and naturally occurring errors. Blind assessors to prior verdicts where required. Report error-class sensitivity, false rejection rates, reviewer agreement, and sample sizes.

## Protocol C — Reuse authorization

Compare similarity-only reuse against contextual and risk-sensitive gates. Include temporal changes, permissions, negation, quantities, jurisdiction, and policy conflicts. Track unsafe authorizations as well as unnecessary denials.

## Protocol D — Computational resource accounting

Specify baseline models, request volumes, generation and verification token counts, model call counts, latency, and pricing assumptions. Report both gross inference avoidance and net system cost. Treat energy/carbon estimates as preliminary until scientific review.

## Publication gates

Publish dataset cards, methodological limitations, and de-identified aggregate results only after privacy, confidentiality, security, and IP review. Do not expose unpublished inventions, credentials, proprietary production thresholds, or identifiable user content.
