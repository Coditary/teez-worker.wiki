# Building and Testing

## Build standalone worker

```bash
git clone https://github.com/Coditary/teez-worker.git
git clone https://github.com/Coditary/teez-core.git   # sibling

cd teez-worker
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

## Embedded in teez-cli

When `teez-worker` is a sibling at configure time, `teez-cli` links `teez_worker_lib` — worker runtime is compiled into `teez`.

## Runtime files

Lua runtime sources live in `runtime/`:

| File | Role |
|------|------|
| `teez-worker.lua` | DSL: `test.describe`, hooks, registration |
| `expect.lua` | Jest-style matchers |

Embedded into C++ at build time (`EmbedRuntime.cmake`) — no separate runtime install needed.

## Run worker tests via teez

```bash
teez run teez-worker/runtime/../tests   # or project root with *.teez.lua fixtures
```

## Development loop

1. Edit `runtime/*.lua` or `src/runner.cpp`
2. Rebuild `teez-worker` or `teez-cli`
3. Run `ctest` + fixture `*.teez.lua` files

## HTTP tests in CI

Worker HTTP tests may need network permission in CI sandboxes.
