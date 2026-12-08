# WordMatch

## Project Overview

WordMatch is a multilingual, browser-based word matching game designed to challenge players to find pairs of words under configurable constraints. The game supports multiple languages and symbol sets, providing an engaging and educational experience. It features a clean, responsive UI with customizable settings such as syllable limits, included/excluded characters, and countdown timers.

---

## Game website

The game is available on the following website: [https://wm.app.helmrich.hu/](https://wm.app.helmrich.hu/)

[![❤️ Donate](https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F%20Donate-a82f50?style=for-the-badge)](https://revolut.me/helmrichk)

## Architecture

WordMatch is implemented as a static web application, primarily using HTML, CSS, and JavaScript. The core logic and UI are contained within a single HTML file (`index.html`), complemented by styling in `static/style.css` and language/word data in text files under `static/txt/`.

The opening screen displays a visit counter provided by [Hits](https://hits.sh/). It counts image requests, not unique visitors, and local previews use the same counter as the live site. Visitors' browsers request the counter image from the external service.

### Key Components

- **User Interface (UI):**  
  Defined in `index.html`, the UI includes the game board, controls, settings popup, and language selection menu. It dynamically updates based on game state and user interactions.

- **Game Logic:**  
  Embedded in the script section of `index.html`, the JavaScript code manages game state, word pair generation, timing, and user input handling.

- **Localization:**  
  Language data and UI text are managed via JavaScript objects within `index.html` and word lists stored in `static/txt/` for Hungarian (`list-hu.txt`), English (`list-en.txt`), German (`list-de.txt`), and symbol/nature sets.

- **Assets:**  
  Static images such as flags, favicon, and title graphics are located in `static/img/`.

- **Styles:**  
  The visual styling is defined in `static/style.css`, providing responsive design and animations.

---

## Folder Structure

```
/
├── index.html               # Main HTML file with embedded JS and UI
├── LICENSE                 # Apache License 2.0
├── .gitignore              # Git ignore rules
├── .github/
│   └── workflows/
│       └── static.yml      # GitHub Actions workflow for deployment
└── static/
    ├── style.css           # CSS styles for the game
    ├── img/                # Image assets (flags, favicon, title)
    └── txt/                # Word lists and symbol sets
        ├── list-hu.txt     # Hungarian word list
        ├── list-en.txt     # English word list
        ├── list-de.txt     # German word list
        ├── list-symbols.txt# Symbol characters list
        └── list-nature.txt # Nature emoji list
```

---

## Setup & Installation

WordMatch is a static web application requiring no backend or build process.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/khelmric/word-match.git
   cd word-match
   ```

2. **Serve the files:**
   - Open `index.html` directly in a modern web browser (Chrome, Firefox, Edge).
   - Or serve via a local HTTP server for full functionality (recommended):
     ```bash
     # Using Python 3
     python3 -m http.server 8000
     ```
     Then open `http://localhost:8000` in your browser.

3. **Optional:**  
   The project includes a GitHub Actions workflow (`.github/workflows/static.yml`) for automatic deployment to GitHub Pages on pushes to the `main` branch.

---

## Usage Instructions

- **Starting the Game:**  
  Click the green **Start** button to begin a new game.

- **Stopping the Game:**  
  Click the red **Stop** button to end the current game session.

- **Home:** The home button resets the game and settings without reloading the page or requesting the visit counter again.

- **Settings:**  
  Click the 🛠 (Settings) icon in the top-left menu to open the settings popup. Configure:
  - Maximum syllables per word (1 to 5+).
  - Required letters to include in words.
  - Letters to exclude from words.
  - Countdown timer duration (5 to 99 seconds).
  - Use **OK** to apply changes or **Cancel** to discard them.

- **Language Selection:**  
  Use the flag icon dropdown in the top-left menu to switch between supported languages:
  - Hungarian (Magyar)
  - English
  - German (Deutsch)
  - Symbols
  - Nature emojis

- **Sharing:**  
  In Settings, copy the preview link with 📋 to share the selected language and settings. The preview updates as settings change.

- **Appearance:** Use the moon/sun button in the top-left menu to switch between light and dark mode. The choice is saved in the browser.

- **Support:** Use the donation button in Settings to open the Revolut payment page.

- **Game Play:**  
  Select the word shared by both cards before the timer runs out. A brief highlight shows whether the choice was correct. Progress through levels as you succeed; after the game ends, use **Play again** to restart.

  If too few words are available for a level, change the settings or choose another set and start a new game.

- **Progress and personal best:** Games start at level 0. The bar shows progress toward the next level, and the first dragon appears at level 1. The badge shows the highest level reached for the selected language or set, saved in the browser on this device for 24 hours after it is last improved; click it for a larger view. Older records without an expiry are cleared. A celebration appears at each level-up; the level 20 dragon is reused for higher levels.

---

## Configuration

All game settings are configurable via the settings popup UI. The game state and settings are managed in JavaScript within `index.html`. No external configuration files are required.

Settings include:

- `syllables`: Maximum number of syllables allowed in words.
- `includeChar1`, `includeChar2`, `includeChar3`: Required characters that must appear in words.
- `excludeCharsContainer`: Letters to exclude from word selection.
- `counter`: Countdown timer duration in seconds.

---

## Development Notes

- The entire game logic and UI are contained in `index.html` for simplicity.
- Word lists are plain text files in `static/txt/` and can be updated or extended.
- Review new words for child suitability before adding them; the existing lists have been reviewed, but suitability is subjective and omissions may remain.
- Language support is managed via the `i18n` object in the embedded script.
- Styling is responsive and uses CSS animations for UI feedback.
- The project uses modern JavaScript features and requires a modern browser.

---

## Warnings & Assumptions

- The game assumes a modern web browser with support for ES6 JavaScript and Clipboard API.
- Word lists are assumed to be UTF-8 encoded plain text files with one word per line.
- The game runs entirely client-side; the visit counter uses an external service.
- The settings UI and language menu rely on JavaScript event handling; disabling JS will break functionality.
- Refreshing the page resets the game; language and appearance preferences are saved in the browser.

---

Thank you for exploring WordMatch! For questions or contributions, please refer to the repository issues or contact the maintainer.