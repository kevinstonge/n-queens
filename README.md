# N-Queens Solver & Visualizer

Interactive, mobile-first web app for exploring the N-Queens problem: solve for any reasonable *n*, browse all solutions on an SVG chessboard, inspect attack rays, and watch backtracking algorithms step by step.

## Live demo

**[https://n-queens-kevinstonge.netlify.app/](https://n-queens-kevinstonge.netlify.app/)**

## Run locally

Open `index.html` in a modern browser (Chrome, Firefox, Safari, Edge). No build step or server is required.

```text
# Optional: serve over HTTP if you prefer
npx serve .
# or
python -m http.server 8080
```

Then open the printed URL (or open the file directly).

## Features

| Area | Details |
|------|---------|
| **Solvers** | Bitmask-optimized (default) and classic array backtracking |
| **Solutions** | Find one / find all, prev–next, jump, random |
| **Board** | Responsive SVG chessboard, queen icons, optional labels |
| **Attack rays** | Hover/tap a queen, or show all rays |
| **Watch mode** | Step-through animation of placement and backtracking |
| **Extras** | Dark mode, share link (`#n=&s=`), copy positions, download SVG |
| **Fundamentals** | Optional unique solutions under rotation/reflection |

## Board size (*n*)

- Solutions exist for **n = 1** and all **n ≥ 4**.
- **n = 2** and **n = 3** have no solutions (explained in the UI).
- Default **n = 8** (92 solutions).
- “Find all” is comfortable through about **n = 12**; larger *n* may show warnings.

## Keyboard

- `←` / `→` — previous / next solution  
- `Space` — play / pause (Watch Algorithm)  
- `Esc` — clear queen highlight  
- `R` — random solution  

## Tech

- Single HTML file: Tailwind CSS (CDN), vanilla JavaScript, inline SVG  
- Theme and last *n* / algorithm preference stored in `localStorage`  
- No backend

## Project docs

See `n-queens-web-app-plan.md` for the full product and implementation plan.
