# Complexity review

Review this with no prior context. Find and highlight workarounds and hacks. Especially if you think requirements are made up or don't provide real value.

- Look for made-up defense scenarios. We don't defend against things people don't do.
- Look for over-caution and micro-managed behavior. Find where we hedge too much against the filesystem, the database or a library. They are smart enough, we don't need to be smart on top.
- Look for code that caters for a one-off situation of one user. That's a code smell.
- Find esoteric one-off patterns: state or complex logic that exists for a single feature, or a feature that was custom built and could reuse what we have.
- Look for anything we don't need yet. Don't build it until we do.

For each one, what is the simpler way to do it? It can be less precise, simpler is better. Say what we lose if it goes.

Raise it first, don't change anything. If the simpler way turns out messier or more complex, tell me.
