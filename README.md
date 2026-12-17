# xuqof

Lint-style uid lint checks for calendar files, implemented in TypeScript with zero dependencies.

Uid lint checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about uid lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/xuqof/releases) and [wiki](https://github.com/tahuq/xuqof/wiki)

## Quick start

```sh
npx xuqof sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: lines longer than 75 octets must be folded; and separately, exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Setup

```sh
npm install github:tahuq/xuqof
```

Zero dependencies; requires Node 20 or newer.

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- UID collisions make clients merge unrelated events.
- Recurrence rules with time zones expand differently across DST changes.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken events; they are listed instead.

## Common questions

**Large inputs?**
It reads events incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Lines longer than 75 octets must be folded. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times.

## Example run

```
[OK] xuqof event=1 lines longer than 75 octets must be folded
[WARN] xuqof event=2 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] xuqof event=3 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] xuqof event=4 UID collisions make clients merge unrelated events
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
