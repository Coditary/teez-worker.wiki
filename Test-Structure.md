# Test Structure

## Suites

```lua
test.describe("User API", function()
    test.describe("GET /users", function()
        test.it("returns 200", function(t)
            -- ...
        end)
    end)
end)
```

Nested `describe` blocks form suite paths in test ids:

```
api/users.teez.lua::User API > GET /users > returns 200
```

## Test functions

| API | Description |
|-----|-------------|
| `test.it("name", fn)` | Runnable test; receives assertion table `t` |
| `test.skip("name", fn)` | Skipped (not run) |
| `test.todo("name")` | Marked todo |
| `test.only("name", fn)` | Run only this test (and other `only` in file) |
| `test.fails("name", fn)` | Expects failure (inverted) |

## Hooks

```lua
test.describe("Database", function()
    test.beforeAll(function()
        -- once before all tests in this suite
    end)

    test.afterAll(function()
        -- once after all tests
    end)

    test.beforeEach(function()
        -- before each test
    end)

    test.afterEach(function()
        -- after each test
    end)

    test.it("inserts row", function(t) end)
end)
```

Hook errors are collected; they fail the suite without crashing the runner.

## Test types

Assign types for filtering:

```lua
test.describe("Fast", { type = "unit" }, function()
    test.it("works", function(t) end)
end)
```

Or rely on `types` globs in `teez.config.lua` (see [[Filters and Types]]).

## File-level behavior

Each `.teez.lua` file is loaded independently. State does not leak between files.

## Defer / cleanup

The runtime supports deferred cleanup (LIFO) for resource teardown — errors in cleanup are reported but do not mask test results.
