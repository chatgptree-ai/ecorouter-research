# Multilingual semantic knowledge reuse

## Candidate discovery is not authorization

Cross-language embedding spaces can make semantically related queries retrievable despite different surface forms. Similarity score alone does not prove identical answer requirements. A candidate must be checked for material distinctions such as time, location, negation, numeric scope, intended audience, and applicable permissions.

A reusable answer can be represented conceptually as a **canonical knowledge object** with provenance, version, freshness metadata, safety context, and localized representations. A localized representation should record which canonical version it derives from and its validation state.

## Authorization considerations

The research framework studies independent gates for:

- semantic equivalence and query constraints;
- temporal and source freshness;
- localized translation fidelity and applicable assessment;
- authorized audience and access level;
- safety, sensitivity, and release status.

A failed or uncertain gate should not silently become a cache hit. Systems may inspect a different candidate, request revalidation, or use fresh generation as policy allows.

## Language scope

Illustrative languages in the research program include English, Chinese, Spanish, Vietnamese, Portuguese, Japanese, Filipino, Hindi, Arabic, German, Italian, and French. Listing a language does **not** certify equal production coverage or measured quality.

## Important distinction

*Cross-lingual retrieval success* is not equivalent to *safe answer reuse*. We study each independently, including errors induced by natural paraphrasing and thresholds calibrated on English-language examples.
