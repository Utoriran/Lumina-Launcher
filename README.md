# Lumina Launcher

A sleek, minimalist deep-space themed app launcher for Windows, built with Electron.

## File structure

```
lumina-launcher/
├── package.json
├── main.js          # Electron main process (window, IPC, file I/O, safe launching)
├── preload.js        # Secure contextBridge API exposed to the renderer
├── index.html         # UI markup
├── styles.css        # Deep-space theme + CSS-only hover/active animations
├── renderer.js        # App state, rendering, drag-and-drop, modals, context menus
└── build/
    └── icon.ico       # (optional) your own .ico for packaging
```

## 1. Install dependencies

Requires [Node.js](https://nodejs.org) (v18+) installed.

```bash
cd lumina-launcher
npm install
```

## 2. Run the app

```bash
npm start
```

This launches Electron and opens the Lumina Launcher window.

## 3. Data file

On first run, Lumina creates `launcher_data.json` inside Electron's `userData`
folder (typically `%APPDATA%\lumina-launcher\launcher_data.json` on Windows).

Schema:

```json
{
  "categories": ["Software", "Games", "Other"],
  "shortcuts": [
    {
      "id": "sc_1234567890_ab12cd",
      "name": "Visual Studio Code",
      "path": "C:\\Users\\You\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe",
      "args": "",
      "category": "Software"
    }
  ]
}
```

To import existing shortcuts, close the app, edit/replace this JSON file with
your own data in the same shape, then relaunch Lumina.

> Tip: if you'd rather keep the data file next to the app instead of in
> `userData` (fully portable install), open `main.js` and change:
> ```js
> const DATA_FILE = path.join(app.getPath('userData'), 'launcher_data.json');
> ```
> to:
> ```js
> const DATA_FILE = path.join(__dirname, 'launcher_data.json');
> ```

## 4. Package into a standalone Windows .exe

Lumina uses `electron-builder`, already listed as a dev dependency.

```bash
npm run dist
```

This produces an NSIS installer (and unpacked app) inside the `dist/` folder,
e.g. `dist/Lumina Launcher Setup 1.0.0.exe`.

Optional: drop your own icon at `build/icon.ico` (256x256 recommended) before
running `npm run dist` — `package.json` is already wired to use it.

## Features recap

- Deep-space theme (`#090A0F` background, `#121520` cards, `#F8FAFC` text, `#8B95B0` muted labels)
- Pure CSS 60fps hover/active animations (`transform: scale()`, `box-shadow`, `border-color`, 180ms `cubic-bezier(0.22, 1, 0.36, 1)`)
- Global live search bar
- Centered floating pill-bar for categories, with an "All" view
- Drag-and-drop reordering of categories, plus right-click **Move Left / Move Right**
- Right-click **Delete Category** (default categories Software/Games/Other are protected; their shortcuts move to "Other")
- `+ Add Shortcut` modal — Display Name, Target Path/URL with native file picker, optional Launch Arguments, Category selector
- Modal closes on Cancel, ✕, Escape, or click-outside
- Right-click a card for **Launch / Edit / Delete**
- Safe launching via `shell.openPath` (for `.exe`/`.lnk`/`.bat` with no args) or a detached `child_process.spawn` (when launch arguments are supplied), and `shell.openExternal` for URLs — no blocking the UI, no flashing console windows
- JSON persistence to `launcher_data.json` with a simple `{ categories, shortcuts }` schema
