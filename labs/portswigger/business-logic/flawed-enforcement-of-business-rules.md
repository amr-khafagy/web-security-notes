> **PortSwigger Lab:** Flawed enforcement of business rules  
> **Category:** Business Logic  
> **Primary topic:** `02-business-rules-and-application-assumptions.md`

---

## 1. Overview

**Flawed enforcement of business rules** occurs when an application has a legitimate business rule but does not enforce that rule consistently throughout the application's workflow.

The application may correctly implement the rule in one situation, but a change in state, workflow, or sequence of actions can cause the rule to be bypassed.

### Core idea

```
Business Rule
      ↓
Application tries to enforce it
      ↓
State / workflow changes
      ↓
Enforcement becomes inconsistent
      ↓
Attacker bypasses the rule
      ↓
Business impact
```

---

# 2. Lab Scenario

The target is an online shopping application.

The objective is:

> Buy a **Lightweight l33t leather jacket** by exploiting a flaw in the purchasing workflow.

Credentials:

```
wiener:peter
```

The application provides promotional coupons.

---

# 3. Initial Business Rules

The application advertises:

```
New customers use code at checkout:

NEWCUST5
```

Applying it gives:

```
NEWCUST5
→ -$5.00
```

When attempting to apply the same coupon again, the application responds:

```
HTTP/2 302 Found
Location: /cart?couponError=COUPON_ALREADY_APPLIED&coupon=NEWCUST5
```

Response body:

```
Coupon already applied
```

This reveals an important rule:

```
NEWCUST5
    ↓
Can only be applied once
```

---

# 4. First Important Observation

The server is enforcing the rule:

```
Coupon already applied
```

Therefore, simply repeating:

```
NEWCUST5
```

doesn't work.

At this point, the important question is not:

> "How can I modify the coupon value?"

Instead:

> **"What application state does the server use to determine whether the coupon has already been applied?"**

This is the mindset required for Business Logic testing.

---

# 5. Testing Cart State

The purchasing workflow was tested by changing the state of the cart.

The important sequence was:

```
Add item
   ↓
Apply NEWCUST5
   ↓
$5 discount
   ↓
Remove item
   ↓
Add item again
   ↓
Apply NEWCUST5
```

Unexpectedly, the coupon could be applied again.

This indicates that changing the cart state affected the enforcement of the coupon rule.

---

# 6. The Logic Flaw

The intended rule is:

```
A customer can only use NEWCUST5 once.
```

But the observed behavior is closer to:

```
Coupon applied
     ↓
Cart changes
     ↓
Coupon can be applied again
```

Therefore, the application is not consistently enforcing the rule at the **customer/account level**.

Instead, the enforcement appears to be tied to the current purchasing workflow/cart state.

---

# 7. Why This Is a Business Logic Vulnerability

The vulnerability is not:

```
"NEWCUST5 accepts twice."
```

The deeper issue is:

```
The application fails to maintain the business rule
across changes in workflow state.
```

The application knows:

```
NEWCUST5 → already applied
```

but after a particular state transition, that restriction can effectively be bypassed.

---

# 8. Discovering Another Coupon

The home page also contained:

```
Sign up to our newsletter!
```

After signing up, another coupon was received:

```
SIGNUP30
```

Applying it produced a significant discount.

This introduced another important part of the application's business logic:

```
Newsletter signup
       ↓
SIGNUP30
       ↓
Discount
```

---

# 9. Testing Coupon Interaction

The two coupons were then tested together:

```
NEWCUST5
SIGNUP30
NEWCUST5
SIGNUP30
...
```

The application accepted the coupons repeatedly through the manipulated workflow.

The resulting cart displayed:

```
Code          Reduction
NEWCUST5      -$5.00
SIGNUP30      -$401.10
NEWCUST5      -$5.00
SIGNUP30      -$401.10
NEWCUST5      -$5.00
SIGNUP30      -$401.10
NEWCUST5      -$5.00
SIGNUP30      -$401.10
```

Result:

```
Total: $0.00
```

This demonstrated that the purchasing workflow allowed the discount rules to be abused in combination.

---

# 10. Important Observation About Discount Calculation

The discount was applied to the **cart total**, rather than being tied to one specific product.

Conceptually:

```
Cart
├── Product A
├── Product B
└── Leather Jacket
       ↓
     Total
       ↓
    Discounts
       ↓
 Final Total
```

This is important because a coupon that applies to the entire cart can have a much greater impact than a discount limited to one product.

---

# 11. Attack Chain

The complete attack chain can be represented as:

```
Login
  ↓
Add product
  ↓
Apply NEWCUST5
  ↓
Coupon marked as applied
  ↓
Change cart state
  ↓
NEWCUST5 becomes usable again
  ↓
Obtain SIGNUP30
  ↓
Apply SIGNUP30
  ↓
Repeat workflow
  ↓
Multiple discounts
  ↓
Cart total heavily reduced
  ↓
Purchase jacket
```

---

# 12. The Important Business Rule

The intended business rule is:

```
A promotional coupon should only provide its intended benefit
according to the eligibility and usage restrictions defined by the application.
```

For example:

```
NEWCUST5
→ New customers
→ One-time benefit
```

The application failed to enforce this consistently.

---

# 13. Business Logic Invariants

An invariant is something that should remain true throughout the workflow.

For this scenario:

```
NEWCUST5 usage <= allowed usage
```

and:

```
Discount benefit <= intended promotional benefit
```

But the workflow allowed:

```
NEWCUST5 usage > allowed usage
```

and multiple discounts could be accumulated.

Therefore:

```
Business invariant violated
```

---

# 14. Why `quantity=-5` Wasn't the Right Path

Testing:

```
quantity=-5
```

was a reasonable Business Logic test.

But the result was:

```
Cart becomes empty
```

This demonstrates an important lesson:

> **Not every abnormal input is the intended attack vector.**

Business Logic testing is about understanding how the application's rules interact.

In this lab, the more interesting attack surface was:

```
Cart state
+
Coupon state
+
Checkout workflow
```

rather than negative quantities.

---

# 15. Root Cause

The root cause can be summarized as:

```
Coupon usage validation
        ↓
Dependent on workflow/cart state
        ↓
State transition
        ↓
Validation can be bypassed
        ↓
Coupon reused
```

More generally:

> The application does not enforce promotional eligibility and usage restrictions consistently across the purchasing workflow.

---

# 16. Generalizable Bug Bounty Pattern

When testing promotional functionality, don't only test:

```
coupon=VALID
coupon=INVALID
```

Instead investigate:

```
Apply coupon
Remove item
Add item
Change quantity
Empty cart
Rebuild cart
Checkout
Cancel checkout
Start checkout again
```

Then check whether:

```
coupon state
eligibility state
discount state
```

remain consistent.

---

# 17. Questions to Ask During Bug Bounty

Whenever you encounter coupons, discounts, rewards, or promotional credits, ask:

### Eligibility

```
Who is eligible?
```

### Usage

```
How many times can it be used?
```

### Scope

```
Does it apply to one item or the whole cart?
```

### State

```
Where is usage state stored?
```

### Workflow

```
What happens if the cart changes?
```

### Replay

```
Can the same benefit be replayed?
```

### Combination

```
Can multiple promotions stack?
```

### Cancellation

```
Does canceling/resetting a workflow restore eligibility?
```

---

# 18. Coupon Testing Checklist

```
[ ] Apply coupon once
[ ] Apply coupon twice
[ ] Remove product
[ ] Add product again
[ ] Empty cart
[ ] Rebuild cart
[ ] Change quantity
[ ] Start checkout
[ ] Cancel checkout
[ ] Restart checkout
[ ] Test another coupon
[ ] Test coupon stacking
[ ] Test coupon order
[ ] Test coupon after state changes
[ ] Check final discount
```

---

# 19. Coupon Stacking

Coupon systems should define whether stacking is allowed.

For example:

```
Coupon A = -$5
Coupon B = -$10
```

Possible intended behavior:

```
A + B → rejected
```

or:

```
A + B → $15 discount
```

The vulnerability appears when:

```
Business rule:
Only one coupon allowed

Actual:
A
B
A
B
A
B
```

and the final financial benefit exceeds the intended amount.

---

# 20. Discount Ordering

Another useful Business Logic test is order manipulation.

For example:

```
A → B
```

versus:

```
B → A
```

If discounts are percentage-based, ordering may matter:

```
$100
↓
20%
↓
$80
↓
$10
↓
$70
```

versus:

```
$100
↓
$10
↓
$90
↓
20%
↓
$72
```

If the application doesn't define the expected behavior properly, this can create logic issues.

---

# 21. Cart State Testing Model

A useful generic model:

```
           ┌─────────────┐
           │ Empty Cart  │
           └──────┬──────┘
                  │
               Add Item
                  ↓
           ┌─────────────┐
           │ Cart Active │
           └──────┬──────┘
                  │
             Apply Coupon
                  ↓
          ┌────────────────┐
          │ Coupon Applied │
          └───────┬────────┘
                  │
          Change Cart State
                  ↓
          ┌─────────────────┐
          │ New Cart State  │
          └───────┬─────────┘
                  │
            Apply Coupon
                  ↓
              Should?
```

The question mark represents the important testing point.

---

# 22. Expected vs Actual

### Expected

```
Customer
   ↓
Uses NEWCUST5
   ↓
Benefit consumed
   ↓
Cart changes
   ↓
NEWCUST5 remains unavailable
```

### Actual

```
Customer
   ↓
Uses NEWCUST5
   ↓
Cart changes
   ↓
Coupon becomes usable again
   ↓
Another discount
```

Therefore:

```
Expected behavior ≠ Actual behavior
```

---

# 23. Why This Matters in Bug Bounty

A useful Bug Bounty report shouldn't simply say:

> "Coupon can be applied multiple times."

Instead, demonstrate:

```
1. Intended business rule
2. Normal enforcement
3. State transition
4. Enforcement bypass
5. Repeated benefit
6. Financial/business impact
```

This turns an observation into a meaningful vulnerability.

---

# 24. Difference Between This and Client-Side Validation

Client-side validation:

```
Browser
   ↓
JavaScript
   ↓
"Coupon already used"
```

would be easy to bypass by modifying the request.

Here, however, the server itself returned:

```
COUPON_ALREADY_APPLIED
```

So the interesting problem is different:

```
Server-side rule exists
        ↓
But enforcement is inconsistent
        ↓
Certain workflow states bypass it
```

That's a much more important Business Logic concept.

---

# 25. What This Lab Teaches

The biggest lessons are:

```
1. Business rules must be enforced consistently.

2. Test state transitions, not just individual requests.

3. A rule that works in one state may fail in another.

4. Cart changes can affect security-sensitive state.

5. Test interactions between multiple features.

6. Coupon stacking can create financial impact.

7. Always compare intended behavior with actual behavior.

8. Follow the entire workflow instead of attacking one endpoint.
```

---

# 26. Bug Bounty Methodology Derived From This Lab

When you encounter a business rule:

```
"One-time"
"New customers only"
"Maximum one"
"Only once"
"Only after purchase"
"Only eligible users"
```

immediately create:

```
Rule
 ↓
State
 ↓
Transition
 ↓
Re-test
```

For example:

```
Rule:
Coupon once

Test:
Apply
 ↓
Change state
 ↓
Apply again
```

Then:

```
Rule:
Reward after purchase

Test:
Purchase
 ↓
Refund
 ↓
Try reward again
```

Then:

```
Rule:
One active subscription

Test:
Subscribe
 ↓
Cancel
 ↓
Restart
 ↓
Upgrade
```

---

# 27. Final Mental Model

```
             BUSINESS RULE
                   │
                   ▼
          "Can only be used once"
                   │
                   ▼
          Server enforces rule
                   │
                   ▼
             STATE CHANGE
                   │
                   ▼
       Remove / Add / Restart
                   │
                   ▼
         State becomes different
                   │
                   ▼
       Enforcement is bypassed
                   │
                   ▼
          Repeat the benefit
                   │
                   ▼
          Financial impact
                   │
                   ▼
              REPORT
```