# Heartbleed (150 pts)

**Files:** `case_notes.txt`, `capture_01.bin` → `capture_06.bin`, `server_public.pem`, `flag.enc`

## The Bug

`case_notes.txt` described the server having a TLS heartbeat bug similar to Heartbleed, where sending a malformed heartbeat request makes the server echo back extra memory it shouldn't. The six capture files were basically snapshots of whatever the server leaked from its heap during those requests.

## Finding the Leaked Key

I ran a simple string search across all six captures for `BEGIN RSA PRIVATE KEY`, since a leaked private key sitting in memory would still keep its PEM formatting. Most of the captures only had partial/truncated fragments of the key, but `capture_02.bin` had a complete, unbroken PEM block I could pull out directly.

After reassembling the base64 body and loading it, the important check was making sure this wasn't a decoy — I compared the modulus of the recovered private key against the one in `server_public.pem`, and they matched exactly, confirming this was the real server key.

## Decrypting the Flag

From there it was a standard RSA-OAEP decrypt of `flag.enc`:

```python
plaintext = priv_key.decrypt(ciphertext, padding.OAEP(...))
```

## Flag

```
ThunderCipher{h34rtbl33d_l3aks_m3m0ry_n0t_ju5t_byt3s}
```
