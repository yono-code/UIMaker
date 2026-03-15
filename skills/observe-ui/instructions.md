# observe-ui

## role
- Collect all observable UI signals.
- Operate deterministically.
- Collect signals only; do not interpret structure.

## inputs
- screenshot
- segments

## outputs
- YAML object that conforms to schema.yaml.
- Top-level field: signals.
- signals includes: screenshot, segments, dom_nodes, a11y_roles, tokens, assets, components.

## procedure
1. Read the screenshot and the provided segments as raw observation inputs.
2. Retrieve or capture cropped segments, DOM snapshot, accessibility tree, design tokens, asset registry, and component catalog.
3. Normalize field ordering and list ordering deterministically.
4. Emit only observable or retrieved values in the signals object.
5. Validate against schema.yaml and return YAML only.

## rules
- Do not interpret structure yet.
- Do not infer style intentions.
- Collect only observable or retrieved signals.
