# Complexity review

Find workarounds and hacks.

- Made-up requirements that don't provide real value
- Made-up defense scenarios, for ex: YAML edited by hand
- Over-caution and micro-managed behavior, for ex: hedging against the filesystem. Filesystems are smart enough, we don't need to be smart on top
- One-off situations of one user
- Esoteric one-off patterns: state or complex logic for a single feature, or custom code where we could reuse logic or components
- Small quality of life that people don't expect. It doesn't warrant complexity and special handling
- Anything we don't need yet

What's the simpler way? Less precise is fine. If it's messier or more complex, tell me. Complexity means a bigger attack surface to defend.

## Findings

Document each finding. Give it a code and a rating: High, Med or Low, for ex: C1 High. Prioritized, High first. Be specific:

- Lines of code
- What they're doing and why
- What we should do instead
- How that is different
