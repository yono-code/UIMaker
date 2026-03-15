# verify-ui examples

## example input
source_screenshot: screenshots/source-home.png
rendered_screenshot: screenshots/rendered-home.png

## example output
visual_diff:
  - category: spacing_drift
    location: [112, 844, 320, 72]
    severity: medium
    description: CTA button top margin is 8px larger than source; reduce margin-top from 24px to 16px.
  - category: color_mismatch
    location: [0, 0, 1440, 96]
    severity: low
    description: Navigation background is lighter than source; align to source hex value.
