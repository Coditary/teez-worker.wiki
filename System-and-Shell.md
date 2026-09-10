# System and Shell

## `sys.exec`

Run a command; returns **stdout as string**. Non-zero exit throws.

```lua
local out = sys.exec("bash", { "-c", "echo hello" })
t.assert_contains(out, "hello")
```

## `sys.run`

Run a command; returns a **result table**:

```lua
local result = sys.run("bash", { "-c", "echo out; echo err >&2; exit 3" })
-- result.exit_code
-- result.stdout
-- result.stderr
```

Use with [[Assertions]] `assert_exit_*` helpers.

## Environment

Child processes inherit the parent environment. Harnesses may inject variables before tests run.

## Working directory

Tests run with project root as context. Use absolute paths or paths relative to the test file's project root.

## Examples

```lua
test.it("git is available", function(t)
    local v = sys.exec("git", { "--version" })
    t.assert_starts_with(v, "git version")
end)

test.it("handles failure", function(t)
    local r = sys.run("false")
    t.assert_exit_code(r, 1)
end)
```

## Safety

Worker tests can execute arbitrary shell commands — run only trusted test code in CI.
