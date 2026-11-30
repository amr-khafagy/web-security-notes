## Vulnerability

The application enforces authorization differently depending on the **HTTP method**. Sensitive functionality is protected when accessed with one method (e.g., `POST`) but insufficiently protected when the same endpoint is accessed using another method (e.g., `GET`).

## Lab Flow

- Logged in as **administrator** to understand the application's functionality.
    
- Identified the privilege management endpoint:
    
    ```
    POST /admin-roles
    ```
    
    Request body:
    
    ```
    username=wiener&action=upgrade
    ```
    
- This request upgrades the specified user to an administrator.
    

## Exploitation

- Logged in as the low-privileged user (**wiener**).
    
- Reused the same endpoint but changed the HTTP method:
    
    ```
    POST  →  GET
    ```
    
- Replaced the administrator's session cookie with **wiener's** session cookie.
    
- Sent the following request:
    
    ```
    GET /admin-roles?username=wiener&action=upgrade
    ```
    
- The server processed the request successfully, promoting **wiener** to an administrator despite the lack of privileges.
    

## Root Cause

Authorization checks were applied only for the **POST** request, while the **GET** request to the same endpoint was not properly protected, allowing a privilege escalation.

## Takeaways

- Never rely on the HTTP method for authorization.
    
- Apply the same authorization checks regardless of whether the request uses `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`.
    
- Restrict sensitive actions based on the user's role, not on the request method.
    
- Test privileged endpoints with alternative HTTP methods during security assessments.
    

## Testing Checklist

- Identify privileged endpoints.
    
- Replay requests using a low-privileged account.
    
- Try alternative HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`).
    
- Verify whether the action succeeds without proper authorization.
    
- Confirm privilege escalation or unauthorized access.