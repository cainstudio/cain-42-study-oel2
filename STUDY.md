# e483-oel-invented-macro-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** An invented macro that failed, and the diagnosis that made the next study possible.

| | |
|---|---|
| OMEGA seal | OMEGA-000001019 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T12:15:31Z |
| Merkle root | `40950ecf1f17749b139b4944bf686fe9d7802bd925e15cf93fa70e24b5243c5a` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **INVENTED_MACRO_NOT_SUPPORTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e483-oel-invented-macro-2026-11-30/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `OEL3_ENGINE_FREEZE.json`
- `OEL3_FINAL_REPORT.md`
- `OEL3_LIMITATIONS.md`
- `OEL3_MEMORY_PUBKEY.hex`
- `OEL3_PREREGISTRATION.json`
- `OEL3_RUN_REPORT.json`
- `SALTS.revealed.json`
- `entries/fresh.json`
- `verify_oel3_offline.py`
