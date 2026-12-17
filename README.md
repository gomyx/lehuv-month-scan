# lehuv-month-scan

lehuv-month-scan handles month scan for dates and durations with no configuration and no third-party packages.

lehuv-month-scan - month scan for dates and durations, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about month scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/lehuv-month-scan/releases) and [wiki](https://github.com/gomyx/lehuv-month-scan/wiki)

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx lehuv-month-scan sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/lehuv-month-scan
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
lehuv-month-scan [pass] timestamp #1: the IANA time zone database changes several times a year
lehuv-month-scan [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
lehuv-month-scan [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
lehuv-month-scan [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
lehuv-month-scan [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
lehuv-month-scan [repair] timestamp #6: adding a month to January 31 has no single right answer
lehuv-month-scan [pass] timestamp #7: the IANA time zone database changes several times a year
lehuv-month-scan [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
lehuv-month-scan [repair] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
