# TypeForge

TypeForge is a free browser-based typing tutor for people learning touch typing and programmers practicing punctuation and code. It runs as a static site with no account, server, or build step.

## Quick start

Clone the repository and open `index.html` in a browser.

```sh
git clone https://github.com/subhash202122/typeforge.git
cd typeforge
```

You can also run `python3 -m http.server 8000` from the project directory and open `http://localhost:8000`.

On your first visit, try **Course** for guided lessons, **Special keys** for punctuation, or **Speed test** to measure your starting speed and accuracy.

## What's included

- **Today** — a daily five-task plan and a practice streak.
- **Course** — 41 lessons across seven chapters.
- **Speed ladder** — 21 levels from 20 to 100 WPM, with an optional pace caret.
- **Special keys** — practice for 32 symbols on US and UK keyboard layouts.
- **Practice** — weak keys, slow key pairs, English and Hinglish passages, and code samples for JavaScript, React, Node.js, SQL, HTML, CSS, and Git. You can paste your own practice text or code.
- **Speed test, Game, and Progress** — measure speed and accuracy, practice with a falling-word game, and review your results and common mistakes.

## Project structure

```
index.html          page markup
css/style.css       all styles (light and dark theme)
js/utils.js         helpers, key sounds
js/data.js          lessons, word list, coder snippet banks, symbols
js/paragraphs.js    full-keyboard paragraphs
js/state.js         saved progress (localStorage) and app state
js/layout.js        US/UK layouts, finger map, on-screen keyboard
js/lessons.js       text generators (lessons, drills, tests, ladder)
js/engine.js        typing engine, stats, results
js/symbols.js       special keys trainer
js/game.js          falling words game
js/progress.js      Progress tab
js/today.js         daily plan and streak
js/ui.js            sidebar, tabs, buttons, start-up
```

The scripts are plain classic scripts, loaded in the order shown in `index.html`
(each file only uses things defined in the files above it).

## Notes

- Progress is saved in the browser (`localStorage`) per website address. If you move the site to a new
  address, use **Progress > Backup > Export** first and **Import** on the new one.
- Fonts (Manrope, JetBrains Mono) load from Google Fonts; without internet the app falls back to system fonts.

## Feedback and contributions

If a lesson, layout, or key behaves unexpectedly, [open an issue](https://github.com/subhash202122/typeforge/issues) with your browser, keyboard layout, and steps to reproduce it. For a pull request that changes a drill or key mapping, test that flow in the browser and describe what you checked.

## License

[MIT](LICENSE)
