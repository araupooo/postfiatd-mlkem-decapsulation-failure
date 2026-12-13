# ML-KEM decapsulation-failure assessment for postfiatd (commit-pinned)

Public, inspectable evidence pack assessing ML-KEM implicit rejection and
decapsulation failure behaviour relevant to integrating ML-KEM into
postfiatd, pinned to one exact upstream commit. Unsupported and untestable
claims are labelled as such; nothing here claims a live node was run.

## Pinned upstream

- Upstream: https://github.com/postfiatorg/postfiatd.git
- Pinned commit: `0085a1ff885d6a446369cf73a4430f75af22be55`
- Candidate KEM library measured: liboqs 0.16.0
  (tag commit `5a1a854b0dc9f2141bdc771c555ee60c37950183`, verified in CI;
  local runs report `liboqs_version: 0.16.0` in `outputs/harness.log`)

## Scope

1. Inventory of ML-KEM implementations, dependencies and call paths in the
   pinned tree, with file:line citations (`interface-inventory.md`,
   `outputs/inventory.log`).
2. Deterministic harness (`scripts/mlkem_harness.c`, driven by
   `scripts/run_harness.py`): FIPS 203 size conformance, valid baseline,
   tampered-ciphertext implicit rejection, constant ciphertexts, wrong
   key, malformed decapsulation-key regions, malformed encapsulation keys,
   caller-side length gate (truncated/oversized/zero/cross-set), and
   derandomized repeatability — across ML-KEM-512/768/1024.
3. Valid-vs-tampered decapsulation timing (3,000 interleaved samples per
   set after 200 warmup; median/p95/min/max/mean in `TIMING` lines).
   Timing is reported as measurement only, never as a constant-time proof.
4. Capability matrix, severity findings, claim-evidence index with
   SOURCE / HARNESS / UNSUPPORTED / UNTESTABLE labels.

## Headline results (fresh runs, 2026-12-13/14 UTC)

- Pinned tree contains no ML-KEM/Kyber/liboqs code (`mlkem_term_hits: 0`,
  `liboqs_term_hits: 0`); `KeyType` has only secp256k1/ed25519
  (`include/xrpl/protocol/KeyType.h:28-31`) and `PublicKey` is fixed
  33 bytes (`include/xrpl/protocol/PublicKey.h:65`), versus ML-KEM
  encapsulation keys of 800/1184/1568 bytes.
- Sizes match FIPS 203 for all three sets; valid baseline 200/200 agree
  per set; tampered ciphertext 1200/1200 implicit rejection with
  deterministic repeat per set.
- Malformed dk splits two ways: dk_pke/z bit flips stay implicit, while
  ek/H(ek) bit flips and all-zero dk return an explicit library error.
- All-zero ek encapsulates successfully (50/50 per set) and silently
  diverges on decapsulation.
- Timing median ratio tampered/valid ≈ 0.999–1.000 per set in run 1
  (see `outputs/harness.log` TIMING lines); run 2 agrees within noise.

## Reproduce

```sh
python3 scripts/verify_digests.py
python3 scripts/inventory.py <postfiatd-checkout-at-pinned-commit>
# diff against outputs/inventory.log (byte-identical expected)
python3 scripts/run_harness.py        # needs a local liboqs 0.16.0 build
# deterministic verdict lines match outputs/harness.log; TIMING lines,
# date_utc, tampered_secret_diff_bytes mean and the malformed_ek_bitflip
# success count are measurements and vary between runs
```

`run_harness.py` finds liboqs via `$LIBOQS_DIR`, else
`scripts/vendor/liboqs/build` (the CI layout), else `~/_oqs`. With no
library present it prints `UNMEASURED` and exits 2 rather than
fabricating results. Toolchain: Python 3.12 (stdlib only), C compiler
(cc, `-O3`), liboqs 0.16.0.

## Layout

- `interface-inventory.md` — file:line inventory of the pinned tree
- `capability-matrix.md` — supported / unsupported / untested per capability
- `findings.md` — severity-ranked findings F-01..F-07, mapped to claims
- `claim-evidence-index.md` — claims C-01..C-18 with evidence labels
- `scripts/` — `inventory.py`, `mlkem_harness.c`, `run_harness.py`,
  `verify_digests.py`
- `outputs/` — unedited `inventory.log`, `harness.log`, `harness-run2.log`
- `fresh-clone-transcript.md` — clean-copy reproduction transcript
- `SHA256SUMS`, `manifest.json` — integrity manifest. **Primary digest
  = SHA-256 of the `SHA256SUMS` file itself** (full 64-char hex),
  recorded in `manifest.json` and printed by `scripts/verify_digests.py`.

## Published links

- Repository: https://github.com/araupooo/postfiatd-mlkem-decapsulation-failure
- Raw evidence (harness log): https://raw.githubusercontent.com/araupooo/postfiatd-mlkem-decapsulation-failure/main/outputs/harness.log
- Raw evidence (inventory): https://raw.githubusercontent.com/araupooo/postfiatd-mlkem-decapsulation-failure/main/outputs/inventory.log
- Raw fresh-clone transcript: https://raw.githubusercontent.com/araupooo/postfiatd-mlkem-decapsulation-failure/main/fresh-clone-transcript.md
- Raw manifest: https://raw.githubusercontent.com/araupooo/postfiatd-mlkem-decapsulation-failure/main/SHA256SUMS
- Clean-runner CI run: https://github.com/araupooo/postfiatd-mlkem-decapsulation-failure/actions

CI (`.github/workflows/ci.yml`) verifies digests, re-extracts the
inventory from a fresh fetch of the pinned postfiatd commit and diffs it
byte-identical, builds pinned liboqs 0.16.0 minimal KEM, runs the harness
smoke scale and greps the deterministic verdict lines, and checks the
UNMEASURED path without the library. CI does not diff TIMING lines.
