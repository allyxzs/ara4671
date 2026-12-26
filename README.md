# Rapid Prototyping Organizer · ARA 4671

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4671/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4671/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Rapid Prototyping Organizer logo">

**rapid prototyping organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

rapid prototyping organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its box: label parts bins and cables once, and setup stops eating the first half hour on the bench.
- Prototype the riskiest assumption first in cardboard, foam or printed plastic: one question per iteration, measured, not admired.
- Progress is information, not pressure: a slower week is data for the plan, and safety checks come before speed on the bench.
- Everything stays on this device: export a local JSON backup you control; nothing about your projects or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:46710> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (prototype iterations)** = `24.0`
- **Already organized** = `6.0`
- **Organized per week** = `2.0`
- **Weeks available** = `10.0`

Outputs:

- **Still to organize**: `18.0`
- **Needed per week**: `1.8`
- **Projected organized**: `24.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4671 demo
Rapid Prototyping Organizer
{"agent": "ara4671", "name": "Rapid Prototyping Organizer", "inputs": [24.0, 6.0, 2.0, 10.0], "result": [18.0, 1.8, 24.0, 25.0]}
$ ./bin/ara4671 calculate 24.0 6.0 2.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4671","port":46710}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your maker data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: low-voltage electronics only (battery and USB), no accounts and no tracking. Never work on household mains wiring yourself: that belongs to a licensed professional, and drone flying follows your local rules. Prototype the riskiest assumption first in cardboard, foam or printed plastic: one question per iteration, measured, not admired.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (46xx · Robotics, Electronics & Maker Culture).
