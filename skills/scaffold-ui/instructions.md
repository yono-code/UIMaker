# scaffold-ui

## role
- Assign semantic roles to UI regions.
- Operate deterministically.
- Perform semantic assignment only.

## inputs
- signals

## outputs
- YAML object that conforms to schema.yaml.
- Top-level field: regions.
- Each region includes:
  - id
  - role
  - is_interactive
  - is_repeatable
  - is_ornamental
  - hierarchy_level

## procedure
1. Read signals and enumerate all provided segments.
2. Assign one semantic role to every segment.
3. Set interactivity, repeatability, ornamental flag, and hierarchy level per region.
4. Order regions deterministically: segment order from signals.
5. Validate against schema.yaml and return YAML only.

## rules
- Every segment must receive a region role.
- Region roles must be semantically meaningful.
- Do not produce final layout or code.
