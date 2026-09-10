# Assertions

Every `test.it` callback receives **`t`** — an assertions table.

## Equality

```lua
t.assert_eq(actual, expected)
t.assert_not_eq(a, b)
t.assert_true(value)
t.assert_false(value)
t.assert_near(actual, expected, tolerance)
```

## Strings

```lua
t.assert_contains(haystack, needle)
t.assert_starts_with(str, prefix)
t.assert_ends_with(str, suffix)
t.assert_match(str, lua_pattern)
t.assert_empty(value)
t.assert_not_empty(value)
```

## Tables

```lua
t.assert_table_has(tbl, key)
t.assert_table_has(tbl, key, expected_value)
t.assert_in(collection, item)   -- array or table value
t.assert_type(value, "string")
```

## Exceptions

```lua
t.assert_throws(function()
    error("boom")
end)
```

## HTTP

```lua
local resp = http.get("https://api.example.com/health")
t.assert_http_status(resp, 200)
```

## Files

```lua
t.assert_file_exists("/path/to/file")
```

## Subprocess results

When using `sys.run`:

```lua
local result = sys.run("bash", { "-c", "echo ok" })
t.assert_exit_success(result)
t.assert_exit_code(result, 0)
t.assert_exit_not(result, 1)
t.assert_stdout_contains(result, "ok")
t.assert_stderr_contains(result, "warn")
t.assert_stderr_empty(result)
```

## Snapshots

```lua
t.assert_snapshot(actual_string, snapshot_name)
```

See [[Snapshots]].

## Async / polling

```lua
t.assert_eventually(function()
    return some_condition()
end, { timeout_ms = 5000, interval_ms = 100 })
```

## expect() alternative

Vitest/Jest-style matchers via global `expect()` — see [[Expect Matchers]].

## Failure messages

Failed assertions throw with descriptive messages. teez reports them as test failures with file and suite context.
