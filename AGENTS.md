# Space-Impact-Web

Browser-based 2D side-scrolling shooter (web re-implementation of Nokia 3310's "Space Impact"). See `README.md` for gameplay details.

## Cursor Cloud specific instructions

- This is a **pure static front-end app**: plain HTML (`index.html`), CSS (`style.css`), vanilla JS (`game.js`), and PNG assets in `img/`. There is **no** package manager, build step, lint config, or test suite. Nothing needs to be installed; the update script is intentionally a no-op.
- To run it, serve the repo root over HTTP and open it in a browser. Example: `python3 -m http.server 8000` (from the repo root), then open `http://localhost:8000/`. Opening `index.html` via `file://` also works, but a static server is preferred for correct relative-path behavior.
- The game starts from a title screen — click the **PLAY** button to begin. Controls: Arrow keys to move, Spacebar to fire, X for special attack. After Game Over, the **EXIT** button returns to the title screen.
- Google Fonts (`Silkscreen`, `VT323`) load from a CDN and require internet; they only affect font appearance and are not required for the game to function.
