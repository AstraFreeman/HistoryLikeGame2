# GEMINI.md — Project Context & Instructions

## Project Overview
**History as a Game (Історія як гра)** is an interactive educational web project focused on Ukrainian history. It features a collection of browser-based games covering 9 historical periods, from ancient times to modern independence, plus specialized augmented reality (AR) sections.

- **Main Hub:** `index.html`
- **Live URL:** https://astrafreeman.github.io/HistoryLikeGame/
- **Key Technologies:** HTML5, CSS3, JavaScript (ES5+), Three.js (3D games), A-Frame + AR.js (AR sections).
- **Architecture:** Hub-and-spoke. Individual games are hosted in `games/` or `ar/` and link back to the main hub. Core logic is shared via `shared/js/`.

## Core Features
- **Shared Engines:** Standardized engines for quizzes (`quiz-engine.js`), falling games (`game-engine.js`), and chronological sorting (`timeline-engine.js`).
- **Accessibility:** A floating settings panel (`accessibility.js`) supports themes (Dark/Light), text scaling (Normal/Large/Extra Large), reduced motion, and high contrast.
- **Analytics:** Private, localStorage-based analytics (`analytics.js`) tracks sessions, scores, and duration without network requests.
- **Asset Validation:** `asset-validator.js` handles missing images gracefully.

## Development Conventions

### Coding Style
- **No Build System:** The project uses pure HTML/CSS/JS and must work via the `file://` protocol. Avoid using ES Modules (use `window.*` globals instead).
- **No `innerHTML`:** Strictly use `document.createElement`, `textContent`, and other DOM methods for security and performance.
- **Naming:** Use `kebab-case` for all filenames (e.g., `my-game-data.js`).
- **Language:** UI text should be in Ukrainian. Follow the "First word capitalized only" rule unless it's a proper noun.
- **Paths:** Always use relative paths (e.g., `../../shared/css/theme.css`) to ensure compatibility with local file systems.

### CSS & Theming
- **Custom Properties:** Use variables defined in `shared/css/theme.css` for colors, spacing, and typography.
- **Typography:** Never hardcode `px` for `font-size`. Use `var(--text-*)` variables which scale with the accessibility settings.
- **Responsive:** Mobile-first approach using `responsive.css`.

### Shared JS API Usage
- **Quiz:** `window.QuizGame.init({ dataVar: 'QUIZ_DATA', containerId: 'quiz-container' });`
- **Falling Game:** `window.FallingGame.init({ dataVar: 'FALLING_DATA', canvasId: 'game-canvas' });`
- **Timeline:** `window.TimelineGame.init({ dataVar: 'TIMELINE_DATA', containerId: 'timeline-container' });`
- **Analytics Integration:**
  ```javascript
  if (window.HLGAnalytics) HLGAnalytics.startSession('module-id');
  // ... on finish
  if (window.HLGAnalytics) HLGAnalytics.endSession({ score: 10, won: true });
  ```

## Project Structure
- `index.html`: The central entry point.
- `shared/`: Shared assets.
  - `css/`: Thematic and layout styles.
  - `js/`: Core game engines and utility modules.
  - `templates/`: HTML templates for engine-driven games.
- `data/`: Game data files (JSON-like JS objects assigned to `window` variables).
- `games/`: Individual game implementations.
  - `narrative/`: Unique game logic and layouts.
  - `start-pages/`: Introduction screens.
- `ar/`: Augmented reality pages using A-Frame.
- `assets/`: Static media (images, 3D models, audio).
- `docs/`: Technical documentation and user guides.

## Building and Running
- **No build step required.**
- **To Run:** Open `index.html` in any browser or use a simple static server:
  ```bash
  python3 -m http.server 8000
  ```
- **Validation:** Use the built-in `AssetValidator` for images and check the browser console for logs from `analytics.js` and game engines.
