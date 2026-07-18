# Padding Oracle (250 pts)

**Files:** `case_notes.txt`, `oracle.pyc`, `admin_cookie.bin`

## The Setup

The notes described an endpoint that returned two different error messages depending on whether a cookie failed padding validation or MAC validation — the classic setup for a padding oracle attack.

## Looking Inside the Validator First

Before going down the padding-oracle road, I wanted to actually look at what the validator was doing. `oracle.pyc` was compiled for Python 3.12 and I was on 3.13, so instead of risking a header patch that could mess up opcode parsing, I just loaded the marshaled code object directly:

```python
import marshal
code_obj = marshal.loads(pyc_bytes)
```

Looking through `code_obj.co_consts` turned up a hardcoded AES key sitting right there as a plain string:

```
dde5b7d786a23e85e35fe9cc2677a5e1
```

## Decrypting Directly

That basically made the whole padding-oracle angle unnecessary — if the key is hardcoded in the validator, I can just decrypt the cookie directly instead of doing a byte-by-byte oracle attack. `admin_cookie.bin` had the IV as its first 16 bytes and the ciphertext after that:

```python
from Crypto.Cipher import AES

key = bytes.fromhex("dde5b7d786a23e85e35fe9cc2677a5e1")
iv, ct = data[:16], data[16:]
plaintext = AES.new(key, AES.MODE_CBC, iv).decrypt(ct)
```

That decrypted straight to:

```
role=admin;access=granted;flag=ThunderCipher{p4dd1ng_0r4cl3s_l34k_pl41nt3xt}
```

## Flag

```
ThunderCipher{p4dd1ng_0r4cl3s_l34k_pl41nt3xt}
```
