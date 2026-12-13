# Interface inventory (pinned postfiatd)

Pinned commit: `0085a1ff885d6a446369cf73a4430f75af22be55`
(https://github.com/postfiatorg/postfiatd.git). All citations verified
with grep/sed on a local checkout of that commit; machine-readable form
in `outputs/inventory.log` (`scripts/inventory.py`, byte-reproducible
in CI from a fresh fetch).

## ML-KEM implementations, dependencies, call paths

| Item | Result | Evidence |
|---|---|---|
| ML-KEM / Kyber code | absent (`mlkem_term_hits: 0`) | `outputs/inventory.log` |
| liboqs dependency | absent (`liboqs_term_hits: 0`) | `outputs/inventory.log` |
| Lattice code in project sources | absent; 2 hits are inside vendored secp256k1 (`external/secp256k1/src/scalar_impl.h:102`, a scalar-lattice comment; `external/secp256k1/tools/tests_wycheproof_generate.py:2`, an author name) | `outputs/inventory.log` |
| "encapsulat*" hits | 9, all English prose (encapsulates/encapsulation), no KEM call path | `outputs/inventory.log` |
| KEM call paths (keypair/encaps/decaps) | none exist to cite | inventory patterns above |

## Existing key infrastructure an integration must extend

| Item | Citation |
|---|---|
| `enum class KeyType { secp256k1 = 0, ed25519 = 1 };` — no KEM key type | `include/xrpl/protocol/KeyType.h:28-31` |
| `PublicKey` fixed size: `static constexpr std::size_t size_ = 33;` | `include/xrpl/protocol/PublicKey.h:65` (comment at :63-64) |
| Crypto subdirectories are only secp256k1 and ed25519-donna | `CMakeLists.txt:98-100` |

Size contrast (measured, `outputs/harness.log`): ML-KEM encapsulation
keys are 800 (512) / 1184 (768) / 1568 (1024) bytes and decapsulation
keys 1632 / 2400 / 3168 bytes — none fits the 33-byte `PublicKey`
representation, so integration needs a new key type and storage format,
not a parameter change.

## Candidate library measured

liboqs 0.16.0 (tag commit `5a1a854b0dc9f2141bdc771c555ee60c37950183`,
asserted in CI before building). API used by `scripts/mlkem_harness.c`:
`OQS_KEM_new`, `OQS_KEM_keypair`, `OQS_KEM_encaps`, `OQS_KEM_decaps`,
`OQS_KEM_keypair_derand`, `OQS_KEM_encaps_derand`, and the
`length_public_key/secret_key/ciphertext/shared_secret` fields.
