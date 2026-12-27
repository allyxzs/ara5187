# Roguelikes Chronicler · ARA 5187

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5187/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5187/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Roguelikes Chronicler logo">

**roguelikes chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

roguelikes chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the play log while it is warm: what read clearly, what confused, and the note you will thank yourself for on the next level.
- A roguelike run is a story with dice: note the build that almost worked, laugh at the trap, and carry one lesson into the next descent.
- Progress is information, not pressure: a slower play week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your saves, notes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:51870> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (roguelike runs)** = `38.0`
- **Already recorded** = `9.5`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `8.0`

Outputs:

- **Still to record**: `28.5`
- **Needed per week**: `3.56`
- **Projected recorded**: `33.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5187 demo
Roguelikes Chronicler
{"agent": "ara5187", "name": "Roguelikes Chronicler", "inputs": [38.0, 9.5, 3.0, 8.0], "result": [28.5, 3.56, 33.5, 25.0]}
$ ./bin/ara5187 calculate 38.0 9.5 3.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5187","port":51870}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. No betting and no real money: records, rankings and personal bests are play notes only. Protected game content only as brief reference; play and share only what you own or are licensed for. A roguelike run is a story with dice: note the build that almost worked, laugh at the trap, and carry one lesson into the next descent.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (51xx · Video Games, Digital Worlds & Play).
