# Dark Mode Orchestrator

![CSS](https://img.shields.io/badge/CSS-Theming-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-Logic-F7DF1E)
![License](https://img.shields.io/badge/License-MIT-green)

A universal dark mode management solution for web applications. Provides seamless light-to-dark theme switching with system preference detection, persistent user choices, and smooth CSS transitions.

## Features

- Automatic detection of system color scheme preference
- Manual toggle with persistent user preference (localStorage)
- Smooth CSS transitions between light and dark themes
- CSS custom property-based theming for easy customization
- Framework-agnostic -- works with React, Vue, Angular, or vanilla JS
- Zero-flicker page load with pre-rendered theme

## Tech Stack

| Technology | Purpose                |
|------------|------------------------|
| CSS3       | Theme definitions      |
| JavaScript | Toggle logic & storage |
| Make       | Build automation       |

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/razinahmed/dark-mode-orchestrator.git
cd dark-mode-orchestrator
```

2. Include the theme stylesheet:

```html
<link rel="stylesheet" href="styles/theme.css" />
```

3. Add a toggle to your page:

```html
<button onclick="toggleDarkMode()">Toggle Theme</button>
```

## Theme Variables

| Variable       | Dark Value | Description           |
|----------------|------------|-----------------------|
| `--primary`    | `#00d4aa`  | Accent color          |
| `--background` | `#1e1e2e`  | Background color      |

## Integration

```javascript
// Detect system preference
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;

// Apply theme
document.documentElement.setAttribute('data-theme', prefersDark ? 'dark' : 'light');
```

## Build

```bash
make build
make test
```

## Project Structure

```
dark-mode-orchestrator/
  styles/
    theme.css       # Light and dark theme definitions
  Makefile          # Build commands
  LICENSE           # MIT License
```

## Contributing

Contributions are welcome. Please ensure theme transitions are smooth and accessible.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
