# Retrofit Twin · Home Safety Digital Twin for New Builds and Retrofits

> **Concept portfolio · personal project by Vikram Seenivasan.** I plan to take Retrofit Twin to market and I'm looking for a co-founder to help ship it. [Get in touch](mailto:vikramkumar.seenivasan@gmail.com?subject=Retrofit%20Twin%20co-founder).

**Live:** https://vikram-pm.github.io/retrofit-twin/ · **Demo video (56 s):** [media/retrofit-twin-demo.mp4](media/retrofit-twin-demo.mp4)

A browser-based digital twin of a home, for new builds at the design stage and existing homes before a retrofit. It stress-tests the house against rain, wind, snow, summer sun and a fire in any room, maps its electrical, water and gas lines against Canadian codes, and ranks the fixes that make it safer. Every suggestion is tested in the twin before it is shown.

![The twin: full-screen 3D with floating scenario, results and AI assistant panels](media/twin-layout.jpg)

## What it does

- **Six tests, one score.** Rain and basement flooding, wind pressure and roof uplift, roof snow load and vent clearance, solar heat gain, room-by-room fire spread and escape time, and utilities. Each test checks the house against the Ontario Building Code, the Ontario Fire Code, CSA C22.1 and CSA B149.1.
- **AI suggestions you can trust.** Each fix (sump pump, backwater valve, sprinklers, heat pump, triple glazing and more) is applied in the twin, the scenario is re-run, and the fixes are ranked by the safety they add. Toronto subsidies are tagged.
- **Upgrade planner.** Eleven upgrades with typical Toronto costs, Ontario Home Renovation Savings rebates, the Toronto basement flooding subsidy, energy savings and CO₂. Finance with cash, Toronto HELP (2026 fixed rates) or a bank loan, and see the monthly payment against monthly savings. Solar panels appear on the roof, and the plan is added to the PDF report.
- **Any blueprint or 3D model.** Upload a PDF floor plan, or a 3D model in GLB, glTF, OBJ, FBX, STL, PLY, DAE, 3MF, USDZ or 3DS format.
  - **PDF plans:** Claude reads the rooms, sizes, doors, windows and north arrow, then rebuilds the house in 3D. This works in the Claude-hosted version; on GitHub Pages, try the built-in example plan.
  - **3D models:** the model is cut through on each floor to find its floors and enclosed rooms automatically, then shown in the twin. Claude names the rooms where it's available; otherwise types are guessed from room size and shape.
  - All six tests then run on the uploaded house.
- **AI assistant: talk to your building.** Type or speak a question or an instruction, such as "start a kitchen fire at night", "is the basement safe in a 100 mm storm?" or "what should I fix first?". The assistant reads the twin's rooms, checks and scores, drives the 3D scene, suggests alternative materials for each issue (best pick, fit, cost and lifespan), and can read its answers aloud. With Claude it uses tools to control every part of the twin; on GitHub Pages it understands plain commands.
- **Day, dusk and night.** Photographic skies (Poly Haven, CC0) light the scene. At night, rooms, windows and street lamps light up.
- **PDF report.** One click produces a 10–12 page report: scores, floor plans, a 3D snapshot and checks for every test, tested suggestions, and methods with code references.
- **Guided tour and shortcuts.** A six-step tour on first visit; keys 1–6 switch hazards, T cycles the time of day, P opens the planner, R runs all tests, / asks the twin, ? lists them all.
- **Cinematic 3D.** The sample house is the furnished Blender model, exported from the OpenUSD twin. The 3D view adds ambient occlusion, a film grade, a cinematic camera, a compass and a live scale bar.

| All six tests | Rain | Snow |
|---|---|---|
| ![All tests](media/all-tests.jpg) | ![Rain](media/rain.jpg) | ![Snow](media/snow.jpg) |

| Upgrade plan | Ask the twin: materials | Wind |
|---|---|---|
| ![Upgrade plan](media/upgrade-plan.jpg) | ![Materials](media/ask-materials.jpg) | ![Wind](media/wind.jpg) |

| Blueprint-built twin | Cinematic camera |  |
|---|---|---|
| ![Blueprint twin](media/blueprint-fire.jpg) | ![Cinematic](media/cinematic.jpg) |  |

**Showcase film:** [60-second Blender walkthrough of the house](media/retrofit-twin-film.mp4). It covers the walkthrough, a drone orbit, the before/after upgrade reveal and day to night.

## The product view

| | |
|---|---|
| **User** | Homeowners and builders planning a new home or an upgrade, and the lenders who finance green retrofits |
| **Problem** | Safety risks such as basement floods, blocked vents and slow fire escape stay invisible until they fail. Upgrade advice is generic and hard to compare. |
| **Bet** | A twin of *your* house, built from *your* plans, that shows each risk and proves which fix helps most before anyone spends money |
| **North-star metric** | Safety points gained per dollar of upgrade |

## How the physics works

- **Rain:** drop sizes follow Marshall-Palmer and fall at their terminal speed, drifting with the wind. Runoff is rainfall times roof area.
- **Wind:** velocity pressure q = ½ρV² against the OBC SB-1 design value, with potential-flow streamlines around the house.
- **Snow:** roof load is depth × density × g. Furnace vents must sit 300 mm above the snow (CSA B149.1).
- **Sun:** solar geometry at 43.7° N, with window gain from irradiance, area and SHGC.
- **Fire:**
  - Two-zone smoke model per room, with t² fire growth.
  - Flashover at 600 °C.
  - Flame height from Heskestad, L = 0.235 Q^0.4 − 1.02 D.
  - Escape margin is ASET minus RSET.

Simplified for planning and education. This is not an engineering or code review.

## Built with

three.js (WebGL, post-processing), Blender and OpenUSD for the house, glTF-Transform for the web model, jsPDF and pdf.js, and Claude for reading floor plans.

## About me

I'm Vikram Seenivasan, a product manager and product designer in Toronto. I take products from idea to launch: discovery, UX, AI prototypes and testing. Retrofit Twin is my own personal project. This version is a working concept on a sample house; the plan is to take it to market for homeowners, home builders, contractors and green-finance lenders.

**Looking for a co-founder.** If you'd like to build and ship Retrofit Twin with me, email [vikramkumar.seenivasan@gmail.com](mailto:vikramkumar.seenivasan@gmail.com) or see my [portfolio](https://vikram-pm.github.io/).

## Copyright

© 2026 Vikram Seenivasan. All rights reserved. First published 8 December 2026. No licence is granted to copy, reuse or redistribute this work; see [LICENSE](LICENSE).
