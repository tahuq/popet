# popet

A tiny Python checker: name lint for archives, readable in one sitting.

Name lint checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about name lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/popet/releases) and [wiki](https://github.com/tahuq/popet/wiki)

## The problem

What goes wrong in practice: ZIP file names have no fixed encoding unless the UTF-8 flag is set; and separately, a small archive can expand to a huge size (decompression bombs).

## Quick start

```sh
python -m popet sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/tahuq/popet
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[OK] popet entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] popet entry=2 a small archive can expand to a huge size (decompression bom
[OK] popet entry=3 timestamps in zip have two-second resolution and no time zon
[OK] popet entry=4 tar stores Unix permissions and owners that zip usually does
[FIXABLE] popet entry=5 the central directory at the end of a zip is the authoritati
[FIXABLE] popet entry=6 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
