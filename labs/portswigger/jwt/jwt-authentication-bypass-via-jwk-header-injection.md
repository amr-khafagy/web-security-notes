# JWT authentication bypass via jwk header injection

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Practitioner
**Category:** JWT

## Lab Overview

The application keeps the logged-in user in a `session` cookie that holds a JWT signed with RS256. RS256 is asymmetric: the server signs with a private key and verifies with the matching public key. The weakness is not the algorithm but where the verification key comes from. The server accepts a `jwk` (JSON Web Key) claim in the token's own header and verifies the signature with the key it finds there, so the attacker supplies the key and signs with the matching private half.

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
  "exp": 1797201254,
  "sub": "wiener"
}
```

Two things stand out. `alg` is RS256, so the server holds a private key and the public half is not enough to sign anything. And `kid` names a specific key, which means the server already keeps its own key store.

That second point is the question worth testing. A server that resolves the key from its own store, and only from there, is fine. A server that also trusts a key the token brings along in a `jwk` header parameter is not, because then the token supplies both the claim and the proof of the claim.

## Exploitation

### Creating my own key pair

In the `JWT Editor Keys` tab: `New RSA Key` → `Generate` → `OK`. I left the size at 2048 bits, the extension's default and a size servers accept without complaint. Both halves are generated locally: the public key is what gets embedded in the token, the private key is what signs it.

![The JWT Editor keys list with the generated RSA 2048 key](images/12-rsa-key.jpg)

### Changing the claim before signing

In Repeater's `JSON Web Token` tab I changed the payload claim `sub` from `wiener` to `administrator`, before touching the header.

The order matters, and this is the step that goes wrong most often. `Embedded JWK` signs whatever payload is in front of it at the moment it runs. A claim edited afterwards leaves a signature over the old bytes, the server rejects the token, and the failure looks like the attack not working when really it is the sequence. Edit the claims first, then run the attack.

### Embedding the key and re-signing

With the payload already edited, `Attack` → `Embedded JWK`, selecting the RSA key I had just generated, then `OK`.

The extension rebuilt the header to carry the public key and re-signed the token with the matching private key. The header now holds a `jwk` object:

```json
{
  "kid": "<key-id>",
  "typ": "JWT",
  "alg": "RS256",
  "jwk": {
    "kty": "RSA",
    "e": "AQAB",
    "n": "<modulus>"
  }
}
```

and the payload still carries `"sub": "administrator"`.

![Repeater with the Embedded JWK attack dialog open, the header carrying jwk and sub set to administrator](images/13-embedded-jwk.jpg)

If `jwk` does not appear in the header afterwards, the attack did not run: the token is still signed with the original key and the server will reject it.

### Reaching the admin panel

Sending that request to `/admin` returned `200` with the admin panel, listing the users with a `/admin/delete?username=carlos` link:

![The admin panel in Repeater showing the delete link for carlos](images/14-admin-panel.jpg)

Requesting that delete link removed `carlos` and the lab was marked solved.

![The lab solved banner](images/15-lab-solved.jpg)

## Why It Works

The signature is genuine. The server verifies it with the key in the token header, the key is mine, the private half is mine, and the maths checks out. Nothing in RS256 is broken.

What is broken is the trust decision. A verification key has to come from a source the verifier controls. Here the token supplies both the identity claim and the key that vouches for it, so the attacker is the signer and also the authority on who signed. Every token I can sign is a valid token, and `sub` decides which user that token is.

## Impact

Full authentication bypass and privilege escalation. Anyone who can register an ordinary account, or who captures any token, can mint a token for `administrator` and reach every administrative function: in this lab, deleting users; in a real application, whatever the admin role can do.

Nothing needs to be cracked and nothing looks unusual in the logs, because every signature the server receives is valid. There is no failed verification to alert on.

## Remediation

- Never take the verification key from the token. Resolve the key from a trusted local store, using `kid` only as a lookup into that store, and reject any token whose `kid` is not in it.
- Reject tokens that carry `jwk`, `jku`, `x5u` or `x5c` unless the application has a specific, reviewed reason to accept them, and allowlist the source when it does.
- Pin the accepted algorithm on the server instead of reading `alg` from the header.
- Add a test that signs a token with a freshly generated key pair, embeds its public key in the header, and asserts that the server rejects it.

## Key Takeaways

- Asymmetric signing is only as strong as the verifier's discipline about which public key it uses. RS256 stops forgery; it does not stop a server that asks the token who signed it.
- `jwk` in the header is a request to trust attacker-supplied material. Any header parameter that names or carries a key is an attack surface.
- Order of operations is part of the technique: change the claims first, run `Embedded JWK` second.
- A valid signature proves possession of a private key. It proves nothing about whether that key belongs to the server.
