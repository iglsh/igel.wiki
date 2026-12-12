# Igel Documentation

Welcome to the Igel documentation. Whether you are installing Igel for the first time, integrating it into your team's CI pipeline, or configuring remote caching, you will find comprehensive guides and references below.

If you are new to Igel, start with the [Installation Guide](installation) and the [Getting Started Tutorial](getting-started).

## Guides and Reference

| Topic | Description |
| :--- | :--- |
| [Installation](installation) | Official install scripts, custom directories, shell completions, and system requirements |
| [Getting Started](getting-started) | Your first build, adding dependencies, and adopting Igel in existing Cargo projects |
| [CLI Commands](commands) | Comprehensive command reference, Cargo-compatible flags, interactive pager, and progress monitoring |
| [Cargo Compatibility](compatibility) | Manifest support, workspaces, build scripts, native dependencies, features, and platform targets |
| [Manifests](manifests) | Working with standard `Cargo.toml` or standalone `Igel.toml` configurations |
| [Configuration](configuration) | Complete settings reference, precedence hierarchy, and global/project options via `igl config` |
| [Testing & Coverage](testing) | Pipelined test execution, failure isolation, flaky-test retries, cached runs, and `igl coverage` |
| [Caching Deep Dive](caching) | Cryptographic unit keys, invalidation triggers, concurrent process safety, and store maintenance |
| [Performance Tuning](performance) | Scheduler mechanics, jobserver sharing, memory management, and bottleneck diagnosis |
| [CI & Remote Caching](ci) | Setting up remote stores, Cairn cache servers, portable cache bundles, and matrix sharding |
| [Supply Chain Security](supply-chain) | Build script sandboxing, dependency resolution rules, SBOM generation, and `igl audit` |
| [Cross-Compilation](cross-compilation) | `igl cross` and `--cross`: building, testing and running for other targets, here or in warm containers |
| [Single-File Scripts](scripts) | Writing and running standalone Rust scripts with embedded dependencies and shebang support |
| [Editor Integration](editor-integration) | Configuring rust-analyzer, JSON compiler messages, and editor build plans |
| [Architecture](architecture) | Internal crate structure, design principles, and building Igel from source |
| [Troubleshooting](troubleshooting) | Common errors, diagnostic commands, and debugging unexpected cache behavior |
| [Benchmarks](../bench/README.md) | Benchmarking methodology and measuring performance differences with `igel-bench` |

## Project Status and Updates

For upcoming milestones and compatibility progress, see the [Roadmap](../ROADMAP.md). For detailed release notes and recent updates, check the [Changelog](../CHANGELOG.md).
