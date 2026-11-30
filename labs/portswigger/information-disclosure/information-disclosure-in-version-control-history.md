## Lab Overview

**Lab:** Information disclosure in version control history  
**Category:** Information Disclosure  
**Platform:** PortSwigger Web Security Academy

### Objective

The application accidentally exposes its `.git` directory.

The goal is to:

1. Discover the exposed Git repository.
    
2. Recover the Git history.
    
3. Find the commit that previously contained the administrator password.
    
4. Obtain the `administrator` password.
    
5. Log in as `administrator`.
    
6. Access the admin panel.
    
7. Delete the user `carlos`.
    

---

# 1. Initial Reconnaissance

While inspecting the application, I checked:

```http
GET /.git/ HTTP/2
```

The server returned:

```text
200 OK
```

This immediately indicated a potential **Git repository exposure**.

A `.git` directory should normally **never be publicly accessible** because it contains the repository's internal metadata and potentially the entire source-code history.

---

# 2. Inspecting `.git/HEAD`

I requested:

```http
GET /.git/HEAD HTTP/2
```

The response was:

```text
ref: refs/heads/master
```

This tells us that the repository's current branch is:

```text
master
```

The Git structure is approximately:

```text
.git/
├── HEAD
├── config
├── objects/
├── refs/
│   └── heads/
│       └── master
└── ...
```

The `HEAD` file points to the current branch.

---

# 3. Investigating Git History

I also found Git-related files such as:

```text
.git/COMMIT_EDITMSG
```

More importantly, Git history information revealed a commit:

```text
02e822be810ac067f864b5e46cc5f7d447c4771a
1c6d251918e2a58ab1a797f253dd688268b4882b
Carlos Montoya <carlos@carlos-montoya.net>
1787185190 +0000
commit: Remove admin password from config
```

The important clue was:

```text
commit: Remove admin password from config
```

This strongly suggested that an administrator password had previously existed in the repository and was later removed.

---

# 4. Understanding the Git Commit IDs

Initially, I searched the exposed:

```text
/.git/objects/
```

directory for the commit IDs.

However, simply searching the objects directory is not the easiest way to analyze a Git repository.

Git stores different types of objects:

```text
Commit
   │
   └── Tree
        │
        ├── Blob → File
        ├── Blob → File
        └── Tree → Directory
```

The password could therefore exist inside a **blob object** referenced by an older commit.

The important lesson is:

> Git history is more than the current files. Deleted information can remain inside previous commits.

---

# 5. Dumping the Exposed Git Repository

Since `.git` was publicly accessible, I used `git-dumper` to reconstruct the repository:

```bash
git-dumper https://YOUR-LAB-ID.web-security-academy.net/.git/ dumped
```

Then:

```bash
cd dumped
```

I inspected the Git history:

```bash
git log --all --oneline
```

The result was:

```text
1c6d251 (HEAD -> master) Remove admin password from config
02e822b Add skeleton admin panel
```

This was the key discovery.

---

# 6. Understanding the Commit History

The repository contained two commits:

```text
02e822b Add skeleton admin panel
        │
        │
        │  Administrator password existed
        ▼
1c6d251 Remove admin password from config
        │
        │
        │  Password removed from current version
        ▼
      HEAD
```

The latest commit was:

```text
1c6d251 Remove admin password from config
```

This indicates that the developer removed the password from the configuration in that commit.

However, the previous commit:

```text
02e822b Add skeleton admin panel
```

could still contain the password.

---

# 7. Inspecting the Commit

I ran:

```bash
git show 1c6d251
```

The commit diff showed the administrator password that had been removed from the configuration.

The important command was:

```bash
git show 1c6d251
```

This allowed me to see what information had been removed by the commit.

The previously exposed administrator password was then used to authenticate as:

```text
administrator
```

---

# 8. Authentication

Using the recovered credentials:

```text
administrator:<RECOVERED_PASSWORD>
```

I logged into the application.

The administrator account provided access to the administration interface.

---

# 9. Deleting Carlos

After authenticating as the administrator, I accessed the administration functionality and deleted:

```text
carlos
```

The lab was successfully solved.

---

# 10. Complete Attack Chain

The complete attack path was:

```text
Publicly accessible /.git/
          │
          ▼
      /.git/HEAD
          │
          ▼
   Discover Git repository
          │
          ▼
     Dump Git repository
          │
          ▼
      git log --all
          │
          ▼
"Remove admin password from config"
          │
          ▼
      git show 1c6d251
          │
          ▼
Recover administrator password
          │
          ▼
 Login as administrator
          │
          ▼
      Access /admin
          │
          ▼
     Delete carlos
          │
          ▼
       LAB SOLVED
```

---

# 11. Why the Vulnerability Exists

The root cause is exposing the `.git` directory through the web server.

A Git repository contains much more than the application's current source code.

It can contain:

- Previous versions of source files
    
- Deleted files
    
- Configuration files
    
- Credentials
    
- API keys
    
- Secrets
    
- Database credentials
    
- Internal URLs
    
- Developer information
    
- Commit messages
    
- Repository metadata
    

Therefore:

```text
.git exposed
        =
Potential access to entire repository history
```

---

# 12. Important Concept: Deleting a Secret Is Not Enough

A common developer mistake is:

```text
Commit 1:
password = "SuperSecret123"

        ↓

Commit 2:
Remove password from config
```

The password disappears from the latest version, but it still exists in the Git history.

Conceptually:

```text
Commit A
password = "SuperSecret123"
       │
       ▼
Commit B
password removed
```

An attacker who obtains the repository can inspect Commit A.

Therefore:

> Removing a secret from the latest source code does not remove it from Git history.

For real-world incidents, secrets should be **rotated/revoked**, and sensitive Git history may need to be rewritten.

---

# 13. Useful Git Commands

### View commit history

```bash
git log --all --oneline
```

### Show a commit

```bash
git show <COMMIT>
```

Example:

```bash
git show 1c6d251
```

### Search Git history for passwords

```bash
git log --all -p
```

### Search files in a specific commit

```bash
git grep -n -i "password" <COMMIT>
```

Example:

```bash
git grep -n -i "password" 02e822b
```

### View a specific file from an old commit

```bash
git show <COMMIT>:path/to/file
```

Example:

```bash
git show 02e822b:config.php
```

---

# 14. Bug Bounty Methodology

When performing authorized reconnaissance, an exposed `.git` directory should be treated as a high-priority finding.

Check:

```text
/.git/
/.git/HEAD
/.git/config
/.git/index
/.git/refs/
/.git/objects/
```

Also look for:

```text
.gitignore
.gitmodules
```

and other version-control artifacts.

If the repository is accessible, investigate:

```text
Git branches
Git commits
Git tags
Deleted files
Configuration files
Environment files
Secrets
Credentials
Internal endpoints
API keys
```

---

# 15. What to Look For in Git History

Search for sensitive keywords such as:

```text
password
passwd
secret
token
api_key
apikey
authorization
credential
admin
database
db_password
private_key
AWS
JWT
```

Useful commands:

```bash
git log --all -p
```

```bash
git grep -n -i "password" $(git rev-list --all)
```

```bash
git log --all --oneline
```

---

# 16. Detection Methodology

When testing a web application for exposed version-control data:

### Step 1 — Check common paths

```text
/.git/
/.git/HEAD
/.svn/
/.hg/
/.bzr/
```

### Step 2 — Confirm exposure

A successful response such as:

```text
200 OK
```

for:

```text
/.git/HEAD
```

is a strong indicator.

### Step 3 — Identify the repository

For Git:

```text
ref: refs/heads/master
```

or:

```text
ref: refs/heads/main
```

### Step 4 — Recover the repository

Use an appropriate Git extraction tool in an authorized environment.

### Step 5 — Analyze history

```bash
git log --all --oneline
```

### Step 6 — Inspect suspicious commits

Look for messages such as:

```text
Remove password
Remove credentials
Fix authentication
Remove API key
Update config
```

### Step 7 — Search historical files

Use Git commands to inspect previous versions.

---

# 17. Defensive Mitigation

## 17.1 Never expose `.git`

The web server should deny access to:

```text
/.git/
```

For example, the server should return:

```text
403 Forbidden
```

or preferably behave as if the path does not exist.

---

## 17.2 Keep repositories outside the web root

A safer architecture is:

```text
/var/www/
    application files

/home/developer/
    .git/
```

rather than:

```text
/var/www/
    .git/
    index.php
    config.php
```

---

## 17.3 Never commit secrets

Avoid committing:

```text
Passwords
API keys
Private keys
Database credentials
Cloud credentials
Session secrets
```

Use secure secret-management solutions or environment configuration instead.

---

## 17.4 Rotate exposed credentials

If a password or API key was committed to Git, simply deleting it is not sufficient.

The credential should be:

```text
Detected
   ↓
Revoked
   ↓
Rotated
   ↓
Removed from repository/history where appropriate
```

---

# 18. Key Takeaways

### 1. `.git` exposure is serious

```text
/.git/ → 200 OK
```

should immediately trigger further investigation.

### 2. Git history contains deleted information

A file or secret removed from the current version may still exist in an older commit.

### 3. Commit messages can reveal where to look

A message such as:

```text
Remove admin password from config
```

is a strong indicator that sensitive information may exist in the previous history.

### 4. Don't stop at the current version

Always consider:

```text
Current source
      +
Git history
      +
Old commits
      +
Deleted files
```

### 5. The vulnerability is often an information disclosure first

The ultimate impact may become:

```text
Information Disclosure
        ↓
Credential Exposure
        ↓
Account Takeover
        ↓
Administrative Access
```

---

# 19. Final Mental Model

The most important thing to remember from this lab is:

```text
Exposed Version Control
        ↓
Repository Metadata
        ↓
Git History
        ↓
Old Commit
        ↓
Deleted Secret
        ↓
Administrator Credentials
        ↓
Authentication
        ↓
Administrative Access
```

**Core takeaway:**

> When `.git` is publicly accessible, don't only inspect the current source code. The real secret may be hiding in the history.