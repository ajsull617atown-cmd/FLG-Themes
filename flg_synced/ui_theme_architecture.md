# FLG-OS UI & Theme Architecture (Galaxy Note 20 Ultra)

## Core Principle: 3-Layer Separation
1. Bottom Layer (z-index: 0): High-detail static PNG/WEBP or looping MP4/WEBM (16:9 / 19.3:9 Note 20 Ultra aspect ratio).
2. Middle Layer (z-index: 1): Dark glassmorphic panels (rgba(10, 12, 16, 0.65) + backdrop-blur) for contrast.
3. Top Layer (z-index: 2): Touch targets, app launch triggers, and live hardware telemetry (CPU, temp, battery).

## Method A: Visual Drag-and-Drop (Zero Code)
- Canvas: Total Launcher (com.ss.launcher2) + KLWP Pro.
- Still/Moving Art: Set looping MP4 or static art as wallpaper/canvas.
- Telemetry: Bind KLWP bars/gauges directly to Android sensor variables ($bi(temp)$, $rm(fst)$, $si(system)$).
- Controls: Place transparent touch zones over drawn HUD buttons.

## Method B: AI-Generated Web/HTML5 Shell (Termux Localhost)
- Host: Python/Node local server or Termux-X11 / Android System WebView wrapper.
- Prompt Rule: Provide reference image + hex palette (#FF3B1F orange-red) + ask for a 3-layer HTML/Tailwind layout over a looping <video> tag.
