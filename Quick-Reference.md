# Quick Reference

## File

`*.teez.lua`

## Structure

```lua
test.describe("Suite", function()
    test.beforeEach(function() end)
    test.it("case", function(t)
        t.assert_eq(1, 1)
    end)
    test.skip("skipped", function(t) end)
end)
```

## Shell

```lua
sys.exec(cmd, args)           -- stdout string, throws on error
sys.run(cmd, args)            -- { exit_code, stdout, stderr }
```

## HTTP

```lua
local resp = http.get(url)
t.assert_http_status(resp, 200)
```

## expect()

```lua
expect(x).toBe(y)
expect(str).toContain("sub")
```

## Snapshots

```lua
t.assert_snapshot(output, "name")
# update: teez run . --update-snapshots
```

## Run

```bash
teez run .
teez list . --flat
teez run . -t unit -n "*smoke*"
```

## Test id

`file.teez.lua::Suite > case name`
