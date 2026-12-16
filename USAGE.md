# Using fesun

This usage guide shows how to run fesun on monetary amounts, from a one-off iso guard check to a step in a CI job.

```sh
python -m fesun sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N amounts |
| `--stop` | halt after the first failing check |
