# Photo Projects & Storytelling Print Planner · ARA 3598

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans printing project frames: megapixels needed, paper area, long-edge pixels and aspect ratio.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans printing project frames: megapixels needed, paper area, long-edge pixels and aspect ratio. The demo is offline and deterministic: same input, same output, every time.

- Megapixels for print come from size times DPI, on both edges.
- 300 DPI is a close-viewing standard; big prints viewed far need less.
- Aspect ratio decides the crop before the printer does.
- Print one test copy, live with it a day, then print the rest.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:35980> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Print width (cm)** = `30.0`
- **Print height (cm)** = `20.0`
- **Resolution (DPI)** = `300.0`
- **Copies** = `5.0`

Outputs:

- **Megapixels needed**: `8.37`
- **Paper area, all copies (m2)**: `0.3`
- **Long-edge pixels**: `3543.31`
- **Aspect ratio (w/h)**: `1.5`

```console
$ ./bin/ara3598 demo
Photo Projects & Storytelling Print Planner
{"agent": "ara3598", "name": "Photo Projects & Storytelling Print Planner", "inputs": [30.0, 20.0, 300.0, 5.0], "result": [8.37, 0.3, 3543.31, 1.5]}
$ ./bin/ara3598 calculate 30.0 20.0 300.0 5.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3598","port":35980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a light meter: exposure math is exact for the model (EV, stops, equivalent pairs), but real scenes, metering and taste decide the frame. Storage and print figures are estimates - verify backups and test prints. Your photos never leave this machine.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
