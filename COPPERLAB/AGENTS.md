# CopperLab agent notes

## Product goal
Build an approachable, local-first electronics design workbench for ECE students. The experience combines the familiar green-board / copper-track visual language of classic PCB design with a fast, high-tech interface. Let students explore freely, including creating custom components with arbitrary pin counts.

## Constraints
- Keep the project dependency-free and usable as a static site.
- Preserve offline-friendly project editing and local browser storage.
- Make component labels and interaction usable on laptop and phone-sized screens.
- Treat footprints and electrical checks as educational approximations. Never present exports as fabrication-verified.
- Do not claim support for schematic capture, electrical-rule checking, autorouting, Gerber generation, or real component datasheets unless implemented.
- Keep library part definitions, project serialization, and SVG canvas behavior in `app.js` understandable for beginners.

## Project commands
- Open `index.html` directly in a modern browser, or run `python -m http.server 8000` and open `http://localhost:8000`.
- No build step or package installation is needed.

## Interface conventions
- Use clear, low-friction labels and keyboard hints.
- Maintain the dark forest / copper / brass visual identity and readable contrast.
- All board dimensions in project data are millimetres; SVG canvas coordinates use a 10× scale.
- Persist project edits to local storage and keep JSON import/export backward-compatible where practical.
