# WeightMirror — validator weight-copying detector

Track 2 (Developer Tools & Infrastructure) entry for the 2026 Bittensor
Global Hackathon (HackQuest), by sanzou0 (GitHub: Sanzou0), solo.
Built during the hackathon window (started 2026-12-16) with AI assistance,
disclosed here and in the submission; no pre-existing code.

**Checkpoint 2 status (2026-12-20): working prototype.** One stdlib-only
Python file, zero dependencies, no network, no wallet, no chain
transactions. 11/11 tests pass.

## Problem

In Bittensor subnets, a validator can free-ride by copying another
validator's weight vector instead of evaluating miners itself. Naive
similarity checks false-positive on honest validators, because honest
validators legitimately agree on good miners (shared consensus) — raw
cosine between two honest validators is routinely > 0.95.

## Approach

1. Compute the consensus weight vector (mean across validators).
2. Remove each validator's projection onto the consensus (the *residual* —
   the part of its judgement that consensus does not explain).
3. Flag validator pairs whose **residual cosine ≥ 0.92**: agreement beyond
   what consensus explains, i.e. likely copying.
4. Flag miners whose weight comes **≥ 80% from a single validator**
   (capture / fragility risk: one validator leaving zeroes the miner).
5. Score every validator's **independence** (1 − highest residual cosine
   to any peer), so subnet owners get a ranked audit list, not just flags.

A flag is evidence to investigate, not proof of intent — thresholds are
CLI-configurable and every number in the output can be recomputed by hand
from the snapshot.

## Quick start (30 seconds, no install)

```bash
python3 weight_mirror.py --demo            # built-in SYNTHETIC demo
python3 weight_mirror.py snapshot.json     # your exported snapshot
python3 weight_mirror.py snapshot.json --html report.html --out result.json
python3 weight_mirror.py snapshot.json --copy-threshold 0.95 --fragility-threshold 0.7
python3 tests/test_weight_mirror.py        # 11 tests, no pytest needed
```

The demo snapshot (8 validators × 12 miners, synthetic — **not live chain
data**) plants exactly one copy pair (`val-copy` mirroring `val-honest-1`,
residual cosine 1.0) and one fragile miner (`miner-11`, 100% from
`val-whale`). Six honest validators who broadly agree are **not** flagged
(highest honest residual cosine 0.8709 < 0.92). See
`examples/demo-snapshot.json`, `examples/demo-output.json`,
`examples/demo-report.html`.

## Snapshot formats (interoperability)

`load_snapshot()` accepts three common export shapes and validates them
(negative / non-numeric / mismatched weights raise a specific error
instead of producing a silent wrong answer):

```jsonc
// 1. dense rows
{"miners": ["m0", "m1"], "validators": {"hotkeyA": [0.5, 0.5]}}
// 2. sparse rows (missing miner = 0)
{"validators": {"hotkeyA": {"m0": 0.5}, "hotkeyB": {"m1": 0.25}}}
// 3. row list (hotkey | uid | name)
[{"hotkey": "hotkeyA", "weights": [0.5, 0.5]}, {"uid": 7, "weights": {"miner-0": 1.0}}]
```

Library use: `from weight_mirror import analyse, load_snapshot, render_html`.

## Output

JSON with `flagged_pairs` (raw + residual cosine), `fragile_miners`
(dominant validator + share), and `independence` (ranked lowest first).
`--html` writes a self-contained report page (no external assets) a subnet
owner can share as-is.

## Honest limitations

- Analysis is offline on a supplied snapshot; there is **no live metagraph
  importer yet** (that is the first post-checkpoint milestone — it needs a
  chain endpoint, which this prototype deliberately does not touch).
- Demo data is synthetic and labelled as such everywhere it appears.
- Thresholds (0.92 / 0.80) are reasoned defaults, not yet calibrated on
  public subnet history; calibration is on the roadmap below.
- Residual cosine can miss a copier who adds large structured noise, and
  can flag two validators running the *same* open-source scoring model —
  which is itself worth a subnet owner's attention, but is not copying.

## Roadmap to final (19 Jan 2027)

1. Metagraph snapshot importer (read-only) + scheduled snapshots, so flags
   gain a time dimension (copying that *starts* after a peer publishes).
2. Threshold calibration on public subnet weight history; publish the
   honest-pair residual distribution so 0.92 becomes evidence-based.
3. Alerting hook (webhook/JSON) for subnet owners; hosted monitoring as
   the paid tier, open-source core stays MIT.

## Tests

```bash
python3 tests/test_weight_mirror.py   # or: python3 -m pytest tests/
```

11 tests: cosine identity, copy flagged / honest not flagged, fragile
miner, demo plants exactly one of each signal, independence bounds, all
three importer shapes, malformed-input rejection, threshold respected,
HTML escaping, zero-weight miner. Verified 2026-12-20, Python 3.12.

MIT licensed (LICENSE). Short pitch: PITCH.md. Demo walkthrough:
DEMO-SCRIPT.md. Checkpoint submission text: CHECKPOINT2.md.
