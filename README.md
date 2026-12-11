# NIST P-256 (secp256r1) Scalar Inversion (`n - 2`) — 281-Op Addition Chain (`253 S + 28 M`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25049167.svg)](https://doi.org/10.5281/zenodo.25049167)

Author: **VerifyHash** (<https://verifyhash.com>)  
Date: 2026

A verified, constant-time Fermat addition chain for **NIST P-256 / secp256r1 (TLS/HTTPS, WebAuthn/passkeys, FIPS 186-4, OpenSSL, BoringSSL, Go `crypto/ecdsa`, `ring`)** scalar inversion ($x^{-1} \equiv x^{n-2} \pmod n$):

```text
n     = 0xFFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC632551
n - 2 = 0xFFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC63254F
```

## Summary

- **Total operations:** **`281`** (`253` squarings + `28` multiplications)
- **Same length as the previous best listed chain, lower weighted cost:** ties the 281-op chain previously listed on [`additionchains.com`](https://additionchains.com/LargeChains.html) (Brian Smith, Nov 2026, `252S + 29M`) and trades **1 multiplication for 1 squaring** (`253S + 28M`), so the weighted cost is strictly lower for **every `S/M < 1.00`** (equal at `S/M = 1.00`).
- **Listed:** since 10 December 2026 this chain is the one listed for NIST P-256 scalar inversion at [`additionchains.com`](https://additionchains.com/LargeChains.html).
- **Against `mmcloughlin/addchain` v0.4.0:** **`-13` ops shorter** (`281` vs `294 = 251S + 43M`), and `-11` ops shorter than Brian Smith's 2017 chain (`292`).
- **Peak live registers:** **`13`** 256-bit registers in-place (`416 bytes` stack; `14` in pure SSA = `448 bytes`).
- Neither chain is proved globally optimal.

OpenSSL (`ecp_nistz256_inv_mod_ord`), BoringSSL (`p256-nistz`) and Go (`crypto/internal/fips140/nistec`, `P256OrdInverse`) compute P-256 scalar inversion with a fixed addition chain and cite Brian Smith's 2017 chain page (`292` ops). RustCrypto `p256` uses `invert_odd_mod` (safegcd-style) instead.

## Cost Comparison Across `S/M` Ratios

| S/M Ratio | Profile | Binary (`255S+168M`) | `addchain` (`251S+43M`) | Previous Best (`252S+29M`, Brian Smith 2026) | **This Chain (`253S+28M`)** | Margin vs Previous Best |
|---:|---|---:|---:|---:|---:|---:|
| **0.70** | Fast squaring | 346.50 | 218.70 | 205.40 | **205.10** | **-0.30 M** |
| **0.75** | Lower bound | 359.25 | 231.25 | 218.00 | **217.75** | **-0.25 M** |
| **0.80** | Standard (`0.8S + M`) | 372.00 | 243.80 | 230.60 | **230.40** | **-0.20 M** |
| **0.85** | Modern x86 | 384.75 | 256.35 | 243.20 | **243.05** | **-0.15 M** |
| **0.92** | Heavy Montgomery | 402.60 | 273.92 | 260.84 | **260.76** | **-0.08 M** |
| **1.00** | Unweighted length (`S + M`) | 423 | 294 | 281 | **281** | **Tie (-1 M)** |

## Files

- `p256_scalar_inv_253s_28m.acc` — Human-readable `addchain`-style schedule (`double`, `shift`, `add`).
- `chain_steps.txt` — Explicit 281-step strictly increasing index representation (`a[k] = a[i] + a[j]`, `a[0] = 1`).
- `p256-scalar-inverse-281.txt` — Strictly increasing one-integer-per-line format (`282` lines, `additionchains.com` format).
- `compare.py` — Side-by-side check against Brian Smith's chain, previously listed on `additionchains.com` (see below).
- `verify.py` — Zero-dependency Python verifier checking all three files from `{1}`, exact `(S, M)` counts, peak live registers, and 100 random 256-bit modular inverses (`inv(x) * x == 1 mod n`).

## Quick Verification

```bash
python3 verify.py
```

## Compare with Brian Smith's chain

```bash
python3 compare.py
```

Downloads Brian Smith's chain (2026), which was listed on [`additionchains.com`](https://additionchains.com/LargeChains.html) before this one and is still served there, and checks it and this repository's chain with the same rules: valid chain from 1, ends at `n - 2`, the same S/M counting, and 200 modular inverses each. It prints both lengths and costs side by side. To use a copy you downloaded yourself: `python3 compare.py <file>`. Zero dependencies.

## Cite

VerifyHash (2026). *NIST P-256 (secp256r1) scalar inversion (n - 2): a 281-operation addition chain (253 S + 28 M).* Zenodo. <https://doi.org/10.5281/zenodo.25049167>

## License

MIT License — free for use in cryptographic libraries with attribution.
