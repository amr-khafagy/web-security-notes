## Overview

This lab demonstrates a **business logic vulnerability caused by inconsistent security controls**.

The application correctly restricts administrative privileges to users with a company email address during account registration, but the same restriction is not properly enforced when changing the email address after registration.

As a result, a normal user can change their email to a company-domain address and have their account incorrectly treated as an employee, gaining access to the admin panel.

---

## Goal

Access the admin panel and delete:

```text
carlos
```

---

## Initial Workflow

I first mapped the account workflow:

```text
GET /register
        ↓
POST /register
        ↓
GET /register?temp-registration-token=...
        ↓
GET /my-account
        ↓
GET /login
        ↓
POST /login
        ↓
POST /login
        ↓
POST /my-account/change-email
        ↓
GET /my-account?id=amr
```

The important functionality was:

```text
/register
/my-account
/my-account/change-email
/admin
```

---

## Initial Testing

I first tested whether I could directly assign an administrative role during registration.

I added:

```text
role=admin
```

to the registration request.

The application still returned:

```text
Please check your emails for your account registration link
```

After activating the account and logging in, I was still treated as a normal user.

This indicated that the `role` parameter was not sufficient to obtain administrative privileges.

---

## Important Business Rule

While inspecting the registration page, I discovered the following message:

```text
If you work for DontWannaCry, please use your @dontwannacry.com email address
```

This revealed an important business rule:

```text
@dontwannacry.com
        ↓
Company employee
        ↓
Potential administrative privileges
```

Therefore, the email domain was likely being used as a security control.

---

## Testing the Email Change Functionality

I then inspected:

```http
POST /my-account/change-email
```

The normal request contained:

```text
email=<new-email>
csrf=<token>
```

I tested changing my email to a company-domain address:

```text
email=aaaaaaaa@dontwannacry.com
```

The server responded with:

```text
HTTP/2 302 Found
Location: /my-account?id=amr1
```

After the email change, my account was treated as an **administrator**.

This was the critical vulnerability.

---

## Exploitation

The successful attack flow was:

```text
1. Register a normal account
        ↓
2. Activate the account
        ↓
3. Log in
        ↓
4. Open My Account
        ↓
5. Change email address
        ↓
6. Use:
   aaaa@dontwannacry.com
        ↓
7. Application identifies the account
   as an employee/admin
        ↓
8. Access /admin
        ↓
9. Delete carlos
        ↓
10. Lab solved
```

---

## Root Cause

The application implements the employee restriction inconsistently.

The intended security rule is:

```text
User email belongs to company domain
        ↓
User is an employee
        ↓
Employee can access administrative functionality
```

The problem is that this rule is enforced differently across different parts of the application.

The registration process applies security controls around the account creation process, but the email-change functionality allows an existing user to change their email to:

```text
@dontwannacry.com
```

without properly preventing the privilege escalation.

Conceptually, the vulnerable logic behaves like:

```text
email ends with @dontwannacry.com
        ↓
Treat user as employee
        ↓
Grant administrative privileges
```

without ensuring that the user actually owns or is authorized to use that corporate email address.

---

## Why `role=admin` Did Not Work

I initially tested:

```text
role=admin
```

during registration.

The application accepted the registration request but did not grant administrative privileges after activation.

This demonstrated that:

```text
role=admin
```

was not the actual trust boundary.

The real security control was related to:

```text
email domain
```

The important discovery was therefore not a hidden `role` parameter, but the application's **business rule for identifying employees**.

---

## Security Control Inconsistency

The application should have one consistent rule for employee verification.

Instead, different workflows apply different controls:

```text
Registration
     ↓
Company email requirement
     ↓
Employee validation
```

but:

```text
Existing account
     ↓
Change email
     ↓
Company email
     ↓
Employee/admin privileges
```

The second workflow allows the security boundary to be bypassed.

---

## Attack Surface

When testing applications with employee/admin restrictions, investigate all functionality that can modify identity attributes:

```text
Email
Username
Role
Organization
Company
Department
Account type
User type
```

Especially look for workflows such as:

```text
Registration
Email verification
Change email
Profile update
Account recovery
Invitation
Organization membership
```

A restriction applied during registration may not necessarily be applied during later account modifications.

---

## Methodology

A useful testing methodology for inconsistent security controls is:

```text
1. Identify a security rule.
2. Determine which attribute controls the rule.
3. Find every endpoint that can modify that attribute.
4. Test whether the same validation is applied everywhere.
5. Modify the attribute through an alternative workflow.
6. Check whether the application's privilege/state changes.
7. Verify access to the protected functionality.
```

For this lab:

```text
Security rule:
Company employees only

Trusted attribute:
Email domain

Modification endpoint:
POST /my-account/change-email

Payload:
email=<company-domain>

Result:
Administrative access
```

---

## Important Questions to Ask

Whenever you discover a security rule, ask:

```text
Where is this rule enforced?

Is it enforced during registration?

Is it enforced during profile updates?

Is it enforced during email changes?

Is it enforced during account recovery?

Can the trusted attribute be changed?

Does changing the attribute change privileges?
```

This is particularly useful for Business Logic testing.

---

## Vulnerability Classification

**Category:** Business Logic  
**Type:** Inconsistent security controls  
**Root Cause:** Employee privilege determined from a modifiable email attribute without consistent validation  
**Impact:** Privilege escalation / unauthorized administrative access  
**Affected functionality:** Account registration and email-change functionality

---

## Key Takeaway

> **A security control is only as strong as its weakest workflow.**

If an application determines privilege using:

```text
email = company-domain
```

then every endpoint capable of modifying the email address must apply the same security requirements.

The main lesson from this lab is:

```text
Security Rule
      ↓
Identify Trusted Attribute
      ↓
Find Every Way to Modify It
      ↓
Compare Validation
      ↓
Look for Inconsistency
      ↓
Test Privilege Escalation
```

Never assume that because a security restriction exists during **registration**, it is also enforced during **account modification**.