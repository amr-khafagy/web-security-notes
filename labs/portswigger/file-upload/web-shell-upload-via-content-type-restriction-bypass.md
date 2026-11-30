## Lab

**PortSwigger Web Security Academy — File Upload**

**Lab:** Web shell upload via Content-Type restriction bypass

**Credentials:**

```text
Username: wiener
Password: peter
```

---

# 1. Objective

The application contains a vulnerable image upload function.

It attempts to prevent unexpected file types by checking the **user-controlled `Content-Type` header**.

The goal is to:

1. Login as `wiener`.
    
2. Upload a PHP web shell through the avatar upload functionality.
    
3. Bypass the Content-Type restriction.
    
4. Access the uploaded PHP file.
    
5. Read:
    

```text
/home/carlos/secret
```

6. Submit the returned secret.
    

---

# 2. Initial Observation

After logging in with:

```text
wiener:peter
```

I found an **avatar upload** functionality.

I first attempted to upload:

```text
shell.php
```

The application rejected it with:

```text
Sorry, file type application/x-php is not allowed
Only image/jpeg and image/png are allowed
```

This indicates that the application is checking the uploaded file's MIME type.

---

# 3. Inspecting the Request

Using Burp Suite, the upload request contained:

```http
Content-Disposition: form-data; name="avatar"; filename="shell.php"
Content-Type: application/x-php
```

The important observation is:

```text
filename = shell.php
Content-Type = application/x-php
```

The application rejected the request because:

```text
application/x-php
```

is not one of the allowed MIME types.

The application claims to allow:

```text
image/jpeg
image/png
```

---

# 4. Identifying the Validation Weakness

The key question was:

> Is the server validating the actual contents of the file, or is it trusting the client-controlled `Content-Type` header?

The `Content-Type` value is supplied by the client.

Therefore, I changed:

```http
Content-Type: application/x-php
```

to:

```http
Content-Type: image/jpeg
```

while keeping the filename:

```text
shell.php
```

---

# 5. Modified Request

The important part became:

```http
Content-Disposition: form-data; name="avatar"; filename="shell.php"
Content-Type: image/jpeg
```

The PHP file itself remained unchanged.

The server responded with:

```text
Success
```

This demonstrated that the upload restriction could be bypassed by modifying the user-controlled MIME type.

---

# 6. Uploaded File

The uploaded file was stored as:

```text
avatars/shell.php
```

The application exposed it through:

```http
GET /files/avatars/shell.php HTTP/2
```

---

# 7. Web Shell Execution

Requesting:

```http
GET /files/avatars/shell.php HTTP/2
```

caused the server to process the uploaded PHP file.

The PHP web shell read:

```text
/home/carlos/secret
```

and returned its contents in the response.

The returned value was the secret required by the lab.

I submitted the secret using the **Submit solution** button, and the lab was successfully solved.

---

# 8. Vulnerability Chain

The complete attack chain:

```text
Avatar Upload
      ↓
Content-Type Validation
      ↓
Validation trusts client-controlled MIME
      ↓
Change application/x-php → image/jpeg
      ↓
shell.php accepted
      ↓
Stored as avatars/shell.php
      ↓
Accessible through /files/avatars/shell.php
      ↓
PHP executed
      ↓
Read /home/carlos/secret
      ↓
Remote Code Execution
```

---

# 9. Why the Bypass Works

The application effectively performs a check similar to:

```text
if Content-Type == image/jpeg
    allow upload
else
    reject
```

The problem is that:

```text
Content-Type
```

is controlled by the client.

An attacker can send:

```http
Content-Type: image/jpeg
```

while the actual file is:

```text
shell.php
```

Therefore:

```text
Client-controlled MIME
        ↓
Trusted by server
        ↓
Validation bypass
```

---

# 10. Important Distinction

There are two separate weaknesses here:

### Weakness 1 — Validation Bypass

The server trusts:

```http
Content-Type
```

instead of reliably determining the actual file type.

### Weakness 2 — Dangerous File Execution

After bypassing the validation, the PHP file is stored somewhere that allows the server to execute it.

Therefore the complete impact becomes:

```text
Content-Type Bypass
        +
PHP Execution
        =
Remote Code Execution
```

---

# 11. What I Should Check in a Real Target

When testing a file upload endpoint, don't only look at the extension.

Compare:

```text
Filename
Content-Type
Magic Bytes
Actual File Content
Server-side Processing
Storage Location
Returned Content-Type
Execution Behavior
```

For example:

```text
filename="shell.php"
Content-Type: image/jpeg
```

should immediately make you ask:

> Does the application trust the MIME type supplied by the client?

---

# 12. Burp Methodology

The practical workflow:

```text
Browser
   ↓
Burp Proxy
   ↓
Upload normal image
   ↓
Capture request
   ↓
Send to Repeater
   ↓
Change Content-Type
   ↓
Observe response
   ↓
Check uploaded file URL
   ↓
Verify server behavior
```

The important part is changing only the variable relevant to the hypothesis.

---

# 13. Key Takeaways

### `Content-Type` is user-controlled

Never assume:

```http
Content-Type: image/jpeg
```

means the uploaded file is actually a JPEG.

---

### Extension and MIME are different things

For example:

```text
Filename:
shell.php

MIME:
image/jpeg
```

These are independent values.

---

### Successful upload ≠ RCE

The critical validation step is:

```text
Can the uploaded file actually execute?
```

In this lab:

```text
shell.php
    ↓
Stored
    ↓
Accessible
    ↓
Executed
```

which resulted in RCE.

---

# 14. Lab Classification

```text
Category:
File Upload

Primary Vulnerability:
Content-Type Restriction Bypass

Validation Weakness:
Trusting User-Controlled MIME Type

Impact:
Remote Code Execution

Technique:
PHP Web Shell
```

---

# 15. Related File

This lab belongs primarily to:

```text
File-Upload-Validation-Bypass.md
```

It should also be reviewed alongside:

```text
File-Upload-File-Execution.md
```

because the validation bypass becomes high impact due to server-side PHP execution.

---

# 16. One-Line Summary

> **The application trusted the client-controlled `Content-Type` header to validate uploaded files, allowing a PHP web shell to be uploaded as `image/jpeg` and subsequently executed, resulting in Remote Code Execution.**