## Vulnerability

The application incorrectly relies on the **Referer** header to enforce access control. If the request contains the expected `Referer` value, the server performs the privileged action without properly verifying the user's role.

## Lab Flow

- Logged in as **administrator** to observe the privilege escalation process.
    
- Identified the privileged endpoint:
    
    ```
    GET /admin-roles?username=wiener&action=upgrade
    ```
    
- The request included:
    
    ```
    Referer: https://<lab-id>.web-security-academy.net/admin
    ```
    

## Exploitation

- Logged in as **wiener**.
    
- Replayed the same request using **wiener's** session cookie.
    
- Included the expected **Referer** header (`/admin`).
    
- The server accepted the request and promoted **wiener** to an administrator.
    

## Root Cause

The application trusted the **Referer** header as proof that the request originated from the admin page instead of verifying whether the authenticated user actually had administrator privileges.

## Takeaways

- Never use the `Referer` header for authorization decisions.
    
- The `Referer` header is client-controlled and can be modified or spoofed.
    
- Always validate the authenticated user's role on the server before performing privileged actions.
    

## Testing Checklist

- Identify privileged endpoints.
    
- Replay requests using a low-privileged account.
    
- Inspect whether the server relies on the `Referer` header.
    
- Modify or add the expected `Referer` value.
    
- Verify whether the privileged action succeeds.