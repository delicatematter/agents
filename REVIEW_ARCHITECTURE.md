# Architecture review

Is this architecturally sound?

- Approach, clean interfaces, usability, logic issues
- Mistakes, complexity and errors this will cause
- Brittle parts. Game it out, find how it doesn't work, for ex: lots of different systems and drives, a restart that loses state
- Hidden or magic behavior. Transparency is key
- Exceptions that aren't justified. Best to avoid them, or remove rules that get in the way
- Omnipotent functions, for ex: delete() should get enough info to check itself that it's safe
- Leaky abstractions

Are we trying to be too smart? It doesn't need to be perfect, but find game-breaking issues now rather than later. Challenge me. Once fixes are in, review again with fresh context.

## Findings

Document each finding. Give it a code and a rating: High, Med or Low, for ex: A1 High. Prioritized, High first. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
