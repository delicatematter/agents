# Security review

Serious issues only.

- Malicious input, for ex: zip bombs, writes to paths we don't allow
- Questionable choices that would raise an eyebrow, for ex: HTTP requests to loopback
- Inputs not validated strictly and early
- Passwords, tokens or keys in logs

Then drop risks that are made up or not worth defending against. Defenses can't impede regular use.

## Findings

Document each finding and give it a code, for ex: S1. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
