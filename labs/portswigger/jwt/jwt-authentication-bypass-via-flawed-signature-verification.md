# JWT authentication bypass via flawed signature verification

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Apprentice
**Category:** JWT

## Lab Overview

The application accepts JSON Web Tokens that carry no signature at all. The JWS specification defines an "unsecured" JWT where the `alg` header is `none` and the signature segment is empty. A library that honours this treats the token as already verified. The application tries to block it with a filter, but the filter only matches the algorithm name in one specific form.

## Lab Goal

Access the admin panel at `/admin` and delete the user `carlos`.

## Lab Information

Credentials provided: `wiener:peter`.

## Discovery

Logging in as `wiener` and capturing the post-login request showed a signed token:

```json
{
  "typ": "JWT",
  "alg": "RS256"
}
```

```json
{
  "iss": "portswigger",
  "exp": 1797136338,
  "sub": "wiener"
}
```

The signature segment is present and the algorithm is asymmetric, so the server holds a private key it signs with.

## Exploitation

1. In Repeater, open the `JSON Web Token` tab added by the JWT Editor extension.
2. Set the header `alg` to `none`.
3. Clear the signature segment entirely. The token must end with a dot after the payload, so the shape is `header.payload.`
4. Set the payload claim `sub` to `administrator`.
5. Send the request to `/admin`.

The server answered `302 Found` with `Location: /admin`, meaning it accepted the unsigned token and treated the session as an administrator. Following the redirect returned the admin panel, and from there `/admin/delete?username=carlos` removed the user.

![JWT Editor tab with alg set to none, the token ending in a trailing dot, and the 302 response pointing to /admin](images/05-alg-none-token.jpg)

The filter that is meant to stop this compares the algorithm name against one exact string. Writing it with different capitalisation (`None`, `NONE`, `nOnE`) gets past the comparison while the library still reads it as the unsecured algorithm.

![The lab solved banner](images/06-lab-solved.jpg)

## Why It Works

Two failures combine.

The library accepts unsecured tokens at all. Per the JWS spec, `alg: none` means the token has no signature, and a library that supports it returns the claims without any verification step. The token is then trusted as if it had been signed.

The application's own guard is a string comparison rather than a decision about the algorithm. It looks for one spelling of the value instead of normalising the input and then refusing it outright, so any variant it does not expect falls through to the library.

## Impact

Complete authentication bypass with no credentials required. Any attacker who can reach the application can forge a token for any user, including administrators, and act with that user's privileges.

## Remediation

- Reject `alg: none` explicitly, and normalise the value before comparing so capitalisation cannot change the outcome.
- Pin the expected algorithm on the server. Decide which algorithm is acceptable before reading the token, instead of taking the value from the header.
- Verify the signature with the server's key on every request, and reject any token that has no signature segment.
- Use a library configured to refuse unsecured tokens, and add a test that submits `alg: none` and expects a rejection.

## Key Takeaways

- A security filter that compares strings is not a control. It has to make the same decision the library makes, in the same form.
- The empty signature is the tell: `header.payload.` with nothing after the last dot means the token carries no proof at all.
- Trying small variations of a blocked value is cheap and often enough. When one spelling is blocked, the neighbouring spellings usually are not.
