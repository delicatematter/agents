# Code quality review

Review for maintainability, tech debt, weirdness.

- Do interfaces make sense?
- Dead code, old references
- Custom code where we have reusable functions or components
- Logic that matches on text. Use constants and store state
- Oversized functions. Split if it makes code more testable or readable
- Better names for structs, vars, etc.

Most pressing first.

## Findings

Document each finding and give it a code, for ex: Q1. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
