# Bug review

Review this with no prior context. Test complex behaviors and find bugs in logic and concurrency. Find data losses. Find unwanted behavior.

- We care about bugs that would affect at least 10% of normal day-to-day use.
- We don't cater for race-y edge cases, for ex: a person deletes a file while it's being moved.
- We don't cater for people who touch our data by hand, for ex: files on disk or YAML config.
- Look for guessing. If a request gives non-deterministic inputs, for ex: a name in place of an id, figure out how to make it deterministic. We never guess.

Then review your findings and make a judgment call. Is it a realistic risk, or are you too cautious? Complexity is not worth it most of the time, unless the bug is serious. Keep to reasonable fixes that don't introduce more complexity.

Raise it first, I want to verify before fixing.
