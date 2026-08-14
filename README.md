# Awesome Rust

> Curated frameworks, libraries, and resources for Rust developers.

## Contents

- [Language & Tooling](#language--tooling)
  - [Compiler & Toolchain](#compiler--toolchain)
  - [Package Management](#package-management)
  - [Code Quality](#code-quality)
- [Web Frameworks](#web-frameworks)
- [HTTP Clients & Servers](#http-clients--servers)
- [Async & Runtime](#async--runtime)
- [Concurrency](#concurrency)
- [Error Handling](#error-handling)
- [Command Line Parsing](#command-line-parsing)
- [Logging & Tracing](#logging--tracing)
- [Serialization](#serialization)
- [Databases](#databases)
- [Data Analysis](#data-analysis)
- [Parsing](#parsing)
- [Math & Graphics](#math--graphics)
- [GUI & Game Development](#gui--game-development)
- [WebAssembly & Frontend](#webassembly--frontend)
- [Testing & Benchmarking](#testing--benchmarking)
- [Data Structures](#data-structures)
- [CLI Tools](#cli-tools)
- [Editors & Terminals](#editors--terminals)
- [Learning Resources](#learning-resources)
- [Related Awesome Lists](#related-awesome-lists)

## Language & Tooling

### Compiler & Toolchain

- [rustc](https://www.rust-lang.org) - The official Rust compiler and toolchain.
- [Cargo](https://doc.rust-lang.org/cargo/) - Package manager, build system, and test runner for Rust.
- [rustup](https://rustup.rs) - Installer and version manager for the Rust toolchain.
- [rust-analyzer](https://rust-analyzer.github.io) - Fast IDE and language server for Rust.

### Package Management

- [crates.io](https://crates.io) - The official registry for Rust packages.
- [docs.rs](https://docs.rs) - Automatic documentation hosting for every crate.
- [cargo-edit](https://github.com/killercup/cargo-edit) - Cargo subcommands to add, remove, and upgrade dependencies.
- [cargo-watch](https://github.com/watchexec/cargo-watch) - Watches source files and re-runs Cargo commands on change.
- [cargo-audit](https://github.com/RustSec/cargo-audit) - Audits your dependencies for known security vulnerabilities.
- [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) - Lint tool for dependency graphs, licenses, and vulnerabilities.
- [cargo-expand](https://github.com/dtolnay/cargo-expand) - Expands macros and shows the generated source code.

### Code Quality

- [Clippy](https://doc.rust-lang.org/clippy/) - Collection of lints to catch common mistakes and improve code quality.
- [rustfmt](https://github.com/rust-lang/rustfmt) - Opinionated code formatter for Rust.
- [just](https://github.com/casey/just) - Command runner for project-specific tasks, like `make` for Rust projects.

## Web Frameworks

- [Axum](https://github.com/tokio-rs/axum) - Ergonomic and modular web framework built with Tokio.
- [Actix Web](https://actix-web.github.io/) - Powerful, pragmatic, and extremely fast web framework.
- [Rocket](https://rocket.rs) - Web framework with a focus on ease of use, expressibility, and speed.
- [Warp](https://github.com/seanmonstar/warp) - Super-easy, composable web server framework built on hyper.

## HTTP Clients & Servers

- [hyper](https://github.com/hyperium/hyper) - Fast and safe HTTP implementation for Rust.
- [reqwest](https://github.com/seanmonstar/reqwest) - Easy-to-use HTTP client with a high-level API.
- [tonic](https://github.com/hyperium/tonic) - Async gRPC framework built on HTTP/2 and Tokio.
- [prost](https://github.com/tokio-rs/prost) - Protocol Buffers implementation with a focus on ergonomics.

## Async & Runtime

- [Tokio](https://tokio.rs) - Asynchronous runtime for Rust providing I/O, networking, and scheduling.
- [async-std](https://async.rs) - Async version of the Rust standard library.
- [Smol](https://docs.rs/smol/latest/smol/) - Small, fast, portable async runtime.
- [rayon](https://github.com/rayon-rs/rayon) - Data-parallelism library that makes parallel code easy and safe.
- [tokio-console](https://github.com/tokio-rs/console) - Diagnostics and debugging tool for async Rust applications.

## Concurrency

- [crossbeam](https://github.com/crossbeam-rs/crossbeam) - Tools for concurrent programming, including channels and scoped threads.
- [parking_lot](https://github.com/Amanieu/parking_lot) - Fast, compact mutexes and synchronization primitives.

## Error Handling

- [anyhow](https://github.com/dtolnay/anyhow) - Flexible, concrete error type for application-level error handling.
- [thiserror](https://github.com/dtolnay/thiserror) - Derive macro for concise, library-friendly error types.

## Command Line Parsing

- [clap](https://github.com/clap-rs/clap) - Full-featured, fast command-line argument parser.
- [structopt](https://github.com/clap-rs/structopt) - Parse command-line arguments by defining a struct.

## Logging & Tracing

- [tracing](https://github.com/tokio-rs/tracing) - Structured, async-aware diagnostics for Rust applications.
- [log](https://github.com/rust-lang/log) - Lightweight logging facade backed by configurable loggers.

## Serialization

- [serde](https://github.com/serde-rs/serde) - Serialization framework for structured data.
- [serde_json](https://github.com/serde-rs/json) - JSON serialization and deserialization powered by serde.
- [toml](https://github.com/toml-rs/toml) - TOML parser and serializer for Rust.
- [quick-xml](https://github.com/tafia/quick-xml) - High-performance XML reader and writer.

## Databases

- [Diesel](https://diesel.rs) - Safe, extensible ORM and query builder for Rust.
- [SQLx](https://github.com/launchbadge/sqlx) - Async SQL toolkit built on Rust's type system.
- [SeaORM](https://www.sea-ql.org/SeaORM/) - Async ORM for Rust with dynamic search and batch operations.
- [rusqlite](https://github.com/rusqlite/rusqlite) - Ergonomic wrapper for the SQLite database.
- [mongodb](https://github.com/mongodb/mongo-rust-driver) - Official MongoDB driver for Rust.
- [redis-rs](https://github.com/redis-rs/redis-rs) - Redis client library for Rust.

## Data Analysis

- [polars](https://github.com/pola-rs/polars) - Fast DataFrame library for data manipulation and analysis.

## Parsing

- [nom](https://github.com/rust-bakery/nom) - Parser combinator library with zero allocation.
- [pest](https://github.com/pest-parser/pest) - Elegant parser library with PEG-based grammars.
- [regex](https://github.com/rust-lang/regex) - Fast regular expression engine and syntax.

## Math & Graphics

- [glam](https://github.com/bitshifter/glam-rs) - Simple and fast 3D math library for games and graphics.
- [wgpu](https://github.com/gfx-rs/wgpu) - Safe, portable graphics abstraction over Vulkan, Metal, and WebGPU.

## GUI & Game Development

- [egui](https://github.com/emilk/egui) - Immediate-mode GUI library for simple, fast interfaces.
- [iced](https://github.com/iced-rs/iced) - Cross-platform GUI focused on simplicity and type safety.
- [bevy](https://bevyengine.org) - Data-driven game engine with a modern ECS.
- [macroquad](https://github.com/not-fl3/macroquad) - Simple, cross-platform game library with minimal dependencies.
- [ggez](https://github.com/ggez/ggez) - Lightweight 2D game framework for making games with ease.
- [nannou](https://github.com/nannou-org/nannou) - Creative coding framework for visual art and interaction.
- [slint](https://github.com/slint-ui/slint) - Declarative GUI toolkit for native and embedded applications.

## WebAssembly & Frontend

- [yew](https://github.com/yewstack/yew) - Modern Rust framework for building multi-threaded front-end apps with WebAssembly.
- [leptos](https://github.com/leptos-rs/leptos) - Fine-grained reactive framework for building web apps.
- [dioxus](https://github.com/DioxusLabs/dioxus) - React-like UI framework for desktop, mobile, and web.
- [sycamore](https://github.com/sycamore-rs/sycamore) - Reactive web library that compiles to WebAssembly.
- [tauri](https://github.com/tauri-apps/tauri) - Framework for building tiny, fast desktop apps with a web frontend.

## Testing & Benchmarking

- [criterion](https://github.com/bheisler/criterion.rs) - Statistics-driven benchmarking library for precise measurements.
- [proptest](https://github.com/proptest-rs/proptest) - Property-based testing framework inspired by Hypothesis.
- [mockall](https://github.com/asomers/mockall) - Powerful mocking library for Rust traits and structs.

## Data Structures

- [once_cell](https://github.com/matklad/once_cell) - Lazy initialization and one-time cell primitives.
- [lazy_static](https://github.com/rust-lang-nursery/lazy-static.rs) - Macro for declaring lazily evaluated statics.
- [indexmap](https://github.com/bluss/indexmap) - Hash map and set that preserve insertion order.
- [dashmap](https://github.com/xacrimon/dashmap) - Concurrent hash map with fine-grained locking.

## CLI Tools

- [ripgrep](https://github.com/BurntSushi/ripgrep) - Line-oriented search tool that recursively searches directories.
- [fd](https://github.com/sharkdp/fd) - Simple, fast, and user-friendly alternative to `find`.
- [bat](https://github.com/sharkdp/bat) - `cat` clone with syntax highlighting and git integration.
- [eza](https://github.com/eza-community/eza) - Modern replacement for `ls`.
- [miniserve](https://github.com/svenstaro/miniserve) - Tiny, self-contained static file server.
- [dust](https://github.com/bootandy/dust) - Du viewer that shows which directories use the most space.
- [duf](https://github.com/sigoden/duf) - Simple file server with WebDAV support and pretty UI.
- [tokei](https://github.com/XAMPPRocky/tokei) - Fast tool for counting lines of code in many languages.
- [hyperfine](https://github.com/sharkdp/hyperfine) - Command-line benchmarking tool with statistical analysis.
- [gitui](https://github.com/extrawurst/gitui) - Blazing-fast terminal UI for git.
- [bottom](https://github.com/ClementTsang/bottom) - Cross-platform graphical process and system monitor.
- [lsd](https://github.com/lsd-rs/lsd) - Next-gen `ls` command with icons and colors.
- [zoxide](https://github.com/ajeetdsouza/zoxide) - Smarter `cd` that learns the directories you use.
- [starship](https://github.com/starship/starship) - Minimal, blazing-fast prompt for any shell.
- [fnm](https://github.com/Schniz/fnm) - Fast and simple Node.js version manager.
- [uv](https://github.com/astral-sh/uv) - Extremely fast Python package and project manager.
- [ruff](https://github.com/astral-sh/ruff) - Fast Python linter and code formatter written in Rust.

## Editors & Terminals

- [Helix](https://github.com/helix-editor/helix) - Modern, modal text editor built in Rust.
- [Alacritty](https://github.com/alacritty/alacritty) - GPU-accelerated terminal emulator focused on performance.
- [Kitty](https://github.com/kovidgoyal/kitty) - Fast, feature-rich GPU-based terminal emulator.
- [WezTerm](https://github.com/wez/wezterm) - GPU-accelerated terminal with multiplexing and ligatures.

## Learning Resources

- [The Rust Programming Language](https://doc.rust-lang.org/book/) - Official Rust book, often called "the book."
- [Rustlings](https://github.com/rust-lang/rustlings) - Small exercises to get you used to reading and writing Rust code.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - Collection of runnable examples illustrating Rust concepts.

## Related Awesome Lists

- [Awesome Rust](https://github.com/rust-unofficial/awesome-rust#readme) - Comprehensive collection of Rust code and resources.
- [Awesome Rust Resources](https://github.com/kszercan/awesome-rust-resources#readme) - Learning materials and tools for Rust.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
