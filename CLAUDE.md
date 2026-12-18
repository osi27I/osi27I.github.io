# Obada's portfolio

A one-page site in a single file, `index.html`. There is no build step and nothing to install: open the file in a browser. Keep it that way (no frameworks, no extra files) unless Obada asks otherwise.

## Structure of index.html

1. `<head>`: page title, description, fonts (Google Fonts, with system fallbacks offline).
2. `<style>`: theme variables are in `:root` at the top.
3. `<body>`: empty containers with ids, plus the nav, button labels, section headings and hand caption.
4. `<script>`:
   - **`const DATA`, marked "MY CONTENT: EDIT HERE"**: all the content.
   - Below "END OF MY CONTENT": code that renders `DATA` and runs the animations.

## Common edits

- **Text, skills, certificates, links**: edit `DATA` only.
- **Add a project**: add one entry to `DATA.projects`. No HTML or CSS changes are needed.
  ```js
  {
    title: "Project name",
    description: "What it does.",
    tech: ["Python"],
    link: "https://github.com/...",  // optional
    linkText: "View the code",       // optional
    visual: "route",                 // optional: "hand", "route" or "terminal"
    start: "",                       // shown on the project page, empty shows a dash
    finish: "",
    summary: "",                     // project page text, empty shows the description
  },
  ```
  Without `visual`, the card shows the project's first letter. New card pictures go in the `VISUALS` object, and the matching live demo in `DEMOS` under the same key.
  The first project gets the large card, and the grid adapts to any number of projects.
- **Certificates**: `status` is a year or "In progress" (any text containing "progress" gets the half-filled dot).
- **Main colour**: change `--accent`, `--accent-rgb` (same colour as r, g, b) and `--accent-soft` together. The favicon in `<head>` has its own copy.
- **Name or role**: the name is shown as "OBADA" only (first name, capitals), by request. If it changes, also update `<title>` and the meta description in `<head>`.

## Project pages

- Each project has its own page inside `index.html`, at `#project/<title-in-lowercase-with-dashes>`. It is built from the same `DATA.projects` entry, so there are no extra files. Renaming a project changes its address.
- `start`, `finish` and `summary` are empty until Obada sends them. Don't fill them in with guesses.
- Every function in `DEMOS` returns a stop function, which runs when the page is left. Demos also need a still version for when `reduceMotion` is true.
- The Rose demo has fixed answers and says so. Never put a Gemini API key in this file: visitors could read it.
- Speeds Obada asked to have slowed down: `LIGHT_SPEED` (card border light, which moves only while the cursor moves on the card), `FOLLOW` (hand) and `MS_PER_CITY` (ants).

## Keep intact

- `esc()` around every `DATA` value inserted with `innerHTML`.
- Element ids: the script fills them.
- The animation switch: the page is still when the visitor's system has animations off, and only then shows a "Turn on animations" button. The choice is saved in `localStorage`.
- Content staying visible if the scroll animation doesn't run.
- `POSES` uses MediaPipe's 21-point landmark order, and `BONES` depends on it.
- Only state facts Obada has provided. Don't invent results, accuracy figures or experience.

## After editing

Check the browser console for errors, and look at the page at desktop width and at about 375px wide (no sideways scrolling).
