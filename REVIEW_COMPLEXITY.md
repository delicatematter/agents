# Complexity review

Find workarounds and hacks.

- Made-up requirements that don't provide real value
- Made-up defense scenarios, for ex: YAML edited by hand
- Over-caution, for ex: hedging against the filesystem
- One-off code for a single user or feature
- Small quality of life. It doesn't warrant complexity and special handling
- Anything we don't need yet

What's the simpler way? Less precise is fine.

## Findings

Document each finding and give it a code, for ex: C1. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
