# Checkpoint 2 — Working Prototype (copy-paste submission text)

Event: 2026 Bittensor Global Hackathon (HackQuest), $17,000 total.
Track 2: Developer Tools & Infrastructure ($3,000 pool).
Checkpoint 2 window closes 22 Dec 2026, 22:59 WIB (15:59 UTC).
Final submission / roster lock: 19 Jan 2027.
Builder: sanzou0 (solo). GitHub: Sanzou0.
Repo: <PASTE PUBLIC GITHUB URL AFTER PUSH — blocker, see SUBMISSION.md>
Demo video: <PASTE VIDEO URL AFTER RECORDING — script in VIDEO-SCRIPT.md>

---

## Project name

WeightMirror — validator weight-copying detector

## One-line description

WeightMirror separates honest validator consensus from weight-copying:
it removes the shared consensus component from each validator's weight
vector and flags pairs whose remaining (residual) judgement still mirrors
each other, plus miners captured by a single validator.

## What is working at Checkpoint 2 (verified 2026-12-20)

- Single-file, stdlib-only Python prototype (`weight_mirror.py`, v0.2.0).
  No dependencies, no network, no wallet, no chain transactions.
- Residual-cosine copy detection (flag at ≥ 0.92), single-validator
  capture/fragility detection (flag at ≥ 80% share), and a ranked
  per-validator independence score.
- Tolerant snapshot importer: dense rows, sparse dict rows, and row-list
  exports (hotkey/uid/name), with explicit validation errors instead of
  silent wrong answers.
- CLI with configurable thresholds, JSON output, and a self-contained
  HTML report (`--html`) a subnet owner can share as-is.
- Built-in synthetic demo (`--demo`, clearly labelled, not live chain
  data): 8 validators × 12 miners with one planted copy pair
  (residual cosine 1.0, flagged) and one planted fragile miner
  (100% single-validator, flagged); six honest validators who broadly
  agree are not flagged (highest honest residual cosine 0.8709).
- 11/11 tests pass (`python3 tests/test_weight_mirror.py`, Python 3.12),
  covering detection, importer shapes, malformed-input rejection,
  thresholds, HTML escaping, and edge cases.
- Examples in repo: `examples/demo-snapshot.json`,
  `examples/demo-output.json`, `examples/demo-report.html`.

## How to run (30 seconds)

    python3 weight_mirror.py --demo
    python3 weight_mirror.py snapshot.json --html report.html
    python3 tests/test_weight_mirror.py

## Why this matters for Bittensor

Validator emissions assume independent miner evaluation. A validator that
copies weights free-rides on honest evaluation and degrades the incentive
signal every subnet depends on, while naive similarity dashboards cannot
distinguish copying from honest agreement. WeightMirror gives subnet
owners an auditable, zero-setup audit tool, honest validators a way to
prove independence, and researchers a reproducible measure of incentive-
mechanism robustness.

## Honest limitations / not yet done

- Offline snapshot analysis only; no live metagraph importer yet (first
  milestone after this checkpoint, read-only).
- Demo data is synthetic and labelled as such; thresholds are reasoned
  defaults awaiting calibration on public subnet history.
- A flag is evidence to investigate, not proof of intent (e.g. two
  validators running the same open-source scoring model will also score
  as low-independence — itself useful signal for a subnet owner).

## Plan to final (19 Jan 2027)

1. Read-only metagraph snapshot importer + scheduled snapshots (time
   dimension: copying that starts after a peer publishes).
2. Threshold calibration on public subnet weight history; publish the
   honest-pair residual distribution.
3. Alerting hook for subnet owners; hosted monitoring as paid tier,
   open-source core stays MIT.

## Disclosure

Built new during the hackathon window (started 2026-12-16) with AI
assistance; no pre-existing code. Solo builder. Free entry; no KYC,
deposit, or wallet transaction used. Testnet NetUID not applicable
(Track 2, not Track 1).
