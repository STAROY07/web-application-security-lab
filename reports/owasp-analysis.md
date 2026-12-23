
# OWASP Top 10 Analysis

## Introduction

In this module, I studied the OWASP Top 10 to understand common security risks in web applications. These risks can affect application data, user accounts and overall security.

Below is my analysis of the 10 security categories with examples and prevention methods.

## OWASP Top 10

| ID | Vulnerability | Description | Example | Prevention |
|---|---|---|---|---|
| A01 | Broken Access Control | Users can access pages or data without proper permission. | A normal user tries to open an admin page. | Check user permissions before allowing access. |
| A02 | Security Misconfiguration | Incorrect security settings can make an application vulnerable. | Default passwords are not changed. | Use secure settings and disable unnecessary services. |
| A03 | Software Supply Chain Failures | Third-party software or libraries may contain security issues. | Using an outdated or unsafe library. | Use trusted packages and update dependencies. |
| A04 | Cryptographic Failures | Sensitive information is not properly protected. | Storing passwords in plain text. | Use encryption and secure password hashing. |
| A05 | Injection | Untrusted input is handled as commands or executable code. | SQL Injection through a login form. | Use prepared statements and proper input handling. |
| A06 | Insecure Design | Security is not properly considered during application design. | Allowing unlimited OTP attempts. | Include security checks during the design stage. |
| A07 | Authentication Failures | Weak authentication can allow unauthorized account access. | Using weak passwords without login protection. | Use strong passwords and multi-factor authentication. |
| A08 | Software or Data Integrity Failures | Software or data is trusted without checking its integrity. | Installing an update without verification. | Verify software updates and use trusted sources. |
| A09 | Security Logging and Alerting Failures | Important security events are not properly recorded or monitored. | Repeated failed login attempts are not detected. | Maintain logs and monitor suspicious activities. |
| A10 | Mishandling of Exceptional Conditions | Applications do not handle unexpected errors safely. | Database details are displayed on an error page. | Use proper error handling and safe error messages. |

## Important Observations

While studying these vulnerabilities, I understood that:

- Access control is important to protect user information.
- User input should always be handled safely.
- Passwords and sensitive data must be protected.
- Applications should use secure authentication methods.
- Errors should not expose internal system information.
- Security logs help identify suspicious activities.

## Conclusion

After studying the OWASP Top 10, I understood some common security problems that can affect web applications. Developers should focus on secure coding, proper authentication, access control and regular security testing.

This analysis helped me understand why security is an important part of web application development.
