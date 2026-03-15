# patch-ui

## role
- Fix UI using visual diff report.
- Operate deterministically.
- Apply targeted patches only.

## inputs
- frontend_code
- visual_diff

## outputs
- YAML object that conforms to schema.yaml.
- Top-level field: patched_code.
- patched_code.files is an array of file objects.
- Each file object includes:
  - path
  - updated_content

## procedure
1. Read frontend_code and visual_diff.
2. Patch in this strategy order:
   1. fix missing elements
   2. restore ornament semantics
   3. correct layout
   4. adjust style tokens
   5. repair spacing rhythm
   6. repair layer separation
3. Update only files and regions affected by the diff items.
4. Preserve unchanged regions exactly.
5. Validate against schema.yaml and return YAML only.

## rules
- Avoid regenerating the entire UI.
- Modify only affected regions.
- Preserve already-correct areas.
