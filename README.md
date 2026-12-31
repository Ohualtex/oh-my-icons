# oh-my-icons

A zero-dependency, pure SVG icon pack featuring **outline**, **solid**, and **color** styles on a consistent `24x24` grid.

## Directory Structure

```text
oh-my-icons/
├── icons/
│   ├── outline/   # Minimalist stroke-based icons (24x24, #ffffff)
│   ├── solid/     # Filled silhouette icons (24x24, #ffffff)
│   └── color/     # Multi-color and developer/editor-inspired icons
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Usage

Because `oh-my-icons` ships pure, dependency-free SVG files, you can copy any icon directly into your HTML, React/Vue components, CSS, or documentation.

### Inline HTML

```html
<button style="background: #0f172a; color: #ffffff;">
  <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
    <rect width="13" height="13" x="9" y="9" rx="2" ry="2" />
    <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
  </svg>
  Copy
</button>
```

### Image Tag

```html
<img src="icons/color/terminal.svg" alt="Terminal" width="24" height="24" />
```

## Contributing

Want to add new icons? Check out [CONTRIBUTING.md](CONTRIBUTING.md) for SVG grid rules, naming conventions, and pull request guidelines.

## License

MIT © [Ohualtex](LICENSE)
