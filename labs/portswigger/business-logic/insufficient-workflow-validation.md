## Overview

This lab demonstrates a **business logic vulnerability caused by insufficient workflow validation**.

The application assumes that users will follow the intended purchasing workflow in the correct sequence:

```text
Product view
    ↓
Add to cart
    ↓
Apply coupon (optional)
    ↓
Place order
    ↓
Order confirmation
```

However, the application does not properly validate whether the user is actually entitled to reach the final stage of the workflow.

This allows an attacker to manipulate the sequence of requests and purchase the:

```text
Lightweight "l33t" Leather Jacket
```

despite not having enough store credit.

---

## Goal

Buy the:

```text
Lightweight "l33t" Leather Jacket
```

using the flawed purchasing workflow.

---

## Credentials

```text
Username: wiener
Password: peter
```

---

## Initial Workflow

I first mapped the normal purchasing process:

```text
Product view
     ↓
Add to cart
     ↓
Coupon (optional)
     ↓
Place order
     ↓
Order confirmation
```

The relevant endpoints observed during testing were:

```text
GET /product
POST /cart
GET /cart
POST /cart/checkout
GET /cart/order-confirmation
```

---

## Initial Testing

I tested manipulating the cart quantity.

For example:

```text
quantity=-1
```

This decreased the existing quantity by one.

Using:

```text
quantity=-2
```

could remove the item from the cart completely.

However, this did not directly solve the lab because the application still performed the checkout validation.

---

## Normal Checkout Attempt

The workflow I observed was:

```text
GET /product?productId=1
        ↓
POST /cart
productId=1&redir=PRODUCT&quantity=1
        ↓
GET /cart
        ↓
POST /cart
productId=1&quantity=-1&redir=CART
        ↓
POST /cart/checkout
        ↓
GET /cart?err=INSUFFICIENT_FUNDS
```

The checkout request resulted in:

```text
INSUFFICIENT_FUNDS
```

This indicated that the application was correctly preventing the purchase when the cart total exceeded the available store credit.

---

## Important Observation

While completing a valid order, I noticed the final confirmation endpoint:

```http
GET /cart/order-confirmation?order-confirmed=true
```

This was an important discovery because it represented a **later state in the purchasing workflow**.

The application appeared to rely on the assumption that the user could only reach this endpoint after completing the intended checkout process.

---

## Exploitation

I first completed a successful order and observed the final request:

```http
GET /cart/order-confirmation?order-confirmed=true
```

I then added the target:

```text
Lightweight "l33t" Leather Jacket
```

to the cart.

Instead of completing the normal checkout workflow again, I requested:

```http
GET /cart/order-confirmation?order-confirmed=true
```

The application accepted the request and the lab was solved.

---

## Attack Flow

The successful attack can be represented as:

```text
1. Log in as wiener
        ↓
2. Complete a legitimate order
        ↓
3. Reach order confirmation
        ↓
4. Observe:
   /cart/order-confirmation?order-confirmed=true
        ↓
5. Add Lightweight "l33t" Leather Jacket
        ↓
6. Request the order-confirmation endpoint again
        ↓
7. Application accepts the workflow state
        ↓
8. Jacket is purchased
        ↓
9. Lab solved
```

---

## Root Cause

The root cause is **insufficient validation of workflow state**.

The application should verify that every transition in the purchasing process is valid.

Conceptually, the application should enforce:

```text
Cart created
    ↓
Cart validated
    ↓
Payment validated
    ↓
Order created
    ↓
Confirmation allowed
```

Instead, the application effectively trusts access to a later workflow endpoint:

```text
/order-confirmation?order-confirmed=true
```

without sufficiently verifying that the current cart and order state correspond to a valid completed purchase.

---

## State Machine

The intended state machine can be represented as:

```text
┌───────────────┐
│ Product       │
└───────┬───────┘
        ↓
┌───────────────┐
│ Cart          │
└───────┬───────┘
        ↓
┌───────────────┐
│ Checkout      │
└───────┬───────┘
        ↓
┌───────────────┐
│ Payment       │
│ validation    │
└───────┬───────┘
        ↓
┌───────────────┐
│ Order created │
└───────┬───────┘
        ↓
┌───────────────┐
│ Confirmation  │
└───────────────┘
```

The vulnerability exists because the application does not adequately verify that the user is in the correct state before reaching the final stage.

---

## Why `INSUFFICIENT_FUNDS` Was Important

The response:

```text
/cart?err=INSUFFICIENT_FUNDS
```

was useful because it showed that the normal checkout process was enforcing the balance check.

Therefore, trying to simply buy the `$1337` jacket with the `$100` store credit would fail.

The successful approach was instead to exploit the **workflow validation**, rather than directly bypassing the payment calculation.

---

## Important Endpoint

The key endpoint discovered during testing was:

```text
GET /cart/order-confirmation?order-confirmed=true
```

This endpoint represented a privileged stage of the purchasing workflow.

The important question was:

```text
Does the server verify that the current cart/order actually completed a valid checkout?
```

The answer was effectively **no**.

---

## Methodology

When testing multi-step business workflows:

```text
1. Map the complete workflow.
2. Record every endpoint.
3. Record redirects.
4. Identify state-changing requests.
5. Identify final/confirmation endpoints.
6. Complete the workflow legitimately once.
7. Look for endpoints representing later states.
8. Try accessing later states directly or replaying them.
9. Change business data between workflow stages.
10. Verify whether the server re-validates the complete workflow.
```

---

## Key Lessons

### 1. Don't test endpoints in isolation

A vulnerability may only become visible when multiple endpoints are combined.

For example:

```text
POST /cart
        +
GET /cart/order-confirmation
```

may be more interesting than either endpoint individually.

### 2. Map the workflow

Always document:

```text
Request → State → Request → State
```

rather than looking only at individual parameters.

### 3. Test replayability

Important questions include:

```text
Can I replay the final request?
Can I skip an intermediate step?
Can I access the final state directly?
Can I change the cart after validation?
Can I reuse a previous successful state?
```

### 4. A successful previous transaction can reveal useful state

Completing one legitimate order exposed:

```text
/cart/order-confirmation?order-confirmed=true
```

which helped identify the vulnerable workflow transition.

### 5. Confirmation is not authorization

An endpoint indicating:

```text
order-confirmed=true
```

should not be trusted simply because the parameter says the order was confirmed.

The server must derive the state from trusted server-side data.

---

## Vulnerability Classification

**Category:** Business Logic  
**Type:** Insufficient workflow validation  
**Impact:** Unauthorized purchase / payment workflow bypass  
**Affected functionality:** Shopping cart and checkout workflow

---

## Key Takeaway

> **Never assume that a user reached a workflow step legitimately just because they requested the endpoint representing that step.**

For every multi-step business process, the server should validate:

```text
Current state
      +
Previous state
      +
Required conditions
      ↓
Allowed next state
```

If the server only checks the requested endpoint or a client-controlled state indicator, attackers may be able to **skip or replay workflow steps and reach a privileged business state without satisfying the required conditions.**