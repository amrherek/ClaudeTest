# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A static, dependency-free Tic-Tac-Toe web app: `index.html`, `style.css`, `script.js`. No build step, no package manager, no test framework.

## Running

Open `index.html` directly in a browser, or serve the directory with any static file server (e.g. `npx serve .`). There is no build/lint/test command to run.

## Architecture

All game logic lives in `script.js` as module-level state (no framework, no classes):

- `board`: flat array of 9 cells (`null | "X" | "O"`), indexed 0-8 in row-major order.
- `WIN_LINES`: the 8 index triples checked for a win.
- `currentPlayer` / `gameOver` / `scores` track turn, end-state, and running X/O/draw tally (scores reset only on page reload, not on "New Game").
- `handleCellClick` is the sole state-mutating entry point: validates the move, updates `board`, calls `render()`, then checks win/draw and updates status text/scoreboard.
- `render()` is a full re-paint of all 9 cells from `board` (no diffing) — DOM state is always derived from `board`, never mutated directly outside of `render`/`highlightWin`/`disableAllCells`.

`index.html` cells are `<button>` elements with `data-index` attributes that map DOM elements to board array positions; `script.js` reads/writes this mapping via `cells[i].dataset.index`.

Theming is handled entirely in `style.css` via CSS custom properties on `:root`, with a `prefers-color-scheme: light` media query override — there is no JS-driven theme toggle.
