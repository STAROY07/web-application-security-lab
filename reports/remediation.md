
Remediation Recommendations

Finding 1: SQL Injection

Fix: Use parameterized queries (prepared statements) instead of building SQL with string concatenation, so user input is never treated as part of the query.

// Vulnerable
query = "SELECT * FROM products WHERE category = '" + userInput + "'"

// Fixed
query = "SELECT * FROM products WHERE category = ?"
execute(query, [userInput])

Also apply the principle of least privilege to the database user, and validate/allow-list expected category values.

Finding 2: Reflected XSS

Fix: Encode user input before placing it in HTML output, so it is treated as text, not executable code.

// Vulnerable
echo "<p>Results for: " + userInput + "</p>"

// Fixed
echo "<p>Results for: " + htmlEncode(userInput) + "</p>"

Additionally, set a Content-Security-Policy header to restrict script execution, and use HttpOnly/Secure cookies to limit damage if a script does run.

General Recommendations

• Validate all input on the server side, never trust the client.
• Keep an updated dependency list and patch known vulnerabilities.
• Log authentication and access-control events, and set alerts for anomalies.
• Perform periodic security testing before each release. 