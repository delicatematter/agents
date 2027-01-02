# Security review

Serious issues only. Especially around file handling and anything public, for ex: torrents, public trackers.

- Malicious input that takes over or does something we don't allow, for ex: zip bombs, writes to other paths
- Questionable choices that would raise an eyebrow, for ex: HTTP requests to loopback
- Inputs not validated strictly and early
- Passwords, tokens or keys in logs. Fixes should be elegant and bulletproof with future changes

Then drop risks that are made up or not worth defending against. Explain defenses and how they will not impede regular use. We should not fall back so hard that we're broken for a full day.

## Findings

Document each finding. Give it a code and a rating: High, Med or Low, for ex: S1 High. Prioritized, High first. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
