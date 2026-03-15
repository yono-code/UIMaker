# compile-ui examples

## example input
ui_ir:
  structure:
    nodes:
      - id: node_nav
        region_id: seg_001
        node_type: navigation
    parent_relationships:
      - child_id: node_nav
        parent_id: node_root
    bounding_boxes:
      - node_id: node_nav
        bbox: [0, 0, 1440, 96]
  style:
    colors:
      - name: color.bg
        value: "#0B1020"
    typography:
      - token: body/md
        font_family: Noto Sans JP
        font_weight: "400"
        font_size: "16px"
        line_height: "24px"
        letter_spacing: "0px"
    spacing:
      - token: space.4
        value: "4px"
    borders:
      - token: border.default
        value: "1px solid #334155"
    shadows:
      - token: shadow.soft
        value: "0 4px 12px rgba(0,0,0,0.15)"
  ornament_graph:
    - motif: frame_glow
      semantic_role: emphasis
      density: low
      symmetry: bilateral
      hierarchy_weight: medium
  layer_graph:
    base: [node_base]
    surface: [node_surface]
    ornament_under: [node_glow_under]
    content: [node_nav]
    ornament_over: [node_shine]
    effects: [node_shadow]
  behavior:
    hover:
      - node_id: node_nav
        value: brighten
    active:
      - node_id: node_nav
        value: pressed
    disabled:
      - node_id: node_nav
        value: false
    focus:
      - node_id: node_nav
        value: ring

## example output
frontend_code:
  files:
    - path: react-tailwind/src/App.tsx
      content: |
        export default function App() {
          return (
            <div className="min-h-screen bg-[var(--color-bg)] text-white">
              <nav className="h-24 border-b border-slate-600">Navigation</nav>
            </div>
          );
        }
    - path: react-tailwind/src/index.css
      content: |
        :root {
          --color-bg: #0B1020;
          --shadow-soft: 0 4px 12px rgba(0,0,0,0.15);
        }
    - path: html-css/index.html
      content: |
        <!doctype html>
        <html>
        <head><link rel="stylesheet" href="./styles.css" /></head>
        <body><nav class="nav">Navigation</nav></body>
        </html>
    - path: html-css/styles.css
      content: |
        :root {
          --color-bg: #0B1020;
          --shadow-soft: 0 4px 12px rgba(0,0,0,0.15);
        }
        body { margin: 0; background: var(--color-bg); }
        .nav { height: 96px; border-bottom: 1px solid #334155; }
