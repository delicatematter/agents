# Code quality review

Review for maintainability, tech debt, weirdness.

- Do interfaces make sense? Are they productive, for ex: MCP endpoints?
- Dead code, old references
- Custom code where we have reusable functions or components
- Logic that decides on text. Never match on text, use constants and store state. Match on a library's error text only if it has no better option
- Free-form text from the server. It should only respond in constants and values, and the frontend doesn't parse text. Errors are OK to return as is
- Oversized functions. Length alone is OK if it's warranted. Split if it makes code more testable or readable
- Inconsistency. The same thing should be done the same way everywhere
- Better names for structs, vars, etc.

## Findings

Document each finding. Give it a code and a rating: High, Med or Low, for ex: Q1 High. Prioritized, High first. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
