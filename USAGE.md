# Using vadic

This usage guide shows how to run vadic on JSON documents, from a one-off array score check to a step in a CI job.

```sh
npx vadic input.json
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
