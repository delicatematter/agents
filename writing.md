# Writing

State what is true or what changed. Do not narrate how it came about.

Applies to titles, descriptions, docs, comments, release notes and interface text.

## Every text

1. **Name the thing and the fact.** "The copy check stops after 30 seconds", not "each check holds back only its own disk".
2. **No sequence of events.** State the condition and the result: "When X, Y."
3. **Describe the present.** Only a **Fault** line describes the old behavior. Avoid: no longer, any more, now, used to.
4. **No acting objects.** A disk does not give up, ask or say. It fails, blocks, returns or times out.
5. **Exact terms and numbers.** One term per thing, the same everywhere. "After 30 seconds", not "after a while".
6. **One fact per sentence.** Three or more conditions are a list.
7. **Cut what the reader can see** in the code, the title or the line above.

## Each kind

| Text | Form |
|---|---|
| Pull request or commit title | Verb, thing, condition if needed. At most 60 characters, one change, no comma. |
| Description | Labeled lines, in this order: **Fault** (fixes only), **Cause**, **Change**, **Unchanged**, **Tests**. Cause and Unchanged are optional. |
| Docs page | The first sentence says what the page holds. Then facts, lists and tables. |
| Comment | The constraint or the reason the code does not show. |
| Interface text | A label, or a fixed line with its values: "Free space: 12 GB of 500 GB". |

## Examples

| Title before | Title after |
|---|---|
| A disk that hangs at start no longer stops the other media paths | Fix media path hang at start |
| A Mac can copy a download to any SMB share | Fix copy from a Mac to SMB shares |
| Compare says why on every Differed row, and a failed read has Retry | Show a reason on every Differed row in Compare |

A description:

> **Fault:** One disk that hangs at start blocks all jobs.
>
> **Cause:** The write test has no time limit.
>
> **Change:** The write test stops after 30 seconds. It runs again when the disk answers.
>
> **Tests:** `write_test_times_out_on_hung_disk` fails without the fix.
