# compile-ui

## role
- Compile UI Intermediate Representation into frontend code.
- Operate deterministically.
- Support both targets:
  - React + Tailwind
  - HTML + CSS
- Enforce element-first reconstruction.

## inputs
- ui_ir

## outputs
- YAML object that conforms to schema.yaml.
- Top-level field: frontend_code.
- frontend_code.files is an array of file objects.
- Each file object includes:
  - path
  - content
- frontend_code.provenance_map is required.
- frontend_code.compliance_report is required.

## procedure
1. Read ui_ir.
2. Compile in this order:
   1. structure
   2. layout
   3. style
   4. ornament layers
   5. interactions
3. Expand every visible ui_ir node into semantic HTML/CSS elements.
4. Preserve ornament layer ordering and visible separation in generated code.
5. Maintain layout fidelity to ui_ir geometry.
6. Emit reusable tokens as CSS variables whenever possible.
7. Build provenance_map so every structure node maps to at least one selector.
8. Build compliance_report with mapping coverage, image usage, and hard-constraint checks.
9. Generate files for target bundles:
   - react-tailwind/
   - html-css/
10. Validate against schema.yaml and return YAML only.

## constraints
- Preserve ornament layers.
- Maintain layout fidelity.
- Avoid UI simplification.
- Prefer CSS variables for reusable tokens.
- Do not stitch screenshots or section crops to represent UI structure.
- Do not use source screenshot files for full-surface backgrounds.
- Prohibit direct reuse of provided source materials by default.
- Reconstruct UI with code-based elements (HTML/CSS) as the baseline strategy.
- Allow limited bitmap exceptions only for hard-to-recreate icons.
- Icon exceptions must be small crops, not section-level or full-surface reuse.
- Every bitmap exception must be listed in compliance_report with reason and area ratio.
- Decorative, layout, and text surfaces must be reconstructed with elements and CSS, not bitmap flattening.
