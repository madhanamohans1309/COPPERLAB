# CopperLab

**Classic boards. Modern possibilities.** CopperLab is a lightweight, local-first circuit and PCB layout workbench designed for ECE students. It gives students a visual place to explore microcontroller modules, processors, Raspberry Pi boards, sensors, passives, and their own custom parts.

## Run it

Open `index.html` in a modern browser. For a local web server, run:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>. There are no dependencies or build step.

## Start designing

1. Click empty board space to select the board, then set its outline width and height in the inspector.
2. Search the parts library or filter by category.
3. Select a component and click the board to place it. Drag to move it.
4. Select it to inspect its position and pin map. Press **R** to rotate; **Delete** removes it.
5. Press **W** or choose **Wire**, then click two pins to make a routed connection.
6. Create a custom component to define your own module, footprint width, and any pin count up to 200.
7. Save in this browser, or export/import a portable JSON project. Choose **Board SVG** for a vector snapshot.

The starter design is a small ESP32 sensor/relay concept, ready to modify. The library includes Arduino Uno, Nano, Mega, ESP32 DevKit and S3, STM32 Blue Pill, Raspberry Pi Pico and boards, 8085 and Z80 processors, sensors, power modules, and passives.

## What's implemented

- Interactive single-board PCB layout with move, rotate, selection, zoom, mounting holes, grid, and copper routes
- Searchable component library and custom components with arbitrary pin counts
- Pin-to-pin net creation and a live net list
- Inspector for component placement and pin maps
- Browser local storage and portable JSON import/export
- SVG board snapshot export
- Basic educational design check and quick-start guide

## Scope and limitations

CopperLab is an educational concept/layout workbench, not a manufacturing EDA tool. The schematic tab is a preview placeholder. The current design check is deliberately basic. Footprints, pin maps, electrical rules, trace geometry, clearances, board outline, and generated SVG must be checked in a production EDA tool before ordering a PCB. JSON and SVG exports are not Gerber/drill files.

## Project record

- [Eight-stage lifecycle and model evidence](docs/EVIDENCE.md)
- [Agent instructions](AGENTS.md)

The repository includes a GitHub Pages workflow at `.github/workflows/pages.yml`. After pushing to a public repository's `main` branch, enable Pages with **GitHub Actions** as the build source in repository settings; the workflow will publish the static app.

## License

MIT. See [LICENSE](LICENSE).
