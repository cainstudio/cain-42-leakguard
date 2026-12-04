# LeakGuard — CAIN-42

**Stop secrets and personal data from being pasted into AI tools.**

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
LeakGuard is one of the gates. Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

A deterministic, no-model data-loss gate that runs **before** text reaches an external AI service. Seven rules: AWS keys, GitHub tokens, Slack tokens, PEM private keys, US SSNs, card numbers, generic API-key assignments. Matched values are never echoed back: only a redacted preview (first/last 2 characters + length), because a DLP tool that logs the secret it caught has made a second copy of the leak.

It runs in production on the **San Jose node** of the CAIN-42 cluster. List price: $449/year self-hosted licence.

## Measured on 2026-12-04 — check it yourself in 10 seconds

We started a disposable copy of the **production image** (fresh database, no customer data) and sent it inputs whose right answers we computed independently. Every response is recorded verbatim in `EVAL_RECORD.json`.

| Test | Result |
|---|---|
| Planted secrets caught (7 classes, randomly generated) | **27/27** — every class 100% |
| Secrets echoed in a response | **0** (every match redacted: True) |
| Clean texts wrongly flagged | **5/18** — see below |

**The misses are published, not hidden.** The card-number rule matches any 16-digit run without a Luhn check, so these harmless strings were flagged:

| Clean text | Flagged as |
|---|---|
| `order number 2026120412345678 shipped` | credit_card |
| `ISBN 978-3-16-148410-0` | credit_card |
| `invoice 1059066581246498` | credit_card |
| `invoice 9210752403078130` | credit_card |
| `invoice 5867754492267373` | credit_card |

None of the five passes the Luhn checksum (verified), so adding a Luhn check to the card rule would remove all five without missing any of the planted cards, which all pass it.

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-leakguard && cd cain-42-leakguard
python3 verify_sjc_products.py EVAL_RECORD.json     # standard library only
```

`verify_sjc_products.py` trusts no number the product reported. It recomputes every expected answer from the recorded inputs with its own code — hashes, fairness ratios, vote tallies, z-tests, cycle detection, trust updates — and ends with `RECORDED SCORECARD MATCHES RECOMPUTATION: True`. The same record covers all eight San Jose products: LeakGuard, CiteGate, DriftGuard, FairGate, QuorumSeal, LiftGate, FlowGate, TrustLedger.

`probe_sjc_products.py` is the exact test client we ran (seed `20261204`). It needs a licensed instance to re-run live.

## Honest status
- Black-box test of one disposable copy on one host, by the CAIN-42 team. Not an independent audit.
- The product's source code is not published (FIRME AI CORPORATION IP). You verify its **behaviour**, not its code.
- The verifier proves the recorded responses agree with independent arithmetic. It cannot prove the record was not edited before publication; the record's SHA-256 is in `SHA256SUMS`, and the full run can be repeated against any licensed instance.
- No paying-customer, certification or third-party claim is made here.
