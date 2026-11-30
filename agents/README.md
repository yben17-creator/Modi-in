# EVI super agent — agent instructions (docs/SUPER_AGENT_SPEC.md)

Stage 2 (2026-11-28): Auditor + basic Maestro. Delta, Oracle, Radar and Nemesis come in stage 3, Referee in stage 5.
Every agent reads ONLY its section of a dossier (`earnings-insight/dossiers/<date>/<TICKER>.json`, built by code) and
never fetches data, never computes new numbers, never guesses: a missing input is "לא ידוע".
Outputs are JSON files in `Modi-in/verdicts/<date>/` (schema: `verdict.schema.json`). Nothing is written to the database
until stage 4 is approved. Runs use the user's Claude subscription only — no Claude API, no Lovable credits.

| file | agent | reads |
|---|---|---|
| `auditor.md` | Auditor (fundamental) | `auditor` + `meta` |
| `maestro.md` | Maestro (coordinator) | the Auditor finding + `delta.gap`, `delta.valuation`, `evidence`, `nextReport`, `missing` |
| `macro.md` | יאיר השמן — the macro agent (once per run, web search; stress gauge for "Sami time") | world events for tech + each company's own disclosed exposure |
| `builder.md` | הבנאי — development super-agent: designs, builds, tests and improves selection methods until the satisfaction criteria are met |
| `benda.md` | בנדה בודק — adversarial tester: designs tests that try to break each candidate (change companies, data, time, rules; placebos), recommends the better way |
| `methodologist.md` | Methodologist — separate monthly run | REGISTRY, reports, audits, paper results; proposes fixes and experiments |
| `RUN.md` | the procedure a Maestro run follows (manual now; nightly only after the user approves) | — |
