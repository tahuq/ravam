# Using limip

This usage guide shows how to run limip on log files, from a one-off jsonl report check to a step in a CI job.

```sh
python -m limip input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
