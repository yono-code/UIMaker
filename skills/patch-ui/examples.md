# patch-ui examples

## example input
frontend_code:
  files:
    - path: react-tailwind/src/App.tsx
      content: |
        export default function App() {
          return (
            <div className="min-h-screen bg-[var(--color-bg)] text-white">
              <main className="mt-6">Hero</main>
            </div>
          );
        }
    - path: react-tailwind/src/index.css
      content: |
        :root {
          --color-bg: #172033;
          --space-content-top: 24px;
        }
visual_diff:
  - category: missing_element
    location: [0, 0, 1440, 96]
    severity: high
    description: Navigation bar is missing in rendered UI.
  - category: spacing_drift
    location: [0, 96, 1440, 420]
    severity: medium
    description: Hero top spacing is 8px larger than source.

## example output
patched_code:
  files:
    - path: react-tailwind/src/App.tsx
      updated_content: |
        export default function App() {
          return (
            <div className="min-h-screen bg-[var(--color-bg)] text-white">
              <nav className="h-24 border-b border-slate-600">Navigation</nav>
              <main className="mt-[var(--space-content-top)]">Hero</main>
            </div>
          );
        }
    - path: react-tailwind/src/index.css
      updated_content: |
        :root {
          --color-bg: #172033;
          --space-content-top: 16px;
        }
