# JWT authentication bypass via unverified signature

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Apprentice
**Category:** JWT

## Lab Overview

The application uses a JSON Web Token (JWT) stored in a `session` cookie to track the logged-in user. The token is signed, but the server never verifies that signature. It decodes the token, reads the claims, and trusts them.

## Lab Goal

Access the admin panel at `/admin` and delete the user `carlos`.

## Lab Information

Credentials provided: `wiener:peter`.

## Discovery

After logging in as `wiener`, I captured the post-login request in Burp and sent it to Repeater:

```
GET /my-account?id=wiener HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=eyJraWQiOiJ...<snip>...<snip>
```

![Repeater showing the original /my-account request with the JWT session cookie](images/01-original-request.jpg)

The session cookie is a JWT with three parts. Decoding the payload in Burp's Inspector showed:

```json
{
  "iss": "portswigger",
  "exp": 1797133226,
  "sub": "wiener"
}
```

![The account response before the token is modified, still resolving to wiener](images/02-token-before.jpg)

The `sub` claim is the identity the server uses.

## Exploitation

1. In Repeater, open the `JSON Web Token` tab that the JWT Editor extension adds to the request editor.
2. Change the payload claim `sub` from `wiener` to `administrator`.
3. Send the request to `/admin` without re-signing the token. The signature segment is left exactly as it was.

The server accepted the token and returned the admin panel. From there I requested `/admin/delete?username=carlos` and the user was deleted.

![JWT Editor tab with the payload sub set to administrator, and the response showing the Admin panel link](images/03-token-after.jpg)

The proof that the signature was never checked is that the signature bytes in the request are identical before and after the payload change.

![The lab solved banner](images/04-lab-solved.jpg)

## Why It Works

The JWT library is being used to decode the token rather than to verify it. Decoding only base64url-decodes the segments and parses the JSON, it does not prove the token was issued by the server. Because the application then reads `sub` to decide who the user is, and `sub` is attacker-controlled, any value placed there is trusted.

The signature is the only thing that binds the claims to the server. Skip the check and the token becomes a plain user-editable object.

## Impact

Complete authentication bypass. An unauthenticated or low-privileged attacker can impersonate any user, including administrators, without knowing any credentials. In a real application this is full account takeover and administrative access to every user record the panel exposes.

## Remediation

- Verify the signature on every request before reading any claim, using a maintained library and calling its verify function, not its decode function.
- Treat an unverified token as untrusted input. Never branch on claims from a token whose signature has not been checked.
- Pin the expected algorithm on the server side instead of accepting the `alg` value from the token header.
- Add tests that assert a token with a modified payload is rejected.

## Key Takeaways

- A JWT is not trustworthy because it looks like a JWT. It is trustworthy only after the signature is verified.
- Changing a claim and watching whether the response changes is a fast way to learn what the server actually checks.
- The identity the server acts on came from the `sub` claim in the token, not from any parameter in the URL. That is what makes a modified token enough to become another user.
