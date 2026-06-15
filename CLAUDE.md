# CLAUDE.md

This repository contains a simple calculator web app built with HTML, CSS, and JavaScript in a single file.

## Structure

- `calculadora.html` — the entire application: markup, embedded `<style>` for layout/theme, and embedded `<script>` for calculator logic.
- `README.md` — project description with a link to a tutorial video and a screenshot.

## Running

- Open `calculadora.html` directly in a browser. No build step, package manager, or server is required.

## Key conventions

- All code lives in the single HTML file; keep CSS and JS embedded inline rather than splitting into separate files.
- CSS class/ID names and JS identifiers are in Portuguese (e.g. `botao`, `resultado`, `calculadora`).
- Calculator logic uses `insert()`, `clean()`, `back()`, and `calcular()` functions that manipulate the `#resultado` element's `innerHTML`.
- `calcular()` evaluates the expression with `eval()`. This is acceptable for this small educational demo but should not be carried over if the project ever needs to handle untrusted input.

## Testing

- There are no automated tests. Verify changes by opening `calculadora.html` in a browser and exercising the calculator buttons.
