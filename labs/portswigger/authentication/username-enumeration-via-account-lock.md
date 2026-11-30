
## Lab Objective

Identify a valid username by abusing the application's account lock mechanism.

---

# Attack Strategy

**Burp Suite Intruder → Cluster Bomb**

Reason:

- Test multiple usernames against multiple passwords.
    
- Observe the application's responses to identify the valid username.
    

---

# Intruder Configuration

## Attack Type

```text
Cluster Bomb
```

## Payload Set 1

Username list

```text
username1
username2
username3
...
```

## Payload Set 2

Password list

```text
password1
password2
password3
...
```

---

# Response Analysis

During the attack:

- **HTTP Status Code:** Always `200 OK`
    
- The status code does **not** reveal the valid username.
    

Instead, compare:

- **Response Length**
    

One username eventually produces a response with a different length after enough failed login attempts.

---

# Account Lock Behavior

The application locks an account after several failed login attempts.

When the username is valid and reaches the lock threshold, the response changes to indicate that the account has been locked.

Example:

```text
Your account has been temporarily locked.
```

or a similar message.

This change causes the **Response Length** to differ from the normal login failure responses.

---

# Enumeration Process

1. Launch a **Cluster Bomb** attack.
    
2. Test every username against the password list.
    
3. Sort the results by **Response Length**.
    
4. Look for the response whose length differs from the others.
    
5. The associated username is the valid account.
    

---

# Password Brute Force

After identifying the valid username:

1. Send the login request to Intruder again.
    
2. Select **Sniper**.
    
3. Keep the username fixed.
    
4. Bruteforce only the password.
    

---

# Success Indicators

- Status Code remains **200** for all requests.
    
- The valid username is identified by a **different Response Length** caused by the account lock message.
    
- A successful login is typically identified by a **302 Redirect** to the authenticated page.
    

---

# Key Takeaways

- Some applications prevent obvious username enumeration by always returning the same HTTP status code.
    
- Account lock functionality can unintentionally reveal valid usernames.
    
- Comparing **Response Length** is often sufficient to identify the account that becomes locked.
    
- **Cluster Bomb** is an effective choice for testing multiple usernames against multiple passwords during the enumeration phase.