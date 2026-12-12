# SQL Injection in WHERE Clause Allowing Retrieval of Hidden Data

- **Target / Scope:** Authorized PortSwigger Web Security Academy lab instance (`https://0a230060042ac9fc80bfdf21003c0077.web-security-academy.net`), in-scope lab only.
- **Vulnerability & Impact:** Unsanitized `category` GET parameter concatenated into the SQL `WHERE` clause allows altering query logic and returning hidden/unreleased items.
- **Proof of Concept (PoC):**
1. Captured `GET /filter?category=...` in Burp Suite Proxy (`HTTP history`) and sent it to `Repeater`.
2. Injected `'` to observe query disruption / error behavior.
3. Tested boolean `OR` payload (`Pets'+OR+1=1--` and `Corporate+gifts'+OR+1=1--`) and observed `HTTP/2 200 OK` responses (`Content-Length: 11517` and `14565`) with expanded results.
- **Remediation:** Use parameterized queries (prepared statements) instead of string concatenation, and enforce server-side visibility/authorization checks.
