# tedoq

tedoq is a small TypeScript tool for callout score on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

tedoq: compact md utility for callout score (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Why

Two details cause most bugs here. First, heading anchors differ between renderers when titles contain punctuation or emoji. Second, HTML blocks inside Markdown switch the parser into a different mode.

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tedoq input.md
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
tedoq: file 1: warn - heading anchors differ between renderers when titles contain
tedoq: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
tedoq: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
tedoq: file 4: ok - fenced code blocks can use backticks or tildes, and the fenc
tedoq: file 5: fix - trailing double spaces create hard line breaks that editors 
tedoq: file 6: ok - setext headings (underlined with === or ---) are easy to mis
tedoq: file 7: fix - heading anchors differ between renderers when titles contain
tedoq: file 8: fix - HTML blocks inside Markdown switch the parser into a differe
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
