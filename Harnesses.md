# Harnesses

Harnesses prepare and tear down the environment around worker tests — Docker stacks, long-running processes, benchmarks.

## Configuration

```lua
return {
    harnesses = { "docker", "process" },
}
```

Listed in order; see [teez-core Harnesses](https://github.com/Coditary/teez-core/wiki/Harnesses) for implementation details.

## Built-in harness names

| Name | Purpose |
|------|---------|
| `process` | Managed subprocess lifecycle |
| `docker` | Docker / compose integration |
| `kubernetes` | K8s test resources |
| `hyperfine` | Performance benchmarks |
| `mqtt-tools` | MQTT broker utilities |

## User perspective

1. Enable harness in `teez.config.lua`
2. Reference harness features in test file (per harness Lua API)
3. Run `teez run .` — harness setup runs before tests, teardown after

## vs plain `beforeAll`

| | `beforeAll` in test | Harness plugin |
|---|---------------------|----------------|
| Scope | Single file / suite | Project-wide, reusable |
| Sharing | Copy-paste setup | Centralized Lua module |
| Tools | Lua only | Can wrap docker/k8s CLI |

## Custom harnesses

Add `kind: "harness"` manifest + Lua under `plugins/` — same as custom runners. See teez-core wiki.
