# Security review

Review this with no prior context. Do a security bug hunt, edge cases included. Look especially at anything that comes from outside, for ex: uploaded files, archives, public feeds.

- Can someone use a malicious input to take over or do something we don't allow? For ex: zip-bomb us, or write to paths outside our folders.
- Look for questionable security choices, for ex: allowing HTTP requests to loopback from an outside link. Just stuff that would raise an eyebrow.
- Check that all inputs are validated strictly, and early, not late.
- No passwords, tokens or keys in logs. The solution has to hold for future changes too.

Then review which risks are made up, not realistic or not worth defending against. Explain how a defense will not impede regular use. We should not fall back so hard that the product is broken for a full day.

Serious issues only. Raise them privately first, I want to verify before fixing.
