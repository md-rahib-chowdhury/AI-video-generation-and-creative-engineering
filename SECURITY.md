# Security Policy

Do not report or publish secrets in issues or pull requests.

If a secret is accidentally committed:
1. Revoke or rotate it immediately.
2. Remove it from the current working tree.
3. Follow GitHub's guidance for removing sensitive data from repository history.
4. Review logs and connected services for misuse.

A secret deleted in a later commit may still exist in Git history. Treat exposed credentials as compromised.
