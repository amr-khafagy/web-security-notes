# JWT authentication bypass via jku header injection

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Practitioner
**Category:** JWT

## Lab Overview

The application keeps the logged-in user in a `session` cookie that holds a JWT signed with RS256, so the server verifies every token with an RSA public key. This lab is about where that public key comes from.

The token header carries a `jku` parameter: a URL that names a JSON Web Key Set. The server reads the header, fetches the key set from the URL it finds there, and verifies the signature with the key inside. Nothing checks that the URL belongs to the application. So an attacker can host a key set of their own, point `jku` at it, and sign the token with the matching private key.

It is the sibling of the `jwk` lab. Instead of carrying the key inside the token, the attacker moves it one step away, to a URL the server will fetch on request.

## Lab Goal

Access the admin panel and delete the user `carlos`.

## Lab Information

Credentials provided: `wiener:peter`.

## Discovery

I logged in as `wiener`, captured the post-login `GET /my-account` request in Burp, and sent it to Repeater. Decoding the `session` cookie showed a normal three-part JWT:

```json
{
  "kid": "<key-id>",
  "alg": "RS256",
  "jku": "https://<lab-id>.web-security-academy.net/jwks.json"
}
```

```json
{
  "iss": "portswigger",
  "exp": <expiry>,
  "sub": "wiener"
}
```

Three fields decide how verification happens. `alg` is RS256, so only the public key is needed to verify. `jku` names the key set, and the application publishes its own set at that path. `kid` names which key inside that set to use.

The `jku` field is the interesting one. The server has to trust its own key set, but nothing in the token proves the URL is the application's. A header is attacker-controlled, so the fetch target is attacker-controlled too. And `kid` is a name, not a key: whichever key set gets fetched, the server looks for the entry whose `kid` matches the token's.

## Exploitation

### Creating my own key pair

In the `JWT Editor Keys` tab: `New RSA Key` → `Generate` → `OK`, leaving the size at 2048 bits.

![The JWT Editor keys list with one RSA 2048 key](images/16-jwt-editor-keys.jpg)

Both halves are generated locally. The public key goes into the JWKS I am about to host. The private key signs the token.

### Hosting my own key set on the exploit server

The lab's exploit server gives me a URL I control, so that is where the key set goes. In the `Craft a response` panel:

- `File`: `/jwks.json`
- `Head`: `HTTP/1.1 200 OK` and `Content-Type: application/json`
- `Body`: the public key as a JWK, wrapped in a `keys` array

```json
{
  "keys": [
    {
      "kty": "RSA",
      "e": "AQAB",
      "kid": "<key-id>",
      "n": "<modulus>"
    }
  ]
}
```

The shape matters. A JWK Set is an object with a `keys` array, not a bare key. The `kid` has to match the one the token will carry, because that is how the server picks the entry out of the set. In Burp the public key comes from the key list with `Copy Public Key as JWK`; the `kid` is added, and the object is wrapped in `keys`.

![The exploit server storing the JWKS body at /jwks.json](images/18-exploit-server-jwks.jpg)

After `Store`, the key set was live at `https://exploit-<id>.exploit-server.net/jwks.json`.

### Pointing jku at my key set and re-signing

Back in Repeater's `JSON Web Token` tab, the header became:

```json
{
  "kid": "<key-id>",
  "alg": "RS256",
  "jku": "https://exploit-<id>.exploit-server.net/jwks.json"
}
```

No `jwk` this time. The token does not carry a key at all; it carries a URL, and the key travels separately in the key set the server will fetch. `kid` still names the entry inside that set.

The payload claim changed from `wiener` to `administrator`:

```json
{
  "iss": "portswigger",
  "exp": <expiry>,
  "sub": "administrator"
}
```

Then `Sign`, choosing the RSA key I generated, with `Don't modify header` checked. That checkbox is what makes this work. Without it the extension rebuilds the header from the key it signs with, and `jku` disappears. With it, the header stays exactly as written, `jku` included, and only the signature is replaced.

![Repeater with the jku header, sub set to administrator, and the admin response](images/17-jku-token.jpg)

### The stale key set that caused repeated 401s

My first several attempts came back `401` even though the token and the key were both valid. The exploit server was still serving the JWKS body stored from an earlier attempt, and that body held the public half of a key I had since replaced. The header, the `kid` and the signature all pointed at the current key. The file at the URL still held the old one, so the server fetched a key that could not verify my signature and rejected the token.

The fix was to open the served URL and read it, rather than trusting the stored form in the editor. The `kid` in the response has to be the `kid` in the token, and the `n` value has to be the modulus of the key that actually signed. Once the stored response was updated to the current key, the same token verified on the first try.

When a server fetches a key from a URL, the URL is part of the attack surface and so is whatever is served there. A `401` in this lab has three causes that look identical from the outside: the signature is wrong, the `kid` does not match an entry, or the fetched key set is not the one that signed the token.

### Reaching the admin panel

With the corrected key set, the request returned `200` and the admin interface, with the Users section listing `/admin/delete?username=wiener` and `/admin/delete?username=carlos`.

Requesting the `carlos` link deleted the user and the lab was marked solved.

![The lab solved banner](images/19-lab-solved.jpg)

## Why It Works

The signature is genuine. The server verifies it with the key from the JWKS, the key set is mine, the private half is mine, and the maths checks out. Nothing in RS256 is broken.

What fails is the trust decision, one level up from the `jwk` lab. A key set URL is a reference, and the token supplies it. The server treats a header parameter as an authority on where its own keys live, then trusts whatever comes back. Fetching a key is not the same as trusting the source of the key, and here the two were never separated.

`kid` makes it worse rather than better. It looks like a control, because the server only accepts a key whose name matches. But `kid` is chosen by whoever builds the token, so all it does is tell the server which entry of the attacker's key set to use.

## Impact

Full authentication bypass and privilege escalation. Anyone who can register an ordinary account can mint a token for `administrator` and reach every administrative function behind the panel: in this lab, deleting users; in a real application, whatever the admin role can do.

Nothing is cracked, and every signature the server receives is valid, so there is no failed verification to alert on.

## Remediation

- Never take a key set URL from the token. Resolve keys from a local store, or from a JWKS URL held in server-side configuration.
- If remote JWKS fetching is genuinely required, allowlist the exact host and reject any `jku` outside it before the request is made. Validate the final URL after redirects too, since a permitted host that redirects elsewhere defeats a check on the first URL alone.
- Use `kid` only to select among keys the server already trusts, never to select a key set.
- Reject tokens that carry `jwk`, `jku`, `x5u` or `x5c` unless the application has a specific, reviewed reason to accept them.
- Pin the accepted algorithm on the server instead of reading `alg` from the header.
- Add a test that publishes an attacker-controlled key set, points `jku` at it and signs with the matching private key, then asserts that the server rejects the token.

## Key Takeaways

- `jku` is the same broken trust decision as `jwk`, moved from the token body to a URL the server fetches on the attacker's instruction.
- `Don't modify header` is what preserves the `jku` parameter when signing in Burp's JWT Editor. Without it the header is rebuilt and the attack quietly turns back into the original token with a new signature.
- A JWK Set is `{"keys":[...]}`. A bare JWK, or an entry whose `kid` does not match the token, fails even when the key itself is correct.
- Verify what a URL actually serves. A stale stored response cost me several `401`s on a token that was correct the whole time.
- A valid signature proves possession of a private key. It says nothing about who owns the key set the verifier was told to trust.
