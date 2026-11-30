> **PortSwigger Lab:** Excessive trust in client-side controls  
> **Category:** Business Logic  
> **Primary topic:** `03-trust-boundaries-and-client-side-controls.md`

---

## 1. Overview

**Excessive trust in client-side controls** occurs when an application relies on values or restrictions enforced by the client instead of enforcing them securely on the server.

The client is controlled by the attacker.

Therefore, any security-sensitive value sent by the browser must be treated as **untrusted input**.

### Core principle

```
Client-controlled value
        ↓
Server trusts it
        ↓
Attacker modifies it
        ↓
Business rule is bypassed
        ↓
Security / financial impact
```

---

# 2. Client-Side vs Server-Side Trust

A web application typically has two sides:

```
Browser
   ↓
Client-side logic
   ↓
HTTP Request
   ↓
Server
   ↓
Business logic
   ↓
Database
```

The browser may display or calculate:

- Product price
- Discount
- Quantity
- User role
- Permissions
- Account balance
- Shipping cost
- Feature availability

But displaying or calculating a value on the client **does not make that value trustworthy**.

---

# 3. What Should Be Trusted?

A good security boundary looks like:

```
Client
  ↓
Untrusted input
  ↓
Server validation
  ↓
Trusted business logic
  ↓
Database
```

A vulnerable implementation may instead look like:

```
Client
  ↓
Price = $1337
  ↓
Server trusts price
  ↓
Checkout
```

The attacker can simply modify:

```
price=1337
```

to:

```
price=50
```

---

# 4. Lab Scenario

The application is an online store.

The objective is:

> Buy a **Lightweight l33t leather jacket** for an unintended price.

Credentials:

```
wiener:peter
```

---

# 5. Initial Request

When adding the product to the cart, the request contained:

```
POST /cart HTTP/2

productId=1&redir=PRODUCT&quantity=1&price=133700
```

The important parameter is:

```
price=133700
```

This immediately raises a security question:

> **Why is the client sending the product price?**

The server should normally determine the price from the trusted product record.

For example:

```
productId=1
        ↓
Database lookup
        ↓
price = 1337
```

Instead, the request contains:

```
price=133700
```

which suggests that the server may be trusting a client-controlled price.

---

# 6. Testing the Client-Controlled Value

The original request was modified from:

```
id="j4f2so"
price=133700
```

to:

```
id="g7y8do"
price=50
```

The modified request was accepted.

The application then returned:

```
HTTP/2 302 Found
```

and the cart showed:

```
Total: $1.00
```

The jacket could then be purchased, solving the lab.

---

# 7. What Happened?

The intended price was approximately:

```
$1337
```

But the client sent:

```
price=50
```

The server accepted the attacker-controlled value.

Conceptually:

```
Original:

Product ID 1
      ↓
Expected price = $1337
      ↓
Checkout
```

The vulnerable behavior:

```
Product ID 1
      +
price=50
      ↓
Server trusts client
      ↓
Checkout uses manipulated price
      ↓
Jacket purchased for unintended price
```

---

# 8. Root Cause

The root cause is:

> **The server trusts a security-sensitive value supplied by the client instead of deriving the authoritative value from server-side data.**

The server should never rely on:

```
price
```

coming from the browser.

Instead:

```
productId
   ↓
Server
   ↓
Database
   ↓
Authoritative price
```

---

# 9. Why This Is a Trust Boundary Problem

The important security boundary is:

```
          TRUST BOUNDARY
               │
               ▼
Browser ───────────────► Server
         Untrusted
```

Everything coming from the browser should initially be considered:

```
UNTRUSTED
```

That includes hidden fields.

For example:

```
<input type="hidden" name="price" value="133700">
```

does **not** make the value secure.

The attacker can modify it using:

- Burp Suite
- Browser DevTools
- Repeater
- Custom HTTP requests

---

# 10. Hidden Does Not Mean Trusted

A common mistake by developers is assuming:

```
Hidden field
     ↓
User cannot modify it
```

But in reality:

```
Hidden field
     ↓
Sent by browser
     ↓
Attacker controls browser
     ↓
Value can be modified
```

Therefore:

```
Hidden ≠ Secure
```

---

# 11. Common Examples

This vulnerability pattern can affect many values.

### Price

```
price=1337
```

Change to:

```
price=1
```

---

### Discount

```
discount=10
```

Change to:

```
discount=90
```

---

### Quantity

```
quantity=1
```

Change to:

```
quantity=100
```

---

### Shipping cost

```
shipping=50
```

Change to:

```
shipping=0
```

---

### Account balance

```
balance=100
```

If the server incorrectly trusts it, this could potentially lead to severe financial impact.

---

### User role

```
role=user
```

Changing it to:

```
role=admin
```

would be an example of the same general trust-boundary mistake, although authorization flaws are usually categorized separately.

---

# 12. What Should Be Trusted Instead?

The server should derive sensitive values from authoritative sources.

### Vulnerable

```
Client
  ↓
productId=1
price=50
  ↓
Server trusts both
```

### Secure

```
Client
  ↓
productId=1
  ↓
Server
  ↓
Database
  ↓
Product #1 = $1337
  ↓
Server calculates total
```

The client should ideally only provide:

```
productId
quantity
```

while the server determines:

```
price
discount
tax
shipping
total
```

---

# 13. Security Invariants

A useful way to analyze this vulnerability is through **business invariants**.

For a product:

```
price = authoritative database price
```

The attacker should not be able to make:

```
client_price != server_price
```

and still have the server use:

```
client_price
```

The invariant should be:

```
Cart price
=
Server-side product price × quantity
```

not:

```
Cart price
=
Client-supplied price × quantity
```

---

# 14. Bug Bounty Testing Methodology

Whenever you see sensitive values in requests, ask:

> **Can I change this value, and does the server actually trust the modified value?**

### Step 1 — Capture the request

Use Burp Proxy:

```
Browser
   ↓
Burp Proxy
   ↓
HTTP Request
```

---

### Step 2 — Identify sensitive parameters

Look for:

```
price
amount
discount
quantity
role
userId
accountId
permissions
shipping
tax
balance
```

---

### Step 3 — Modify one value

For example:

```
price=133700
```

→

```
price=50
```

---

### Step 4 — Observe server behavior

Don't stop because the request returned:

```
HTTP/2 302
```

Follow the workflow and check:

```
Cart total
Order total
Checkout
Transaction
Database-visible result
```

---

### Step 5 — Prove impact

A good finding should demonstrate:

```
Client-controlled value
        ↓
Server accepts modification
        ↓
Business logic uses modified value
        ↓
Attacker gains unintended benefit
```

---

# 15. Burp Suite Workflow

A practical workflow:

```
1. Add product to cart
        ↓
2. Capture POST /cart
        ↓
3. Send request to Repeater
        ↓
4. Identify price parameter
        ↓
5. Modify price
        ↓
6. Send request
        ↓
7. Inspect cart
        ↓
8. Attempt checkout
        ↓
9. Verify final price
```

The important part is **not merely getting a different response**.

You need to confirm that the modified value affects the actual business transaction.

---

# 16. Detection Checklist

When testing an application, look for:

```
[ ] Client-supplied price
[ ] Client-supplied discount
[ ] Client-supplied total
[ ] Client-supplied tax
[ ] Client-supplied shipping cost
[ ] Hidden security-sensitive fields
[ ] JavaScript-generated security values
[ ] Client-side validation
[ ] Values calculated in JavaScript
[ ] Server accepts modified values
[ ] Modified values affect final transaction
```

---

# 17. Important Distinction

Not every client-controlled parameter is automatically a vulnerability.

For example:

```
quantity=2
```

is normally expected to be controlled by the user.

The vulnerability occurs when the server trusts a value that **should be authoritative server-side**.

For example:

```
price=1
```

when the actual product price is:

```
$1337
```

and the server uses `$1` for the transaction.

So the correct question is:

> **Should the client have authority over this value?**

---

# 18. Client-Side Validation vs Server-Side Validation

### Vulnerable

```
Browser
  ↓
Check price >= $100
  ↓
Send request
  ↓
Server trusts price
```

The attacker can simply bypass the browser check.

### Secure

```
Browser
  ↓
Send productId
  ↓
Server
  ↓
Look up price
  ↓
Validate business rules
  ↓
Calculate total
  ↓
Process transaction
```

---

# 19. Impact

Depending on the application, excessive trust in client-side controls can lead to:

- Price manipulation
- Unauthorized discounts
- Financial loss
- Free or underpriced purchases
- Quantity manipulation
- Business rule bypass
- Privilege manipulation
- Unauthorized actions

The impact depends on **what the server trusts**.

---

# 20. Root Cause vs Exploit

It's important to distinguish:

### Root cause

```
Server trusts client-controlled price
```

### Exploit

```
Modify:

price=133700

to:

price=50
```

### Impact

```
Purchase product for unintended price
```

A professional Bug Bounty report should explain all three.

---

# 21. Secure Design

Sensitive business values should be calculated server-side.

### Bad

```
POST /cart

productId=1
quantity=1
price=50
```

### Better

```
POST /cart

productId=1
quantity=1
```

Then:

```
Server
   ↓
Lookup product 1
   ↓
Price = $1337
   ↓
quantity = 1
   ↓
Calculate total
   ↓
Validate
   ↓
Checkout
```

---

# 22. General Mental Model

```
             CLIENT
                │
                │
       Attacker controls it
                │
                ▼
        ┌───────────────┐
        │ HTTP Request  │
        └───────┬───────┘
                │
                ▼
       ┌────────────────┐
       │     SERVER     │
       │                │
       │ Validate input │
       │ Lookup data    │
       │ Apply rules    │
       │ Calculate      │
       └───────┬────────┘
               │
               ▼
          Final action
```

The critical rule is:

> **Never allow an attacker-controlled client value to become authoritative merely because the application originally generated it.**

---

# 23. Key Takeaways

```
1. The client is always attacker-controlled.

2. Hidden fields are not trusted fields.

3. JavaScript validation is not a security boundary.

4. Sensitive business values should be derived server-side.

5. Test price, discount, quantity, amount, tax, shipping, and totals.

6. Modify one parameter at a time and observe the entire workflow.

7. Don't stop at the HTTP response; verify the final business impact.

8. Distinguish between user-controlled values and server-authoritative values.

9. In Bug Bounty, prove that the manipulated value changes a real business outcome.
```