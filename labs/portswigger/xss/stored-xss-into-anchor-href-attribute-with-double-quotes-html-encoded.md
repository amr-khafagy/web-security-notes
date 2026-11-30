## Lab Information

- **Category:** Cross-Site Scripting (XSS)
    
- **Type:** Stored XSS
    
- **Context:** HTML Attribute / URL
    
- **Sink:** Anchor `href`
    
- **Difficulty:** Apprentice
    

---

## Objective

Exploit a stored XSS vulnerability in the comment functionality by injecting a payload into the author's name so that JavaScript executes when the comment author's name is clicked.

---

## Vulnerability

The application allows users to submit comments containing:

```text
comment
name
email
website
```

The submitted author name is later rendered as an anchor element.

Conceptually, the application generates:

```html
<a id="author" href="USER_CONTROLLED_VALUE">
    Author Name
</a>
```

The important point is that the user-controlled value is placed inside the `href` attribute.

---

# Testing Process

## 1. Identify the Input

The comment form accepts:

```text
comment
name
email
website
```

The `name` field controls information associated with the comment author.

The objective indicates that JavaScript should execute when the author name is clicked.

Therefore, inspect the HTML generated for the author link.

---

## 2. Identify the Sink

A test value was submitted through the relevant field.

The resulting HTML contained an anchor similar to:

```html
<a id="author" href="aaaa">
```

This confirms that user-controlled input reaches the `href` attribute.

### Context

```text
Stored Input
     ↓
HTML
     ↓
Anchor
     ↓
href attribute
```

---

# 3. Understand the `href` Context

The application uses an attribute similar to:

```html
<a id="author" href="USER_INPUT">
```

The value is therefore interpreted as a URL when the link is clicked.

This is different from injecting:

```html
<script>alert(1)</script>
```

into the HTML body.

The relevant question becomes:

> Can a URL value inside `href` execute JavaScript?

---

# 4. Test a JavaScript URL

A JavaScript URL can use the `javascript:` scheme:

```text
javascript:alert(1)
```

Conceptually:

```html
<a id="author" href="javascript:alert(1)">
    Author
</a>
```

When the link is clicked, the browser interprets the `javascript:` URL and executes the JavaScript.

---

# 5. Test HTML Tag Injection

A payload such as:

```html
<script>alert(1)</script>
```

was also tested.

The application displayed it encoded rather than interpreting it as a new HTML element.

This indicates that the application protects against direct HTML tag injection.

However, this does not necessarily make the `href` value safe.

---

# 6. Successful Exploitation

The successful approach was to inject:

```text
javascript:alert(1)
```

into the vulnerable value associated with the author's link.

After the comment was stored, the author name/link was rendered with the attacker-controlled `href`.

Clicking the author name caused:

```javascript
alert(1)
```

to execute.

This confirms Stored XSS.

---

# Why the Attack Works

The application treats the attacker-controlled value as an `href` URL.

A URL using the:

```text
javascript:
```

scheme can execute JavaScript when navigated to in certain browser contexts.

Therefore, the attack does not require injecting a `<script>` tag.

The attack flow is:

```text
User input
    ↓
Comment stored
    ↓
Input rendered into href
    ↓
javascript: URL
    ↓
Victim clicks author name
    ↓
JavaScript executes
```

---

# Why `<script>` Injection Is Not Required

A common mistake is to assume XSS always requires:

```html
<script>alert(1)</script>
```

In this lab, the vulnerable context is:

```html
href="USER_INPUT"
```

Therefore, the payload should be appropriate for a URL/attribute context.

The key is:

```text
Context → Payload
```

not:

```text
XSS → <script>
```

---

# Stored XSS Aspect

This is a **Stored XSS** vulnerability because the malicious value is saved by the application.

The attack flow is:

```text
Attacker
   ↓
Submit malicious comment
   ↓
Server stores input
   ↓
Comment page renders input
   ↓
Victim views page
   ↓
Victim clicks author name
   ↓
JavaScript executes
```

Unlike Reflected XSS, the attacker does not necessarily need to send a malicious URL to the victim.

---

# Bug Bounty Methodology

When testing stored user-controlled fields:

### 1. Identify all input fields

Examples:

```text
Name
Comment
Website
Profile URL
Bio
Social links
```

---

### 2. Find Where Each Field Is Rendered

Determine whether the value appears in:

```text
HTML body
HTML attribute
href
src
JavaScript
CSS
DOM
```

---

### 3. Analyze the `href` Context

If the value appears as:

```html
<a href="USER_INPUT">
```

test how the application handles URL schemes and special characters.

---

### 4. Test for JavaScript URL Handling

A key concept to understand is:

```text
javascript:
```

and whether the application allows attacker-controlled URL schemes.

---

### 5. Verify Execution

For a controlled lab:

```javascript
alert(1)
```

confirms successful execution.

---

# Important Security Considerations

A secure application should not blindly place user-controlled values into an `href`.

It should:

- Validate the URL scheme
    
- Allow only expected protocols such as `https:`
    
- Reject dangerous schemes such as `javascript:`
    
- Apply appropriate output encoding
    
- Sanitize untrusted HTML where necessary
    

---

# Testing Checklist

-  Identify stored input
    
-  Identify comment fields
    
-  Identify author name reflection
    
-  Inspect generated HTML
    
-  Identify `href` attribute context
    
-  Test HTML tag injection
    
-  Analyze URL handling
    
-  Test JavaScript URL scheme
    
-  Store the payload
    
-  Trigger the payload by clicking the author name
    
-  Confirm JavaScript execution
    

---

# Key Takeaways

- Stored XSS can occur through attributes, not only HTML body content.
    
- `href` is a security-sensitive sink because it can interpret URL schemes.
    
- HTML-encoding quotes and angle brackets does not automatically make an `href` safe.
    
- Always analyze the **semantic meaning of the sink**.
    
- For URL contexts, investigate protocol/scheme validation in addition to HTML encoding.
    
- Stored XSS can affect every user who interacts with the stored malicious content.
    

---

# Related Notes

- [[04-Stored-XSS]]
    
- [[06-XSS-Context-Analysis]]
    
- [[08-Attribute-Context-XSS]]
    
- [[09-JavaScript-Context-XSS]]
    
- [[12-XSS-Filter-Bypass]]
    
- [[16-XSS-Exploitation]]
    
- [[17-XSS-Payload-CheatSheet]]
    
- [[18-XSS-Bug-Bounty-Methodology]]