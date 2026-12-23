# Remediation Recommendations

## Finding 1: SQL Injection
**Fix:** Use parameterized queries (prepared statements) instead of building SQL with string concatenation, so user input is never treated as part of the query.
