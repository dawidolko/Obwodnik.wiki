# Getting Started

You need Node.js 24.

```bash
git clone https://github.com/dawidolko/Obwodnik.git
cd Obwodnik
npm ci
npm run dev        # http://localhost:4321/
```

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Static site into `dist/` |
| `npm run serve` | Serves `dist/` on port 4321 |
| `npm run verify` | Secrets scan, types, lint, formatting, unit tests, build, crawl |
| `npm run test:browser` | Bench, main features at two sizes and axe on every page; needs `npm run serve` in another terminal |

## First circuit

1. Open the [bench](https://obwodnik.dawidolko.pl/en/bench/) and choose one of the ready circuits.
2. Tap a terminal, then another one, to join them.
3. Switch the power on and read the list of remarks.

![A solved task, light theme](https://raw.githubusercontent.com/dawidolko/Obwodnik/main/docs/readme/task-light.png)
