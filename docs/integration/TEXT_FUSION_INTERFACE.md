# Text-to-Fusion Interface Contract

## Component
BioBERT evidence-aware classifier + Europe PMC RAG.

## Required input
- claim: Medical claim to verify.
- evidence_text: Retrieved evidence supplied to paired-input BioBERT.

## Text output
- modality: text
- claim: Original claim
- prediction: Supported / Not Enough Information / Refuted
- confidence: Model confidence (not calibrated factual probability)
- class_probabilities: Three-class probability distribution
- rag: Evidence-grounded assessment and limitations

## Evidence metadata
Each evidence item should preserve:
- title
- source
- PMID / DOI
- study type
- finding
- verification status

## Integration requirements
1. Preserve individual modality predictions.
2. Preserve source evidence and provenance.
3. Support missing modalities.
4. Keep Not Enough Information separate from Refuted.
5. Do not interpret confidence as factual certainty.
6. Fusion should combine outputs, not overwrite modality-specific results.

## Important limitation
The text component is a prototype. Its external generalization,
retrieval coverage, and calibration require further validation.
