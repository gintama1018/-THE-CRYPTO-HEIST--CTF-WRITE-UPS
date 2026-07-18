# ROCA (150 pts)

**Files:** `public_key.pem`, `evidence_notes.txt`, `encrypted_flag.bin`

## The Bug

The public key looked normal at first glance, but when I actually parsed it, the modulus turned out to be only 69 bits:

```
n = 394261996058655985789
e = 65537
```

A real RSA key is 2048+ bits, so seeing something this small is already a huge red flag. `evidence_notes.txt` mentioned the key came from an emulated Infineon smartcard library, which is exactly the setup behind the real-world ROCA vulnerability (CVE-2017-15361) — Infineon's RSALib generated primes in a special structured form that made them far more guessable than their bit length suggested.

## Factoring It

In this challenge the modulus is small enough that I didn't even need the ROCA-specific math — plain factorization does the job in a fraction of a second:

```python
import sympy
sympy.factorint(394261996058655985789)
# {22071131611: 1, 17863243399: 1}
```

So:
```
p = 22071131611
q = 17863243399
```

I checked p × q against n to confirm the factorization was right, then rebuilt the private exponent the normal way:

```python
phi = (p - 1) * (q - 1)
d = pow(65537, -1, phi)   # = 258477820482176369513
```

## Decrypting the Flag

The first 16 bytes of `encrypted_flag.bin` turned out to just be the ASCII string `ThunderCipherIV0` — basically the IV sitting in plaintext at the front of the file. The remaining 64 bytes were the AES-CBC ciphertext.

After trying a few obvious key-derivation guesses, the one that actually produced valid PKCS7 padding was SHA-256 of the two primes concatenated:

```python
import hashlib
key = hashlib.sha256(f"{q}:{p}".encode()).digest()[:16]
```

Decrypting with that key and the leaked IV gave a clean result.

## Flag

```
ThunderCipher{1nf1n30n_pr1m3s_4r3_pr3d1ct4bl3_pr1m3s}
```
