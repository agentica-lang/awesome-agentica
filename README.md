# Awesome Agentica [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Libraries, tools and applications for [Agentica](https://www.agentica-lang.com), a statically typed language for AI agents and humans.

Every Agentica program is checked before it runs, and values never change in place. The language, its packages and the projects below are developed in the open by [agentica-lang](https://github.com/agentica-lang).

## Contents

- [Start here](#start-here)
- [Language and runtimes](#language-and-runtimes)
- [Frameworks and libraries](#frameworks-and-libraries)
- [Packages](#packages)
  - [Web and HTTP](#web-and-http)
  - [Networking and messaging](#networking-and-messaging)
  - [Distributed systems](#distributed-systems)
  - [Concurrency and jobs](#concurrency-and-jobs)
  - [Security and identity](#security-and-identity)
  - [Data formats](#data-formats)
  - [Compression and encoding](#compression-and-encoding)
  - [Storage](#storage)
  - [Observability](#observability)
  - [User interfaces and media](#user-interfaces-and-media)
  - [AI agents](#ai-agents)
  - [Testing, building and native code](#testing-building-and-native-code)
- [Editors and developer tools](#editors-and-developer-tools)
- [Applications](#applications)
- [Research](#research)
- [Websites](#websites)
- [Contributing](#contributing)
- [License](#license)

## Start here

- [Home page and blog](https://www.agentica-lang.com) - What Agentica is, and its news.
- [Documentation](https://www.agentica-lang.com/agentica/) - The guide and the reference of the language.
- [Ecosystem](https://www.agentica-lang.com/ecosystem/) - The projects around the language.
- [Package docs](https://www.agentica-lang.com/packages/) - Examples and API of every small package.

## Language and runtimes

- [agentica](https://github.com/agentica-lang/agentica) - The language: compiler, C virtual machine, standard library and docs, in one binary. Tasks run in parallel on several cores, and HTTP, TLS and WebSockets are included.
- [agentica-micro](https://github.com/agentica-lang/agentica-micro) - A small second virtual machine, written in Rust, for the same bytecode. It targets WASI, the browser, ESP32 and Pico. Experimental. ([Docs](https://www.agentica-lang.com/agentica-micro/))

## Frameworks and libraries

- [bond](https://github.com/agentica-lang/bond) - Web framework in the spirit of Sinatra: router, filters, JSON and forms, signed sessions, static files, streaming, WebSockets, uploads, views and a test helper. ([Docs](https://www.agentica-lang.com/bond/))
- [agentica-db](https://github.com/agentica-lang/agentica-db) - One API for PostgreSQL, SQLite and MySQL or MariaDB, with a small typed ORM on top. ([Docs](https://www.agentica-lang.com/agentica-db/))
- [agentica-tui](https://github.com/agentica-lang/agentica-tui) - Terminal user interfaces: build a view tree, draw it full screen, and read key, mouse, paste and resize events.
- [agentica-gpui](https://github.com/agentica-lang/agentica-gpui) - Native desktop windows on Linux for apps written with the [`ui`](https://www.agentica-lang.com/packages/ui/) package, drawn with GPUI.
- [ml](https://github.com/agentica-lang/ml) - Machine learning: tensors, training and inference over a reference backend, ggml and XLA, with models such as Qwen3, BERT, CLIP and Whisper. The API is not stable yet. ([Docs](https://www.agentica-lang.com/ml/))
- [agc-grammy](https://github.com/agentica-lang/agc-grammy) - PEG parser generator like pest: the grammar lives in a `.grammar` file and the code that uses it in ordinary `.agc` files.

## Packages

Small packages that live together in [agentica-lang/packages](https://github.com/agentica-lang/packages), one folder each, every one with its own version. Add one with its tag and its folder:

```sh
agentica add prop agentica-lang/packages --tag prop-0.5.0 --subdir prop
```

The current tag of each package is in the [table of the repository](https://github.com/agentica-lang/packages#readme).

### Web and HTTP

- [http-client](https://www.agentica-lang.com/packages/http-client/) - HTTP/1.1 client in the spirit of Req, with opt-in HTTP/2: pooled connections, JSON, auth, retries, streamed bodies and server-sent events.
- [websocket-client](https://www.agentica-lang.com/packages/websocket-client/) - WebSocket client (RFC 6455) for `ws://` and `wss://`, with a size limit and a read timeout.
- [websocket-client-micro](https://www.agentica-lang.com/packages/websocket-client-micro/) - The same WebSocket API for the micro profile.
- [bond-channels](https://www.agentica-lang.com/packages/bond-channels/) - Action Cable channels for Bond apps: one WebSocket per tab, a pub/sub hub and Turbo Streams signing.
- [md2html](https://www.agentica-lang.com/packages/md2html/) - Markdown to safe HTML: a CommonMark subset with GFM tables, where all text is escaped and raw HTML stays text.
- [hpack](https://www.agentica-lang.com/packages/hpack/) - HPACK header blocks for HTTP/2.

### Networking and messaging

- [dock](https://www.agentica-lang.com/packages/dock/) - TCP server: an accept loop, one task per client, and the clean-up when a client ends or crashes.
- [dns](https://www.agentica-lang.com/packages/dns/) - DNS client over TCP, TLS and HTTPS to the nameservers you choose.
- [smtp](https://www.agentica-lang.com/packages/smtp/) - Sends mail over plain, STARTTLS or implicit TLS connections, with text and HTML bodies.
- [amqp](https://www.agentica-lang.com/packages/amqp/) - AMQP 0-9-1 client for RabbitMQ: confirms, consumers with acks, prefetch and streams. No TLS yet.

### Distributed systems

- [cluster](https://www.agentica-lang.com/packages/cluster/) - Connects Agentica nodes: messages to named mailboxes, groups, heartbeats, and events when a node comes or goes.
- [raft](https://www.agentica-lang.com/packages/raft/) - Replicated state machines with the Raft algorithm: elections, linearizable reads, and a durable log with snapshots. Static membership, no TLS.

### Concurrency and jobs

- [jobs](https://www.agentica-lang.com/packages/jobs/) - Background jobs with a backend you can swap: leases, retries, unique keys, dead jobs, and a manual clock for tests.
- [pool](https://www.agentica-lang.com/packages/pool/) - Generic resource pool in the style of NimblePool; a caller that crashes never keeps its resource.
- [stream](https://www.agentica-lang.com/packages/stream/) - Bounded concurrent map over a list, like Elixir's `Task.async_stream`.

### Security and identity

- [password](https://www.agentica-lang.com/packages/password/) - Password hashing with scrypt and a constant-time check.
- [webauthn](https://www.agentica-lang.com/packages/webauthn/) - Passkey registration and sign-in, also without a user name, over `webauthn-rs`.
- [totp](https://www.agentica-lang.com/packages/totp/) - One-time passwords, HOTP and TOTP, with the `otpauth://` address for authenticator apps.
- [jwt](https://www.agentica-lang.com/packages/jwt/) - JSON Web Tokens signed with HS256 or HS512, with key rotation and rules for the claims.

### Data formats

- [csv](https://www.agentica-lang.com/packages/csv/) - CSV (RFC 4180) as lists, maps or structs, read in chunks or as a lazy stream.
- [yaml](https://www.agentica-lang.com/packages/yaml/) - YAML 1.2 parser with limits on depth, aliases and size, and errors with line and column.
- [xml](https://www.agentica-lang.com/packages/xml/) - Safe XML writer and strict reader for sitemaps, Atom and RSS.
- [parquet](https://www.agentica-lang.com/packages/parquet/) - Reads the schema, columns and rows of Parquet files, in pure Agentica.

### Compression and encoding

- [zstd](https://www.agentica-lang.com/packages/zstd/) - Zstandard decoder in pure Agentica, with a limit on the output size.
- [snappy](https://www.agentica-lang.com/packages/snappy/) - Snappy raw blocks, both ways, in pure Agentica.
- [base64](https://www.agentica-lang.com/packages/base64/) - Base64 with a strict decoder, for profiles without the builtin.
- [sha1](https://www.agentica-lang.com/packages/sha1/) - SHA-1 digest, for profiles without OpenSSL.

### Storage

- [s3](https://www.agentica-lang.com/packages/s3/) - Client for AWS S3, MinIO and rustfs: presigned URLs, streams and multipart uploads.
- [rocksdb](https://www.agentica-lang.com/packages/rocksdb/) - Ordered keys and values on disk over RocksDB: atomic batches, scans by prefix and checkpoints.

### Observability

- [telemetry](https://www.agentica-lang.com/packages/telemetry/) - Events with measurements that an app can count, log or send; a slow handler never slows the code that emits.
- [metrics](https://www.agentica-lang.com/packages/metrics/) - Counters, gauges and histograms in memory, and their text for Prometheus.

### User interfaces and media

- [ui](https://www.agentica-lang.com/packages/ui/) - Small UI kit: a tree of widgets and an Elm loop, on any screen that a platform provides.
- [elm-loop](https://www.agentica-lang.com/packages/elm-loop/) - The Elm loop for any UI: a model, messages, commands and subscriptions as values.
- [image](https://www.agentica-lang.com/packages/image/) - Decode, encode, resize, crop and rotate images, on libvips.
- [audio](https://www.agentica-lang.com/packages/audio/) - Plays MP3, FLAC and WAV on Linux, macOS and Windows, several tracks at once.

### AI agents

- [mcp](https://www.agentica-lang.com/packages/mcp/) - Model Context Protocol client and server, on stdio or Streamable HTTP.
- [web-fetch](https://www.agentica-lang.com/packages/web-fetch/) - Fetches a public web page for a model and cleans it to compact text, with limits on addresses, time and size.
- [skills](https://www.agentica-lang.com/packages/skills/) - Lists and reads the Agent Skills that a project's dependencies bring.

### Testing, building and native code

- [prop](https://www.agentica-lang.com/packages/prop/) - Property-based testing: checks a law on generated inputs and reports the smallest one that breaks it.
- [release](https://www.agentica-lang.com/packages/release/) - Builds an app into a folder that runs on another machine, as `mix release` does.
- [native-gen](https://www.agentica-lang.com/packages/native-gen/) - Generates the C header of a native module from its `.agc` declaration.

## Editors and developer tools

- [agc-lsp](https://github.com/agentica-lang/agc-lsp) - Language server: diagnostics, hover, completion and more, written in Agentica.
- [agc-tmlanguage](https://github.com/agentica-lang/agc-tmlanguage) - TextMate grammar and VS Code extension ([Marketplace](https://marketplace.visualstudio.com/items?itemName=agentica-lang.agentica-language)).
- [tree-sitter-agentica](https://github.com/agentica-lang/tree-sitter-agentica) - Tree-sitter grammar for editors and for structural search with ast-grep.
- [setup-agentica](https://github.com/agentica-lang/setup-agentica) - GitHub Action that installs a pinned Agentica release, with a sha256 check and a cache.
- [cchecker](https://github.com/agentica-lang/cchecker) - Static analyzer for C, written in Agentica: `gcc -fanalyzer`, `clang-tidy` and project rules in one command. ([Docs](https://www.agentica-lang.com/cchecker/))

## Applications

- [agc-agent](https://github.com/agentica-lang/agc-agent) - Finn, a coding agent for the terminal, with extensions and MCP servers. ([Docs](https://www.agentica-lang.com/agc-agent/))
- [agc-kanban](https://github.com/agentica-lang/agc-kanban) - Shared Kanban board for coding agents: they use a command line, and people watch it live on a web page.
- [agentica-campfire](https://github.com/agentica-lang/agentica-campfire) - Group chat: a port of 37signals' ONCE Campfire on Bond and agentica-db. In progress, and not affiliated with 37signals.
- [agentica-llama-server](https://github.com/agentica-lang/agentica-llama-server) - Prototype LLM inference server: Bond in front of llama.cpp, with an OpenAI-shaped chat API.
- [agc-redis-s](https://github.com/agentica-lang/agc-redis-s) - Redis-compatible server in memory: a subset, without persistence or Lua.
- [agentica-cube](https://github.com/agentica-lang/agentica-cube) - ClassiCube server for up to 127 players in one saved world.

## Research

- [agentica-lean](https://github.com/agentica-lang/agentica-lean) - Translates pure Agentica functions to Lean 4 and proves things about them, with tests against the real virtual machine. ([Docs](https://www.agentica-lang.com/agentica-lean/))
- [evals](https://github.com/agentica-lang/evals) - Measures how well AI agents write and repair Agentica programs, with tasks, a runner and results.

## Websites

- [agentica-lang.github.io](https://github.com/agentica-lang/agentica-lang.github.io) - The source of the home page and the blog.
- [docs-theme](https://github.com/agentica-lang/docs-theme) - The Hugo theme that the documentation sites share.

## Contributing

Did you make something with Agentica, or is something missing? Open an issue or a pull request with one line: the link, and what it does in plain words. The project must be public and must say how to run it.

## License

[CC0 1.0](LICENSE): this list is in the public domain. Each project keeps its own license.
