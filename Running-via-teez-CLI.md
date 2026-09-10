# Running via teez CLI

Most users never invoke `teez-worker` directly — `teez run` discovers and executes worker tests.

## Discovery

If a directory contains `*.teez.lua`, teez selects the **teez-worker** runner (priority 150).

```bash
teez discover tests/
```

## Commands

```bash
teez run tests/              # run all worker tests
teez list tests/ --flat      # list ids
teez run tests/ -t unit       # filter by type
teez run tests/ --update-snapshots
```

## Embedded worker

Release `teez` binaries embed the worker library. `teez run` executes tests **in-process** — faster startup, no separate binary install.

Equivalent hidden command:

```bash
teez worker tests/
teez worker --list tests/
```

## Output

Same modes as any teez run — see [CLI Output Modes](https://github.com/Coditary/teez-cli/wiki/Output-Modes):

```bash
teez run tests/ --simple
teez run tests/ --progress --json
```

## Reports

```bash
teez run tests/ --report junit --report-output reports/worker-junit.xml
```

## When you need standalone `teez-worker`

- Debugging worker runtime without CLI
- Custom embedding in another tool
- Non-embedded teez-cli builds (`worker_bin` in config)

```bash
teez-worker /path/to/tests
```
