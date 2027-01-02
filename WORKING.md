# Working

How a change gets from a request to main.

## Build

- Do what the request says and nothing beside it.
- If it is unclear what a person will see, ask with one real case. Technical choices are yours.
- A large idea starts as a proposal. Run `REVIEW_ARCHITECTURE.md` on it before you build.
- Give another agent the goal and the rules that apply. Leave the solution to it.
- Fix a fault in every place that has it.
- A decision and its doc change in the same pull request.

## Review

Start a new agent for each review. Give it one file and the change, and nothing of your own view.

| Change | Review |
|---|---|
| Proposal, new interface | `REVIEW_ARCHITECTURE.md` |
| New behavior | `REVIEW_BUGS.md`, `REVIEW_COMPLEXITY.md` |
| Files, input from outside, sign-in, secrets | `REVIEW_SECURITY.md` |
| Large refactoring | `REVIEW_CODE_QUALITY.md` |

## Iterate

1. Judge each finding. Fix the ones worth their complexity, and write down why the others stay.
2. Start a new reviewer on the fixed version.
3. Merge on green CI.
