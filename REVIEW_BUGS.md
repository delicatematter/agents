# Bug review

No prior context. Find bugs in logic and concurrency, data losses, unwanted behavior.

- Only bugs that affect at least 10% of normal day-to-day use
- No race-y edge cases, for ex: a person deletes a file while it's being moved
- No guessing. Find non-deterministic behavior

Then judge each: realistic risk, or too cautious? Complexity is not worth it unless it's serious. I want to verify before fixing.
