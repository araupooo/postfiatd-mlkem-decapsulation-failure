# Capability matrix

Pinned postfiatd `0085a1ff885d6a446369cf73a4430f75af22be55`; candidate
library liboqs 0.16.0. SUPPORTED = measured/cited in this pack;
UNSUPPORTED = not present or not claimed; UNTESTED = not exercised here.

| # | Capability | Status | Evidence |
|---|---|---|---|
| 1 | ML-KEM in pinned postfiatd tree | UNSUPPORTED (absent) | `mlkem_term_hits: 0`, inventory.log |
| 2 | KEM key type in `KeyType` enum | UNSUPPORTED (absent) | KeyType.h:28-31 |
| 3 | 33-byte `PublicKey` holding an ML-KEM ek (800–1568 B) | UNSUPPORTED | PublicKey.h:65 vs measured sizes |
| 4 | FIPS 203 sizes ek/dk/ct/ss, all 3 sets | SUPPORTED | `sizes_match_fips203: YES` ×3 |
| 5 | Valid keypair/encaps/decaps agreement | SUPPORTED | 200/200 per set |
| 6 | Tampered-ct implicit rejection (no error, diverged ss) | SUPPORTED | 1200/1200 per set |
| 7 | Implicit-rejection determinism (repeat decaps identical) | SUPPORTED | 1200/1200 per set |
| 8 | Constant ct (all-zero / all-0xFF) rejection | SUPPORTED | 50/50 each per set |
| 9 | Wrong-dk decapsulation divergence | SUPPORTED | 100/100 per set |
| 10 | Malformed dk_pke / z bit flip stays implicit | SUPPORTED | 50/50 success+diverged (dk_pke); z undetectable on valid ct |
| 11 | Malformed dk ek/H(ek) region, all-zero dk | SUPPORTED (explicit error) | status_success=0, 50/50 per set |
| 12 | Malformed ek bit flip | SUPPORTED (mostly encapsulates, then diverges; occasional modulus-check rejection) | encaps_success 97–100/100 across runs |
| 13 | All-zero ek encapsulation | SUPPORTED (succeeds, silently diverges) | 50/50 per set |
| 14 | Truncated/oversized/zero/cross-set length rejection | SUPPORTED at caller gate only | length_gate 15/15 per set, before library |
| 15 | Length validation inside liboqs decaps/encaps | UNTESTED (exact-length buffers; short buffers are UB) | harness gate design |
| 16 | Derandomized keypair/encaps repeatability | SUPPORTED | derand_identical YES ×3 sets |
| 17 | Valid-vs-tampered decaps timing similarity | SUPPORTED as measurement | median ratio 0.999–1.000 run 1 |
| 18 | Constant-time / side-channel resistance proof | UNTESTED | timing ≠ proof; no leakage analysis |
| 19 | Full FIPS 203 ACVP/KAT conformance | UNTESTED | sizes + behaviour only |
| 20 | Live-node ML-KEM integration behaviour | UNSUPPORTED (no node run, no code) | inventory absence |
| 21 | Other commits / branches beyond the pin | UNSUPPORTED | single-commit scope |
