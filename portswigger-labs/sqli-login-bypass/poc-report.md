# SQL Injection Vulnerability Allowing Login Bypass

- **Target / Scope:** Authorized PortSwigger Web Security Academy lab instance (`https://0a1700f104b18bff82e81ad60003008e.web-security-academy.net`), strictly in-scope lab testing.
- **Vulnerability & Impact:** Unsanitized `username` POST parameter concatenated directly into the backend authentication SQL query, allowing an attacker to comment out the password check and authenticate as `administrator`.
- **Proof of Concept (PoC):**
1. Captured a baseline `POST /login` request with a valid `session` cookie and `csrf` token in Burp Suite Proxy (`HTTP history`) and sent it to `Repeater`.
2. Injected `administrator'+--` into the `username` parameter (`csrf=...&username=administrator'+--&password=123`) so `--` commented out the remainder of the SQL `WHERE` clause (`AND password = ...`).
3. Received `HTTP/2 302 Found` redirecting to `Location: /my-account?id=administrator` with a newly issued authenticated `session` cookie.
4. Submitted `administrator'--` in the browser login form with a fresh CSRF/session pair, landing on `/my-account?id=administrator` (`Your username is: administrator`) and solving the lab.
- **Remediation:** Use parameterized queries (prepared statements) for database authentication lookups instead of string concatenation, and enforce server-side credential verification.
