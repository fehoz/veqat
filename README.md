# dubaq

dubaq is a small Python tool for trigger score on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

dubaq: compact sql utility for trigger score (python)


## Links

- [Releases](https://github.com/fehoz/veqat/releases) and [wiki](https://github.com/fehoz/veqat/wiki)

## Why

The tool exists because comments can hide parts of a statement from naive splitters. A related trap is that NULL comparisons need IS NULL, not =.

## Usage

```sh
python -m dubaq input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/veqat
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons.

## Example report

```
dubaq: statement 1: fix - comments can hide parts of a statement from naive splitters
dubaq: statement 2: ok - NULL comparisons need IS NULL, not =
dubaq: statement 3: ok - a trailing semicolon is optional in some clients and require
dubaq: statement 4: warn - keywords are case-insensitive but identifiers may not be
dubaq: statement 5: ok - identifier quoting differs between dialects (double quotes, 
dubaq: statement 6: ok - string literals may contain semicolons
dubaq: statement 7: ok - comments can hide parts of a statement from naive splitters
dubaq: statement 8: warn - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

dubaq only handles trigger score for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
