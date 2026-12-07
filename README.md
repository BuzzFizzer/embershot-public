# <img src="./assets/icon.png" width="32" height="32" alt="Embershot Icon" /> Embershot · Optical Capture & QA Studio

**Local-first screenshot, screen video, animated GIF, live CSS restyling, and frontend QA studio for Chrome & Firefox (Manifest V3).**

> **Current Release:** `v2.3.0` · [Download Latest Release](https://github.com/BuzzFizzer/embershot-public/releases/latest) · [Privacy Policy](./PRIVACY.md) · [Release Notes](./CHANGELOG.md) · [Security Policy](./SECURITY.md) · [Report an Issue](https://github.com/BuzzFizzer/embershot-public/issues)

![Embershot Optical Studio Hero](./assets/store/screenshot-01-studio-capture.png)

---

## Why Embershot?

Embershot captures viewports, stitched full pages (including nested dashboard scrollers), custom regions, unclipped DOM elements, animated GIFs, and local MP4/WebM + Mic screen videos, paired with an in-page **Live CSS & DOM Studio** and an on-device **Optical Studio** for non-destructive markup, automatic PII redaction, background chroma removal, QA Flight Recording, visual diffing, Encrypted Private Vault storage, and 9-format export, with **zero mandatory cloud accounts and zero telemetry trackers**.

---

## Download & Install

Grab the prebuilt browser extension archives from the [GitHub Releases](https://github.com/BuzzFizzer/embershot-public/releases/latest) page:

- **Chromium (Chrome / Edge / Brave / Arc / Vivaldi — Manifest V3):** Download `embershot-2.3.0-chromium.zip`, extract the archive, open `chrome://extensions` (or your browser's extensions page), turn on **Developer mode**, and click **Load unpacked** on the extracted directory.
- **Firefox:** Download `embershot-2.3.0-firefox.zip`. Standard Firefox blocks permanent installs of unsigned `.zip` packages; extract and load it temporarily from `about:debugging#/runtime/this-firefox` (**Load Temporary Add-on...** -> `manifest.json`), or install the signed listing from Firefox Add-ons (AMO).
- **Checksums:** Every release includes `SHA256SUMS.txt` so you can verify archive integrity locally before loading.

---

## Core Capabilities

### 1. Capture Modes, Responsive Stage, Screen Video Bay & Live In-Page CSS Studio
- **Visible Viewport (`Alt+Shift+V`):** Instant device-pixel-synchronized viewport snap with configurable post-capture routing (`TOAST`, `STUDIO`, `COPY`, `SAVE`, `COPY+EDIT`).
- **In-Page Responsive Viewport Stage:** Test and capture `375×812` Mobile, `768×1024` Tablet, `1440×900` Laptop, `1920×1080` Desktop, or custom `W × H` viewports inside the active tab with orientation swap, scale-to-fit, and zero OS window resizing.
- **Full Webpage Stitch (`Alt+Shift+F`):** Multi-slice scroll & stitch engine with nested dashboard scroller & open Shadow DOM detection, `scroll-snap` neutralization, sticky-header suppression (`Lock Fixed`), lazy-image hydration, and seam-safe animated GIF freezing.
- **Custom Region (`Alt+Shift+S`) & DOM Element (`Alt+Shift+E`):** Crosshair selection reticle with aspect-ratio locks, numeric `X / Y / W / H` inputs, unclipped element stitching, animated GIF capture, and live **Region & Element Video Recording** straight into the Studio timeline.
- **Studio Screen, Window & Tab Video Bay:** Record local `1080p`/`720p` screen, window, or tab video with optional system audio and microphone voiceover directly into IndexedDB, use the collapsible right-edge **Video Trim & Export Dock** for `IN`/`OUT` bounds and resolution/FPS presets, export `MP4`/`WebM`/`GIF`, or **Snap Still Frame** into Studio for vector annotation.
- **Live In-Page CSS & DOM Studio:** Draggable Shadow DOM visual & raw CSS restyling dock with optical box-model redlines, interactive page `classList` toggle chips, inline `contenteditable` copy editing, `:hover`/`:focus-visible`/`:active` state simulation, `Ctrl+Z`/`Ctrl+Y` undo, dual **Override Tailwind v4** & **Merged `class="..."`** copy, and 1-click **Compare Before / After** in Studio's Split-Curtain comparator.

### 2. Non-Destructive Optical Studio
- **14 Canvas Tools:** `Select / Pan`, `Crop` (with auto-trim margins), `Arrow` (straight, curved Bezier, elbow), `Line`, `Box / Ellipse`, `Brush`, `Highlighter`, `Step Counter`, `Text Callouts & In-Place Image Text Replacement`, `Optical Loupe & Spotlight`, `Pixel Redline Ruler`, `Multi-Format Eyedropper`, `PII Auto-Shield Redaction`, and `Dual Markup / Pixel Eraser`.
- **Region Patch / Image Merge:** Merge cropped regions from other captures (Edited or Raw), clipboard pastes (`Ctrl+Shift+V`), or local image files onto static captures with Seamless and Inset Card presets, z-ordered redaction over patches, Hybrid Vector SVG export, and Encrypted Vault patch storage.
- **Smart-Holes Chroma Key:** Remove solid or shaded backgrounds to transparent alpha (clearing enclosed letter counters automatically) or swap to custom solid backdrops with split-curtain preview and touch-up brushes.
- **Visual Regression Comparator:** Compare any two captures via **Split Curtain**, **Onion Skin**, **Side-by-Side**, or **Pixel Diff** with mismatch metrics, framework stack diffs, and **Save to Studio** compositing directly into the Optical Buffer.
- **Animated GIF89a & Video Timelines:** Scrub, trim In/Out ranges, adjust frame delays, reverse, boomerang, or export lossless/adaptive 255-color GIFs, MP4, and WebM clips.
- **Custom Themes & Seasonal Studio Decorations:** Switch Light and Dark modes, built-in or custom brand palettes, Google Fonts, corner geometry, and optional seasonal Studio themes (Christmas, New Year's, Spring Sakura, and Halloween) with calendar Auto mode, Off toggle, and 1-click preview buttons in Settings -> 01 · Appearance.

![DOM CSS X-Ray & Design Tokens](./assets/store/screenshot-03-design-system.png)

### 3. Frontend QA Inspectors (`Alt+1` - `Alt+0`)
- **Presentation Framing (`Alt+1`)** & **Chroma Background Removal (`Alt+2`)**
- **DOM CSS Telemetry & X-Ray Grid (`Alt+3`):** Inspect box-model metrics, computed styles, `8px` / `12-col` grids, and WCAG contrast.
- **Design System & Tokens (`Alt+4`):** Audit computed colors, CSS `:root` variables, typography scale, spacing rhythm, shadows, and Z-index layers; copy as CSS, Tailwind v3/v4, or W3C JSON.
- **Page Images, Inline SVGs & SEO (`Alt+5`):** Extract resolved inline SVGs with built-in **SVGO-Lite SVG Minification** (as SVG, Vue SFC, React JSX, Data URI, or `.ZIP`), preview social cards, and check `H1`-`H6` outlines.
- **Tech Stack Detector (`Alt+6`):** Offline signature detection across **1,327 frameworks and tools** in 16 collapsible categories with per-framework detection proof.
- **Page Links & Health Verifier (`Alt+7`):** Audit internal/external/anchor links, verify live HTTP statuses with rate-limit-safe pacing, and highlight broken links on the canvas.
- **Cookies & Web Storage (`Alt+8`):** Inspect masked cookies, `localStorage`, and `sessionStorage` with optional `HttpOnly`/`SameSite` security audits and 6 export formats.
- **Issue Context, 1-Click Ticket Handoff & BYO Cloud Push (`Alt+9`):** Open secret-scrubbed **GitHub, Linear, GitLab, or Jira** tickets with the annotated PNG auto-copied to your clipboard, dispatch captures or visual comparisons to multiple named **Slack Webhooks**, **Slack Bot API (`slack.com` / `files.slack.com`)** channels, or **Discord Webhooks / Thread IDs** via the Push Composer, upload and test **S3 / Cloudflare R2** buckets (`AWS4-HMAC-SHA256`), or export self-contained **HTML**, **Markdown**, and **JSON** QA bug reports.
- **Session Flight Recorder & Core Web Vitals (`Alt+0`):** Inspect passive `LCP`, `CLS`, `INP`, `FCP`, and `TTFB` vitals plus opt-in secret-scrubbed console errors, failed/slow network requests, and user click breadcrumbs.

### 4. Nine Local Export Formats & Encrypted Private Vault
- **9 Native Encoders:** `PNG`, `WEBP`, `JPEG`, `AVIF`, `BMP`, **4-Layer Editable Hybrid `SVG`**, `GIF`, multi-size `ICO`, and `PDF` (single page, multi-page deck, or stitched walkthrough strip).
- **Zero-Knowledge Private Vault:** Protect sensitive captures and folders at rest in IndexedDB using WebCrypto `PBKDF2` (`SHA-256`) + `AES-256-GCM` encryption with a 4-digit PIN and one-time Recovery Key.
- **9 Interface Languages:** English, Français, العربية (full RTL), Español, Deutsch, 日本語, Português, 简体中文, and 한국어.

### 5. Local MCP Server for AI Coding Agents (`embershot-mcp`)
Connect **Claude Code**, **Cursor**, **Windsurf**, **Antigravity**, or **VS Code** directly to your browser over `127.0.0.1` with zero cloud relay. Enable **Local MCP** in **Settings -> 06 · Integrations**, copy your generated `emb_local_...` token or editor snippet, and click **Send to AI Agent** on any capture (Private Vault items stay excluded, PII redactions burn into staged images, and queued items can be reviewed or removed individually in Settings).

![Local MCP Server & All-in-One Studio](./assets/store/screenshot-02-local-mcp.png)

```bash
claude mcp add embershot -e EMBERSHOT_MCP_TOKEN=YOUR_TOKEN -e EMBERSHOT_MCP_PORT=49381 -- npx -y embershot-mcp
```

All seven read and queue-management tools (`embershot_list_staged_captures`, `embershot_get_capture_bundle`, `embershot_get_flight_recorder_logs`, `embershot_get_dom_and_css_changes`, `embershot_get_page_diagnostics`, `embershot_get_visual_diff`, and `embershot_clear_staged_captures`) share a multi-editor hub on port `49381` with constant-time bearer auth and extension-origin verification.

---

## Privacy & Permissions Transparency

Embershot is engineered around strict local-first privacy:
- **Zero Cloud Uploads:** Every capture, annotation, redaction, background removal, vault encryption, and format conversion runs 100% locally in your browser.
- **Minimal Install Permissions:** Optional `cookies` and site host permissions (`*://*/*`, plus `<all_urls>` on Firefox) are **never** requested at install, only on-demand when you explicitly trigger a deep scan, link check, cookie unlock, protected GIF download, or push/upload to BYO Slack, Discord, or S3/R2 endpoints, and can be revoked anytime in **Settings -> Permissions & Access**.
- Read the full [Privacy Policy (PRIVACY.md)](./PRIVACY.md) for complete storage key and permission details.

---

## Support & Feedback

This public repository hosts Embershot's verified **Privacy Policy**, **Release Notes**, **Security Policy**, and **Public Issue Tracker** while the core extension source remains in a private repository.

- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/BuzzFizzer/embershot-public/issues/new/choose)
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md)
- **Release History:** [CHANGELOG.md](./CHANGELOG.md)
- **Security Disclosures:** [SECURITY.md](./SECURITY.md)
