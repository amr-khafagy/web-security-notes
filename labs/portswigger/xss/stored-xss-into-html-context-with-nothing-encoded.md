## Lab Information

- **Category:** Cross-Site Scripting (XSS)
- **Type:** Stored XSS
- **Difficulty:** Apprentice

---

## Objective

Identify and exploit a stored XSS vulnerability in the blog comment functionality by injecting JavaScript that executes whenever the affected page is viewed.

---

## Vulnerability

The application stores user-supplied input from the comment field and renders it back into the page without any output encoding or sanitization.

The submitted comment is permanently stored on the server and displayed to anyone who visits the blog post.

---

## Testing Process

### 1. Identify the Input

The blog allows users to submit comments.

Request:

```http
POST /post/comment
```

Parameters:

```
postId
comment
name
email
website
```

---

### 2. Submit a Test Payload

Inject a JavaScript payload into the `comment` parameter:

```html
<script>alert(1)</script>
```

Example request:

```
postId=6
comment=<script>alert(1)</script>
name=aaaaaa
email=aaaaa@asdsd.com
website=
```

---

### 3. Trigger the Payload

After submitting the comment, revisit the blog post.

The stored payload is rendered inside the page and executed automatically by the browser.

---

## Why It Works

The application stores user-controlled input without sanitization or output encoding.

When the comment is displayed, the browser parses the injected `<script>` tag as part of the HTML document and executes the JavaScript.

Unlike reflected XSS, the payload is stored on the server and does not require reinjection with every request.

---

## Impact

A successful Stored XSS vulnerability may allow an attacker to:

- Execute arbitrary JavaScript in visitors' browsers
- Steal sensitive information
- Perform actions on behalf of authenticated users
- Target privileged users such as administrators
- Persist malicious payloads until removed

---

## Reflected vs Stored XSS

| Reflected XSS | Stored XSS |
|----------------|------------|
| Payload comes from the current request | Payload is stored on the server |
| Victim must visit a crafted URL | Victim only needs to visit the affected page |
| Usually affects one request | Can affect multiple users repeatedly |

---

## Key Takeaways

- Stored XSS is generally more impactful than Reflected XSS because the payload persists on the server.
- Always test user-generated content such as comments, reviews, profile descriptions, and messages.
- If input is rendered without output encoding, HTML and JavaScript may execute.
- Consider who can view the stored content, as administrator-facing Stored XSS often has a higher impact.

---
