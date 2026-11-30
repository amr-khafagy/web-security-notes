## Lab Information

- **Category:** Cross-Site Scripting (XSS)
- **Type:** Reflected XSS
- **Difficulty:** Apprentice

---

## Objective

Identify and exploit a reflected XSS vulnerability in the search functionality by executing arbitrary JavaScript.

---

## Vulnerability

The application reflects user input from the `search` parameter directly into the HTML response without any output encoding or sanitization.

Example:

```
https://LAB-ID/?search=test
```

Response:

```html
<h1>Search results for: test</h1>
```

Since the input is inserted into the HTML context without encoding, the browser interprets injected HTML and JavaScript as part of the page.

---

## Testing Process

### 1. Identify the Reflection

Test the search parameter with a unique value:

```
?search=test123
```

Verify that the value appears in the response.

---

### 2. Identify the Context

The reflected input appears inside the HTML body:

```html
<h1>Search results for: INPUT</h1>
```

This is an **HTML Context**.

---

### 3. Test for XSS

Inject a simple payload:

```html
<script>alert(1)</script>
```

Example:

```
?search=<script>alert(1)</script>
```

The browser executes the injected JavaScript, confirming the XSS vulnerability.

---

## Why It Works

The application inserts user-controlled input into the HTML page without escaping special characters such as:

- `<`
- `>`
- `"`

As a result, the browser parses the injected `<script>` element as executable code.

---

## Impact

An attacker can execute arbitrary JavaScript in the victim's browser, which may lead to:

- Session hijacking
- Phishing attacks
- DOM manipulation
- Performing actions on behalf of the victim
- Further client-side attacks

---

## Key Takeaways

- Always identify where the input is reflected before testing payloads.
- Determine the execution context (HTML, Attribute, JavaScript, DOM).
- In an HTML context without encoding, HTML tags are interpreted directly by the browser.
- Reflected XSS requires the victim to visit a malicious URL containing the payload.

---
