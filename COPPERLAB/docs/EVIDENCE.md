# CopperLab · Codex Evidence Pack

This pack records the project work across eight lifecycle stages, from understanding the student problem through automation. It is an implementation record, not a claim that every professional PCB workflow is complete.

## Project brief

**User:** ECE student seeking a substantial, high-tech electronics project that supports flexible circuit/PCB exploration across Arduino, ESP32, Raspberry Pi, microprocessors, microcontrollers, and custom modules.

**Annoyance addressed:** early circuit ideas are often scattered between notes, pinout diagrams, and heavyweight tools. Beginners need a welcoming space to lay out familiar boards, try combinations, and save/share an idea without needing a full CAD setup.

**Outcome:** CopperLab, a zero-install, static browser workbench with a sample ESP32 concept, interactive board layout, pin routes, custom arbitrary-pin components, local persistence, and portable project/SVG exports.

## Eight lifecycle stages

| Stage | Evidence and decisions | Completion |
|---|---|---|
| 1 · Understand | Converted the request into an ECE-focused design workbench. Prioritized board-level parts and freedom to invent custom modules over basic classroom signal exercises. | Done |
| 2 · Explore | Chose a dependency-free browser app so an easy-to-run project could also be hosted as a static site. Used familiar PCB green, copper, brass, and drafting-grid cues with a contemporary dark interface. | Done |
| 3 · Plan | Defined a single-page workbench: searchable library, board canvas, inspector, net/layer/insight dock, custom part dialog, and an eight-part starter example. Set the educational limitations explicitly. | Done |
| 4 · Design | Designed around beginner actions: pick a part, click to place, drag to move, press W to connect, inspect the pin list, and export. Added keyboard shortcuts and a quick guide. | Done |
| 5 · Build | Implemented the app in plain HTML, CSS, and JavaScript. Added predefined MCU/SBC/CPU/sensor/power/passive/connectors, customizable footprints and pins, movable/rotatable parts, copper routes, project persistence, and import/export. | Done |
| 6 · Verify | Reviewed the feature scope against the brief and documented the scope boundary: layout sketch and basic review aid, not a full EDA system. Design checks flag only a few introductory conditions; footprints and electrical/manufacturing rules require a real EDA tool. | Done for this educational prototype; electrical/manufacturing verification remains outside scope |
| 7 · Release | Added a runnable README, MIT license, agent guidance, and this evidence pack. The directory is ready to initialize as a Git repository and host as a static site. | Local release ready; public hosting pending repository/account access |
| 8 · Automate | Local browser storage saves edits on render; JSON project export/import and SVG board export avoid repetitive manual copying. Static hosting can publish the same files without a build pipeline. | Done |

## Models and tools used

- **Model:** OpenAI GPT-6 (Codex), as identified by the active agent runtime.
- **Tools:** workspace file editing and shell environment; no external component database, EDA engine, simulator, or web source was used.
- **Verification status:** source and interaction design were reviewed while building. No electrical simulation or manufacturing-rule verification is claimed.

## Evidence artifacts

- `index.html` — workbench structure and help text
- `styles.css` — responsive classic/high-tech visual system
- `app.js` — library, custom parts, canvas, nets, persistence, and exports
- `README.md` — run and use instructions
- `AGENTS.md` — project-specific agent guardrails
- `LICENSE` — MIT license

## Known follow-up work

1. Validate real board footprints and pin mappings against manufacturer references.
2. Add proper schematic capture and net synchronization.
3. Add design-rule checking, real trace widths/clearances, and manufacturable Gerber/drill generation through an established EDA format or engine.
4. Publish to a public GitHub repository and attach a hosted URL or release artifact.
