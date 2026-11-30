## Overview

This lab demonstrates an **authentication bypass caused by a flawed state machine**.

The application makes incorrect assumptions about the order in which authentication-related actions should occur. By manipulating the authentication workflow and changing the sequence of requests, it is possible to reach the application in an authenticated/privileged state without completing the intended login flow.

### Goal

- Bypass authentication
    
- Access the admin interface
    
- Delete the user `carlos`
    

### Credentials

```text
Username: wiener
Password: peter
```

---

## Initial Recon

After logging in with the provided credentials, the application redirects to:

```text
/role-selector
```

The page contains two available roles:

```text
user
content-author
```

The normal workflow is:

```text
GET /login
      ↓
POST /login
      ↓
GET /role-selector
      ↓
POST /role-selector
      ↓
GET /
```

This immediately suggests that the application is using a **state machine** to control the authentication process.

---

## Testing `/role-selector`

The normal request looks like:

```http
POST /role-selector HTTP/2

role=user&csrf=<token>
```

or:

```http
POST /role-selector HTTP/2

role=content-author&csrf=<token>
```

When trying to access the role-selection functionality without first establishing the expected login state, the application returned:

```text
No login credentials provided
```

This indicated that `/role-selector` depends on an authentication state established earlier in the workflow.

---

## CSRF Observation

The login page and role-selector page use different CSRF tokens.

For example:

```text
/login
    ↓
CSRF = token A

/role-selector
    ↓
CSRF = token B
```

The role-selector page also caused a session change:

```http
Set-Cookie: session=<new-session>
```

Therefore, the role-selection stage has its own session/CSRF state.

This was useful for understanding that the application is not simply performing:

```text
login → authenticated
```

Instead, authentication is being handled through multiple states.

---

## Testing Role Manipulation

I tested changing:

```text
role=user
```

to:

```text
role=admin
```

The server accepted the request and returned:

```text
HTTP/2 302 Found
Location: /
```

However, this did **not** immediately prove that the account had administrator privileges.

The homepage still appeared to be a normal authenticated page.

This showed that simply changing the role parameter was not the intended exploit.

---

## Important Discovery

While testing the authentication workflow, I noticed that the **sequence of events matters**.

The application expects the user to pass through several states:

```text
Unauthenticated
      ↓
Login
      ↓
Role selection
      ↓
Authenticated user
```

The vulnerability exists because the application makes a flawed assumption about this sequence.

Instead of correctly validating that every authentication step was completed in the intended order, the application can be manipulated into an unexpected state.

---

## Exploitation

After logging in and then navigating directly to the home page under the appropriate session state, the application exposed the **Admin panel**.

The admin functionality contained:

```text
/admin
```

The admin interface also exposed a delete endpoint:

```text
/admin/delete?username=carlos
```

The vulnerable workflow therefore allowed me to reach the admin functionality without following the intended authentication state transitions.

---

## Final Request

The final administrative action was:

```http
GET /admin/delete?username=carlos
```

This deleted the user:

```text
carlos
```

The lab was then successfully solved.

---

## Attack Flow

The overall exploitation flow can be summarized as:

```text
1. GET /login
       ↓
2. POST /login
       ↓
3. Authentication state changes
       ↓
4. Role-selection state
       ↓
5. Manipulate / bypass the expected state sequence
       ↓
6. Reach authenticated admin state
       ↓
7. Access /admin
       ↓
8. Find /admin/delete?username=carlos
       ↓
9. Delete carlos
       ↓
10. Lab solved
```

---

## Why This Is a State Machine Vulnerability

The application can be viewed as a state machine:

```text
                    ┌──────────────────┐
                    │  Unauthenticated │
                    └────────┬─────────┘
                             │
                         POST /login
                             │
                             ▼
                    ┌──────────────────┐
                    │ Authentication   │
                    │     state        │
                    └────────┬─────────┘
                             │
                     /role-selector
                             │
                             ▼
                    ┌──────────────────┐
                    │ Role-selection   │
                    │     state        │
                    └────────┬─────────┘
                             │
                    POST /role-selector
                             │
                             ▼
                    ┌──────────────────┐
                    │ Authenticated    │
                    │     state        │
                    └──────────────────┘
```

The application assumes that the user can only reach a later state by correctly completing the previous state.

The vulnerability occurs because that assumption is not properly enforced.

---

## Key Observations

### 1. Authentication is stateful

The application changes the session during the authentication workflow.

```text
POST /login
    ↓
new session

GET /role-selector
    ↓
another session state

POST /role-selector
    ↓
final session state
```

### 2. CSRF tokens are state-dependent

The CSRF token used by `/role-selector` is different from the token used by `/login`.

Therefore, CSRF tokens can also provide clues about the application's current workflow state.

### 3. `/role-selector` is part of authentication

It is not simply a normal profile preference.

The server expects the user to have reached a specific authentication state before processing it.

### 4. Changing `role=admin` alone is not enough

Although the server accepted:

```text
role=admin
```

this did not directly provide administrator access.

The actual vulnerability is the **flawed authentication state transition**.

### 5. The admin panel confirmed successful privilege escalation

The strongest confirmation was not the HTTP status code.

It was the appearance of the:

```text
Admin panel
```

and the ability to access:

```text
/admin/delete?username=carlos
```

---

## Methodology

When testing authentication workflows, don't only test usernames and passwords.

Analyze the entire state machine:

```text
1. Map every authentication endpoint.
2. Record redirects.
3. Record session-cookie changes.
4. Record CSRF-token changes.
5. Identify intermediate pages.
6. Determine what each endpoint assumes happened previously.
7. Try accessing states out of order.
8. Test whether authentication/authorization is enforced at every transition.
9. Confirm privilege escalation through an actual privileged function.
```

---

## Lessons Learned

- Authentication is often more than a single `/login` request.
    
- Model authentication as a **state machine**.
    
- Pay attention to redirects and session rotation.
    
- Different CSRF tokens can indicate different application states.
    
- Test whether intermediate authentication states can be skipped.
    
- Don't assume that a successful `302` means the exploit worked.
    
- Always confirm privilege escalation using a privileged action.
    
- Business logic and authentication flaws can exist even when cryptographic controls such as CSRF tokens are correctly implemented.
    

---

## Vulnerability Classification

**Category:** Authentication / Business Logic  
**Vulnerability:** Authentication bypass  
**Root Cause:** Flawed state-machine implementation  
**Impact:** Privilege escalation / unauthorized admin access  
**Affected functionality:** Login workflow and role selection

---

## Key Takeaway

> **Authentication workflows should explicitly enforce valid state transitions instead of assuming that users will follow the intended sequence of events.**

When testing a multi-step login flow, always ask:

```text
What state am I in?
What state does the server think I'm in?
What event moves me to the next state?
Can I skip, repeat, or reorder that event?
```

That mindset is often enough to uncover **authentication bypass via flawed state machines**.