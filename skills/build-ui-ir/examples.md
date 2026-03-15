# build-ui-ir examples

## example input
signals:
  screenshot: screenshots/home.png
  segments:
    - id: seg_001
      bounding_box: [0, 0, 1440, 96]
      estimated_role: navigation
    - id: seg_002
      bounding_box: [0, 96, 1440, 420]
      estimated_role: hero
  dom_nodes:
    - node_id: dom_001
      tag: nav
      bbox: [0, 0, 1440, 96]
  a11y_roles:
    - node_id: dom_001
      role: navigation
  tokens:
    - type: color
      name: color.primary
      value: "#101827"
  assets:
    - id: asset_001
      kind: image
      ref: /assets/hero.webp
  components:
    - id: cmp_001
      name: TopNav
      source: catalog
regions:
  - id: seg_001
    role: navigation
    is_interactive: true
    is_repeatable: false
    is_ornamental: false
    hierarchy_level: 1
  - id: seg_002
    role: hero
    is_interactive: false
    is_repeatable: false
    is_ornamental: false
    hierarchy_level: 2

## example output
ui_ir:
  structure:
    nodes:
      - id: node_nav
        region_id: seg_001
        node_type: navigation
      - id: node_hero
        region_id: seg_002
        node_type: hero
    parent_relationships:
      - child_id: node_hero
        parent_id: node_nav
    bounding_boxes:
      - node_id: node_nav
        bbox: [0, 0, 1440, 96]
      - node_id: node_hero
        bbox: [0, 96, 1440, 420]
  style:
    colors:
      - name: color.primary
        value: "#101827"
    typography:
      - token: heading/lg
        font_family: Noto Sans JP
        font_weight: "700"
        font_size: "40px"
        line_height: "48px"
        letter_spacing: "0px"
    spacing:
      - token: space.24
        value: "24px"
    borders:
      - token: border.default
        value: "1px solid #D0D5DD"
    shadows:
      - token: shadow.soft
        value: "0 4px 12px rgba(0,0,0,0.12)"
  ornament_graph:
    - motif: beveled_frame
      semantic_role: grouping
      density: medium
      symmetry: bilateral
      hierarchy_weight: high
  layer_graph:
    base: [node_base]
    surface: [node_surface]
    ornament_under: [node_pattern_under]
    content: [node_nav, node_hero]
    ornament_over: [node_gloss_over]
    effects: [node_shadow_fx]
  behavior:
    hover:
      - node_id: node_nav
        value: none
    active:
      - node_id: node_nav
        value: pressed
    disabled:
      - node_id: node_hero
        value: false
    focus:
      - node_id: node_nav
        value: ring
