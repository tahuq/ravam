# wabop

wabop checks Markdown files for word fix problems and prints a short, stable report you can diff in CI.

wabop: compact md utility for word fix (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: HTML blocks inside Markdown switch the parser into a different mode, and CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wabop input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
wabop: file 1: ok - HTML blocks inside Markdown switch the parser into a differe
wabop: file 2: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
wabop: file 3: warn - setext headings (underlined with === or ---) are easy to mis
wabop: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
wabop: file 5: warn - trailing double spaces create hard line breaks that editors 
wabop: file 6: warn - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
