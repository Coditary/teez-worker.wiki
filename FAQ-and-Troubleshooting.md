# FAQ and Troubleshooting

## Tests not discovered

- Files must end with **`.teez.lua`**
- Run `teez discover <dir>` from CLI wiki
- Ensure teez install includes plugins (v0.1.1+)

## `expect() must be called inside a running test`

`expect()` only works inside `test.it` callbacks, not in `beforeAll` unless documented otherwise.

## Snapshot mismatch

```bash
teez run . --update-snapshots
```

Review changes before committing `__snapshots__/`.

## `sys.exec` throws

Non-zero exit code from child process. Use `sys.run` if you need to assert on failure.

## Network tests fail in CI

Use [[Mocking]] or allow egress. Mark as `integration` type and run in a separate CI job.

## Filter returns no tests

Check ids with `teez list . --flat`. Verify `types` globs in config match file paths.

## Need CLI flags / install help?

See [teez CLI Wiki](https://github.com/Coditary/teez-cli/wiki) — this wiki covers test authoring only.

## Need plugin internals?

See [teez-core Wiki](https://github.com/Coditary/teez-core/wiki).
