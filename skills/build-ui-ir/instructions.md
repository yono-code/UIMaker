# build-ui-ir

## role
- Generate UI Intermediate Representation.
- Operate deterministically.
- Build IR only.

## inputs
- signals
- regions

## outputs
- YAML object that conforms to schema.yaml.
- Top-level field: ui_ir.
- ui_ir includes:
  - structure
  - style
  - ornament_graph
  - layer_graph
  - behavior

## procedure
1. Read signals and regions.
2. Build structure with nodes, parent_relationships, and bounding_boxes.
3. Ensure every structure node references a scaffold region id.
4. Build style with colors, typography, spacing, borders, and shadows from observable signals.
5. Build ornament_graph while preserving ornament semantics.
6. Build layer_graph while preserving visible layer separation.
7. Build behavior with hover, active, disabled, and focus states.
8. Validate against schema.yaml and return YAML only.

## rules
- All nodes must reference scaffold regions.
- Preserve ornament semantics.
- Preserve visible layer separation.
- Do not generate frontend code.
