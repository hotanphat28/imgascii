# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-16

### Added
- **Architecture & Flow Diagrams (`docs/`)**: Added self-contained HTML/SVG editorial diagrams — `docs/architecture.html` (client-side architecture), `docs/conversion-pipeline.html` (5-step conversion pipeline), and `docs/sequence.html` (runtime upload, conversion, and export sequence).
- **Interactive Playground**: Added `docs/pixel-mapper-playground.html` to interactively explore `mapPixelToAscii()` luminance, contrast, invert, and character ramp behavior.

### Changed
- **Documentation Structure**: Moved `CONTEXT.md` to `docs/CONTEXT.md` and updated references in `AGENTS.md` and `README.md`.

### Removed
- **Unused Template Leftovers**: Removed unused `src/App.css` and `public/icons.svg` left over from the Vite starter template.

## [1.1.1] - 2026-12-01

### Changed
- **Repository Hygiene (`.gitignore`)**: Added ignore rules for locally generated artifacts (`coverage`, `.vite`, `.cache`, `*.tsbuildinfo`), environment files (`.env`, `.env.*`, `!.env.example`), and Windows OS metadata (`Thumbs.db`, `Desktop.ini`).
- **Dependencies**: Updated `package-lock.json`.

### Removed
- **Tracked Coverage Reports**: Untracked the generated `coverage/` directory from version control so local test reports are no longer pushed to GitHub.

## [1.1.0] - 2026-09-06

### Added
- **Testing Infrastructure**: Added `vitest`, `jsdom`, and `React Testing Library` for robust component and unit testing.
- **Unit and Component Tests**: Implemented a comprehensive test suite (20 passing tests) for UI components, state management, and core ASCII conversion logic.

### Changed
- **Architectural Refactor**: Extracted the `mapPixelToAscii` calculation into a pure function within `AsciiConverter.js` to ensure fast, deterministic testing decoupled from the HTML5 Canvas API.
- **Accessibility Improvements**: Updated `BrutalistInput` and Sidebar controls to use `React.useId()` for proper semantic linkage between labels and inputs.

### Removed
- **Legacy Files & Dependencies**: Removed all obsolete `docs`, unused `assets`, broken 3D legacy tests, and unneeded `devDependencies` left over from previous architectural iterations.

## [1.0.0] - 2026-09-04

### Added
- **Image-to-ASCII Conversion**: A completely new 2D Canvas-based engine that processes uploaded images and converts them to ASCII art based on pixel luminance.
- **Controls Panel**: Added real-time sliders for Resolution (character width) and Contrast.
- **Invert Colors Toggle**: Added the ability to invert the ASCII character mapping.
- **Export to `.txt`**: Added functionality to download the raw text string exactly as shown in the preview.
- **Export to `.png`**: Added functionality to download the ASCII art rendered to an image file.
- **Drag-and-Drop Image Upload**: A simple, brutalist-styled file upload area.

### Changed
- **Project Name**: Renamed the project from `ascii-tool` to `imgascii`.
- **Architectural Pivot**: Transitioned from a 3D WebGL text generator to a 2D image processing tool.
- **UI Aesthetic**: Retained and refined the brutalist UI design (high-contrast, thick borders, monospace fonts) to fit the new layout.

### Removed
- **WebGL & Three.js Dependencies**: Removed `three`, `@react-three/fiber`, `@react-three/drei`, and `@react-three/postprocessing` as they are no longer needed for static 2D image conversion.
- **FFMpeg Dependencies**: Removed `@ffmpeg/core`, `@ffmpeg/ffmpeg`, and `@ffmpeg/util`. Client-side rendering is now handled entirely through the native Canvas API.
