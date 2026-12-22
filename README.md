# qalur

Tracing plus-tags in mail addresses and headers is what qalur does, needing neither setup files nor outside libraries.

qalur: Python helper following the + part of addresses in mail headers


## Further material

- [How to operate it](./USAGE.md) - invocation, switches, status values
- [Design rationale](./DESIGN.md) - boundaries and report shape
- [Answers](./FAQ.md) - on tracing plus tags
- [What changed](./CHANGELOG.md) - notes for every version
- [Demo files](./EXAMPLES.md) - inputs next to output
- [Built versions](../../releases) along with a [wiki](../../wiki)

## Installation

```sh
pip install git+https://github.com/gomyx/qalur
```

It is one module using nothing beyond what Python ships. Any interpreter from 3.10 up will do.

## Invocation

```sh
python -m qalur sample.email
```

Calling it from a program:

```python
import main

status = main.run(["--format ndjson", "inbox.email"])
raise SystemExit(status)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Switch | What happens |
|---|---|
| `--fail-fast` | quit on encountering the earliest problem |
| `--limit N` | examine no more than N mailboxes |
| `--silent` | print nothing and use the status value |
| `--write` | emit a fixed duplicate named <input>.fixed |

## Why bother

People tend to think this is a settled matter. Far from it: correct form proves nothing regarding a real inbox, and any human name containing a comma needs quotation marks.

## What it catches

- Folding is required so that no header row exceeds 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- Tagging with user+label works at many mail hosts, not every one.

## Asked and answered

**Can it sit in a shell pipeline?**
Mostly that is how it gets used. Branch on the status value or read the NDJSON records.

**What is the point of a single module?**
Copying it into your repository is easy, and reading it through takes minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

A change that ships with a sample case is simple to accept.

## Mail addressing facts

Passing a format check does not show that anyone receives mail there. A sender name with a comma inside has to be wrapped in quotes. No header line may run past 998 octets without folding. Capitals before the @ matter on paper and hardly ever in reality. Plus addressing (user+tag) is supported by many providers but not all. Non ASCII mailboxes require SMTPUTF8 along the whole delivery path.

## Example report

```
qalur <fix> mailbox 1: correct form proves nothing about a real inbox
qalur <fix> mailbox 2: names containing commas need quotation marks
qalur <ok> mailbox 3: header rows fold before reaching 998 characters
qalur <fix> mailbox 4: capitals before @ matter on paper, hardly ever in
qalur <ok> mailbox 5: the user+label trick works at many hosts, not
qalur <info> mailbox 6: non ASCII mailboxes depend on SMTPUTF8 the whole way
qalur <ok> mailbox 7: a format check cannot show that mail gets received
```

## Quality

Fixtures in tests/ pair with saved output for every rule, compared byte for byte. Whenever a defect is repaired, another fixture joins them.

## Decisions

Results use the standard stream and notes about failures use the error stream. Flags only, no config file. It starts out stringent, and options relax it.

## Releases

- v0.1.0: the first tag.
