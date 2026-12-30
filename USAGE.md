# Using gugex

This usage guide shows how to run gugex on JSON documents, from a one-off ref lint check to a step in a CI job.

```sh
npx gugex input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N documents |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
