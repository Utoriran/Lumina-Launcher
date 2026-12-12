# ✦ Lumina Launcher

**Lumina** is a minimalist, deep-space-themed desktop and game launcher for Windows. Built with Electron, it blends a calm, starry void aesthetic with the nostalgic, tactile feel of classic console and OS interfaces like the **PSP XMB**, **Nintendo Wii / Wii U**, and **Windows XP**.

---

## ✨ Features

- **Deep-Space Minimalist UI:** Frameless window design with native Windows controls, subtle glowing borders, and a twinkling background starfield.
- **Smooth Directional Navigation:** Hardware-accelerated sliding transitions when switching between categories (**Software**, **Games**, **Other**, or your own custom tabs).
- **Nostalgic Synthesized Audio (`Nostalgia` Sound Pack):** Zero-latency UI chimes, hover ticks, and launch swells generated in real time via the Web Audio API—no external audio files required, complete with volume slider and mute controls.
- **Smart Shortcut & Icon Handling:**
  - Automatically resolves Windows `.lnk` shortcuts directly to their target executables to avoid generic shortcut arrow overlays.
  - Ignores generic file-handler icons (such as browser icons on `.html` files) in favor of clean first-letter monogram badges.
  - **Built-in 1:1 Square Icon Cropper:** Upload any custom image and pan/zoom it inside a square frame for any shortcut.
- **Optional On-Demand Library Scanner:** Manually scan and cherry-pick installed **Steam** games, **Epic Games** titles, and **Desktop** shortcuts via a filterable checklist—nothing is ever mass-imported without your permission.
- **Bulk Management (`Manage All`):** Select multiple shortcuts at once to move them between categories or clean up your library in bulk.
- **Local & Lightweight Persistence:** All shortcuts, categories, custom icons, and preferences are saved locally in `launcher_data.json`.

---

## 🚀 Getting Started

### Option 1: Download the Windows Release (Recommended)
1. Head over to the [**Releases**](../../releases) page.
2. Download the latest Windows `.zip` or `.exe` package.
3. Extract (if zipped) and run **Lumina**—no coding tools or setup required.

*(Note: Because Lumina is an independent, unsigned app, Windows SmartScreen may show a prompt on first launch. Click **More info → Run anyway** to open it.)*

### Option 2: Run from Source
If you want to modify or build Lumina yourself, make sure you have [Node.js](https://nodejs.org/) installed:

```bash
# Clone the repository
git clone [https://github.com/YOUR_USERNAME/lumina-launcher.git](https://github.com/YOUR_USERNAME/lumina-launcher.git)
cd lumina-launcher

# Install dependencies
npm install

# Launch Lumina
npm start
