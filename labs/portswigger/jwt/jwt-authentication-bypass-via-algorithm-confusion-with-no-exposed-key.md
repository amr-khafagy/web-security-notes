# JWT authentication bypass via algorithm confusion with no exposed key

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Expert
**Category:** JWT

## Lab Overview

The application keeps the logged-in user in a `session` cookie that holds a JWT signed with RS256, so verification runs against an RSA public key that only the server holds. The bug is the same one as in the plain algorithm confusion lab: the verification function reads `alg` from the token header and decides from it how to treat the key. RS256 means "this is an RSA public key"; HS256 means "this is an HMAC secret". The server passes its public key in either way, so a token that says `alg: HS256` makes it HMAC with the public key.

The difference is the key. In the earlier lab the public key was published at `/jwks.json` and the work was a conversion. Here the key is not exposed anywhere: no key set endpoint, no `jwk` header accepted, no PEM to download. So the public key has to come out of the signatures themselves.

That sounds like breaking RSA, and it is not. An RSA signature is `s = m^d mod n`. Raise it to the public exponent and the padded message comes back: `s^e ≡ m (mod n)`. Rearranged, `s^e - m` is an exact multiple of `n`. The message `m` is not secret, because it is the PKCS#1 v1.5 encoding of a hash of the token, and the token is right there. Two signatures, two multiples of `n`, and a greatest common divisor gives `n`.

## Lab Goal

Access the admin panel at `/admin` and delete the user `carlos`.

## Lab Information

Credentials provided: `wiener:peter`.

## Discovery

I logged in as `wiener`, captured the post-login `GET /my-account` request in Burp, and sent it to Repeater:

```
GET /my-account?id=wiener HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=eyJraWQiOiJ...<snip>...<snip>
```

Decoding the cookie showed a normal three-part JWT:

```json
{
  "kid": "<key-id>",
  "alg": "RS256"
}
```

```json
{
  "iss": "portswigger",
  "exp": 1797960489,
  "sub": "wiener"
}
```

The header tells me what the attack needs. `alg` is RS256, so the server signs with a private key and verifies with the public half. `kid` names a specific key entry, so the same key verifies every token and the forged token has to keep that `kid` for the server to resolve the same entry.

What the header does not give me is the public key. There is no key set to fetch here, and the lab says as much. The public half of an RSA key is the pair `(n, e)`. `e` is 65537 in every JWT library default and is the only realistic value; `n` is the modulus, 2048 bits, and it is the unknown.

## Exploitation

### Recovering n from two signatures

For any signature `s` over a message `m` under modulus `n` and exponent `e`:

```
s^e ≡ m (mod n)
```

so

```
s^e - m = k·n        for some integer k
```

`m` is the padded, hashed message: `0x00 0x01 0xFF...FF 0x00 || DigestInfo(SHA-256) || SHA-256(header.payload)`. Everything in that is attacker-visible. The header and payload are the token's own first two segments, the hash algorithm is a JWT library default, and the padding is fixed by the PKCS#1 v1.5 spec. So `m` can be computed for any token I hold.

Two tokens signed by the same key give two equations with the same `n`:

```
s1^e - m1 = k1·n
s2^e - m2 = k2·n
```

`n` divides both numbers, so `gcd(s1^e - m1, s2^e - m2)` is a multiple of `n`. When `k1` and `k2` share no factor the GCD is `n` exactly; when they do, it is `n` times that common factor, which is why the tool reports the multiplier it had to strip out. The numbers are 65537th powers, so they are enormous, but a GCD over two 130000-bit integers is nothing for a laptop.

I used silentmatt's `rsa_sign2n` (`jwt_forgery.py`) in Kali, from the `standalone` directory, after installing its one dependency:

```
pip3 install pycryptodome --break-system-packages
python3 jwt_forgery.py <jwt-1> <jwt-2>
```

The tool takes two tokens signed by the same key, which a fresh login or a second session supplies. The output:

```
[*] GCD: 0xcdc3d084b...
Found n with multiplier 1:
0xcdc3d084b...
[*] Written to c38b1084b8215d5_6537_x509.pem
[*] Tamped: JWT: b'eyJraWQiOiJ...<snip>...'
[*] Written to c38b1084b8215d5_6537_pkcs1.pem
[*] Tamped: JWT: b'eyJraWQiOiJ...<snip>...'
```

![rsa_sign2n recovering n from two signatures in Kali and writing the two candidate PEM files](images/24-rsa-sign2n.jpg)

Two things in that output matter more than the modulus itself.

"Multiplier 1" means the GCD was already `n`, so nothing had to be divided out. A higher multiplier would mean the tool found the candidate by stripping a common factor first, and that the GCD on its own was not the modulus.

Then it wrote **two** candidate keys and one tamped token per candidate. The recovery gives me `n` and `e`, which is the key in the abstract, but not the file format the server hashes when it uses that key as an HMAC secret. An X.509 SubjectPublicKeyInfo PEM (`BEGIN PUBLIC KEY`) and a PKCS#1 PEM (`BEGIN RSA PUBLIC KEY`) are the same key written two different ways, and the bytes differ, so the HMAC secret differs. The tool cannot know which one the server holds, so it emits both and leaves the choice to me. Any extra candidate from the multiplier lands in that list too.

### Building the HMAC key from a candidate

The server reads its PEM file and hashes those exact bytes as the HMAC key, so the key I register in JWT Editor has to be that same byte string, base64-encoded. I opened one of the candidate files, sent its whole text through `Decoder` → base64-encode, header and footer lines included.

Back in `JWT Editor Keys`: `New Symmetric Key` → `Specify secret` (not `Generate`) → replace the `k` value with the base64 string → `OK`. The entry that appears is an OCT key of a few hundred bytes, carrying nothing but the encoded PEM:

```json
{
  "kty": "oct",
  "kid": "<generated-id>",
  "k": "LS0tLS1CRUdJTiBQVUJMSUMgS0VZLS0tLS0KTUlJQklqQU5CZ2txaGtpRzl3MEJBUUVGQlFBRGdnRVBBRENDQVFvQ2dZRUExVzVzMG0xTG..."
}
```

![The JWT Editor symmetric key carrying the base64-encoded candidate public key](images/25-symmetric-key.jpg)

`Specify secret` matters. `Generate` fills `k` with a random secret, and a random secret produces a valid HMAC that the server will not agree with.

### Signing a token as administrator

In Repeater's `JSON Web Token` tab:

```json
{
  "kid": "<key-id>",
  "alg": "HS256"
}
```

```json
{
  "iss": "portswigger",
  "exp": 1797960489,
  "sub": "administrator"
}
```

`alg` becomes `HS256`, `sub` becomes `administrator`, and `kid` stays exactly as it was, because the server uses it to pick the entry it verifies with. Then `Sign`, choosing the symmetric key, with `Don't modify header` checked, so the `alg: HS256` I set survives into the token instead of being rebuilt from the key.

One detail costs more time than the whole recovery: `exp`. The token has to be unexpired when it reaches the server. The tamped tokens the tool prints carry the payload of the tokens I fed it, `exp` included, and session tokens are short-lived. A token whose `exp` has passed is rejected before the signature is ever checked, and the rejection is the same `Invalid JWT` you get from a wrong key, so it reads like the recovered key is wrong when the key is fine. I set `exp` to a future timestamp before signing.

### Reaching the admin panel

Sending the request to `/admin` with the forged token returned `200` and the admin panel page, not the `401` the server gives for a token it cannot verify:

![Repeater with the HS256 token signed with the recovered key and the admin panel in the response](images/26-admin-delete-carlos.jpg)

Requesting the delete link for `carlos` removed the user and the lab was marked solved.

![The lab solved banner](images/27-lab-solved.jpg)

If the first candidate had come back `401`, the next one in the list was the other encoding, and the multiplier output would have added more. Nothing about a failed attempt means the recovery was wrong; it means the byte string the server hashes is not the one I built the key from.

## Why It Works

Every signature in the final request is valid, and nothing was cracked. I never factored `n` and I never had the private key. I recovered the public key, which is public by definition, and then the application's own verification code used it as an HMAC secret because the token asked for HS256.

The RSA step is worth being precise about, because "recovering the key from signatures" sounds like a break. It is arithmetic that only works because RSA signatures are deterministic and the padding is public: `s^e - m` is a multiple of `n` for every signature, and two multiples are enough to take a GCD. RSA is not weakened. What is weakened is any design that treats the public key as a secret, because there is no such thing. A public key that is not published is still recoverable from two signatures, so "the key is not exposed" is not a mitigation for algorithm confusion.

## Impact

Full authentication bypass and privilege escalation. Anyone who can register an ordinary account, or who holds two tokens from the application, can recover the public key offline and mint a token for `administrator`. In this lab that means deleting users; in a real application it means whatever the admin role can do.

The server sees nothing unusual. Every signature it checks is valid, so there is no failed verification to alert on, and the forged token is structurally identical to a legitimate one apart from the `alg` value.

## Remediation

- Pin the accepted algorithm when verifying, in code rather than from the token: `jwt.verify(token, key, { algorithms: ["RS256"] })`. The `alg` header is attacker-controlled input like any other.
- Never pass one key object to a verifier that can use it as either a public key or an HMAC secret. Keep symmetric and asymmetric verification on separate code paths with separate keys.
- Reject `HS256` outright when the application only issues asymmetric tokens.
- Do not treat an unpublished public key as a secret. It is recoverable from two signatures by anyone who can log in, so the algorithm pinning has to be real, not a matter of hiding the key.
- Add a test that recovers `n` from two of the application's own tokens, signs an HS256 token with the result, and asserts that verification fails.

## Key Takeaways

- `s^e - m` is a multiple of `n`. Two signatures plus a GCD give the modulus, and the padded message is public data the attacker can compute.
- A GCD that is not `n` is still a multiple of `n`; stripping the small common factor is what the "multiplier" line reports.
- One recovered modulus does not mean one candidate key. The PEM encoding is a guess, so the tool emits X.509 and PKCS#1 variants and you try them until the server agrees.
- `exp` is checked before the signature. An expired token fails in a way that looks exactly like a wrong key.
- "The public key is not exposed" is not a defence against algorithm confusion. A public key is public, whether or not the application publishes it.
