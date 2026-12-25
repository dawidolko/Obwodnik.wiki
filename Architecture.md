# Architecture

The site is static: Astro writes every page in both languages, and Svelte runs only where something is interactive.

| Path | Responsibility |
| --- | --- |
| [`src/lib/sim`](https://github.com/dawidolko/Obwodnik/tree/main/src/lib/sim) | The simulation and the diagnosis, plain TypeScript without dependencies |
| [`src/lib/project`](https://github.com/dawidolko/Obwodnik/tree/main/src/lib/project) | The flat: plan, circuits, rules, papers, trial |
| [`src/lib/draw`](https://github.com/dawidolko/Obwodnik/tree/main/src/lib/draw) | Symbols, pictures of devices, routing of wires, figures |
| [`src/lib/three`](https://github.com/dawidolko/Obwodnik/tree/main/src/lib/three) | 3D models built in code, and their viewer |
| [`src/lib/drills`](https://github.com/dawidolko/Obwodnik/tree/main/src/lib/drills) | Tasks that are not wired |
| [`src/lib/content`](https://github.com/dawidolko/Obwodnik/tree/main/src/lib/content) | Chapters, guides, glossary, sources |
| `src/components`, `src/pages` | Bench, project, meter, exam and the routes of both languages |
| `tests` | Unit, crawl, bench, feature and accessibility tests |

![The consumer unit](https://raw.githubusercontent.com/dawidolko/Obwodnik/main/docs/readme/project-board.png)

## The simulation

A circuit becomes a net of nodes, and nodal analysis gives the voltages and currents. Devices then react to current, leakage and coil voltage, and the calculation repeats until nothing changes. A separate check looks for faults that work, such as a switch in the neutral or a missing earth.

Tasks test what a circuit does, not the order in which it was wired.

Every load is a resistance and every wire is five metres of copper. What this leaves out is listed on [How the simulation works](https://obwodnik.dawidolko.pl/en/about/). The decisions behind the stack are in [`.docs/architecture.md`](https://github.com/dawidolko/Obwodnik/blob/main/.docs/architecture.md), the sources of all numbers in [`.docs/data-sources.md`](https://github.com/dawidolko/Obwodnik/blob/main/.docs/data-sources.md).
