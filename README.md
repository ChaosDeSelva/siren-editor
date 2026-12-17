# Siren Editor

A browser-based diagram editor with live preview, AI chat, and project management — all in a single HTML file.

## Features

- **Live Diagram Editor** — CodeMirror-powered editor with syntax highlighting and real-time preview
- **Multiple Diagram Types** — Flowcharts, sequence diagrams, class diagrams, state diagrams, ER diagrams, Gantt charts, pie charts, mindmaps, timelines, and more
- **Export** — PNG (2x–8x), SVG, and PDF export with optional notes
- **Sharing** — Copy diagram links or generate short URLs
- **Projects** — Organize diagrams into projects with import/export (JSON)
- **AI Chat** — Built-in chat panel for diagram assistance
- **Notes & Annotations** — Add annotations directly on diagrams
- **Revision History** — Track and restore previous versions
- **Keyboard Shortcuts** — Full shortcut support (Cmd+S, Cmd+O, Cmd+/, F for fullscreen, N for notes, etc.)

## Getting Started

No build step required for development — just open `index.html` in a browser:

```bash
open index.html
```

## Building for Production

The build step minifies HTML, CSS, and JavaScript into `min/index.html`:

```bash
# Install dependencies
npm install

# Build minified version
npm run build

# Output: min/index.html
```

To clean the build output:

```bash
npm run clean
```

## Tech Stack

- Pure HTML, CSS, and JavaScript (no frameworks)
- [CodeMirror 5](https://codemirror.net/5/) — Code editor
- [Mermaid](https://mermaid.js.org/) — Diagram rendering
- IndexedDB — Local storage for projects and chat history
- Google Fonts (Inter)

## Analytics

Optional Google Analytics support. To enable, set your measurement ID in `index.html`:

```js
window.GA_MEASUREMENT_ID = 'G-XXXXXXXXXX';
```

Leave it as an empty string to disable (default).

## License

All rights reserved.

## Privacy

Siren Editor runs entirely in your browser. There is no backend.

- **Diagrams and projects** are saved in your browser's IndexedDB and localStorage. Nothing is uploaded.
- **AI chat** uses your own Claude API key. The key is kept in `sessionStorage` (cleared when the tab closes) and is sent only to `api.anthropic.com`.
- **Share links** put the diagram in the URL fragment (`#share=...`), which browsers never send to a server.
- **Short links** are optional. Choosing "Short link" sends the share URL, including the diagram, to the public is.gd shortener.
- **Analytics** are off. Google Analytics loads only if you set `GA_MEASUREMENT_ID`.

## Hosting on GitHub Pages

The app is a single static `index.html`, so it can be served straight from the repository:
Settings > Pages > Deploy from a branch > `main` / root.

## License

MIT. See [LICENSE](LICENSE).
