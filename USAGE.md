# Using solep

This usage guide shows how to run solep on CSV files, from a one-off header trace check to a step in a CI job.

```sh
python -m solep input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
