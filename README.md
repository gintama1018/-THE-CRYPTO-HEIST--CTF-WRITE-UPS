# ThunderCipher CTF — Crypto Writeups

Writeups for the crypto category challenges I solved in ThunderCipher CTF. Each one covers the vulnerability, how I found it, and how I got to the flag.

| # | Challenge | Points | Writeup |
|---|-----------|--------|---------|
| 1 | Heartbleed | 150 | [01-heartbleed.md](01-heartbleed.md) |
| 2 | ROCA | 150 | [02-roca.md](02-roca.md) |
| 3 | Predictable Random Numbers | 250 | [03-predictable-random-numbers.md](03-predictable-random-numbers.md) |
| 4 | Sony PS3 ECDSA Failure | 250 | [04-sony-ps3-ecdsa-failure.md](04-sony-ps3-ecdsa-failure.md) |
| 5 | Padding Oracle | 250 | [05-padding-oracle.md](05-padding-oracle.md) |
| 6 | Ransomware Crypto Failure | 250 | [06-ransomware-crypto-failure.md](06-ransomware-crypto-failure.md) |

**Total: 1300 points, all 6/6 solved.**

## What's covered

- **Heartbleed** — recovering a leaked RSA private key from raw memory captures after a TLS heartbeat over-read.
- **ROCA** — factoring a deliberately weak, Infineon-style RSA modulus to rebuild the private key.
- **Predictable Random Numbers** — exploiting the 2008 Debian OpenSSL entropy bug to pull a known-weak key from a factor database.
- **Sony PS3 ECDSA Failure** — recovering an ECDSA private key from nonce reuse across two signatures (the classic fail0verflow bug).
- **Padding Oracle** — pulling a hardcoded AES key straight out of compiled bytecode instead of running a full oracle attack.
- **Ransomware Crypto Failure** — brute-forcing a ransomware's encryption key by recovering the predictable PRNG seed it was generated from.

## Tools used

Python, `pycryptodome`, `sympy`, `cryptography`, `marshal` (for bytecode inspection), plus some manual RSA/ECDSA math for the key-recovery steps.
