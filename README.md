# Tex — LaTeX to PDF Chrome Extension (Manifest V3)

<p align="center">
  <img src="https://raw.githubusercontent.com/abhiram-tekulapalli/project_readme_assets/main/header.svg" alt="Tex — LaTeX to PDF Chrome Extension" width="100%" />
</p>

<p align="center">
  <a href="https://developer.chrome.com/docs/extensions/mv3/"><img src="https://img.shields.io/badge/Chrome%20Extension-MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Extension MV3"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-5.4+-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"></a>
  <a href="https://tectonic-typesetting.github.io/"><img src="https://img.shields.io/badge/Engine-Tectonic%20LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="Tectonic"></a>
  <a href="https://developer.mozilla.org/en-US/docs/WebAssembly"><img src="https://img.shields.io/badge/WebAssembly-Enabled-654FF0?style=for-the-badge&logo=webassembly&logoColor=white" alt="WebAssembly"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License"></a>
</p>

---

## 🎯 Overview

**Tex** is a Manifest V3 Chrome extension that lets you **compile LaTeX to PDF directly in your browser** — no external services, no uploads, fully local. Paste LaTeX source, click compile, preview the PDF, and download `document.pdf`.

Built with **Tectonic (WASM)** for fast, accurate LaTeX compilation in the browser via WebAssembly.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📄 **Local LaTeX Compilation** | Tectonic WASM engine — runs entirely in-browser via WebAssembly |
| 🎯 **Zero-Config** | No TeXLive, no Docker, no server — just install and use |
| ⚡ **Instant Preview** | Live PDF rendering with zoom, pan, page navigation |
| 💾 **Download PDF** | One-click `document.pdf` download |
| 🎨 **Syntax Highlighting** | CodeMirror editor with LaTeX syntax highlighting |
| 📦 **Offline-Capable** | Works without internet after first load (WASM cached) |
| 🔒 **Privacy-First** | Your LaTeX source never leaves your browser |

---

## 🚀 Quick Load (Developer Mode)

1. Open Chrome → `chrome://extensions`
2. Toggle **Developer mode** ON (top right)
3. Click **Load unpacked** (top left)
4. Select the `tex/` directory (or `dist/` after `npm run build`)
5. Click the **Tex** icon in your toolbar → start compiling!

---

## 🛠️ Development Setup

### Prerequisites

- **Node.js** 18+
- **npm** / **bun** / **pnpm**

### Install & Build

```bash
# Clone
git clone https://github.com/abhiram-tekulapalli/tex.git
cd tex

# Install dependencies
npm install

# Development (with HMR)
npm run dev

# Production build
npm run build
# → outputs to dist/
```

### Load Development Build

1. Run `npm run dev`
2. Chrome → `chrome://extensions` → **Load unpacked** → select `dist/` folder
3. Extension reloads automatically on code changes

---

## 📁 Project Structure

```
tex/
├── public/                 # Static assets (manifest.json, icons)
├── src/
│   ├── background.ts       # Service worker (MV3)
│   ├── content.ts          # Content script (if needed)
│   ├── popup/              # Extension popup UI
│   │   ├── Popup.tsx       # Main popup component
│   │   ├── Editor.tsx      # CodeMirror LaTeX editor
│   │   ├── Preview.tsx     # PDF.js viewer
│   │   └── styles.css
│   ├── wasm/               # Tectonic WASM loader
│   │   ├── tectonic.js     # WASM glue code
│   │   └── tectonic.wasm   # Compiled Tectonic engine
│   └── utils/              # Helpers, types
├── manifest.json           # MV3 manifest
├── vite.config.ts          # Vite + WASM config
├── tsconfig.json
├── package.json
└── README.md
```

---

## ⚙️ How It Works

```
User pastes LaTeX
       │
       ▼
CodeMirror Editor (syntax highlighting, linting)
       │
       ▼
Tectonic WASM Engine (WebAssembly)
       │
       ├──► Parses LaTeX source
       ├──► Resolves packages (on-demand download)
       ├──► Runs XeTeX compilation pipeline
       └──► Outputs PDF bytes
       │
       ▼
PDF.js Viewer (render, zoom, navigate)
       │
       ▼
Download document.pdf
```

---

## 📦 Key Dependencies

| Package | Purpose |
|---------|---------|
| `@tectonic-typesetting/tectonic-wasm` | Tectonic LaTeX engine compiled to WASM |
| `pdfjs-dist` | PDF rendering in browser |
| `codemirror` / `@codemirror/lang-latex` | LaTeX code editor |
| `vite-plugin-wasm` | WASM loading in Vite |
| `webextension-polyfill` | Cross-browser extension API |

---

## 🔧 Configuration

### Manifest V3 (`manifest.json`)

```json
{
  "name": "Tex",
  "version": "1.0.0",
  "manifest_version": 3,
  "permissions": ["activeTab", "scripting", "downloads"],
  "action": {
    "default_popup": "popup.html",
    "default_icon": { "128": "icon-128.png" }
  },
  "content_security_policy": {
    "extension_pages": "script-src 'self' 'wasm-unsafe-eval'; object-src 'self'"
  }
}
```

> **Note:** `wasm-unsafe-eval` required for Tectonic WASM instantiation.

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| WASM fails to load | Ensure `vite.config.ts` has `wasm` plugin; check CSP allows `wasm-unsafe-eval` |
| Package not found | Tectonic downloads packages on-demand — check internet connection |
| Compilation timeout | Large documents may exceed extension CPU limits — split into parts |
| PDF doesn't render | Check DevTools console for PDF.js errors; ensure PDF bytes valid |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 👨‍💻 Author

**Tekulapalli Abhiram**  
[@abhiram-tekulapalli](https://github.com/abhiram-tekulapalli)

---

<p align="center">
  <img src="https://raw.githubusercontent.com/abhiram-tekulapalli/project_readme_assets/main/footer.svg" alt="Footer" width="100%" />
</p>