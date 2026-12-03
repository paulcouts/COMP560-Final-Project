# Pixel Cube Lab — COMP 560 Final Project

[![Project checks](https://github.com/paulcouts/COMP560-Final-Project/actions/workflows/check.yml/badge.svg)](https://github.com/paulcouts/COMP560-Final-Project/actions/workflows/check.yml)

**How much do small pattern databases help optimal Rubik's Cube search?** We compare four admissible heuristics within the same IDA* solver and a separately labeled two-phase reference. The application animates verified solutions and replays actual search decisions.

## Submission materials

| Requirement | Files |
| --- | --- |
| Paper | [Compiled PDF](paper/Paper.pdf) · [LaTeX source](paper/Paper.tex) · [official NeurIPS 2023 style](paper/neurips_2023.sty) · [build instructions](paper/README.md) |
| Presentation and demo | [Four-slide presentation](presentation/Slides.pdf) · [demo recording](https://www.youtube.com/watch?v=uaEskzFjyVU) · [five-minute presentation guide](presentation/README.md) |
| Working code | [Source](src/) · [experiment scripts](scripts/) · [tests](tests/) · setup and reproduction commands below |
| Evidence | [Raw measurements](results/main/raw.jsonl) · [summary](results/main/summary.json) · [per-instance CSV](results/main/instances.csv) · [figures](results/main/figures/) · [run provenance](results/main/manifest.json) |
| Credits | [Third-party code, methods, data, and tooling](THIRD_PARTY.md) · [licenses](licenses/) |

The paper has three pages of main text and one page of references, within the four-page limit excluding references. It uses the unmodified official NeurIPS 2023 style. All names and PIDs appear in both the source and PDF.

| Team member | PID | Email |
| --- | --- | --- |
| Bryen Alvarez | 730555926 | bryen@unc.edu |
| Justin Owusu | 730710582 | jow@unc.edu |
| Paul Couts | 730659778 | alexcout1@unc.edu |
| Mena Tobia | 730676781 | matobia@unc.edu |

## Run the application

Requires **Node.js 22.12+ and npm**; the reported experiment used Node 24.13.0. No API keys, GPU compute, account, pretrained model, or Python installation is needed to run the application. Pattern databases are included in [public/pdb](public/pdb/).

```sh
git clone https://github.com/paulcouts/COMP560-Final-Project.git
cd COMP560-Final-Project
npm ci
npm run dev
```

Open **http://127.0.0.1:5173/** (or the address Vite prints if that port is occupied). In Windows PowerShell with script execution disabled, use `npm.cmd` and `npx.cmd` instead of `npm` and `npx`.

1. Click **Generate scramble** with the default six turns and seed 560.
2. Select **H3** and click **Solve the cube**. A successful search shows **VERIFIED · SHORTEST HTM**.
3. Play or step through the solution; inspect the move-by-move verification log.
4. Restart and step through **Search tree** to see actual expansions and pruning. Only the first 240 visits are recorded, so later solution branches may be outside the recording.
5. Try the **two-phase reference** for longer scrambles. Its solutions are verified but not guaranteed shortest.

Drag to rotate the camera. Keys `U R F D L B` turn faces; Shift reverses a turn. Entered notation is applied from the solved state. Invalid notation leaves the current state untouched. A six-face net is available if WebGL is unavailable.

The interactive custom budget is 1–30 seconds, at most 2,000,000 expansions, and depth 20. Difficult states can exceed these limits; a budget failure does not mean the cube is unsolvable. Cancellation terminates the worker.

For a static production build:

```sh
npm run build
npm run preview
```

Open **http://127.0.0.1:4173/**. Generated files go to `dist/`, which is excluded from Git. Serve the app over HTTP(S); module workers do not work by opening the HTML directly from disk.

## Main results

The study uses 120 unique seeded random-walk states, twenty at each scramble length 2, 4, 6, 8, 10, and 12. Five methods run three times per state: **1,800 measurements**. Custom search uses caps of **100,000 expansions, one second, and depth 20**. The two-phase reference uses a one-second watchdog (150 ms scheduling grace) and a 22-move cap. Initialization and table loading are excluded from search timing.

| Method | Lower bound / approach | Solved / 120 | Median time (ms) | Median turns |
| --- | --- | ---: | ---: | ---: |
| H0 | Zero; uninformed baseline | 41 | 1.05 | 2 |
| H1 | Incorrect-piece count bound | 65 | 0.18 | 4 |
| H2 | Max of H1 and corner/edge orientation distances | 86 | 0.52 | 6 |
| H3 | Max of H2 and corner-permutation distance | 87 | 0.31 | 6 |
| Two-phase | `cubejs` reference; no optimality guarantee | 120 | 0.93 | 13.5 |

These medians are over **each method's own solved subset**. On the 65 states solved by both H1 and H3, the median H1/H3 ratio is **4.3× for expansions** and **1.9× for time**. On the 87 states with known optimal lengths, the reference matches the optimum 20 times and uses a median of seven extra turns. None of H0–H3 solves a length-12 state in all three repetitions.

All 18 outer-face turns cost one in the half-turn metric (HTM). Each custom method uses the same move order and consecutive-same-face pruning. Taking the **maximum** of overlapping lower bounds preserves admissibility. Distance arrays occupy 44,555 bytes; with transition arrays, the shipped tables total 1,648,535 bytes.

Random-walk length is an upper bound on optimal depth, not a uniform difficulty measure. Timings describe three warm repetitions on one Intel Core Ultra 9 285H machine. Coverage includes failures; timing summaries require all repetitions to succeed. The two-phase comparison changes both algorithm and implementation. See the [paper](paper/Paper.pdf) for the full protocol and limitations.

## Verify and reproduce

### Audit the submitted measurements

After `npm ci`, run:

```sh
npm run check
npm run results:verify
npx playwright install chromium
npm run test:browser
```

`check` runs the ten headless tests, TypeScript checking, and a production build. The tests cover cube moves against an independent engine, physical invariants, coordinate tables, admissibility on all 3,502 states through depth three, optimal solutions, resource limits, and a 36-state solver regression. The four browser tests exercise production workers, verified playback, search traces, cancellation, reference solving, invalid input, and mobile controls.

`results:verify` checks the measured solver, dependency lock, corpus, and table hashes; checks all 1,800 records; and replays all 1,199 successful runs in **both cube engines**. It then recomputes aggregate statistics and the per-instance CSV from raw measurements and requires an exact match. This does not rerun timed searches. A solver change requires new measurements rather than relabeling old results.

GitHub Actions runs these checks on Ubuntu 24.04 with Node 24. On Linux, use `npx playwright install --with-deps chromium` to install required system packages as well.

### Regenerate summaries and figures from the recorded experiment

Python 3.11+ is needed only for plotting:

```sh
python -m pip install -r requirements.txt
npm run figures -- --input results/main
npm run results:verify
```

This preserves raw measurements and recreates [summary.json](results/main/summary.json), [instances.csv](results/main/instances.csv), and [the SVG figures](results/main/figures/).

### Rerun the experiment

From the repository root, after installing JavaScript and plotting dependencies:

```sh
npm run pdb:build
npm run corpus:generate -- --config experiments/main.json
npm run benchmark -- --config experiments/main.json
npm run figures -- --input results/main
npm run results:verify
```

The original main run took about six minutes. These commands replace the corpus and outputs named in [the configuration](experiments/main.json). To retain the submitted evidence, first copy the configuration and change its `name`, `corpus`, and `output` paths. Seeds reproduce the states and job order; wall-clock times and time-limited outcomes can vary with hardware and background load. If replacing the submitted measurements, update the paper and slides to match the new results.

A smaller [pilot configuration](experiments/pilot.json) is available for a quick trial:

```sh
npm run corpus:generate -- --config experiments/pilot.json
npm run benchmark -- --config experiments/pilot.json
npm run figures -- --input results/pilot
```

Pilot outputs are ignored by Git and are not used for the paper's results. The experiment [manifest](results/main/manifest.json) records the environment, initialization costs, configuration, hashes, and source provenance. Trace recording is disabled during benchmarks.

## Repository layout

| Folder | Purpose |
| --- | --- |
| [paper/](paper/) | Final PDF, LaTeX source, official style, build instructions |
| [presentation/](presentation/) | Final slides, demo link, five-minute guide |
| [src/](src/) | Cube engine, IDA*, reference adapter, workers, and interface |
| [scripts/](scripts/) | Table/corpus generation, benchmarks, aggregation, plotting, auditing |
| [tests/](tests/) | Headless correctness and production browser tests |
| [experiments/](experiments/) | Main and optional pilot configurations |
| [data/](data/) | Reproducible main input corpus |
| [results/main/](results/main/) | Submitted raw results, provenance, summary, CSV, figures |
| [public/pdb/](public/pdb/) | Precomputed tables loaded by the application |
| [licenses/](licenses/) | Third-party license notices |

No external dataset or learned model is required. The corpus is generated by this project. Third-party code and algorithm sources are credited in [THIRD_PARTY.md](THIRD_PARTY.md); AI assistance is disclosed in the paper.
