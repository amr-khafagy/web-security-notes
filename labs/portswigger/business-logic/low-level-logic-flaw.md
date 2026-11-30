## Overview

This lab demonstrates a **low-level business logic flaw** caused by insufficient server-side validation of the `quantity` parameter.

The application trusts client-controlled purchase parameters and fails to enforce valid quantity boundaries on the server. By manipulating the quantity, it is possible to make the cart total negative and then use the negative balance to purchase the required **Lightweight "l33t" Leather Jacket** for an unintended price.

**Lab:** Low-level logic flaw  
**Credentials:** `wiener:peter`

---

## Initial Observation

The product page contains a quantity input:

```html
<input required type=number min=0 max=99 name=quantity value=1>
```

The client-side interface suggests that the valid range is:

```text
0–99
```

However, client-side restrictions are not sufficient because the server must independently validate the parameter.

---

## Testing the `quantity` Parameter

I intercepted the request and modified the quantity manually.

### `quantity=-1`

Using:

```text
quantity=-1
```

caused the item's quantity/value to **decrease** instead of being rejected.

This indicates that the server accepts a negative quantity.

### `quantity=0`

Using:

```text
quantity=0
```

produced no useful change.

### `quantity=100`

Using:

```text
quantity=100
```

returned:

```text
Invalid parameter: quantity
```

So the application does enforce an upper limit, but the validation is flawed because negative values are still accepted.

---

## Exploitation Strategy

Since the application allows adding up to `99` items per request, I repeatedly added the maximum quantity.

I used **Burp Intruder** with a **Null payload** to automate repeated requests.

The goal was to increase the quantity until the cart calculation became negative.

Eventually, the cart reached approximately:

```text
Quantity = 408177
Total = -$12613099.48
```

The important observation is that the negative quantity/value can manipulate the cart's financial calculation.

---

## Price Calculation

The target product was:

```text
Lightweight "l33t" Leather Jacket
Price = $1337.00
```

Another product available in the application was:

```text
Conversation Controlling Lemon
Price = $80.78
```

I used the manipulated negative cart value together with the product quantities to bring the final calculated total down to an amount that could be paid.

Final calculated price:

```text
$70.52
```

I then purchased the:

```text
Lightweight "l33t" Leather Jacket
```

for the unintended price of:

```text
$70.52
```

The lab was successfully solved.

---

## Root Cause

The vulnerability exists because the application relies on insufficient **server-side validation** of the `quantity` parameter.

The HTML contains:

```html
min=0
max=99
```

but these restrictions are only client-side controls.

The server should have rejected negative quantities as well.

Conceptually, the vulnerable logic behaves like:

```text
quantity = user-controlled value
total = price × quantity
```

without properly enforcing:

```text
0 <= quantity <= 99
```

This allows an attacker to manipulate the application's business calculations.

---

## Why This Is a Business Logic Vulnerability

There is no traditional memory corruption or injection vulnerability here.

Instead, the attacker abuses the **expected business workflow**:

```text
Add product
   ↓
Specify quantity
   ↓
Calculate price
   ↓
Update cart
   ↓
Checkout
```

The application assumes that the quantity will always be a legitimate positive value, but that assumption is not correctly enforced server-side.

This is therefore a **business logic flaw**, specifically a **low-level logic flaw** involving improper validation of a purchase parameter.

---

## Methodology

```text
1. Identify client-controlled purchase parameters
2. Inspect client-side validation
3. Modify the parameter manually
4. Test boundary values
5. Test negative values
6. Confirm server accepts invalid input
7. Determine the effect on the business calculation
8. Automate repeated requests with Burp Intruder
9. Monitor the cart total
10. Use the manipulated balance to complete the intended purchase
```

---

## Key Takeaways

- Never trust HTML validation such as `min` and `max`.
    
- Always test numeric parameters with:
    
    - `0`
        
    - negative values
        
    - values above the expected maximum
        
    - very large values
        
    - decimal values where applicable
        
- Business logic vulnerabilities often appear in:
    
    - shopping carts
        
    - quantities
        
    - prices
        
    - discounts
        
    - balances
        
    - credits
        
    - refunds
        
    - transfer amounts
        
- Repeated valid requests can sometimes produce an unintended cumulative effect.
    
- Always inspect how manipulated values affect the **final business calculation**, not just the immediate response.
    
- Server-side validation should enforce the complete business rule independently of the client.
    

---

## Useful Burp Workflow

### Manual Testing

Start with:

```text
quantity=1
```

Then test:

```text
quantity=0
quantity=-1
quantity=99
quantity=100
```

Compare the application's behavior and responses.

### Automation

Once the behavior is confirmed:

```text
Burp Suite
→ Intruder
→ Null payload
→ Repeated requests
→ Monitor cart quantity/total
```

The objective is not simply to generate a large number of requests, but to determine how repeated operations affect the application's **business state**.

---

## Vulnerability Classification

**Category:** Business Logic Vulnerability  
**Type:** Low-Level Logic Flaw  
**Primary Issue:** Improper server-side validation of quantity  
**Impact:** Price manipulation / unintended purchase price  
**Affected Component:** Shopping cart / purchasing workflow

### Core Lesson

> **Client-side validation is not a security boundary.**

If the business rule says that quantity must be between `0` and `99`, the server must enforce that rule regardless of what the browser sends.