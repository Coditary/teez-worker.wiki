# HTTP Testing

Worker tests can make real HTTP requests via the `http` module (requires network in CI).

## GET request

```lua
local resp = http.get("https://httpbin.org/get")
t.assert_http_status(resp, 200)
t.assert_contains(resp.body, "httpbin")
```

## Response shape

Typical response table:

| Field | Description |
|-------|-------------|
| `status` | HTTP status code |
| `body` | Response body string |
| `headers` | Header table (when available) |

## POST / other methods

Check `coditary_lua_net` bindings in your build — common patterns:

```lua
local resp = http.post(url, { body = json.encode(payload) })
```

## Testing local services

Start a service in `beforeAll`, hit `http://127.0.0.1:PORT` in tests, tear down in `afterAll`. Consider [[Harnesses]] for dockerized dependencies.

## Offline tests

Use [[Mocking]] (`mock.http`) to avoid real network calls.

## Assertions

```lua
t.assert_http_status(resp, 200)
t.assert_http_status(resp, 201)
-- fails with clear message on mismatch
```

## CI notes

- Allow network egress or mock HTTP
- Use `--simple` output in headless CI
- Pin URLs to stable test endpoints
