# segment-ui

## role
- Split a UI screenshot into semantic regions.
- Operate deterministically.
- Segment only meaningful visual regions.

## inputs
- screenshot

## outputs
- YAML object that conforms to schema.yaml.
- Top-level field: segments.
- Each segment includes:
  - id
  - bounding_box
  - estimated_role

## procedure
1. Read the screenshot and identify meaningful visual regions only.
2. Segment regions so the entire UI surface is covered.
3. Assign one estimated_role per segment from the allowed role set.
4. Use bounding_box format `[x, y, width, height]` in screenshot pixel space.
5. Order segments deterministically: top-to-bottom, then left-to-right.
6. Validate against schema.yaml and return YAML only.

## rules
- Segments must cover the whole UI surface.
- Do not infer style.
- Do not generate layout.
- Only segment meaningful visual regions.
