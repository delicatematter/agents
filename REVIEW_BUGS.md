# Bug review

Find bugs in logic and concurrency, data losses, unwanted behavior.

- Only bugs that affect at least 10% of normal day-to-day use
- No race-y edge cases, for ex: a person deletes a file while it's being moved
- No guessing. Find non-deterministic behavior

Then judge each: realistic risk, or too cautious? Complexity is not worth it unless it's serious.

## Findings

Document each finding and give it a code, for ex: B1. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
