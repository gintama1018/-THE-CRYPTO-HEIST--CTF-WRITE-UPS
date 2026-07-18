# Ransomware Crypto Failure (250 pts)

**Files:** `flag.txt.enc`, `backup_notes.txt.enc`, `photo_notes.txt.enc`, `report.txt.enc`

## The Bug

This one simulated a piece of ransomware ("cipherlock") that encrypted a handful of files with AES-CBC. The bug was in how it generated the key and IV — it seeded Python's built-in `random` module with `int(time.time())`, then pulled 16 bytes for the key and 16 for the IV using `random.getrandbits(8)` in a loop.

The problem is that `random` is a Mersenne Twister, not a cryptographic RNG. If you know (or can narrow down) the seed, you can regenerate the exact same key and IV it produced.

## Brute-Forcing the Seed

I had a rough window for when the "infection" happened, which narrowed the timestamp down to about 500 possible values. So I just brute-forced it:

1. For each candidate timestamp, seed `random` with it.
2. Pull the same sequence of `getrandbits(8)` calls to rebuild the 16-byte key and 16-byte IV.
3. Try AES-CBC decrypting `flag.txt.enc` and check for valid PKCS7 padding + readable text.

```python
import random
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

for ts in range(1784102455, 1784102979):
    random.seed(ts)
    key = bytes(random.getrandbits(8) for _ in range(16))
    iv  = bytes(random.getrandbits(8) for _ in range(16))
    try:
        pt = unpad(AES.new(key, AES.MODE_CBC, iv).decrypt(ciphertext), 16)
        print(ts, pt)
        break
    except ValueError:
        continue
```

Exactly one timestamp worked: `1784102848` (2026-07-15 08:07:28 UTC), giving:

```
Key: 90beef057234b074cee246d3cfa0ac82
IV:  8425099e2a2fff691df6336fc6922a4f
```

I ran the same key/IV against the other three encrypted files as a sanity check, and all three decrypted cleanly too — confirming it wasn't a fluke.

## Flag

```
ThunderCipher{n3v3r_r0ll_y0ur_0wn_crypt0}
```

*Side note: this is basically why some real ransomware families have had free decryptors released — if the "encryption" is really just a non-cryptographic PRNG dressed up as security, the keyspace collapses to something brute-forceable.*
