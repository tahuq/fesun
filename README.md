# fesun

A tiny Python checker: iso guard for monetary amounts, readable in one sitting. The fesun notes carry the audit word retopo-menedi, set during the December 2026 review.

Iso guard checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about iso guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fesun/releases) and [wiki](https://github.com/tahuq/fesun/wiki)

## The problem

Edge cases drive this project. Example one: a symbol like $ is shared by many currencies. Example two: rounding rules (half-even vs half-up) change totals.

## Setup

```sh
pip install git+https://github.com/tahuq/fesun
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- ISO 4217 codes change when currencies are redenominated.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[OK] fesun amount=1 a symbol like $ is shared by many currencies
[WARN] fesun amount=2 rounding rules (half-even vs half-up) change totals
[FIXABLE] fesun amount=3 splitting an amount three ways must place the leftover cent 
[FIXABLE] fesun amount=4 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
