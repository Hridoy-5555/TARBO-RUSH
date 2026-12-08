# Copilot instructions

## Architecture
- This is a dependency-light, single-page browser racing game; all UI, styles, game data, physics, drawing, persistence, and the main loop live in `index.html`.
- `package.json` declares only `firebase` (`^13.4.0`); no Firebase SDK is initialized or imported in `index.html`, and there is currently no build system or package script.
- `node_modules/` and `package-lock.json` are installed dependencies, not application source. Keep edits focused on `index.html` unless adding a real build/module structure.
- Treat `D` as the active account save, `G` as active race state, `T` as held touch controls, and `keys` as held keyboard controls.

## Key data and flow
- Game catalog data starts in `/* ================= GAME DATA ================= */`: `CARS`, `COLORS`, `EFFECTS`, `MAPS`, names, rewards, and placement multipliers.
- Accounts and saves use localStorage keys `turborush_users_v1` and `turborush_session_v1`; `defaultData()` is the migration-compatible baseline for a profile.
- `loadUsers()`/`saveUsers()` read all users, `login()` loads `D`, and `save()` persists `D` under the session user's key. Preserve `D.owned`, `D.colors`, `D.fx`, `D.prog`, and coin fields when extending saves.
- UI navigation is DOM-screen based: `show(id)` toggles `.screen.show`, while `openMenu()`, `openMaps()`, `openGarage()`, `startRace()`, and `finishRace()` initialize each view.

## Race implementation
- `buildMap(mi)` caches deterministic 720-point track geometry in `MAPC`; its `MAPS[mi].harm` data creates curves and `MAPS[mi].deco` controls scenery.
- `startRace(mi, lvl)` creates the player and bots and sets `G.state` to the countdown state. The requestAnimationFrame loop in `loop()` calls `update(dt)` and `render()`.
- Physics progression is: `playerInput()`/`botThink()` -> `stepCar()` -> `locate()` -> collision and coin collection in `update(dt)`. Lap progress is stored in `c.lap`/`c.prog`, not only by spatial position.
- Rendering is split: `drawCar()` and `drawParts()` draw entities, `render()` transforms world coordinates for the player, and the minimap is drawn in canvas screen coordinates.
- A top-three finish updates `D.prog` and can unlock the next level/map; rewards combine placement rewards with collected coins in `finishRace()`.

## Interactions and conventions
- UI actions use delegated clicks through `data-act`, `data-a`, and `data-b` attributes. Add new actions to the central `document.addEventListener('click', ...)` switch and corresponding DOM markup.
- For touch controls, use the `pointerdown/pointerup/pointercancel/lostpointercapture` pattern in `bindBtn()`; do not add separate race movement paths.
- Keyboard input uses `e.code` in `keydown`/`keyup`; keep WASD/arrows and Space/Shift mirrored in `keys` and `T`.
- Preserve the no-framework style: plain DOM queries (`$`, `$$`), template-generated HTML, and inline constants/functions. Avoid introducing imports or module boundaries without an explicit refactor.
- Canvas size and DPR are handled by `resize()` and `cv.width/cv.height`; race drawing uses `ctx.setTransform()` before changing between world and screen-space coordinates.
- Reuse `clamp()`, `wrapA()`, `rnd()`, `fmt()`, `toast()`, `beep()`, and `spend()` instead of duplicating small utilities.

## Development and validation
- Serve the repository over HTTP (for example `python -m http.server 8000`) and open `http://localhost:8000/index.html`; opening from `file://` is less reliable for browser storage and fullscreen behavior.
- There are no scripts or test suite currently configured. Validate changes in a desktop and mobile-sized browser, checking auth, race countdown, HUD, pause, restart, result, garage purchases, and localStorage persistence.
- Use browser DevTools for `G`, `D`, `keys`, `T`, and canvas errors: objects are intentionally global (`let G`, `let D`, `const cv`, and `const ctx`) for debugging.
- Clear `turborush_users_v1` and `turborush_session_v1` in Application/Local Storage to exercise fresh-registration and migration states.
