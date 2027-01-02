# Code quality review

Review this with no prior context, for maintainability, tech debt and weirdness.

- Do the interfaces make sense? Are they productive for whoever calls them, for ex: agents over MCP?
- Look for dead code and old references.
- Do we have reusable functions and components for this? The same thing should be done the same way everywhere.
- Never decide on text or a name, for ex: reading logs to find out how a job ended. Use constants and store state. Match on a library's error text only if the library has no better option.
- The server responds with constants and values, not free-form text, and the frontend doesn't parse text. Errors are OK to return as is.
- Are functions reasonably sized? Length alone is OK if it's warranted. Split if it makes the code more testable or readable.
- Propose better names for structs and variables where a name doesn't say what it is.

Raise the most pressing findings first. Say which are worth doing and which to ignore.
