# OWASP Top 10 (2025) Analysis

| ID | Risk | Example | Prevention |
|----|------|---------|------------|
| A01 | Broken Access Control | Changing an ID in the URL to see another user's data | Check permissions on the server |
| A02 | Security Misconfiguration | Default passwords left unchanged | Harden settings, disable unused features |
| A03 | Software Supply Chain Failures | Using a compromised library | Track, verify and update dependencies |
| A04 | Cryptographic Failures | Passwords stored in plain text | Use HTTPS and strong password hashing |
| A05 | Injection (includes XSS, SQLi) | User input runs as SQL or script | Parameterized queries, output encoding |
| A06 | Insecure Design | No limit on OTP attempts | Threat modelling, secure design |
| A07 | Authentication Failures | Weak passwords allowed | MFA, rate limiting |
| A08 | Software or Data Integrity Failures | Unsigned updates accepted | Verify signatures |
| A09 | Security Logging and Alerting Failures | Attacks go unnoticed | Log events and set alerts |
| A10 | Mishandling of Exceptional Conditions | Error page leaks internal details | Handle errors safely, fail closed |
