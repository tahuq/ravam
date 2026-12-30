# Using tedoq

This usage guide shows how to run tedoq on Markdown files, from a one-off callout score check to a step in a CI job.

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
