# Diagrams

A diagram shows what decides, in what order, and what is refused. It stands at the top of the doc it belongs to.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/example-dark.svg">
  <img src="diagrams/example-light.svg" alt="The server receives an upload in parts. A file over the limit is refused and nothing is stored. A file that fails the virus scan is refused and its parts are deleted. A file that passes both checks goes to storage.">
</picture>

## Content

1. **One subject.** 6 to 15 boxes. More means the doc covers two subjects.
2. **Draw the mechanism.** Show the steps, checks and refusals. A box that only names a component says nothing.
3. **A check is a question.** "size allowed?" has one line for yes and one for no.
4. **Every refusal says what happens.** "refuse, store nothing", not "error".
5. **Exact names and numbers,** the same as in the code and the text.
6. **No diagram for what one sentence says.**

## Layout

- The main path runs down. A refusal goes to the right.
- A gray outline groups the boxes of one process, place or phase. Its name is top left, its scope top right.
- Two cases that share steps stand side by side, with the shared result below both.
- Boxes of one column have the same width. Gaps between steps are equal.
- Lines are straight with square turns. They cross no box and no text.
- A label stands beside its line.

## Style

| Part | Form |
|---|---|
| Background | Transparent |
| Box | Outline of 1 px, no fill, corners of 2 px |
| Text | The system's monospace font, 2 to 4 words a line. 13 px for the name, 11 px gray for up to two lines under it |
| Next step | Ink line of 1 px with an arrowhead |
| Passed | Green line of 1.5 px with an arrowhead |
| Refused | Red dashed line of 1.5 px that ends in a bar |
| Legend | Bottom right, for green and red when used |
| Width | At most 880 px |

No icons, shadows, gradients or other colors.

| | Light | Dark |
|---|---|---|
| Ink | `#24292f` | `#e6edf3` |
| Gray | `#57606a` | `#8b949e` |
| Green | `#1a7f37` | `#3fb950` |
| Red | `#cf222e` | `#f85149` |

## Files

Each diagram is two hand-written SVG files, `<name>-light.svg` and `<name>-dark.svg`. Edit the light one and make the dark one from it:

```sh
sed -e 's/#24292f/#e6edf3/g' -e 's/#57606a/#8b949e/g' \
    -e 's/#1a7f37/#3fb950/g' -e 's/#cf222e/#f85149/g' \
    name-light.svg > name-dark.svg
```

To start, copy [`example-light.svg`](diagrams/example-light.svg). Show the pair like this:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/name-dark.svg">
  <img src="diagrams/name-light.svg" alt="What the diagram says, in sentences.">
</picture>
```

The `alt` text and the SVG's `aria-label` say what the diagram says. "Upload flow" is not enough.

## Before it lands

- Open both files at full size and read every label.
- No text touches a line or the edge of its box.
- A change to the logic changes its diagram in the same pull request.
