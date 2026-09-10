# Getting Started

## File naming

Worker tests use the extension **`.teez.lua`**:

```
tests/
├── smoke.teez.lua
├── api/
│   └── users.teez.lua
└── __snapshots__/
    └── smoke.teez.lua.snap
```

Any directory with `*.teez.lua` files is discovered by teez as a worker project.

## Minimal test

```lua
test.describe("Smoke", function()
    test.it("adds numbers", function(t)
        t.assert_eq(1 + 1, 2)
    end)
end)
```

## Run tests

```bash
# Via teez CLI (recommended)
teez run .

# Direct worker subcommand (embedded build)
teez worker tests/

# Standalone teez-worker binary
teez-worker tests/
```

## List tests

```bash
teez list tests/ --flat
```

## Project config (optional)

```lua
-- teez.config.lua
return {
    types = {
        unit = "tests/unit/**",
        integration = "tests/integration/**",
    },
}
```

```bash
teez run . -t unit
```

## Next steps

- [[Test Structure]] — suites, hooks, skip/todo
- [[Assertions]] — full `t.assert_*` list
- [[System and Shell]] — run commands
- [[HTTP Testing]] — API tests
