# scaffold-ui examples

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
    - id: seg_003
      bounding_box: [0, 516, 1440, 320]
      estimated_role: content

## example output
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
  - id: seg_003
    role: content
    is_interactive: false
    is_repeatable: true
    is_ornamental: false
    hierarchy_level: 2
