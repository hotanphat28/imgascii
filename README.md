# imgascii

imgascii - Turn any image into beautiful ASCII art instantly. Upload, convert, and download as image or text.

## Features

- **Instant Conversion**: Client-side rendering ensures fast conversion and complete privacy.
- **Adjustable Controls**: Tweak resolution, contrast, and invert colors to get the perfect ASCII look.
- **Export Options**: Download your art as a `.png` image or as raw `.txt` for use anywhere.
- **Brutalist Design**: A bold, high-contrast, utility-first user interface.

## Getting Started

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start the Development Server**
   ```bash
   npm run dev
   ```

3. **Run Tests**
   ```bash
   npm test
   # Or to run with coverage:
   npm run test:coverage
   ```
   `npm run test:coverage` writes HTML/JSON reports to the local `coverage/` folder (which is gitignored and not committed).

4. **Build for Production**
   ```bash
   npm run build
   ```

## Documentation

For more information about the project's architecture, design decisions, and release history, please refer to:
- [docs/CONTEXT.md](./docs/CONTEXT.md) - Architectural decisions and technical overview.
- [docs/architecture.html](./docs/architecture.html) - Client-side architecture diagram.
- [docs/conversion-pipeline.html](./docs/conversion-pipeline.html) - 5-step image-to-ASCII conversion pipeline diagram.
- [docs/sequence.html](./docs/sequence.html) - Runtime sequence diagram (upload, conversion, and export flows).
- [docs/pixel-mapper-playground.html](./docs/pixel-mapper-playground.html) - Interactive `mapPixelToAscii` luminance & ramp playground.
- [CHANGELOG.md](./CHANGELOG.md) - Version history and notable changes.

> Tip: The HTML diagrams and interactive playground in `docs/` are self-contained and can be opened directly in any modern browser.
