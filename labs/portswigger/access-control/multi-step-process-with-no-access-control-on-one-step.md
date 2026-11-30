## Vulnerability

The application performs a sensitive action through a **multi-step workflow**, but only the first step is protected by access controls. A later step can be accessed directly without proper authorization, allowing privilege escalation.

## Lab Flow

- Logged in as **administrator** to observe the privilege escalation process.
    
- Identified that promoting a user to administrator requires **two requests**.
    

### Step 1

```
POST /admin-roles
```

Request body:

```
username=wiener&action=upgrade
```

- Replaying this request using **wiener's** session returned **401 Unauthorized**, confirming that access control is enforced on the first step.
    

### Step 2

```
POST /admin-roles
```

Request body:

```
action=upgrade&confirmed=true&username=wiener
```

- Replayed this request using **wiener's** session cookie.
    
- The server responded with **302 Found** and successfully promoted **wiener** to an administrator.
    

## Root Cause

The application validates authorization only during the initial step of the workflow. The confirmation step (`confirmed=true`) does not perform its own authorization check and trusts that the previous step has already been completed by an authorized user.

## Impact

An attacker can bypass the protected step and directly invoke the unprotected confirmation request to perform privileged actions, resulting in **Privilege Escalation**.

## Takeaways

- Every step of a multi-step workflow must enforce its own authorization checks.
    
- Never assume previous requests were performed by an authorized user.
    
- Sensitive operations should always validate the user's role before execution.
    
- Do not rely on client-controlled parameters (such as `confirmed=true`) to authorize privileged actions.
    

## Testing Checklist

- Identify multi-step workflows for sensitive actions.
    
- Capture every request involved in the process.
    
- Test each step independently using a low-privileged account.
    
- Check whether later requests can be executed directly.
    
- Verify whether the sensitive action succeeds without completing the protected step.