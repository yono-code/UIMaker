# observe-ui examples

## example input
screenshot: screenshots/home.png
segments:
  - id: seg_001
    bounding_box: [0, 0, 1440, 96]
    estimated_role: navigation
    crop_ref: crops/seg_001.png
  - id: seg_002
    bounding_box: [0, 96, 1440, 420]
    estimated_role: hero
    crop_ref: crops/seg_002.png

## example output
signals:
  screenshot: screenshots/home.png
  segments:
    - id: seg_001
      bounding_box: [0, 0, 1440, 96]
      estimated_role: navigation
      crop_ref: crops/seg_001.png
    - id: seg_002
      bounding_box: [0, 96, 1440, 420]
      estimated_role: hero
      crop_ref: crops/seg_002.png
  dom_nodes:
    - node_id: dom_001
      tag: nav
      bbox: [0, 0, 1440, 96]
    - node_id: dom_002
      tag: section
      bbox: [0, 96, 1440, 420]
  a11y_roles:
    - node_id: dom_001
      role: navigation
    - node_id: dom_002
      role: region
  tokens:
    - type: color
      name: color.primary
      value: "#0B0F1A"
  assets:
    - id: asset_001
      kind: image
      ref: /assets/hero.webp
  components:
    - id: cmp_001
      name: TopNav
      source: catalog
