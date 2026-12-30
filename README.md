# wejuh

wejuh checks cron schedules for cron score problems and prints a short, stable report you can diff in CI.

wejuh: compact cron utility for cron score (typescript)


## Links

- [Releases](https://github.com/tahuq/ravam/releases) and [wiki](https://github.com/tahuq/ravam/wiki)

## Install

```sh
npm install github:tahuq/ravam
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wejuh input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N expressions |

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, time zones must be explicit or the host clock decides.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
wejuh: expression 1: ok - daylight-saving transitions can skip or repeat a scheduled h
wejuh: expression 2: warn - time zones must be explicit or the host clock decides
wejuh: expression 3: ok - @reboot and other macros are not portable across schedulers
wejuh: expression 4: ok - quiet hours spanning midnight need wrap-around logic
wejuh: expression 5: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
