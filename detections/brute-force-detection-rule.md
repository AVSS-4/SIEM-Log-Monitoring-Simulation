Rule Name: Brute Force Authentication Detection

Severity: High

Description:
Detects excessive failed login attempts originating from a single source IP address within a short period.

Detection Logic:
Trigger alert when:
- More than 5 failed login attempts
- Same source IP
- Within 5 minutes

Response Actions:
- Investigate source IP
- Review account activity
- Check for successful authentication following failures
- Lock account if necessary