# Claim-evidence index

Labels: SOURCE = pinned-tree citation; HARNESS = measured in
`outputs/harness.log` (run 2: `outputs/harness-run2.log`);
UNSUPPORTED = explicitly not claimed; UNTESTABLE = cannot be exercised
safely/here. Pinned commit `0085a1ff885d6a446369cf73a4430f75af22be55`.

| ID | Claim | Label | Evidence |
|---|---|---|---|
| C-01 | No ML-KEM/Kyber code in pinned tree | SOURCE | `mlkem_term_hits: 0` inventory.log |
| C-02 | No liboqs dependency; crypto = secp256k1 + ed25519-donna | SOURCE | `liboqs_term_hits: 0`; CMakeLists.txt:98-100 |
| C-03 | KeyType only secp256k1/ed25519; PublicKey fixed 33 B | SOURCE | KeyType.h:28-31; PublicKey.h:65 |
| C-04 | ek/dk/ct/ss sizes match FIPS 203, all 3 sets | HARNESS | `sizes_match_fips203: YES` ×3 |
| C-05 | Valid roundtrip agrees 200/200 per set | HARNESS | `valid_baseline` lines |
| C-06 | Tampered ct: implicit rejection 1200/1200, deterministic repeat | HARNESS | `tampered_ciphertext` lines |
| C-07 | Constant ct (zero/0xFF): rejection 50/50 each per set | HARNESS | `constant_ciphertext_*` lines |
| C-08 | Wrong dk diverges 100/100 per set, deterministic | HARNESS | `wrong_key` lines |
| C-09 | Malformed dk: dk_pke implicit; ek/H(ek)/all-zero explicit error; z invisible on valid ct | HARNESS | `malformed_dk_*` lines |
| C-10 | Malformed ek: bitflip mostly encapsulates+diverges (97–100/100); all-zero ek 50/50 encapsulates+diverges | HARNESS | `malformed_ek_*` lines, both runs |
| C-11 | Caller length gate rejects truncated/oversized/zero/cross-set 15/15 per set | HARNESS | `length_gate` lines |
| C-12 | Derandomized keypair/encaps repeatable, decaps agrees | HARNESS | `derand_identical: pk=YES ct=YES ss=YES decaps_agrees=YES` |
| C-13 | Decaps timing median ratio tampered/valid 0.999–1.000 (run 1), 3000 samples/set | HARNESS | `TIMING` lines |
| C-14 | Live-node ML-KEM behaviour | UNSUPPORTED | no code, no node run |
| C-15 | Constant-time / side-channel resistance | UNTESTABLE | timing measurement only |
| C-16 | Behaviour at other commits/branches | UNSUPPORTED | single-commit pin |
| C-17 | Full FIPS 203 ACVP/KAT conformance | UNTESTABLE | sizes + behaviour only |
| C-18 | Wrong-length buffers inside liboqs | UNTESTABLE | exact-length API; short buffers are UB, gated caller-side |
