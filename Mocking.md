# Mocking

Worker provides mock helpers for HTTP, filesystem, and binary execution — useful for isolated tests without real I/O.

## HTTP mock

```lua
local client = mock.http()
-- configure expected requests/responses per API docs in harness/runtime
```

Use when you need deterministic API responses without network.

## File mock

```lua
mock.file({
    ["/virtual/path.txt"] = "contents",
})
```

Redirects file reads to in-memory content.

## Binary mock

```lua
mock.binary("mytool", {
    -- stub command behavior
})
```

Intercepts execution of named binaries.

## expect() integration

Mocks that expose `get_calls()` work with:

```lua
expect(mock).toHaveBeenCalledWith("expected", "args")
```

## When to use mocks vs real I/O

| Approach | Use when |
|----------|----------|
| Real `http.get` | Integration / e2e tests |
| `mock.http` | Unit tests, offline CI |
| `sys.run` | CLI contract tests |
| `mock.binary` | Stub external tools |

See C++ implementation: `mock_http.cpp`, `mock_file.cpp`, `mock_binary.cpp`.
