# Predictable Random Numbers (250 pts)

**Files:** `public.pem`, `flag.enc` (packaged in `Chall.zip`)

## The Bug

This one's based on the real 2008 Debian OpenSSL bug (CVE-2008-0166), where a patch accidentally stripped almost all the entropy out of the random number generator used for key generation, leaving only the process ID as effective randomness. That means every key ever generated on an affected system comes from a tiny, known set of possible keys.

## Finding the Factors

The public key here was a normal-looking 2048-bit RSA key with `e = 35`. Since the notes flagged it as generated on a vulnerable Debian build, I didn't need to factor it myself from scratch — keys from this bug are already catalogued. I looked the modulus up against a database of known weak Debian-generated keys and got the matching `p` and `q` back directly.

## Rebuilding the Private Key

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.backends import default_backend

phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)

public_numbers = rsa.RSAPublicNumbers(e, n)
private_numbers = rsa.RSAPrivateNumbers(
    p, q, d,
    d % (p - 1),
    d % (q - 1),
    pow(q, -1, p),
    public_numbers,
)
priv_key = private_numbers.private_key(default_backend())

plaintext = priv_key.decrypt(ciphertext, padding.PKCS1v15())
```

## Flag

```
ThunderCipher{En7R0qy_l5_53)nrl7y}
```
