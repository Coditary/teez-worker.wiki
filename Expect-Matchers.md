# expect() Matchers

The worker runtime loads `expect.lua` — a Vitest/Jest-compatible matcher API.

## Basic usage

```lua
test.it("uses expect", function()
    expect(1 + 1).toBe(2)
    expect("hello").toContain("ell")
    expect({ a = 1 }).toMatchObject({ a = 1 })
end)
```

`expect()` must be called **inside a running test** (uses internal `__teez_active_assertions`).

## Common matchers

| Matcher | Description |
|---------|-------------|
| `.toBe(expected)` | Strict equality (including table deep compare) |
| `.toEqual(expected)` | Deep equality |
| `.not.toBe(expected)` | Negated |
| `.toBeTruthy()` / `.toBeFalsy()` | Truthiness |
| `.toBeNil()` / `.not.toBeNil()` | nil checks |
| `.toContain(item)` | String substring or array element |
| `.toMatch(pattern)` | Lua pattern on string |
| `.toThrow()` | Function raises error |
| `.toMatchObject(partial)` | Subset of table fields |
| `.toHaveProperty(key, value?)` | Table key exists |

## Mock matchers

When using mocks with `get_calls()`:

```lua
expect(mock).toHaveBeenCalled()
expect(mock).toHaveBeenCalledWith("arg1", "arg2")
```

See [[Mocking]].

## vs `t.assert_*`

| Style | When |
|-------|------|
| `t.assert_*` | teez-native, explicit, subprocess helpers |
| `expect()` | Familiar if you know Jest/Vitest |

Both work in the same test file.
