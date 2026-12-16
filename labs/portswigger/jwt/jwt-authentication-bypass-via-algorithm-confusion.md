# JWT authentication bypass via algorithm confusion

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Practitioner
**Category:** JWT

## Lab Overview

The application keeps the logged-in user in a `session` cookie that holds a JWT signed with RS256, so verification runs against an RSA public key and only the server can produce a token. The weakness is in how the verification code decides which algorithm to use.

JWT libraries usually expose a single `verify(token, key)` function. It reads `alg` from the token header and picks the check to run: RS256 means "treat `key` as an RSA public key", HS256 means "treat `key` as an HMAC secret". The application always passes its public key into that function. A token that says `alg: HS256` therefore makes the library use the public key as a shared secret, and the public key is published at `/jwks.json`.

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
  "exp": <expiry>,
  "sub": "wiener"
}
```

Two values matter. `alg` is RS256, so the token was signed with a private key. `kid` names the key the server used, which means the server keeps a key store and selects an entry from it.

The lab hint says the public key is stored as an X.509 PEM file, and the standard endpoint for a key set is `/jwks.json`. Requesting it returned the whole public key:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "e": "AQAB",
      "use": "sig",
      "kid": "<key-id>",
      "alg": "RS256",
      "n": "<modulus>"
    }
  ]
}
```

![Repeater showing the jwks.json response with the server's RSA public key](images/20-jwks-response.jpg)

The `kid` in the key set is the same `kid` the session token carries, which confirms this is the key that verifies my tokens. A public key is meant to be public, so nothing here is a leak. The open question is whether the verifier treats it as "public key for RSA" or as "key bytes for whatever algorithm the token asks for".

## Exploitation

### Converting the published key into a signing key

The attack needs the key in the form the server holds it: an X.509 PEM file. The JWK in the response is the same key in a different encoding, and JWT Editor converts between the two.

In the `JWT Editor Keys` tab: `New RSA Key` → select the `JWK` option → paste the object from inside the `keys` array → `OK`. The object has to be copied without any of the surrounding array brackets, or the dialog will not parse it.

With the key in the list, `Copy Public Key as PEM` on its context menu gives:

```
-----BEGIN PUBLIC KEY-----
<base64 of the modulus and exponent>
-----END PUBLIC KEY-----
```

Then `Decoder` → base64-encode that PEM text, header and footer lines included. The encoded string is what goes into the symmetric key, because the library hashes the key's bytes rather than parsing them.

Back in `JWT Editor Keys`: `New Symmetric Key` → `Generate` → replace the generated `k` value with the base64-encoded PEM → `OK`. The key list now holds two entries: the RSA key imported from the key set, and the OCT key carrying the same public key as an HMAC secret.

![The JWT Editor keys list with the imported RSA key and the OCT key built from its PEM](images/21-jwt-editor-keys.jpg)

### Signing a token as administrator

Back in Repeater's `JSON Web Token` tab, two fields changed:

```json
{
  "kid": "<key-id>",
  "alg": "HS256"
}
```

```json
{
  "iss": "portswigger",
  "exp": <expiry>,
  "sub": "administrator"
}
```

`alg` becomes `HS256` and `sub` becomes `administrator`. `kid` stays exactly as it was, because the server uses it to select the key it verifies with, and the entry it resolves is the RSA public key I have just re-used as a secret.

Then `Sign`, choosing the symmetric key, with `Don't modify header` checked. That checkbox carries more weight here than in the other JWT labs: without it the extension rebuilds the header from the key it signs with, and the `alg` value I set has to survive into the token. The signature is now an HMAC over `header.payload`, keyed with the server's public key.

### Reaching the admin panel

Sending that token to `/admin` returned `200` with the admin panel, listing the users with a `/admin/delete?username=carlos` link:

![Repeater with the HS256 token signed by the public key and the admin panel in the response](images/22-admin-delete-carlos.jpg)

Requesting that delete link removed `carlos` and the lab was marked solved.

![The lab solved banner](images/23-lab-solved.jpg)

## Why It Works

Every signature in this attack is valid and no key was cracked. The server verified the HMAC with the public key, I signed with the same public key, and the maths agrees.

What broke is the algorithm decision. `alg` is a header field, so the attacker sets it, and the verification function trusted it to choose between two key types with completely different security models. A public key is not a secret; an HMAC key must be. Feeding one into the other turns a value the server publishes on purpose into the signing key.

The key has to match byte for byte. The server reads its PEM file from disk and hashes those exact bytes, so a PEM with different line breaks, without its trailing newline, or in PKCS#1 (`BEGIN RSA PUBLIC KEY`) instead of X.509 (`BEGIN PUBLIC KEY`) yields a different HMAC secret and a token that gets rejected. That is why the JWK is converted to PEM first instead of being hashed in its JSON form.

## Impact

Full authentication bypass and privilege escalation. Anyone who can reach the application can read the public key from `/jwks.json`, sign a token for `administrator`, and reach every administrative function: in this lab, deleting users; in a real application, whatever the admin role can do.

Nothing looks wrong from the server's side. Every signature verifies, so there is no failed verification to alert on, and the token is structurally identical to a legitimate one apart from the `alg` value.

## Remediation

- Pin the accepted algorithm when verifying, in code rather than from the token: `jwt.verify(token, key, { algorithms: ["RS256"] })`. The `alg` header is attacker-controlled input like any other.
- Never pass one key object to a verifier that can use it as either a public key or an HMAC secret. Keep symmetric and asymmetric verification on separate code paths with separate keys.
- Reject `HS256` outright when the application only issues asymmetric tokens. A server that has never signed an HMAC token has no reason to accept one.
- Treat the published key set as public, and remember that assumption when reviewing auth code: anything reachable from `/jwks.json` is available to every attacker.
- Add a test that signs a token with HS256 using the server's public key and asserts that verification fails.

## Key Takeaways

- Algorithm confusion is a type confusion: the same bytes are a public key in one branch and a shared secret in the other.
- `alg` in the header is a request, not a fact. The verifier has to decide the algorithm from its own configuration.
- A published public key becomes a signing key the moment the verifier will accept it as an HMAC secret.
- Format matters to the byte. The PEM has to be the server's exact file, newlines included, or the HMAC secret differs and verification fails.
- `Don't modify header` keeps `alg: HS256` and the original `kid` in place while the signature is replaced.
