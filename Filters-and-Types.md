# Filters and Types

## Config-defined types

Map type names to file globs in `teez.config.lua`:

```lua
return {
    types = {
        unit = "tests/unit/**",
        integration = "tests/integration/**",
        system = "tests/system/**",
    },
}
```

## CLI filtering

```bash
teez run . -t unit
teez run . -t integration -t system   # repeatable
teez list . -t unit --flat
```

## Inline type on suite

```lua
test.describe("API", { type = "integration" }, function()
    test.it("hits server", function(t) end)
end)
```

Inline type overrides glob-based inference for tests in that suite.

## Other filters (via teez CLI)

| Flag | Effect |
|------|--------|
| `-f <regex>` | File path regex |
| `-n <glob>` | Test name glob |
| `-p <substring>` | Id substring |
| `--name-pattern <regex>` | Name regex |

Filters are passed to worker as `TEEZ_FILTERS` JSON env.

## Test id format

```
<file>::<suite> > <suite> > <test name>
```

Example:

```
tests/api.teez.lua::User API > GET /users > returns 200
```

Use `teez list . --flat` to see exact ids for `-p` / `-n` filtering.
