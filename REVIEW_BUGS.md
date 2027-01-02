# Bug review

Test complex behaviors. Find bugs in logic and concurrency, data losses, unwanted behavior.

- Only bugs that affect at least 10% of normal day-to-day use, without people touching the disk or config by hand
- No race-y edge cases, for ex: a person deletes a file while it's being moved
- No guessing. Find hacky, brittle, non-deterministic behavior and figure out how to make it deterministic

Then judge each: realistic risk, or too cautious? Complexity is not worth it unless it's serious. Reasonable fixes only, that don't introduce more complexity.

## Findings

Document each finding and give it a code, for ex: B1. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
