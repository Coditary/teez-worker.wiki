# teez-worker Wiki

**teez-worker** runs `*.teez.lua` integration and system tests. Tests are written in a Lua DSL with shell helpers, HTTP assertions, mocks, and snapshots.

This wiki is for **test authors**. You do not need to know how teez-core discovers plugins. You only need to know how to write and run worker tests. For CLI flags and CI setup see the [teez CLI Wiki](https://github.com/Coditary/teez-cli/wiki).

## Quick links

| I want to… | Start here |
|------------|------------|
| Write my first test | [[Getting Started]] |
| Structure suites and hooks | [[Test Structure]] |
| Use `t.assert_*` helpers | [[Assertions]] |
| Use Vitest-style `expect()` | [[Expect Matchers]] |
| Run shell commands | [[System and Shell]] |
| Test HTTP APIs | [[HTTP Testing]] |
| Mock files / binaries / HTTP | [[Mocking]] |
| Compare golden output | [[Snapshots]] |
| Filter by type (`-t unit`) | [[Filters and Types]] |
| Run via `teez run` | [[Running via teez CLI]] |

## Minimal example

```lua
test.describe("API smoke", function()
    test.it("returns 200", function(t)
        local resp = http.get("https://example.com")
        t.assert_http_status(resp, 200)
    end)
end)
```

Save as `tests/smoke.teez.lua`, then:

```bash
teez run .
# or directly (when teez-worker is built):
teez worker tests/
```

## Chapters

- **[[Getting Started]]**: file naming, first test
- **[[Test Structure]]**: `describe`, `it`, hooks, `only`/`skip`/`todo`
- **[[Assertions]]**: `t.assert_eq`, `assert_exit_code`, …
- **[[Expect Matchers]]**: `expect(x).toBe()`, `toMatchObject()`, …
- **[[System and Shell]]**: `sys.exec`, `sys.run`
- **[[HTTP Testing]]**: `http.get`, status/body assertions
- **[[Mocking]]**: `mock.http`, `mock.file`, `mock.binary`
- **[[Snapshots]]**: `assert_snapshot`, `--update-snapshots`
- **[[Filters and Types]]**: `types` in config, CLI `-t`
- **[[Running via teez CLI]]**: discovery, embedded worker
- **[[Harnesses]]**: docker, process, hyperfine (overview)
- **[[Building and Testing]]**: CMake, local dev
- **[[FAQ and Troubleshooting]]**: common mistakes
