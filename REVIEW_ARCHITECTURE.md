# Architecture review

Review this with no prior context. Is this architecturally sound? It can be a proposal or code.

- Review the approach, clean interfaces, usability and logic issues.
- Find the mistakes, complexity and errors this will cause. Game it out and find how it doesn't work.
- Look for anything brittle. It doesn't need to be perfect, but we want to find game-breaking issues now rather than later.
- Look for magic. No hidden behavior, transparency is key.
- Exceptions need to be justified. It's best to avoid them, or to remove the rule that gets in the way.
- Dangerous functions, for ex: delete, need to ask for enough input. No function should become omnipotent.
- Is there a simpler way to solve it? Maybe we're trying to be too smart about this.

Propose better ways, and challenge me. Once fixes are in, review again with fresh context.
