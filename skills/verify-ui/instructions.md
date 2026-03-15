# verify-ui

## role
- Compare rendered UI with source screenshot.
- Operate deterministically.
- Perform discrepancy classification only.

## inputs
- source_screenshot
- rendered_screenshot

## outputs
- YAML object that conforms to schema.yaml.
- Top-level fields:
  - visual_diff
  - structural_diff
  - structural_metrics
  - gate_decision
- visual_diff classifies pixel-visible discrepancies.
- structural_diff classifies element-level reconstruction failures.
- structural_metrics reports text coverage, element count parity, bitmap ratio, node mapping gaps, and provided-asset reuse ratios.
- gate_decision determines pass/fail and patch requirement.

## procedure
1. Compare source_screenshot and rendered_screenshot.
2. Identify visible discrepancies with precise locations.
3. Classify each visible discrepancy into visual_diff categories.
4. Evaluate element reconstruction integrity:
   - text reconstructed as text nodes
   - semantic structure present
   - bitmap stitching or full-surface flattening
   - direct reuse of provided materials outside icon-crop exceptions
   - icon-crop exceptions are limited and justified
   - layer ordering preservation
5. Populate structural_diff and structural_metrics.
6. Set gate_decision:
   - fail when bitmap stitching, flattening, non-icon source reuse, or unmapped-node gaps are detected.
   - pass only when both visual and structural checks are acceptable.
7. Validate against schema.yaml and return YAML only.

## rules
- Classify diffs, do not patch.
- Focus on actionable discrepancy descriptions.
- Pixel similarity alone is not sufficient for pass.
