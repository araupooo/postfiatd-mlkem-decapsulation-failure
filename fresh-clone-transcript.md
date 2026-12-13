# Fresh-clone reproduction transcript

Method: the pack was copied to a clean directory (`/tmp/fresh-pack`,
no `.git`, no caches) and the commands below were run there with
Python 3.12 (standard library only) plus a local liboqs 0.16.0 build.
The inventory step reads a postfiatd checkout at the pinned commit
`0085a1ff885d6a446369cf73a4430f75af22be55`; CI performs the same steps
from a fresh fetch of `https://github.com/postfiatorg/postfiatd.git`
at that commit and a fresh build of pinned liboqs 0.16.0.

```sh
cp -r <pack> /tmp/fresh-pack
cd /tmp/fresh-pack
python3 scripts/inventory.py <postfiatd-at-0085a1f> > /tmp/fresh-inventory.log
# inventory_exit=0
diff outputs/inventory.log /tmp/fresh-inventory.log
# inventory_diff_exit=0  (byte-identical)
python3 scripts/run_harness.py 10 > /tmp/fresh-harness.log
# harness_exit=0
grep -E "ALL_CHECKS|tampered_ciphertext|length_gate" /tmp/fresh-harness.log
# tampered_ciphertext: trials=120 status_success=120 diverged=120 deterministic_repeat=120
# length_gate: cases=15 rejected_before_library=15 exact_length_accepted=YES
# (repeated for ML-KEM-512, ML-KEM-768, ML-KEM-1024)
# ALL_CHECKS: OK
python3 scripts/verify_digests.py
# exit=0  (all SHA256SUMS entries OK; PRIMARY_DIGEST printed in full;
# manifest_primary_digest_match: YES)
sha256sum outputs/inventory.log outputs/harness.log outputs/harness-run2.log
```

SHA-256 of the committed evidence outputs (full 64-char hex):

```
b7a343de646956bc924a088445954881b55dd3f2ce76af9a208673ef35e636e0  outputs/inventory.log
0a36d52f7a55d04699207c0c5b72974785bed8b0d35d8ba0dc220f16d13d5a59  outputs/harness.log
99dabf2fb208fd6a379dd7273899a1c7f87c66558fb0a248502dd85e4c0cbc29  outputs/harness-run2.log
```

Deterministic-verdict repeatability between the two committed full runs
(volatile lines excluded: `date_utc`, `TIMING`,
`tampered_secret_diff_bytes` mean, `malformed_ek_bitflip` count):

```sh
diff <(grep -vE '^(date_utc|TIMING|tampered_secret_diff_bytes|malformed_ek_bitflip)' outputs/harness.log) \
     <(grep -vE '^(date_utc|TIMING|tampered_secret_diff_bytes|malformed_ek_bitflip)' outputs/harness-run2.log)
# DETERMINISTIC_DIFF_OK
```

Primary digest definition: SHA-256 of the `SHA256SUMS` file itself,
recorded in `manifest.json` and printed by
`python3 scripts/verify_digests.py`. It is deliberately not embedded
in this transcript, since this file is itself covered by `SHA256SUMS`.
