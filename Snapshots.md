# Snapshots

Golden-file testing for stable output comparison.

## Basic usage

```lua
test.it("output matches snapshot", function(t)
    local output = sys.exec("mytool", { "report" })
    t.assert_snapshot(output, "report-output")
end)
```

Snapshot files are stored under `__snapshots__/` next to the test file.

## Update snapshots

When output changes intentionally:

```bash
teez run . --update-snapshots
```

Sets `TEEZ_UPDATE_SNAPSHOTS=1` for the worker runtime.

## Review workflow

1. Run tests — snapshot mismatch fails
2. Review diff
3. Update with `--update-snapshots` if correct
4. Commit `__snapshots__/` to version control

## Tips

- Keep snapshots small and focused
- Prefer structured assertions for logic; snapshots for large formatted output
- Avoid timestamps in snapshotted content (or normalize first)
