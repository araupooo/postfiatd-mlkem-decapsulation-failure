# Findings (severity-ranked)

Scope: ML-KEM decapsulation failure behaviour for a prospective postfiatd
integration, pinned at `0085a1ff885d6a446369cf73a4430f75af22be55`,
candidate library liboqs 0.16.0. Severity: HIGH = blocks or silently
breaks integration; MEDIUM = integration breaks or misleads if
unhandled; LOW = friction. Every finding maps to claim rows in
`claim-evidence-index.md`. No node binary was run.

## F-01 (HIGH) — No ML-KEM exists in the pinned tree; key format cannot hold it
`mlkem_term_hits: 0` and `liboqs_term_hits: 0` (`outputs/inventory.log`);
`KeyType` is only secp256k1/ed25519 (`include/xrpl/protocol/KeyType.h:28-31`)
and `PublicKey` is fixed 33 bytes (`include/xrpl/protocol/PublicKey.h:65`),
versus measured ek sizes 800/1184/1568 bytes. Integration is greenfield:
new key type, storage, serialization and dependency. Claims C-01..C-03.

## F-02 (MEDIUM) — Malformed dk breaks pure implicit rejection with an explicit error
Bit flips in the dk ek region (byte 768/1152/1536) or H(ek) region
(1568/2336/3104), and all-zero dk, return `status_success=0` (50/50 per
set) instead of an implicit-rejection secret, while dk_pke flips stay
implicit (50/50 success, diverged). A caller assuming "decaps never
errors" will mishandle corrupted stored keys, and the error path itself
must not leak which check failed. Claims C-09.

## F-03 (MEDIUM) — All-zero encapsulation key encapsulates silently
`malformed_ek_all_zero: trials=50 encaps_success=50 decaps_diverged=50`
for every set. There is no all-zero ek rejection; the failure only
surfaces as a shared-secret mismatch downstream. Integrators must
validate ek provenance themselves. Claim C-10.

## F-04 (MEDIUM) — Length validation is entirely the caller's job
liboqs encaps/decaps take exact-length buffers; truncated, oversized,
zero-length and cross-set (512 ct into 768, etc.) inputs must be
rejected before the call. The harness gate rejects 15/15 such cases per
set (`length_gate: cases=15 rejected_before_library=15`); behaviour
inside the library for wrong lengths is UNTESTABLE safely. Claims
C-11, C-18.

## F-05 (LOW) — z-region tampering is undetectable on valid ciphertexts
`malformed_dk_z: status_success=50 diverged=0` per set: flipping the
implicit-rejection seed z changes only rejection outputs, so dk
corruption there is invisible until a failure case occurs. Claim C-09.

## F-06 (LOW) — Timing medians match, but that is not a side-channel result
Run 1 median decaps: valid vs tampered 11867/11858 ns (512),
18427/18427 ns (768), 24977/24967 ns (1024); ratio 0.999–1.000,
3,000 interleaved samples each. p95/max show OS noise (max up to
781232 ns). This supports "no gross timing split on this machine" only;
constant-time behaviour remains UNTESTABLE here. Claims C-13, C-15.

## F-07 (LOW) — Bit-flipped ek sometimes rejected at encaps (modulus check)
`malformed_ek_bitflip` encaps_success was 97/99/97 per set in run 1 and
100/99/98 in run 2: most flips encapsulate and then diverge on decaps,
a few are rejected when a coefficient leaves range. The count is
inherently run-dependent and must not be treated as a fixed verdict.
Claim C-10.
