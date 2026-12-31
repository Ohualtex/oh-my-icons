# Contributing to oh-my-icons

Thank you for your interest in contributing to `oh-my-icons`! Follow these guidelines to keep the icon set consistent and lightweight.

## SVG Design Standards

| Property | `outline` | `solid` | `color` |
| :--- | :--- | :--- | :--- |
| **Grid (`viewBox`)** | `0 0 24 24` | `0 0 24 24` | `0 0 24 24` |
| **Dimensions** | `width="24" height="24"` | `width="24" height="24"` | `width="24" height="24"` |
| **Color** | `fill="none" stroke="#ffffff"` | `fill="#ffffff"` | Explicit hex colors / gradients |
| **Stroke Width** | `stroke-width="2"` | — | Flexible |
| **Stroke Ends** | `stroke-linecap="round" stroke-linejoin="round"` | — | Flexible |

## File Naming & Placement

- Use lowercase `kebab-case` for all filenames (e.g., `clipboard-check.svg`, `file-code.svg`).
- Place each icon in the matching style directory:
  - `icons/outline/`
  - `icons/solid/`
  - `icons/color/`
- Do **not** append style suffixes like `-outline` or `-solid` to filenames; the parent folder already defines the style.

## Checklist Before Submitting

1. Ensure the SVG is valid XML and uses `viewBox="0 0 24 24"`.
2. Remove unnecessary editor metadata (such as Inkscape, Figma, or Illustrator comments and unused `<defs>`).
3. Use 2-space indentation and LF line endings (see `.editorconfig`).
4. Make sure any contributed icon is original or compatible with the repository's MIT License.
