# e272-active-identification-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000225 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T13:37:47Z |
| Merkle root | `4c97b9d8bee45ce1adca8b6b829c3184ab9134e7f8449c204a2d2360c98ba72b` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **ACTIVE_STRUCTURE_IDENTIFICATION_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e272-active-identification-2026-11-25/`.

## Contents

- `E272_ACCEPTANCE_REGISTRY.json`
- `E272_EXTERNAL_REVIEW_STATUS.json`
- `E272_FINAL_REPORT.md`
- `E272_LIMITATIONS.md`
- `E272_MANIFEST.json`
- `E272_NEXT_RESEARCH_PLAN.md`
- `E272_OMEGA_SEAL.json`
- `E272_PREREGISTRATION.json`
- `E272_PREREGISTRATION_FREEZE.json`
- `E272_PUBLIC_SUMMARY.md`
- `E272_RUN_REPORT.json`
- `E272_SALT_REVEALED.json`
- `E272_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e272_offline.py`
