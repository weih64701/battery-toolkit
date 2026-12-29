# Battery Toolkit

A small collection of offline, single-file browser tools for lithium-ion batteries — charge and discharge simulation, capacity conversion, and battery health estimation.

**Live demo:** https://weih64701.github.io/battery-toolkit/

No installation, no account, no backend. Every page is a self-contained `.html` file: open it in a browser, or save it to disk and keep using it without a network connection.

---

## Tools

| Page | File | What it does |
| --- | --- | --- |
| Charging Simulator | [`battery-charging-simulator.html`](battery-charging-simulator.html) | Simulates a full charge cycle of a lithium-ion cell, including the constant-current and constant-voltage stages, with live voltage, current, capacity and temperature read-outs. |
| Discharging Simulator | [`battery-discharging-simulator.html`](battery-discharging-simulator.html) | Simulates a physics-based discharge under a given load, from full down to the cut-off voltage, and plots how the terminal voltage falls over time. |
| Capacity Converter | [`battery-capacity-converter.html`](battery-capacity-converter.html) | Converts between mAh, Ah and Wh at any nominal voltage, and estimates runtime for a given load. Light and dark themes follow the system setting. |
| Battery Health Calculator | [`battery-health-calculator.html`](battery-health-calculator.html) | Takes design capacity and measured full-charge capacity and returns remaining health, wear level and a replacement verdict. |

The repository root holds an English index page that links to all four tools.

## Usage

### Online

Open the live demo and pick a tool:

```
https://weih64701.github.io/battery-toolkit/
```

### Offline

1. Download the HTML file you need from this repository (or clone the whole repo).
2. Double-click the file — it opens directly in any modern browser.
3. Optional: bookmark it, or add it to your phone's home screen for app-like access.

## Notes on the numbers

- Results are simulation estimates based on standard lithium-ion behaviour (nominal 3.7 V per cell, CC/CV charging, load-dependent voltage sag). They are intended for learning and rough planning, not for validating a real battery pack.
- Battery health should be measured with a full charge/discharge cycle under a stable temperature; readings taken at different temperatures or charge levels will differ.
- Capacity in Wh = capacity in Ah × nominal voltage. For multi-cell packs, use the pack voltage and pack capacity.

## Tech

- Plain HTML, CSS and JavaScript — no frameworks, no build step, no dependencies loaded at runtime.
- Each page is standalone; the pages do not share code or state.
- Responsive layout for desktop and mobile, with light/dark support where applicable.

## License

Free to use, modify and redistribute for personal or commercial projects.
