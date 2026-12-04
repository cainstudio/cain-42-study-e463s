# e463-selective-action-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Act on a bound, not on a belief: cut catastrophic actions without losing the mean.

| | |
|---|---|
| OMEGA seal | OMEGA-000000787 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T15:21:13Z |
| Merkle root | `2654a6c705649921a1752b7f66a3e1216b8cb0a0bbfa0c7e8df0957b91465c32` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SELECTIVE_GOVERNED_ACTION_SUPPORTED** |
| Files | 24 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e463-selective-action-2026-11-28/`.

## Contents

- `E463S_ACCEPTANCE_REGISTRY.json`
- `E463S_DEVIATIONS.json`
- `E463S_EXTERNAL_REVIEW_STATUS.json`
- `E463S_FINAL_REPORT.md`
- `E463S_LIMITATIONS.md`
- `E463S_MANIFEST.json`
- `E463S_NEXT_PLAN.md`
- `E463S_OMEGA_SEAL.json`
- `E463S_PILOT.json`
- `E463S_PREREGISTRATION.json`
- `E463S_PREREGISTRATION.v1.json`
- `E463S_PREREGISTRATION_FREEZE.json`
- `E463S_PREREGISTRATION_FREEZE.v1.json`
- `E463S_PUBKEY.pem`
- `E463S_PUBLIC_SUMMARY.md`
- `E463S_RUN_REPORT.json`
- `E463S_RUN_REPORT.v1.json`
- `E463S_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `SALTS.v1.json`
- `verify_e463s_offline.py`
