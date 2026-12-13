keniran answers one question: *can this machine run that game?* The user passes a Steam App ID, keniran audits the local hardware, fetches the game's published minimum requirements, and prints a per-component verdict. It is a one-shot CLI by default, with an optional terminal UI as a second front end over the same result.

## The problem
A game's minimum spec is published as messy free text, and "can I run it?" is a yes/no floor — not a request to benchmark. The hard part isn't the interface; it's producing an honest verdict from an unreliable requirements string and a hardware audit that can't always see every fact.

## Shape of the system
- `core/` — pure domain: models, requirement parsing, and ratio scoring math, with no I/O.
- `adapters/` — the I/O edges: Steam `appdetails`, per-platform hardware audit, benchmark lookup, and a deferred LLM interface.
- `services/` — orchestrates one game check into a plain `Report`.
- `rendering/` — pure `Report` → Rich renderables, shared by both front ends.
- `cli/` and `tui/` — the two renderers; the CLI is the default, the TUI is additive.
- Flow: cached hardware audit → Steam fetch → HTML strip → rules parse → benchmark/capacity comparison → verdict.

## Key decisions
- **Ports & adapters, not MVC.** The `Report` is the single seam: the CLI and TUI are just renderers of one plain dataclass, so presentation and honesty rules are written once. A new front end joins without touching scoring.
- **Scoring is a ratio; the verdict is the worst verified component.** Ratios give proportional leniency instead of a pass/fail cliff (15.5/16 GB reads as ~97%). Storage is the only hard cap, because a game that doesn't fit genuinely can't be installed.
- **Degrade to `unverified`, never guess.** An unconfirmed value is excluded from the verdict rather than fabricated — a wrong number silently corrupts the answer.
- **Benchmark data is vendored and offline.** PassMark CPU/GPU tables ship as package data, so scoring is deterministic, needs no runtime network, and tests run offline.
- **Rules-based requirement parsing; the LLM stays deferred.** Steam's blocks are stereotyped enough for a deterministic parser; the LLM interface is pre-paid but unshipped.

## Boundaries
- Compares against Steam's **minimum** requirements only — "how well will it run" is out of scope.
- Runs on Windows, native Linux, and WSL2; native-Linux hardware validation is still incomplete.
- Any component keniran can't verify is marked and excluded, not approximated.

## Stack
Python 3.11 · Typer + Rich (CLI) · Textual (TUI) · pydantic · vendored PassMark JSON

## Going deeper
The maintained decision record — what was chosen, why, and what was rejected: https://github.com/rkvilena/keniran/blob/main/docs/decisions.md
Release history: https://github.com/rkvilena/keniran/blob/main/CHANGELOG.md
