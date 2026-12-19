# Embershot Release Notes

All notable user-facing features, improvements, and bug fixes across Embershot releases.

## v2.3.2 (2026-12-21)

> Long pages stay intact, demo samples respect buffer limits and export filenames match the saved format.

### ✨ Features
- Capture the last train to Ember Bay in the Pro dialog. Scrub through the scene and develop a print.
- Pages taller than 16,384 pixels now scale down to fit the image, including the bottom of the page.

### 🛠️ Improvements & Changes
- Use the side rails to switch Settings sections or browse release notes by version. Storage has a new layout, and dialog controls fit more languages.
- Full-page capture uses less memory by decoding one screenshot at a time during stitching.

### 🐛 Bug Fixes
- Inspector tools keep their width as you switch. The short fade respects reduced motion.
- If an image preview needs site access, you can load it directly in Page Images without opening a new capture.
- Auto-Shield checks every line for custom patterns and includes those matches in the count.
- You can move older captures into the Vault and include them in ZIP exports, even past the first 25 items.
- Deep Scan works in Firefox. Tech Stack ignores Embershot overlays and checks the page generator before reporting Astro or Shopware.
- The MCP connection badge updates when the local hub disconnects or reconnects.
- Demo samples now check for space before loading. When the buffer fills up, unstarred samples go first.
- If your browser saves WebP or PNG instead of AVIF, ZIP filenames and export notices show the saved format.
- Adding or duplicating a step after erasing a marker gives it a new number.
- The popup fits all nine languages. The capture count and low-space warning now share the footer.
- Sticky tabs in scrolling panes stay with their section. With Lock Fixed on, dashboard headers and tall sidebars appear only once.
- Floating controls near the bottom of the first screen no longer cover article text when you freeze fixed elements.

## v2.3.1 (2026-12-14)

> Toggle seasonal effects in Studio, compare Pro plans and see which daily export limit you reached.

### ✨ Features
- Use the sparkles button next to Hide bottom controls to turn seasonal effects on or off. Choose a theme or follow the calendar in Settings > Appearance.
- The store gallery now includes an example of sharing a screenshot through Local MCP.

### 🛠️ Improvements & Changes
- Christmas, New Year, Sakura and Halloween have new illustrated stickers and animated backdrops. Click a sticker or brush the zoom bar to see it react. Decorations stay out of exports and respect reduced motion.
- The Pro dialog puts the seven-day free trial beside a sample capture. Monthly is selected by default. Choose a plan, then click Buy to open checkout.
- Compare Free and Pro in four expandable groups with icons and feature counts. The dialog resizes as you open and close sections and keeps your plan selected.
- See how much time is left in your trial. If you already have Pro, the dialog opens with your license and billing controls. Expand View plans to see other options.
- Rewrote the extension summary in all nine languages to explain what you can do in the browser.
- Added transitions to context menus, dropdowns, settings categories, Studio subbars, the Optical Buffer toggle, GIF frame previews, stacked notifications, capture toasts, and guided tour scrims, plus RTL slide direction and Firefox slider hover parity.
- Auto-collapsed the left Optical Buffer rail below 1400px with automatic restore on wider windows, deepened Firefox modal scrims, added dark iframe scrollbars in Chrome's Responsive Viewport Stage, and tightened empty workspace, converter, tour, and inspector labels across all nine languages.

### 🐛 Bug Fixes
- Studio and the converter now distinguish the daily batch limit from the Pro export limit and show when the allowance resets.
- Corrected the store description to explain how to turn a video clip into a GIF.
- Fixed clipped Pro preview CTAs, Compare split slider collisions, Arabic RTL favorite star overlap on popup thumbnails, stale video capture dimensions in Studio, and truncated Tech Stack, Assets, Elevation Shadow, and Theme Popover labels.
- Fixed empty Design System grid percentages, dangling font-weight dividers, unrounded or escaped Firefox Live CSS readouts, duplicate Tech Stack counts, and a German Color Picker header typo.

## v2.3.0 (2026-12-07)

> Non-destructive Region Patch image merging, Compare Save to Studio, and Hybrid SVG & Vault patch storage.

### ✨ Features
- Added non-destructive Region Patch image merging via a source crop modal with Edited/Raw toggle, Crop Copy Region, Ctrl+Shift+V clipboard overlay paste, and local image insert.
- Added Seamless and Inset Card patch presets, Shift-toggled aspect-ratio corner resize, horizontal/vertical flip, border, corner radius, and drop shadow controls in StudioToolDock.
- Added Compare Mode Save to Studio action to composite Split Curtain, Onion Skin, Side-by-Side, or Pixel Diff views directly into the Optical Buffer.
- Added Hybrid Vector SVG image patch export (<image>, <clipPath>, shared drop-shadow filter, transform, border rect) and AES-GCM Encrypted Vault patch encryption.

### 🛠️ Improvements & Changes
- Stored placed overlay patches as independent cropped PNG or sniffed-MIME blobs in IndexedDB (overlay_<captureId>_<assetId> and vault_overlay_<captureId>_<assetId>) with save-time orphan pruning and quota attribution.
- Added Buffer card Merge Region onto Canvas, Canvas right-click Merge / Insert Patch submenu, and Command Palette patch actions.
- Support redacting directly over placed Image Patches (sampling composited patch pixels on canvas and raster-baking overlapped patches in Hybrid Vector SVG exports so unredacted bytes never leak).
- Stream large Local MCP queues above 24 MiB in chunks with SYNC_ACK confirmation and automatic reconnect after primary IDE restarts.
- Close webpage Shadow DOM overlays (mode: closed), require trusted user clicks on privileged capture and MCP controls, and declare Firefox optional technicalAndInteraction telemetry alongside updated PRIVACY.md disclosures.
- Removed live Region and Element GIF recording and the blocked-GIF tab sampling toggle while keeping Capture GIF, full-page GIF freezing, Studio GIF editing, and Video-to-GIF export.
- Detached the Private Vault toggle from the Optical Buffer search bar and aligned Input and Select heights with the 2px raised button lip across Studio, Settings, modals, subbars, and the popup.

### 🐛 Bug Fixes
- Blocked overlay placement on animated GIF or video timelines with a static-only notice while keeping animated captures usable as merge sources.
- Preserved overlay blobs across Undo/Redo history entries, capture clones, delete/undo backups, Vault sessions, and safe ImageBitmap disposal.
- Fixed Region Patch placement races on rapid capture switches, preserved original JPEG/WebP/GIF/AVIF patch MIME types, decremented Encrypted Vault byteSize on orphan patch cleanup, and isolated Vault copied patches from non-Vault captures.
- Fixed MCP hub crashes on null JSON frames, early-abort video trim timer errors, zero-length custom PII regex freezes, Studio chassis and compare scratch canvas leaks, MCP port input typing, and stale GIF buffer hover previews.
- Hardened Flight Recorder reload and cross-origin disarming, background tab-sender checks, HEAD-only same-origin link probes, IPv6 SSRF and redirect guards, Firefox tab audio listener cleanup, and Whop license Worker validation.
- Kept Firefox Region and Element video recordings alive when leaving the tab via tabs.captureTab when site access is granted, or automatic pause and resume on return.
- Stopped custom context-menu Copy from appending trailing spaces and blank lines when selecting read-only headings such as Design System & Tokens.

## v2.2.1 (2026-11-30)

> Multi-channel Slack & Discord push composer, MCP queue manager, SVG zoom scaling, and Studio polish.

### ✨ Features
- Added a live Local MCP Staged Queue list in Settings -> 06 · Integrations with thumbnails, domain and telemetry badges, Select All checkboxes, Remove Selected, and per-item removal.
- Rebuilt the Version History & Release Notes dialog as a wider two-pane master-detail view with instant search and grouped 2.x.x / 1.x.x version navigation.
- Added multi-channel Slack and Discord destinations in Settings -> 06 · Integrations with named channels, Discord Thread IDs, and native Slack Bot uploads.
- Added a Push Composer dialog with channel switching, Vault disclosure confirmation, section toggles, Ctrl+Enter send, and Compare Subbar push.
- Added a Test Connection check (SigV4 HEAD) and a Public Base URL warning for Cloudflare R2 buckets in Settings -> 06 · Integrations.
- Added seasonal Studio decorations for Christmas, New Year's, Spring Sakura, and Halloween with ambient backdrop particles, zoom-bar trim, interactive HUD toppers, and Auto/Off plus 1-click preview button groups in Settings -> 01 · Appearance.

### 🛠️ Improvements & Changes
- Replaced the Flight Recorder & Web Vitals rail label and waveform icon with a concise Flight Recorder title and balanced dial icon so all rail buttons share identical height.
- Updated Chromium, Firefox, and Shadow DOM scrollbars to a quiet inset pill that brightens on hover while reserving stable gutter width with extra content padding.
- Overhauled the Pro upgrade plan cards as full-height CNC hardware spec modules with domain icon tiles and expanded the embershot-mcp setup and tool documentation.
- Refined Studio header, sidebar, and modal sizing for 14-inch 1920x1080 displays across 100%, 125%, and 150% OS scaling.
- Upscaled imported SVGs below 512px to a crisp 512px working stage while preserving viewBox, filled buffer/popup SVG thumbnails, added lossless zoom canvas re-rasterization, and preserved pure vector markup on unedited .svg exports.
- Prepared webhook media automatically by keeping animated GIFs under size limits, rasterizing unedited SVGs to PNG, and stepping large images down to WebP.
- Enriched Discord and Slack cards with top console and network failures, Web Vitals, Live CSS diffs, Compare metrics, and automatic PNG clipboard fallback.

### 🐛 Bug Fixes
- Fixed French and long-locale text bleeding past the Settings modal sidebar divider and overflowing multi-column buttons or tabs.
- Hid image-only zoom, fit, minimap, and Hold: Original controls from the Studio bottom HUD and keyboard shortcuts during video editing, leaving History, Info, and Hide.
- Fixed popup footer shortcut keycap bottom-lip clipping and normalized Local MCP Settings Port, Agent Image Format, and Bearer Token controls to compact xs height.
- Fixed query token leaks in webhook payloads, unescaped Slack mrkdwn or Discord links, auth-gated R2 image URLs, and pre-permission Pro quota charges.
- Redacted query tokens and Bearer secrets from 1-Click Issue Tracker tickets and Markdown, HTML, and JSON Evidence Bundles, while blocking Encrypted Vault captures from external ticket handoffs.
- Converted SVG and GIF captures to PNG during Issue Tracker clipboard copy, waited until S3 / R2 uploads succeed before counting daily Pro quota with a private R2 link notice, and trimmed non-extension files from Firefox AMO source zips.

## v2.2.0 (2026-11-23)

> Local 127.0.0.1 MCP server for AI coding agents, zero-setup AI Prompt Bundles, and vision-safe capture staging.

### ✨ Features
- Added opt-in Local MCP Bridge (127.0.0.1) in Settings -> 06 · Integrations with 256-bit bearer token generation and 1-click config snippets for Claude Code CLI, Cursor, Windsurf, Antigravity, and VS Code.
- Published standalone embershot-mcp CLI package supporting stdio MCP tools and seamless Primary/Secondary multi-IDE hub sharing over localhost.
- Added Send to AI Agent across Studio Issue & QA (Alt+9), Header Export Menu, Canvas Context Menu, Compare Subbar, and Live CSS Studio with instant toast feedback and a quiet 3-minute IDE auto-sync window.
- Added zero-setup Copy AI Prompt Bundle across Studio and Live CSS Studio for copying LLM-ready Markdown (URL, QA notes, Live CSS Tailwind v4 classes, and Flight Recorder errors) with no external server required.

### 🛠️ Improvements & Changes
- Automatically clamped staged MCP screenshots and visual diffs to <= 4096px edge via stepped OffscreenCanvas resampling and <= 3.5 MB base64 while reporting original source dimensions.
- Burned PII redactions and pixel erasers into exported agent images while stripping overlapping DOM text nodes, broken-link coordinates, URL tokens, and raw cookie or storage values.
- Kept basic screenshot + QA note staging free forever and metered rich telemetry/diff AI bundles against the 3/day Free Pro allowance with unlimited access on Trial and Pro.

### 🐛 Bug Fixes
- Blocked Encrypted Private Vault items from MCP staging and excluded local integrations tokens and MCP queues from settings backups and browser sync.
- Hardened loopback WebSocket upgrades and HTTP RPC endpoints against DNS rebinding and non-extension browser Origins while keeping zero new manifest permissions.

## v2.1.0 (2026-11-16)

> Responsive Viewport Stage, Video Dock, separate Slack/Discord webhooks, zero-shift scrollbars, and SVG buffer fixes.

### ✨ Features
- Added an in-page Responsive Viewport Stage (375x812 Mobile, 768x1024 Tablet, 1440x900 Laptop, 1920x1080 Desktop, custom WxH, Rotate, and Scale-to-Fit) with same-origin iframe rendering, automatic Live-DOM fallback, and cropped Visible, Full-Page, Region, and Element captures.
- Added a collapsible right-edge Video Trim & Export Dock in Studio for precision IN/OUT bounds, Save Trimmed Clip, audio toggle, video resolution presets, and GIF frame rate or max-width controls.
- Added live Region and DOM Element video recording alongside uniform 10 FPS stream-sampled GIF recording, Document Picture-in-Picture controls, and a determinate export progress banner with Cancel support.
- Expanded Live CSS & DOM Studio with interactive page classList toggle chips, dual Override Tailwind v4 and Merged class views, alpha hex support, live keystroke preview, and an optical reticle HUD with redline T-caps.
- Split BYO webhook dispatch into separate Push Slack and Push Discord buttons in Issue & QA (Alt+9) and the Studio Header More Exports menu, with automatic S3/R2 screenshot embedding on Slack pushes when configured.
- Upgraded Discord embeds and Slack Block Kit messages with severity/status labels, capture mode, viewport/DPR telemetry, quoted notes, clickable tags, source page links, and version timestamps.
- Added automatic sequential numbering (#2, #3) for repeated captures on the same webpage along with matching export filename deduplication.

### 🛠️ Improvements & Changes
- Grouped Release Notes versions by major release series (2.x.x and 1.x.x) in compact side-by-side dropdown selectors.
- Replaced the cramped 52px Popup preview box with a 1-line Active Capture Bar (Mode, Title, Rename, and Favorite) and nearly doubled the 4-column buffer thumbnail height to 56px within the zero-scroll budget.
- Overhauled Pro Upgrade plan cards in 01 · Plans & Activation into a 3-zone layout with full-width prices, 3-cell Tier Highlights, un-truncated persona summaries, top-aligned 6-perk checklists, tighter modal height, and tactile raised CTA buttons.
- Auto-anchored the in-page Capture Toast beside Live CSS Studio so it never covers the editor dock, and prioritized avc3 MP4 codecs with buffered Web Vitals observers.
- Adopted a nine-tail aperture brand mark that recolors live across UI headers, the Studio tab favicon, and the browser toolbar button to match the active palette or custom theme.
- Switched scrollbars to a 6px floating pill style with stable gutters across Studio panels, modals, and Live CSS Studio so showing or hiding a scrollbar never shifts content.
- Bound the boot Splash Screen version badge directly to the app release version.

### 🐛 Bug Fixes
- Fixed Element Video and Element GIF recordings stalling at 0 frames on normal DOM elements by replacing W3C RestrictionTarget with a live-tracked, even-dimension canvas crop pipeline.
- Fixed overflowing DOM elements shifting upward when starting Element recordings by intersecting target bounds with the visible viewport, and fixed Element Picker click jitter and Enter confirmation.
- Fixed Live CSS Studio intercepting clicks on Capture Toast action buttons (STUDIO, PNG, PDF, COPY, and Close) and fixed 0-second full-page screenshots keeping the extension popup open.
- Fixed SVG captures in the Optical Buffer displaying PNG badges and stretching edge-to-edge by detecting actual MIME formats and centering SVGs on smart-contrast checkerboards.
- Fixed uneven action button and coordinate input heights in the Region and Element selection bar by locking every control to 28px with inline SVG icons.
- Fixed Chrome 121+ ignoring custom scrollbar styles and rendering native arrow steppers.
- Fixed Firefox Studio screen recording, Region/Element video and GIF recording, tab audio capture, microphone input controls, and WebM video export by bridging webpage playback audio into recordings, selecting audio-free WebM codecs on silent streams, adding background cropped video capture, and disabling unsupported MP4 export without consuming daily Pro credits.

## v2.0.0 (2026-11-09)

> Live CSS Studio, local MP4/WebM Video Bay, Alt+0 Flight Recorder, BYO R2/Webhook push, and SVG minifier.

### ✨ Features
- Added a Shadow DOM Live In-Page CSS & DOM Studio with hover redlines, breadcrumbs, visual/raw CSS & live text editing, Undo/Redo, Tailwind v4 mapping, and 1-click Before/After Studio Compare.
- Added an integrated Studio MP4/WebM + Microphone Video Bay with zero new permissions, IndexedDB & Encrypted Vault storage, In/Out trim, GIF conversion, and Snap Still Frame to Studio.
- Added a session-scoped Console, Network, Core Web Vitals & Breadcrumb Flight Recorder (Alt+0) with Reload & Record Boot, secret scrubbing, and automatic Evidence Bundle inclusion.
- Added 1-click zero-auth GitHub, GitLab, Linear & Jira issue handoff plus optional Bring-Your-Own Slack/Discord Webhooks and WebCrypto AWS4 S3/Cloudflare R2 direct upload (Settings -> 06 · Integrations).
- Added a zero-dependency pure-TypeScript SVG Minifier in Page Assets & SEO (Alt+5) and a cycling Post-Capture Quick Route bar in the zero-scroll Popup.

### 🛠️ Improvements & Changes
- Upgraded Full-Page and Element scroll stitching to score inner scroll containers even when body overflows slightly, traverse open Shadow DOM roots, stitch self-scrolling panes, and disable scroll-snap seams.
- Expanded passive page performance telemetry to capture TTFB, FCP, LCP, CLS, transfer size, and slow resources alongside failed HTTP statuses.
- Added Encrypted Vault AES-256-GCM support and quota accounting for recorded video clips.

### 🐛 Bug Fixes
- Fixed Element capture mode scrolling window instead of el.scrollTop when snapping self-scrolling overflow-y panes on multi-pane dashboards.
- Prevented CSS scroll-snap-type mandatory rules from snapping mid-slice and duplicating full-page capture seams.

## v1.5.0 (2026-11-02)

> Optical searchbars, 1,300+ Tech Stack & Proof, live Link Health, SVG fixes, multi-Locate, and Replace Image Text.

### ✨ Features
- Overhauled all 12 searchbars into Optical Telemetry Bars with reticle wells, top scanline glow, live match counters, Escape-to-clear, and global / quick-focus.
- Expanded Tech Stack detection to 1,300+ signatures across 16 categories (including AI & LLM) with a per-framework Detection Proof modal and 1-click Copy.
- Added live per-URL Link Health streaming with an active URL ticker, pulsing CHECKING cards, smart auto-follow, same-origin auth fallback, and a Restricted (401/403) status filter.
- Added multi-occurrence Locate on Canvas across Design System Colors, Typography, Shadows, and Shapes, highlighting every match simultaneously and cycling 1/N on repeat clicks.
- Added a Patch Fill color picker, 1-click DOM text hit-testing, empty-string blanking, and auto-expanding patches to Replace Image Text, plus 2-column HTML Evidence Bundles, Google Fonts launcher, and stroke opacity.

### 🛠️ Improvements & Changes
- Upgraded Pro Upgrade modal plan cards with hover bleed clearance, billing value pills, persona callouts, and 6 concrete capabilities per tier alongside uniform full-height tabs and a one-time crypto notice.
- Made Detected Tech Stack collapsible and collapsed by default in Image Info, and updated the 4 Image Info metadata cards to recessed accent-bordered cards.
- Added smart per-tile Checker contrast for monochrome white and black SVGs in Page Assets & SEO.
- Removed summary/spec canvas-pinning buttons from Page Assets & SEO, Design System Tokens, Cookies & Web Storage, and Page Links while preserving visual Broken Link box pinning, and synced the public companion repo.

### 🐛 Bug Fixes
- Fixed empty standalone inline and sprite SVGs in Page Assets & SEO by rewriting computed URL paint-server IDs, preserving black fills under fill='none' ancestors, stripping hidden sprite styles, and inlining SVG2 CSS geometry.
- Fixed false HTTP 403 link-check failures on valid links via browser-standard Accept headers, expanded HEAD-to-GET status fallbacks, same-origin live-tab probing, and non-broken Restricted classification.
- Fixed Replace Image Text dropdown node selection, persistent Brush/Marker stroke opacity across sessions, and Popup Trial countdown badge clipping.

## v1.4.0 (2026-10-26)

> Live screenshot progress HUD, rate-safe link verification, collapsible Tech Stack, and unified recessed callout cards.

### ✨ Features
- Added a live on-page Screenshot-in-Progress HUD across Visible, Full-Page, Region, and Element modes with slice progress, countdowns, Cancel, and rAF shutter hiding.
- Added collapsible framework category groups with Expand / Collapse All controls in Tech Stack & Frameworks.
- Added Cancel and 1-click Retry 429 actions to Page Links & Health with a dedicated Rate Limited warning badge.

### 🛠️ Improvements & Changes
- Unified EmptyState, Inspector empty states, DOM CSS Telemetry header icon, and modal intro banners around recessed accent-bordered cards.
- Removed canvas stack-card pinning from Tech Stack & Frameworks and hid the export bar when zero technologies are detected.
- Deferred same-origin response-header probing until after pixel capture for instant screenshot shutter response.
- Updated Pro tier pricing to $5.99/mo, $29.99/yr (Save 58%), and $69.99 one-time Lifetime.

### 🐛 Bug Fixes
- Eliminated chrome-extension:// CORS errors when capturing or recording over cross-origin CDN GIFs and page assets.
- Prevented HTTP 429 bursts during link verification via #hash deduplication, per-host round-robin pacing, and Retry-After backoff.

## v1.3.0 (2026-10-19)

> 24-guide interactive overhaul, Demo Samples folder, click-through spotlight, and completion tracking.

### ✨ Features
- Expanded the Interactive Guide library to 24 workflows with new guides for Capture Modes & GIF Hydration, Explorer Capture Folders, Encrypted Private Vault, Crop/Markup/Dual Eraser, GIF Studio, and Command Palette/Shortcuts/Permissions.
- Added persistent Demo Samples seeding into a dedicated Demo Samples folder (SaaS v2/v1 compare pair, Chroma card with letter holes, and a 4-frame animated GIF89a) so guides work even in an empty Studio.
- Rebuilt the spotlight engine with a live 4-pane click-through cutout so highlighted controls stay interactive without closing the guide, plus ResizeObserver, modal, dock, and Arabic RTL collision-free card placement.
- Added guide launch triggers to Command Palette (Ctrl+K), a rebindable F1 Studio shortcut, Empty Studio, Tool/GIF/Compare Docks, and Popup Quick Settings.

### 🛠️ Improvements & Changes
- Replaced 4-per-page Guide Catalog pagination with a pinned search and 5-category filter bar above a scrollable 2-column grid with persistent X/24 completion badges.
- Retired the legacy YouTube/video walkthrough player and hardened extension CSP in favor of 100% local, click-through interactive Studio guides.

### 🐛 Bug Fixes
- Fixed broken guide targets, mismatched Overview Tour step descriptions, missing staged PII/broken-link/GIF states, and un-reverted Chroma/X-Ray preview toggles when closing a guide.
- Fixed the DOM & CSS Telemetry inspector header quick-launch button opening the wrong guide.

## v1.2.1 (2026-10-12)

> Vault & Explorer folders, 4-tab Shortcuts, dual-edge card accents, and refresh persistence.

### ✨ Features
- Overhauled Capture Folders into an in-list Explorer directory with color-coded tactile rows, mini thumbnail peeks, count badges, root decluttering, and a sticky Back breadcrumb bar.
- Added zero-knowledge Encrypted Vault Folders: move entire folders into the Vault with AES-256-GCM encrypted folder metadata, browse folders inside unlocked Vault view, or restore folders back to the buffer.
- Added a non-empty Folder Deletion choice dialog so users can choose between moving captures back to All or permanently deleting both the folder and its captures.
- Reorganized Studio Keyboard Shortcuts into 4 single-row category tabs (Tools, Canvas & History, Inspector, Workspace & Export) with live search filtering and per-binding reset buttons.
- Persisted the active Studio capture (and open folder view) across page refreshes and Studio reopens while automatically prioritizing newly taken captures.

### 🛠️ Improvements & Changes
- Redesigned the Optical Buffer selected capture card indicator into a top-right corner 30% feathered accent (top-end right-to-left and end-edge top-to-bottom) paired with a subtle neutral hover lift.
- Introduced raised 2px-accented hardware cards inside recessed wells across Studio Settings, Popup Quick Settings, Keyboard Shortcuts, Release Notes, and Inspector helper callouts, and downsized shortcut item titles.
- Streamlined Version History & Release Notes to three single-line tabs (Features, Changes, Bug Fixes) with numbered tactile cards.

### 🐛 Bug Fixes
- Fixed duplicate checkmarks appearing on Copy and Apply buttons across Custom Swatches, Image Info, Evidence Export, and Crop subbars.
- Fixed top version switcher buttons in Release Notes having their bottom hardware lips and hover lifts clipped, and centered the Capture Folders header label beside its icon.

## v1.2.0 (2026-10-05)

> Region GIF recording, faster Firefox modals, tabbed release notes, and sharper Studio tools.

### ✨ Features
- Added interactive Region GIF Recording inside the region picker with an outside-region Stop HUD that opens straight into the GIF Timeline Editor.
- Added Selected-Object controls in Select (V) mode with Tab/Shift+Tab annotation cycling, Hold-O Peek Original, 1-click X-Ray Crop & Spotlight, Retina <img> copy, PNG drag-out, and expanded Dev/Cloud secret PII presets.
- Added Width × Height numeric controls, aspect-ratio lock, and truly borderless mode for the Optical Loupe tool.

### 🛠️ Improvements & Changes
- Standardized all Studio and Popup modals onto unified sm, md, and lg size tiers.
- Switched the Release Notes modal to tabbed category navigation with a raised release date badge and concise at-a-glance summaries.
- Opened both Chroma Key and Advanced Chroma Refinement cards by default with independent ON/OFF switches, auto-enable on interaction, and an on-canvas draggable Before/After split line.
- Pinned top controls and search filters above full-height bordered scrollable lists across Links, Tech Stack, Cookies & Storage, Assets & SEO, and Design System Tokens, and removed the Vault UNLOCKED badge.

### 🐛 Bug Fixes
- Eliminated severe modal opening lag in Firefox by bypassing full-viewport backdrop-blur readbacks in Gecko, optimizing dialog focus-trap checks, teleporting all dialogs, and deferring canvas PNG readbacks.
- Fixed Loupe lens and selection box detaching when dragged against or outside screenshot edges by clamping both to active screenshot bounds.
- Fixed the DOM Hierarchy Tree jumping vertically when hovering elements in DOM CSS Telemetry.

## v1.1.1 (2026-09-28)

> Added right-click copying inside modals and stabilized the Release Notes window.

### ✨ Features
- Added dialog-scoped right-click Copy and Select All actions across Studio and Popup modals with toast confirmation.
- Added right-click Copy Section and Copy Release Notes (Markdown) menu actions inside the Release Notes modal.

### 🛠️ Improvements & Changes
- Replaced the version number on the lower Right Rail trigger with the Lucide ScrollText icon and localized Release Notes label when expanded.
- Raised ContextMenu z-index stacking (z-130 / z-135) above modals, selects, color pickers, and notification toasts, and coordinated dialog focus traps with open menus.

### 🐛 Bug Fixes
- Fixed right-click context menus opening invisibly behind lazy-mounted z-100 modals such as StudioChangelogModal.
- Fixed Select All inside modals targeting the background page instead of the active modal body container.
- Fixed Release Notes modal resizing vertically when switching between v1.1.1, v1.1.0, and v1.0.0.

## v1.1.0 (2026-09-21)

> Faster GIF playback, viewport-smart dropdowns, unified tool docks, and crisp SVG previews.

### ✨ Features
- Added Extension Versioning and a fixed-height Release Notes modal triggered from the lower Right Rail icon with an unseen-update indicator dot.
- Added global body-teleported Select dropdown panels with viewport boundary clamping, auto-flip collision detection, and RTL-aware alignment.
- Upgraded GIF playback with ImageBitmap decoding, background idle frame pre-warming, drift-compensated frame pacing, and lazy 160 px hover thumbnails.
- Hardened Full-Page GIF capture with taint-safe and CSP-safe canvas freeze overlays plus a best-slice patch pass for CSS background GIFs and late video frames.
- Upgraded Page Assets preview cards with a persisted Checker / Light / Dark backdrop toggle and broken-image fallback.
- Redesigned Input controls with a CNC recessed-well chassis, top-edge focus hairline, embedded icons, clear button, and matched height alignment.

### 🛠️ Improvements & Changes
- Moved the Language selector from the Right Rail into the Studio and Popup headers (PRO | Theme | Language | Settings) with mutually exclusive popovers.
- Unified Tool Controls, GIF Edit & Trim, and Compare docks (w-9 collapsed tab, SlidersHorizontal header, w-56 / w-64 chassis) with zero internal scrollbars.
- Moved the Canvas Minimap cleanly to the opposite edge (inset-s-4) whenever any right-edge dock is expanded.
- Matched height parity (28px / 32px) across all Input and adjacent Button pairs and embedded search icons inside filter inputs.
- Updated Pro Lifetime tier pricing to $34.99 one-time.

### 🐛 Bug Fixes
- Fixed blank inline SVGs in Page Images, SVGs & SEO by resolving same-document <use> sprites, defs, computed styles, CSS variables, currentColor, and viewBox/dimensions.
- Fixed Text Replace Image Text dropdown menu clipping and subbar scrolling by teleporting Select overlays to document.body.
- Fixed Page Links & Health list stopping short at 420px inside the Right Inspector.
- Fixed solo GIF Edit & Trim dock scrollbar and bottom-clamped full-page overlap slicing over animated GIFs.

## v1.0.0 (2026-09-14)

> First release of Embershot with multi-mode capture, Studio editing, and 9-format export.

### ✨ Features
- Viewport, Full-Page, Region, DOM Element, and manual image upload capture modes.
- 14-tool non-destructive canvas Studio with PII Auto-Redact, Chroma Key BG removal, Presentation Chassis, and Compare workspace.
- Dedicated multi-frame GIF timeline editor with delay adjustment, trim bounds, reverse, boomerang, and lossless raw passthrough.
- Right Inspector suite for DOM CSS Telemetry, Design System Tokens, Page Assets & SEO, Tech Stack, Links, Cookies, and QA Issues.
- Local 9-format exporter & batch converter (PNG, WEBP, JPEG, AVIF, BMP, Hybrid Vector SVG, GIF, ICO, PDF).

### 🛠️ Improvements & Changes
- Local IndexedDB blob storage and Encrypted Vault protection paired with tactile hardware themes across 9 locales.

### 🐛 Bug Fixes
- Initial baseline release hardening for Chrome MV3 and Firefox MV3.
