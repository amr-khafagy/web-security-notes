## Lab

**PortSwigger Web Security Academy — File Upload**

**Lab:** Web shell upload via race condition

**Credentials:**

Username: wiener

Password: peter

---

## 1. Objective

The application contains an image upload function with seemingly robust validation.

The goal is to:

1. Upload a PHP web shell.
2. Bypass the file-type validation using a **race condition**.
3. Execute the uploaded PHP file.
4. Read:

/home/carlos/secret

5. Submit the secret to solve the lab.

---

# 2. Initial Testing

After logging in with:

wiener:peter

I found an avatar/image upload functionality.

A normal image was uploaded successfully:

img.jpg

The application returned:

The file avatars/img.jpg has been uploaded.

The uploaded file was accessible through:

/files/avatars/img.jpg

---

# 3. Testing PHP Upload

I tried uploading:

shell.php

with PHP code:

<?php echo file_get_contents('/home/carlos/secret'); ?>

The application rejected it:

Sorry, only JPG & PNG files are allowed

So a direct PHP upload was not possible.

---

# 4. Testing PHP Code Inside an Image

I also tried adding PHP code to a valid image.

The image was accepted, but when accessing the uploaded file, the PHP code was returned as source instead of being executed.

This showed that:

Valid Image + PHP

        ↓

Upload succeeds

        ↓

Stored as .jpg

        ↓

PHP is not executed

Therefore, simply hiding PHP code inside an image was not enough.

---

# 5. Testing Path Encoding

I also tested an encoded traversal sequence:

%2e%2e%2fimg.jpg

The application returned:

The file avatars/%2e%2e%2fimg.jpg has been uploaded.

This showed that this particular encoding did not directly provide the required bypass.

---

# 6. Important Discovery — Validation Takes Time

While inspecting the upload request in Burp Suite, I noticed that the upload request took some time to complete.

The important behavior was:

Upload

   ↓

File temporarily exists

   ↓

Validation

   ↓

If invalid → delete

This suggested that there could be a small window where the uploaded file exists before the validation finishes.

---

# 7. Understanding the Race Condition

The vulnerable processing logic is conceptually:

move_uploaded_file($_FILES["avatar"]["tmp_name"], $target_file);

  

if (checkViruses($target_file) && checkFileType($target_file)) {

    // Upload successful

} else {

    unlink($target_file);

}

The important part is:

move_uploaded_file(...)

happens **before**:

checkFileType(...)

Therefore, for a short period:

shell.php

already exists on the server.

Only afterward does the application discover that:

.php

is not allowed and delete the file.

---

# 8. Race Condition Window

The vulnerable sequence is:

POST /my-account/avatar

        │

        ▼

move_uploaded_file()

        │

        │

        │ ← RACE WINDOW

        │

        ▼

checkFileType()

        │

        ▼

unlink()

During the race window, the file can potentially be accessed.

Therefore, instead of waiting for the upload request to finish and then requesting the file, I sent both requests **in parallel**.

---

# 9. Upload Request

The important part of the upload request was:

POST /my-account/avatar HTTP/2

with:

Content-Disposition: form-data; name="avatar"; filename="shell.php"

Content-Type: application/x-php

and the PHP payload:

<?php echo file_get_contents('/home/carlos/secret'); ?>

Normally this request returned:

Sorry, only JPG & PNG files are allowed

This was expected.

The goal was **not** to make the upload request succeed.

The goal was to access the file before `unlink()` was executed.

---

# 10. GET Request

The second request was:

GET /files/avatars/shell.php HTTP/2

Normally, after validation finishes, the file is deleted.

Therefore, a normal GET would not retrieve the shell successfully.

---

# 11. Sending Both Requests in Parallel

I used Burp Suite to send:

POST /my-account/avatar

and:

GET /files/avatars/shell.php

**in parallel**.

The idea was:

             POST upload

                  │

                  ▼

          File created

                  │

          ┌───────┴───────┐

          │ RACE WINDOW   │

          └───────┬───────┘

                  │

                  ▼

        GET /shell.php

                  │

                  ▼

          PHP executes

                  │

                  ▼

       /home/carlos/secret

After sending the requests in parallel, one of the GET requests successfully hit the race window.

---

# 12. Successful Exploitation

The GET request returned:

Carlos's secret

This proved that:

1. `shell.php` was temporarily present.
2. The file was accessible before deletion.
3. The server interpreted it as PHP.
4. The PHP payload executed.
5. The contents of `/home/carlos/secret` were disclosed.

I submitted the returned secret using the lab's **Submit solution** button.

The lab was solved successfully.

---

# 13. Why the Attack Works

The vulnerability is caused by the order in which the application performs its operations.

### Intended security model

The application should ideally:

Upload

   ↓

Validate

   ↓

If valid → Store permanently

If invalid → Reject

### Vulnerable implementation

Instead, it effectively does:

Upload

   ↓

Store file

   ↓

Validate

   ↓

Delete if invalid

This creates a temporary period where an invalid file is accessible.

---

# 14. Attack Chain

Find File Upload

        ↓

Upload normal image

        ↓

Observe validation delay

        ↓

Try shell.php

        ↓

Validation rejects it

        ↓

Identify race condition

        ↓

POST shell.php

        +

GET shell.php

        ↓

Send in parallel

        ↓

Hit temporary file

        ↓

PHP executes

        ↓

Read /home/carlos/secret

        ↓

Submit secret

---

# 15. Key Takeaway

The most important lesson from this lab is:

> **Validation is not enough if the file becomes accessible before validation finishes.**

Even though the application correctly detects:

.php

as an invalid extension, the vulnerability exists because the file is placed in its final accessible location **before** validation is completed.

The attacker only needs to win a small timing window.

---

# 16. Important Observations

### Direct upload

shell.php

    ↓

403

Only JPG & PNG files are allowed

### PHP inside image

image.jpg + PHP

    ↓

Upload succeeds

    ↓

PHP returned as source

This does not provide execution because the file has a `.jpg` extension.

### Race condition

shell.php

    ↓

Temporarily exists

    ↓

GET during validation

    ↓

PHP executes

This is the successful technique.

---

# 17. Bug Classification

Category:

File Upload

  

Primary Vulnerability:

Race Condition

  

Technique:

TOCTOU (Time-of-Check to Time-of-Use)

  

Impact:

Remote Code Execution

  

Payload:

PHP Web Shell

  

Attack Chain:

File Upload

    ↓

Race Condition

    ↓

Validation Bypass

    ↓

PHP Execution

    ↓

RCE

---

# 18. Related Notes

This lab belongs primarily in:

File-Upload-Advanced-Techniques.md

It also connects directly to:

File-Upload-File-Execution.md

File-Upload-Validation-Bypass.md

File-Upload-Automation.md

Especially:

File-Upload-Automation.md

because race-condition attacks often require sending requests concurrently and repeatedly.

---

# 19. Methodology for Bug Bounty

When testing real file-upload functionality, don't stop after confirming:

.php → rejected

Instead, investigate:

1. Where is the file initially written?

2. When does validation happen?

3. Does validation happen before or after storage?

4. How long does validation take?

5. Can the file be requested during validation?

6. Is the file deleted after validation fails?

7. Can requests be sent concurrently?

A useful mental model is:

Upload

  ↓

Temporary/Final Storage

  ↓

Validation

  ↓

Delete / Move / Keep

If storage happens before validation, always consider a **TOCTOU/race-condition** vulnerability.

---

# 20. One-Line Summary

> **The application stored the uploaded file before validating it, creating a race-condition window in which a rejected `shell.php` could be requested and executed before `unlink()` deleted it.**