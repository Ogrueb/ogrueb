# Owen Gruebmeyer-Mulqueen

Software engineer
B.S. Computer Science (Regis University).
Two years on Azure data and application systems at Chevron, 2023 to 2025.

Everything below was built solo with LLM coding tools. My work is the planning, orchestration, and validation: setting the objectives and parameters, directing the model's workflows in parallel, and testing instead of trusting the output.

## Project timelines

![Milestone timeline for eight projects, September 28 to December 14, 2026: start, first result, verified and public dates, a marker for every release after the first, with bars for elapsed time and ticks for days with recorded work](timeline/project-timeline.svg)

Bars span the time between dated milestones, not hours worked; the ticks mark the days with recorded work, and purple dots mark each release after the first (for Stelli, a private job-search app, its first and latest beta builds). ZimRose grew out of scripts written over several months, so its row starts at its first public release.

## Projects

| Project | What it is | How it was verified |
|---|---|---|
| [FTR-header-animations](https://github.com/Ogrueb/FTR-header-animations) | The six Windows file-operation progress animations, decoded from the undocumented `FTR` resource format in shell32 and re-rendered by an independent renderer with two rendering models (geometric, and GDI+-faithful). Python. | Frame-by-frame comparison against 1:1 screen recordings on Vista, 7 and 10: median error 1.0 to 1.6 levels out of 255 on lossless captures, with no fitting. |
| [Lightscreen-Rd](https://github.com/Ogrueb/Lightscreen-Rd) | A maintained fork of the Lightscreen screenshot tool, carried from Qt 5 to Qt 6.8 and CMake: mixed-DPI capture, a configurable uploader, a PNG optimization queue. C++. | QtTest suite; CI on Windows and Linux for every change; a release workflow that publishes a runnable build. |
| [openrct2-screensaver](https://github.com/Ogrueb/openrct2-screensaver) | A screensaver mode for OpenRCT2: engine patches (C++) adding the mode and background park loading, a plugin (TypeScript) driving the camera and interface, and a generator (Python, and rewritten in Rust as a native program the engine build carries) that picks views per park. | Engine built by GitHub Actions against the pinned v0.5.6 release; the plugin falls back cleanly on an unpatched engine. |
| [DST-NewWave](https://github.com/Ogrueb/DST-NewWave) | An unofficial 64-bit port of Deep Sea Tycoon (Atlantis Underwater Tycoon) for Windows 10/11 and Linux, rebuilt from a C decompile of the original executable: SDL 3, OpenAL and a D3DX replacement in place of the DirectX layers, DXVK rendering, bugfixes, a larger sandbox and mod support. C. | Decompiled code checked package by package until the rebuilt exe matched the original; a test suite that runs 32-bit against 64-bit builds on the game's own data (saves, textures, meshes, a headless simulation); 32 play tests on Windows. |
| [GeOsmAnd](https://github.com/Ogrueb/GeOsmAnd) | Offline geology maps for OsmAnd: bedrock units, faults, mines, fossils and strike/dip measurements as tappable OsmAnd map files, with fossil sites, measured ages and a mineral belt as add-ons, installed through one plugin. Current release Colorado v1.3, with a one-command build pipeline per state. Python. | Phone test rounds v03 to v26 and a release candidate, the later rounds run end to end in a cloud emulator with real OsmAnd; every release file verified after upload and the in-app download checked on an Android phone; a licence status recorded for every source map. |
| [ZimRose](https://github.com/Ogrueb/ZimRose) | A command-line tool that enriches ZIM offline-wiki files made by scrapers such as mwoffliner and zimit: adds content the scraper left out, removes what is extraneous, repairs structural faults and inspects the result, with every change recorded in a manifest. Alpha. Python. | A pytest suite run in CI against a mock wiki; inspection commands that fail on any change the manifest does not list, check every internal link and load pages in headless Chromium with the network cut off. |
| [nonstandard-notes](https://github.com/Ogrueb/nonstandard-notes) | An offline-first Android build of Standard Notes as an ordered series of ten patches over a pinned upstream commit, with network isolation and offline licensing. TypeScript. | Each patch is one reviewable commit; the README states exactly what does not work and why. |

Write-up on catching the model's errors in these projects: [Testing instead of trusting](testing-instead-of-trusting.md).

Contact: ogrueb@gmail.com · [LinkedIn](https://www.linkedin.com/in/ogrueb)
