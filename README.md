<div align="center">
  <img src="crates/ui/assets/kestrel-logo.svg" alt="Kestrel logo" width="68" height="68" />
  <h1>Kestrel</h1>
  <p>
    <strong>Databases, queues, and clusters in one native Rust + GPUI desktop app.</strong>
  </p>
  <p>
    <a href="https://usekestrel.dev"><img src="https://img.shields.io/badge/website-usekestrel.dev-38BDF8?style=flat" alt="Website" /></a>
    <a href="https://github.com/sequester0/kestrel/releases/latest"><img src="https://img.shields.io/github/v/release/sequester0/kestrel?include_prereleases&label=download&color=0284C7" alt="Latest Release" /></a>
    <a href="https://github.com/sequester0/kestrel/actions/workflows/ci.yml"><img src="https://github.com/sequester0/kestrel/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
    <a href="rust-toolchain.toml"><img src="https://img.shields.io/badge/rust-stable-orange?logo=rust" alt="Rust" /></a>
    <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg" alt="License" /></a>
  </p>
  <p>
    <a href="https://usekestrel.dev">Live Browser Demo</a> ·
    <a href="https://github.com/sequester0/kestrel/releases/latest">Download (Windows · macOS · Linux)</a> ·
    <a href="#building-from-source">Build from Source</a>
  </p>
</div>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/kestrel-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/kestrel-light.png" />
    <img src="docs/screenshots/kestrel-dark.png" alt="Kestrel desktop workbench showing Explorer, SQL console, results grid, and read-only Copilot" width="100%" />
  </picture>
</p>

## Supported Services

| Service | Capabilities |
| --- | --- |
| **PostgreSQL** | SQL console, multi-result tabs, WHERE filter, FK navigation, ER diagrams, row counts, roles/grants DDL, tablespaces |
| **SQL Server / MSSQL** | SQL console, Windows Auth & SQL Auth, ER diagrams, row counts, server/database principals, linked servers |
| **MongoDB** | Find & aggregation pipelines, table & Extended JSON views, document CRUD, Atlas SRV & replica sets |
| **Redis** | Key browser, scanner, inspector, command runner |
| **RabbitMQ** | Queues, exchanges, bindings, message peek/publish |
| **Kubernetes** | Resources, live pod logs, embedded ConPTY/PTY terminal with isolated `KUBECONFIG`, external terminal launcher |
| **MinIO / S3** | Bucket/prefix browser, instant filter, structured CSV/TSV table preview, PDF/image/text preview with zoom/pan, upload/download |
| **Jenkins** | Jobs, build history, live build console logs |

## Native Performance

Kestrel compiles to a single native binary with GPU-accelerated rendering (`gpui`), with no Electron, Chromium, or JVM runtime.

| Scenario (Windows 11 Task Manager) | Kestrel | DataGrip | Difference |
| --- | ---: | ---: | ---: |
| **Idle** (no open connections) | **63.3 MB** | 1,240.5 MB | **19.6x less RAM** |
| **Active** (connections & tabs open) | **103.0 MB** | 1,395.8 MB | **13.5x less RAM** |

## Highlights

- **GPU-accelerated Islands UI (`gpui`)** with 5 built-in themes (Kestrel Dark, Kestrel Midnight, Kestrel Light, Tokyo Night, Catppuccin Mocha) and custom user themes (`themes/*.json`).
- **Safety by default:** OS keyring secret storage, hard Read-Only mode, and Production write confirmation guardrails.
- **Local migration:** import connections from DataGrip (`dataSources.xml` / clipboard) and DBeaver (`.dbp` / local workspace) without sending credentials over the network.
- **Optional Kestrel Copilot:** read-only, metadata-only by default (`never_send_row_values: true`) cross-datasource AI assistant with automatic secret and PII redaction plus Production approval gates.
- **Pure `rustls` + `ring` TLS stack:** zero OpenSSL or `aws-lc-rs` dependencies, verified in CI by `scripts/check-tls-deps.sh`.

## Download & Demo Mode

Pre-built binaries for **Windows (x86_64)**, **macOS (Apple Silicon & Intel)**, and **Linux (x86_64 & ARM64)** are published on [GitHub Releases](https://github.com/sequester0/kestrel/releases/latest).

You can also try Kestrel with in-process demo providers and sample data, without any live services:

```sh
cargo run -p kestrel -- --demo
```

Open a specific demo view with `KESTREL_DEMO_VIEW`:

```sh
KESTREL_DEMO_VIEW=mongodb cargo run -p kestrel -- --demo
```

Supported views: `mongodb`, `terminal`, `logs`, `redis`, `rabbitmq`, `minio`, `jenkins`.

## Building from Source

Requirements:

- Rust stable toolchain (see `rust-toolchain.toml`).
- Linux: `pkg-config`, `libdbus-1-dev`, `libxkbcommon-dev`, `libxkbcommon-x11-dev`, and the X11/Wayland/fontconfig development packages required by GPUI.

```sh
cargo run -p kestrel
cargo build --release -p kestrel
cargo test --workspace
./scripts/check-tls-deps.sh
```

Tagged releases use the `dist` Cargo profile (`cargo build --profile dist -p kestrel`).

## Acknowledgments

Special thanks to [@alp1x](https://github.com/alp1x) for designing [usekestrel.dev](https://usekestrel.dev).

## Contributing & License

See [CONTRIBUTING.md](CONTRIBUTING.md) for the GitHub Flow branching model, commit conventions, and verification checklist. Security reports should follow [SECURITY.md](SECURITY.md).

Kestrel is dual-licensed under either of:

- [MIT License](LICENSE-MIT)
- [Apache License, Version 2.0](LICENSE-APACHE)

at your option. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this project shall be dual-licensed as above, without any additional terms or conditions.

## What Kestrel Is (and Is Not)

Kestrel is a **unified desktop workbench for inspecting and managing infrastructure services**. It brings common workflows for databases, queues, clusters, object storage, and CI systems into one native application.

Without a unified workbench, developers and operators often move between provider-specific tools, command-line clients, and web dashboards. For example, they might use a SQL client for PostgreSQL, RedisInsight or `redis-cli` for Redis, the RabbitMQ Management UI for queues, `kubectl` or a Kubernetes dashboard for clusters, and a separate console for S3-compatible storage. Kestrel aims to reduce that tool-switching by providing a common interface and connection workspace.

### What problem does Kestrel solve?

- **One place to work:** connect to and inspect several supported technologies from one desktop application.
- **Less tool-switching:** use a consistent workbench instead of opening a different management application for each service.
- **A native, lightweight client:** use a compiled Rust + GPUI application without bundling an Electron, Chromium, or JVM runtime.
- **Operational visibility and control:** inspect data, resources, logs, queues, and other supported service features through the integrations listed above.

Kestrel is a client and management interface. It connects to infrastructure that you already run or have access to; it does not provision, host, or replace those services.

### Does Kestrel replace PostgreSQL, Redis, Kubernetes, or other infrastructure?

No. Those services continue to run independently. Kestrel connects to them using their supported protocols and APIs. If Kestrel is closed, the databases, queues, clusters, and storage systems it was connected to continue operating.

Kestrel is therefore not a backend runtime, service orchestrator, cloud provider, or production hosting platform.

### How is Kestrel different from LocalStack?

Kestrel and [LocalStack](https://www.localstack.cloud/) both support a developer-friendly workflow, but they solve different problems:

| | Kestrel | LocalStack |
| --- | --- | --- |
| Main purpose | Manage and inspect existing infrastructure | Emulate supported cloud services locally for development and testing |
| Typical role | Unified desktop management workbench | Local cloud development environment |
| Works with real services | Yes, through its supported integrations | Its core purpose is local emulation; it is not a production cloud replacement |
| Replaces the underlying infrastructure? | No | No; it emulates selected service behaviour |

They can complement one another. For example, LocalStack can provide local instances of supported AWS service APIs for application testing, while Kestrel can manage supported databases, queues, or other infrastructure that it can connect to. Do not assume every LocalStack service or API is supported by Kestrel, or that Kestrel provides a LocalStack-compatible AWS emulator.

### How does Kestrel fit with AWS Amplify and the AWS Free Tier?

Kestrel does not replace AWS Amplify, deploy Amplify backends, or reduce AWS charges by itself. Amplify is an application hosting and backend development platform; LocalStack can help test supported AWS integrations locally; Kestrel is for managing supported infrastructure services.

A possible workflow is:

1. Develop an application and its Amplify backend.
2. Use LocalStack selectively to test AWS service integrations that LocalStack supports.
3. Deploy the application and required managed services to AWS.
4. Use Kestrel to inspect and manage compatible infrastructure, such as a PostgreSQL database or Redis instance, where the relevant integration is supported.

Local emulation can reduce the need to create cloud resources for every development test, but it does not guarantee that a deployment will fit within free-tier allowances. Real AWS usage, data transfer, build minutes, storage, and services outside an included allowance can still incur charges. Check current AWS and Amplify pricing before deploying.

### Does the Rust implementation guarantee high backend traffic capacity?

No. Kestrel is a desktop client, not a network-facing application backend. Its Rust implementation and its reported desktop memory measurements describe the Kestrel application itself; they do not establish the traffic capacity of PostgreSQL, Redis, Kubernetes, or any backend connected to it.

Rust can be a good choice for efficient native software, but the language alone does not guarantee that a system will avoid out-of-memory failures or handle a particular number of requests. Backend capacity depends on the workload, database performance, connection management, concurrency, CPU and memory budgets, queueing, network conditions, and failure behaviour.

Kestrel should not be treated as evidence that a production backend has implemented or load-tested:

- Bounded server-side connection pools and concurrency.
- CPU and memory limits.
- Backpressure and overload handling.
- Request timeouts and cancellation.
- Bounded queues, retry policies, and dead-letter handling.
- Graceful degradation when dependencies fail.
- Throughput and p95/p99 latency targets.
- Sustained-load, stress, and failure-recovery tests.

Those controls belong in the backend services and their deployment environment. They must be implemented, measured, and tested separately.

### What does Kestrel replace in a developer's toolbox?

Kestrel can reduce the need to switch between multiple management clients for the services it supports. It does not make every specialised tool unnecessary. You may still need a provider's own console, CLI, or specialist utility for workflows that Kestrel does not implement.

The practical benefit is consolidation of supported management workflows, not removal of the underlying infrastructure or every operational tool.

