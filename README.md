> [!WARNING]
> **This repository is no longer maintained.**
>
> The Rust SDK for `apcore-a2a` has been migrated and consolidated into **[apstack/apcore-kit](https://github.com/apstack/apcore-kit)** (under [`rust/src/a2a`](https://github.com/apstack/apcore-kit/tree/main/rust/src/a2a)).
>
> This repository is kept for historical reference only and will not receive further updates, bug fixes, security patches, or releases. Please open all issues, discussions, and pull requests in the new repository.
>
> - **New repository:** [apstack/apcore-kit](https://github.com/apstack/apcore-kit)
> - **Replacement package:** `cargo add apcore-kit --features a2a` (import from `apcore_kit::a2a`)
> - **Documentation:** [kit.apstack.org/a2a/](https://kit.apstack.org/a2a/)
> - **Migration guide:** [Upgrade to the unified SDK](https://kit.apstack.org/migration/unified-sdk/)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/aiperceivable/apcore-a2a/main/apcore-a2a-logo.svg" alt="apcore-a2a logo" width="200"/>
</div>

# apcore-a2a (Rust)

[![Crates.io](https://img.shields.io/crates/v/apcore-a2a)](https://crates.io/crates/apcore-a2a)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

## What is apcore-a2a?

**apcore-a2a** is the [A2A (Agent-to-Agent)](https://google.github.io/A2A/) protocol adapter for the [apcore](https://github.com/aiperceivable/apcore-rust) ecosystem.

It solves a common problem: **you've built AI capabilities with apcore modules, but you need them to talk to other AI agents over a standard protocol.** apcore-a2a bridges that gap — it reads your existing module metadata (schemas, descriptions, examples) and automatically exposes them as a standards-compliant A2A server. No hand-written Agent Cards, no JSON-RPC boilerplate, no manual task lifecycle management.

**In short:** `apcore modules` + `apcore-a2a` = a fully functional A2A agent, ready to be discovered and invoked by any A2A-compatible client.

Built on [axum](https://github.com/tokio-rs/axum) and [tokio](https://tokio.rs/).

> **Also available in:** [Python](https://github.com/aiperceivable/apcore-a2a-python) | [TypeScript](https://github.com/aiperceivable/apcore-a2a-typescript)

## Features

- **One-call server** — launch a compliant A2A server with `serve(source, config)`
- **Automatic Agent Card** — `/.well-known/agent-card.json` (A2A 1.0; `/.well-known/agent.json` kept as a 0.3 alias) generated from module metadata
- **Skill mapping** — apcore modules become A2A Skills with names, descriptions, tags, and examples; `metadata.display.a2a` overrides surface-facing fields (§5.13)
- **Full task lifecycle** — submitted, working, completed, failed, canceled, input-required
- **JWT authentication** — tokens bridged to apcore's Identity context
- **Built-in client** — `A2AClient` for calling remote A2A agents
- **SSE streaming** — `message/stream` server-sent events; `A2AClient::stream_message` on the client
- **Push notifications** — `tasks/pushNotificationConfig/{set,get,delete}` with webhook delivery
- **OpenAPI backend** (cargo feature `openapi`) — point it at an OpenAPI 3.0/3.1 document and every operation becomes an A2A Skill, proxied over HTTP, with no apcore project on the other end
- **CLI support** — `apcore-a2a --extensions-dir ./extensions` (or `--from-openapi <url|path>`, or an `apcore-a2a.openapi.spec` in your apcore config) for zero-code startup
- **Pluggable storage** — `TaskStore` / `PushConfigStore` traits for custom backends, owner-scoped per call
- **Observability** — `/health` endpoint
- **Config Bus** — registers `apcore-a2a` namespace with `APCORE_A2A` env prefix (apcore 0.22)
- **Error Formatter Registry** — registers A2A error formatter with apcore ecosystem (§8.8)

> **Note:** Metrics (`/metrics`) are Python/TypeScript-only — the Rust crate does not serve a `/metrics` endpoint. SSE streaming (`message/stream`) and push notifications (`tasks/pushNotificationConfig/*`) are fully supported.

## Requirements

Toolkit 0.14.1 is published, but the crates.io index did not return that version during local verification. Source builds currently use the sibling checkout `../apcore-toolkit-rust` with the `>=0.14.1` version requirement; clone that repository alongside this SDK. The local release commit matches the published 0.14.1 crate. Remove the temporary `path` dependency once Cargo can resolve the indexed release.


- Rust >= 1.86 (edition 2021)
- `apcore` >= 0.32.3
- `apcore-toolkit` >= 0.14.1

---

## Getting Started

### Add to your project

```toml
[dependencies]
apcore-a2a = "0.8"

# Or, to serve an OpenAPI document instead of (or alongside) an extensions
# directory. The feature pulls in apcore-toolkit's `http-proxy` support, which
# is what fetches the spec and registers each operation as an HTTP proxy.
apcore-a2a = { version = "0.8", features = ["openapi"] }
```

### Expose your modules as an A2A Agent

```rust
use apcore_a2a::{APCoreA2A, APCoreA2AConfig, BackendSource};
use std::path::PathBuf;

#[tokio::main]
async fn main() {
    let source = BackendSource::ExtensionsDir(PathBuf::from("./extensions"));
    let config = APCoreA2AConfig::default();

    apcore_a2a::serve(source, config).await.unwrap();
}
```

### Serve an OpenAPI document instead

No apcore project required. Build with `--features openapi`, then either name the document on
the command line:

```bash
apcore-a2a --from-openapi https://petstore3.swagger.io/api/v3/openapi.json \
           --openapi-prefix petstore
```

...or declare it in your apcore config and run `apcore-a2a` with no flags at all:

```yaml
apcore-a2a:
  openapi:
    spec: ./openapi.json          # URL, or a path relative to Config::project_root
    prefix: petstore
    include_deprecated: false
    timeout: 30.0                 # spec-fetch timeout; Config-Bus only, no flag
    headers:                      # spec fetch only, never sent on proxied calls
      X-Api-Key: "${PETSTORE_SPEC_KEY}"
```

Precedence is per key, and an explicit flag wins: `--openapi-prefix zoo` above overrides
`prefix` and leaves `spec`, `include_deprecated`, `timeout` and `headers` exactly as
configured. `timeout`, `include`, `exclude` and `acknowledge_unapproved_writes` have no flag
in any of the three SDKs and are set through the Config Bus only.

Each skill's ID is the module ID apcore-toolkit (>= 0.13) derives, already in apcore's ID
alphabet: `operationId: listPets` under prefix `petstore` becomes `petstore.list_pets`, and
`GET /pets/{petId}` without an `operationId` becomes `petstore.pets.pet_id.get`. An operation
whose ID still has a segment beginning with a digit (`/v1/2fa`) is skipped with a warning —
name it with a `derive_module_id` or `transform_module` hook.

> **Warning:** an OpenAPI document describes an API's *shape*, not the *consequences* of
> calling it, so `requires_approval` is never inferred — a `POST /charges` that moves money is
> annotated exactly like a `POST /echo`, and is therefore advertised on the **public** Agent
> Card, which is served without authentication. apcore-a2a warns about this at startup, and
> the warning is not silenced by merely attaching an ACL.

### Call a remote A2A Agent

```rust
use apcore_a2a::A2AClient;
use serde_json::json;

#[tokio::main]
async fn main() {
    let client = A2AClient::new("http://remote-agent:8000");

    // `message` is an A2A message object; `metadata.skillId` selects the module.
    let task = client
        .send_message(
            json!({
                "messageId": "m1",
                "role": "ROLE_USER",
                "parts": [{ "data": { "name": "Tercel" } }]
            }),
            Some(json!({ "skillId": "demo.greet" })),
            None, // optional contextId
        )
        .await
        .unwrap();

    println!("Result: {}", task);
}
```

### Add authentication

```rust
use apcore_a2a::{JWTAuthenticator, ClaimMapping};

let auth = JWTAuthenticator::new("your-secret-key")
    .with_claim_mapping(ClaimMapping {
        id_claim: "sub".into(),
        roles_claim: "roles".into(),
        ..Default::default()
    });
```

---

## Architecture

| A2A Concept    | apcore Mapping                            |
| -------------- | ----------------------------------------- |
| **Agent Card** | Derived from Registry configuration       |
| **Skill id**   | `module_id`                               |
| **Skill name** | `metadata.display.a2a.alias` or humanized `module_id` |
| **Skill desc** | `metadata.display.a2a.description` or `module.description` |
| **Skill tags** | `metadata.display.tags` or `module.tags`  |
| **Task**       | Managed execution via `ApCoreAgentExecutor::call` / `stream_channel` |
| **Security**   | Bridged to apcore's `Identity` context    |

### Module Structure

```
src/
  adapters/    AgentCardBuilder, SkillMapper, SchemaConverter, ErrorMapper, PartConverter
  auth/        JWTAuthenticator, AuthMiddleware, Authenticator trait
  server/      A2AServerFactory, ApCoreAgentExecutor
  client/      A2AClient, AgentCardFetcher
  storage/     TaskStore + PushConfigStore traits, in-memory implementations, CallContext
  explorer/    Explorer UI HTML + card handler
  apcore_a2a.rs  APCoreA2A builder, serve(), async_serve()
  cli.rs       CLI entrypoint
```

## Examples

A self-contained example lives in [`examples/run/main.rs`](examples/run/main.rs). It
registers a tiny in-code `demo.greet` module and serves it as an A2A agent — **no
extensions directory or deployed modules required**:

```bash
# Serve the demo module on port 8000
cargo run --example run

# Bind to a different port if 8000 is taken (e.g. by a Docker container)
A2A_URL=http://localhost:8001 cargo run --example run
```

> **Port 8000 already in use?** If `curl http://localhost:8000/...` returns a
> non-apcore response such as `{"detail":"Not Found"}` with a `server: uvicorn`
> header, another process (often a Docker container) owns the port. Find it with
> `lsof -nP -iTCP:8000 -sTCP:LISTEN`, then either stop it or set `A2A_URL` to a
> free port as shown above.

Once it's running, probe the agent from another terminal:

```bash
curl http://localhost:8000/.well-known/agent-card.json   # Agent Card (A2A 1.0; lists demo.greet)
# (0.3 alias) curl http://localhost:8000/.well-known/agent.json
curl http://localhost:8000/health                   # Health check
open  http://localhost:8000/explorer                # Explorer UI (browser)

# Invoke the skill — inputs go in a `data` part; metadata.skillId picks the module:
curl -X POST http://localhost:8000/ -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":"1","method":"message/send",
       "params":{"message":{"messageId":"m1","role":"ROLE_USER",
                            "parts":[{"data":{"name":"Tercel"}}]},
                 "metadata":{"skillId":"demo.greet"}}}'
# => artifacts[0].parts[0].data == {"greeting":"Hello, Tercel!"}
```

To serve **your own** modules instead, build an `apcore::registry::Registry`,
register your modules, and pass `BackendSource::Registry(Arc::new(registry))` to
`serve` — or point a `BackendSource::ExtensionsDir` at a directory of deployed
modules. See the [`serve`](src/apcore_a2a.rs) entry point for all backend sources.

To verify the example compiles as part of a check, build all examples:

```bash
cargo build --examples
```

### Contributing

```bash
git clone https://github.com/aiperceivable/apcore-a2a-rust.git
cd apcore-a2a-rust
cargo test            # run the test suite
cargo build --examples  # ensure examples still compile
```

## Documentation

- [Product Requirements (PRD)](https://github.com/aiperceivable/apcore-a2a/blob/main/docs/apcore-a2a/prd.md)
- [Technical Design](https://github.com/aiperceivable/apcore-a2a/blob/main/docs/apcore-a2a/tech-design.md)
- [Software Requirements (SRS)](https://github.com/aiperceivable/apcore-a2a/blob/main/docs/apcore-a2a/srs.md)

## License

Apache 2.0 — see [LICENSE](LICENSE).
