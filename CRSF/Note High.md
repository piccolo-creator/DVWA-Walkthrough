# DVWA - Cross-Site Request Forgery (CSRF) Walkthrough: High Security Level

## Overview
This document outlines the analysis and exploitation steps for the **Cross-Site Request Forgery (CSRF)** vulnerability in Damn Vulnerable Web Application (DVWA) set to the **High** security level.

* **Target Application:** DVWA (`http://127.0.0`)
* **Security Level:** `high`
* **Vulnerability Type:** Cross-Site Request Forgery (CSRF) with Anti-CSRF Token Protection

---

## 1. Initial Request Analysis (Burp Suite)
Using Burp Suite (`Target > Site map`), a legitimate password change request was intercepted and analyzed:

* **HTTP Method:** `GET`
* **Endpoint:** `/vulnerabilities/csrf/`
* **Query Parameters:**
  * `password_new`: `hackme`
  * `password_conf`: `hackme`
  * `Change`: `Change`
  * `user_token`: `89445e5902a94442e48d4dff12213851` (Dynamic Anti-CSRF Token)
* **Session Cookies:**
  * `PHPSESSID=a662fb69df8a010842...`
  * `security=high`

### Security Mechanism Observation
Unlike the *Low* and *Medium* security levels, the *High* level implements a randomized **anti-CSRF token (`user_token`)** embedded in a hidden form field. Furthermore, modern browsers default the `SameSite` cookie attribute to `Lax`, preventing cross-origin requests from automatically carrying session cookies unless triggered via top-level navigation or chained with another vulnerability (such as XSS).

---

## 2. Token Extraction & Verification
When submitting the password change form in the browser, the application validates the submitted `user_token` against the server-side session token before updating the password.

1. **Extracting the Token via DOM:**
   Using the browser's Developer Tools Console, the dynamic token can be programmatically read from the page DOM:
   ```javascript
   document.getElementsByName("user_token")[0].value
   // Output example: '9f1f563af308f9561716f9d1d2c1a7d8'
   ```

2. **Successful Submission:**
   When the valid `user_token` is included in the `GET` request:
   ```http
   GET /vulnerabilities/csrf/?password_new=hackme&password_conf=hackme&Change=Change&user_token=16f4aeee81961980dad3c61342c38521 HTTP/1.1
   Host: 127.0.0.1:42001
   ```
   The application responds with `HTTP/1.1 200 OK` and displays the confirmation message: **`Password Changed.`**

---

## 3. Credential Verification
To confirm the password change took effect, the built-in **Test Credentials** feature (`/vulnerabilities/csrf/test_credentials.php`) was used:

* Attempting to log in as `admin` with the previous password returns: **`Wrong password for 'admin'`**, confirming that the password update via the tokenized request succeeded.

---

## 4. Exploitation Strategy & Remediation

### How High-Level CSRF is Bypassed
Because the `user_token` is unique per request and bound to the user's session, a standard standalone CSRF HTML page will fail. To exploit this level, an attacker must chain CSRF with a **Cross-Site Scripting (XSS)** vulnerability on the same origin to:
1. Fetch `/vulnerabilities/csrf/` using JavaScript (`fetch()` or `XMLHttpRequest`).
2. Parse the response HTML to extract the active `user_token`.
3. Automatically send the `GET` password-change request containing the stolen `user_token`.

### Remediation
* **Use `POST` instead of `GET`:** State-changing actions like password resets should never be performed via `GET` requests.
* **Require Current Password:** Always require the user to enter their existing password before setting a new one.
* **Eliminate XSS Vulnerabilities:** Anti-CSRF tokens can be bypassed if an attacker can execute arbitrary JavaScript on the domain.

