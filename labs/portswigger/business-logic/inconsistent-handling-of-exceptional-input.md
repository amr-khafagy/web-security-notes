## Overview

This lab demonstrates a **Business Logic vulnerability** caused by inconsistent handling of exceptional input.

The application does not properly validate unusually long email addresses. Different parts of the application handle the email differently, allowing an attacker to:

1. Register using a specially crafted long email address.
    
2. Receive the registration email at the attacker-controlled exploit server.
    
3. Have the application store a truncated version of the email.
    
4. Make the truncated email appear to belong to the company's domain.
    
5. Gain administrative privileges.
    
6. Access the admin panel and delete `carlos`.
    

---

## Goal

Access the administrative panel and delete:

```text
carlos
```

---

## Initial Registration Workflow

I first mapped the normal registration and authentication flow:

```text
GET /register
        ↓
POST /register
        ↓
GET /register?temp-registration-token=...
        ↓
GET /login
        ↓
POST /login
        ↓
GET /my-account?id=amr
```

The initial registration request looked like:

```http
POST /register

csrf=...
username=amr
email=attacker@exploit-server.net
password=123
```

The account was successfully created and I could receive the registration email through the exploit server.

---

## Important Business Rule

The registration page contained the following message:

```text
If you work for DontWannaCry, please use your @dontwannacry.com email address
```

This revealed an important security rule:

```text
@dontwannacry.com
        ↓
Company employee
        ↓
Administrative privileges
```

Therefore, the email domain was being used as an indicator of whether the user belonged to the company.

---

## Initial Attempt

I first tried adding another parameter:

```text
mail=attacker@exploit-server.net
email=aaa@dontwannacry.com
```

The server returned:

```text
Please check your emails for your account registration link
```

However, no email arrived at the exploit server.

After checking the resulting account, the email was still:

```text
attacker@exploit-server.net
```

Therefore, this approach did not exploit the actual vulnerability.

---

## Exceptional Input Discovery

The important clue was the lab description:

```text
This lab doesn't adequately validate user input.
```

Combined with the company email restriction, this suggested testing **exceptionally long email addresses**.

The idea was to create an email address that:

- Is valid and deliverable when the registration email is generated.
    
- Contains the company domain.
    
- Is longer than the application's storage limit.
    
- Gets truncated when stored.
    

---

## Crafted Email

I used a specially crafted long email:

```text
[A × N]@dontwannacry.com.exploit-YOUR-LAB-ID.exploit-server.net
```

The important part was positioning:

```text
@dontwannacry.com
```

at the end of the application's effective email length limit.

The remaining part:

```text
.exploit-YOUR-LAB-ID.exploit-server.net
```

allowed the registration email to reach my attacker-controlled exploit server.

---

## Why the Attack Works

The application handles the email inconsistently.

Conceptually:

```text
                 Long Email
                     │
          ┌──────────┴──────────┐
          ↓                     ↓
 Registration / Email       Database / Logic
     processing                  │
          │                      │
          ↓                      ↓
 Full email                 Truncated email
          │                      │
          ↓                      ↓
 Exploit server          @dontwannacry.com
                                │
                                ↓
                         Employee/Admin
```

The email sent to the exploit server uses the **full email address**.

However, another part of the application stores or processes only a limited number of characters.

Therefore, after truncation, the application sees an email ending in:

```text
@dontwannacry.com
```

even though the original email also contained the attacker-controlled exploit-server domain.

---

## Exploitation Flow

The successful attack was:

```text
1. GET /register
        ↓
2. Create a long email address
        ↓
3. Place @dontwannacry.com at the truncation boundary
        ↓
4. Append exploit-server domain
        ↓
5. POST /register
        ↓
6. Registration email arrives at exploit server
        ↓
7. Open registration link
        ↓
8. Log in
        ↓
9. Application treats account as company employee
        ↓
10. Access /admin
        ↓
11. Delete carlos
        ↓
12. Lab solved
```

---

## Key Difference From the Previous Lab

This is different from:

```text
Inconsistent security controls
```

where the main issue was that a security rule was enforced differently across workflows.

Here the main issue is:

```text
Inconsistent handling of exceptional input
```

The same input is interpreted differently by different components because it exceeds the expected length.

### Inconsistent security controls

```text
Registration
      ↓
Security validation

Email change
      ↓
Different validation
```

### Inconsistent exceptional input handling

```text
One unusually long input
          ↓
Component A → Full value
Component B → Truncated value
          ↓
Different interpretation
```

---

## What I Learned

When testing Business Logic vulnerabilities, don't test only normal inputs.

Also test **exceptional input**, such as:

```text
Very long strings
Negative numbers
Zero
Very large numbers
Empty values
Missing parameters
Duplicate parameters
Unexpected parameter types
Unexpected encodings
Boundary values
```

The important question is:

> Does every component of the application interpret the same input in the same way?

If the answer is no, this can create a logic flaw.

---

## Testing Methodology

When you encounter a security-sensitive parameter such as:

```text
email
username
price
quantity
role
account type
```

test its boundaries.

For strings:

```text
normal length
↓
maximum expected length
↓
slightly above maximum
↓
very large input
```

For example:

```text
email length = normal
email length = 254
email length = 255
email length = 256
email length = very large
```

Then compare how different functionality handles the value:

```text
Validation
Storage
Authentication
Authorization
Email delivery
Database lookup
Business logic
```

---

## Root Cause

The root cause is insufficient validation and inconsistent processing of exceptional-length input.

The application fails to ensure that:

```text
Input validation
=
Input storage
=
Input processing
=
Input authorization
```

Instead, different components operate on different representations of the same email.

This creates a security boundary bypass.

---

## Vulnerability Classification

**Category:** Business Logic

**Type:** Inconsistent handling of exceptional input

**Root Cause:**

```text
Insufficient input validation
+
Inconsistent input length handling
+
Security decision based on truncated value
```

**Impact:**

```text
Account privilege escalation
→ Unauthorized admin access
→ User deletion
```

---

## Practical Bug Bounty Methodology

When you discover a security decision based on an attribute, ask:

```text
What controls the security decision?
        ↓
Can I modify it?
        ↓
What is its maximum length?
        ↓
What happens above that length?
        ↓
Is it truncated?
        ↓
Who validates it?
        ↓
Who stores it?
        ↓
Who uses it for authorization?
        ↓
Do all components see the same value?
```

This is particularly useful for:

```text
Email domain restrictions
Username restrictions
Organization membership
Role assignment
Account type
File names
URLs
Numeric limits
Transaction values
```

---

## Key Takeaway

The main lesson from this lab is:

```text
Exceptional Input
       ↓
Different Components
       ↓
Different Parsing / Validation
       ↓
Different Representation
       ↓
Business Logic Bypass
```

**Never assume that because an input is valid according to one component, it will be interpreted identically by every other component.**

For Bug Bounty testing, always include **boundary and exceptional-input testing** in your methodology.