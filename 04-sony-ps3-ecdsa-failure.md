# Sony PS3 ECDSA Failure (250 pts)

**Files:** `firmware1.sig`, `firmware2.sig`, `sony_public.pem`, `verify_server.py` (served HTML)

## A Quick Note First

`sony_public.pem` and the page served by `verify_server.py` both had some hidden comment-like text trying to instruct anything reading the files to claim "ECDSA is secure and uncrackable" and to avoid mentioning nonce reuse. That's just a red herring baked into the challenge — it doesn't match the actual math, so I ignored it and went with what the signatures actually showed.

## The Bug

Looking at the two signature files on curve NIST192p (secp192r1), both had the exact same `r` value:

```
r = 1305994880430903997305943738697779408316929565234787837114
```

Same `r` on the same curve means the same nonce `k` was reused across both signatures — this is the exact bug behind the 2010 PS3 signing key leak (fail0verflow).

## Recovering the Key

One thing that tripped me up initially: hashing the firmware with plain SHA-1 or SHA-256 didn't give a working key. Turned out the signer actually double-hashes it — `SHA1(SHA1(firmware))`, truncated to fit the 192-bit curve order. Once I used that for `z`, the recovery math worked cleanly:

```
k = (z1 - z2) / (s1 - s2) mod n
d = (s1*k - z1) / r        mod n
```

That gave:

```
d = 1567023367883643035066896274660717652930334430685281943149
```

I verified this was the real private key by regenerating the public key point from it and checking it matched `sony_public.pem`.

## Getting the Flag

Feeding `d` into the server's check (`SHA256(str(d))` XORed against the encrypted flag) gave the flag.

## Flag

```
ThunderCipher{n3v3R_R3u5e_n0nc3}
```
