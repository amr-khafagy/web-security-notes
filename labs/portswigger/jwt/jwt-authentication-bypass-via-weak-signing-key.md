# JWT authentication bypass via weak signing key

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Practitioner
**Category:** JWT

## Lab Overview

The application keeps the logged-in user in a `session` cookie that holds a JWT. The token is signed with HS256, which is HMAC-SHA256 keyed with a shared secret. The secret is a short dictionary word, so one captured token is enough to recover it offline and then sign any token I want.

## Lab Goal

Access the admin panel at `/admin` and delete the user `carlos`.

## Lab Information

Credentials provided: `wiener:peter`.

## Discovery

I logged in as `wiener` and captured the post-login `GET /my-account` request in Burp, then sent it to Repeater:

```
GET /my-account?id=wiener HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=eyJraWQiOiJ...<snip>...<snip>
```

Decoding the cookie showed a normal three-part JWT:

```json
{
  "alg": "HS256",
  "kid": "<key-id>"
}
```

```json
{
  "iss": "portswigger",
  "exp": 1797215412,
  "sub": "wiener"
}
```

The `alg` value is the important part. With RS256 the server signs with a private key and I could only ever verify. With HS256 the same secret both signs and verifies, so if the secret is weak and I can recover it, I become the signer.

## Exploitation

### Cracking the signing key

The signature is an HMAC over `header.payload`, and the secret is the only unknown in it. That makes it an offline dictionary attack: no request reaches the server, so no lockout and no rate limit slows it down.

I ran hashcat in JWT mode against a wordlist of common secrets:

```
hashcat -a 0 -m 16500 eyJraWQiOiJ...<snip>... jwt-wordlists
```

`-m 16500` is hashcat's JWT mode and `-a 0` is a straight dictionary attack. The hash cracked in under a second at about 1.1 MH/s on the CPU:

```
eyJraWQiOiJ...<snip>...YFcfUo6N4uzECgU3kkUo1AOtXamzMnaqxv3gHsdA4oA:secret1
```

![hashcat cracking the HS256 signing secret, recovered value secret1](images/07-hashcat-cracked.jpg)

### Loading the secret into JWT Editor

The JWT Editor key stores the secret as base64, not as raw text. I checked the encoding in Burp Decoder first, base64-decoding `c2VjcmV0MQ==` back to `secret1`:

![Burp Decoder showing c2VjcmV0MQ== decoding to secret1](images/09-decoder-base64.jpg)

Then in the `JWT Editor Keys` tab: `New Symmetric Key` → `Generate` → replace the `k` value with `c2VjcmV0MQ==` → `OK`. The key JSON now holds `"kty": "oct"` with that `k` value, which is the HMAC secret in base64.

![JWT Editor symmetric key with k set to c2VjcmV0MQ==](images/08-symmetric-key.jpg)

### Forging an admin token

In Repeater's `JSON Web Token` tab I changed the payload claim `sub` from `wiener` to `administrator`, pressed `Sign`, picked the symmetric key I had just created, left `Don't modify header` selected, and confirmed.

Sending that token to `/admin` returned `200` with the admin panel, listing the users with a `/admin/delete?username=carlos` link:

![Repeater with the re-signed token and the admin panel in the response](images/10-admin-panel.jpg)

Requesting that delete link removed `carlos` and the lab was marked solved.

![The lab solved banner](images/11-lab-solved.jpg)

My first cracking run found nothing and hashcat reported the keyspace exhausted. I had run it against a token whose `sub` I had already changed to `administrator`. That can never match: the signature is computed over the exact header and payload bytes, so editing a claim invalidates the signature before the attack starts. The token has to be cracked as the server issued it, then edited and re-signed.

## Why It Works

HS256 turns the signing key into a password. Anyone holding a token holds a check for that password, and the check is a local computation, so guessing is limited only by hardware. A secret that appears in a wordlist falls in seconds.

Once the secret is known the rest is mechanical. The server cannot tell a token I signed from one it signed, because verification runs the same HMAC either way. The `sub` claim decides identity, so a valid signature over `sub: administrator` is an administrator session.

## Impact

Full authentication bypass. Anyone who captures a single token, their own included, can mint a token for any user, including administrators, and keep using it until the secret is rotated. Every account the application serves is reachable.

## Remediation

- Generate the HS256 secret with a cryptographically secure random generator, at least 32 random bytes. A secret that appears in a wordlist is not a secret.
- Prefer asymmetric signing (RS256 or ES256) for session tokens, so the server can verify with a public key and a leaked verifier is not a signing key.
- Treat a weak or default secret as already leaked and rotate it, which invalidates every token issued under it.
- Pin the accepted algorithm on the server instead of trusting the `alg` value in the token header.
- Add a startup check or test that rejects a configured secret which is a known default or a dictionary word.

## Key Takeaways

- HS256 makes the signing secret a password that every issued token carries a check for. The strength of that secret is the entire security margin.
- Offline cracking leaves no trace in the application's logs. It cannot be detected, only prevented, by using a strong random secret.
- Crack first, edit second. The signature binds the exact bytes, so an edited token tells you nothing about the key.
- hashcat mode 16500 takes a JWT and a wordlist, and one captured token is all the input it needs.
