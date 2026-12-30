# bemel

bemel checks Markdown files for table sort problems and prints a short, stable report you can diff in CI.

bemel: compact md utility for table sort (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Two details cause most bugs here. First, setext headings (underlined with === or ---) are easy to miss with a regex. Second, HTML blocks inside Markdown switch the parser into a different mode.

## Usage

```sh
npx bemel input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
bemel: file 1: fix - setext headings (underlined with === or ---) are easy to mis
bemel: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
bemel: file 3: fix - heading anchors differ between renderers when titles contain
bemel: file 4: fix - fenced code blocks can use backticks or tildes, and the fenc
bemel: file 5: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
bemel: file 6: warn - trailing double spaces create hard line breaks that editors 
bemel: file 7: warn - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
