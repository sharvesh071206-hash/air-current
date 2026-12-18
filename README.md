# Air Current

**Air Current** is a single-screen 2D HTML5 Canvas sky-platformer built with vanilla HTML, CSS, and JavaScript. Ride visible directional air currents across floating sky islands, collect optional Wind Tokens, avoid signaled storm clouds, and reach the Exit Gate before time runs out.

## Controls

| Action | Keys / Input |
| :--- | :--- |
| Move Left / Right | `A` / `D` or `←` / `→` (or touch D-pad on mobile) |
| Jump | `Space` (also `W` / `↑` or touch `Jump`) |
| Instant Restart | `R` or **Restart (R)** button |
| Pause / Resume | `P`, `Escape`, or **Pause** button |
| Mute / Unmute Audio | `M` or **Sound** button |
| Switch Level | `1` / `2` or **L1** / **L2** buttons |

## Levels & Mechanics

- **Air-Current Zones:** Visible color-coded zones (**Tailwind**, **Updraft**, **Crosswind**, **Headwind**) with animated directional arrows, flowing particles, wind-trail feedback, and entry hint banners.
- **Level 1 (`Breeze Basics`):** A safe tutorial route with a lower recovery deck that introduces Tailwind, Updraft, and gentle Headwind currents.
- **Level 2 (`Gale Crossing`):** A multi-tiered route with stronger currents, narrower sky platforms, and repeating **Storm Cloud** hazards with dashed patrol rails.
- **HUD & Scoring:** Tracks level progress, countdown timer, score, best score (`localStorage`), and optional Wind Tokens (`+100` each plus time clear bonus).

## Running Locally

Open `index.html` directly in any modern browser, or serve the folder over a local static HTTP server.
