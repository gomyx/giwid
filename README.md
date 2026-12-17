# giwid

giwid: point it at your TLS certificates, get a list of keysize fix findings, nothing more.

giwid - keysize fix for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/giwid/releases) and [wiki](https://github.com/gomyx/giwid/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m giwid sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/giwid
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
giwid [pass] certificate #1: intermediate certificates must be sent by the server; client
giwid [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
giwid [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
giwid [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
giwid [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
giwid [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
giwid [note] certificate #7: intermediate certificates must be sent by the server; client
giwid [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
