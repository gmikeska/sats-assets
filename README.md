# Sats Asset Manager Workspace

This is a Cargo workspace located at `~/Projects/sats-assets/` containing the Sats Asset Manager ecosystem projects.

## Projects

### sats-asset-manager
The main web application built with Loco framework. Provides a full-featured asset management platform for Liquid Network assets.

### sats-asset-manager-demo
A terminal-based demo/CLI application for interacting with the asset manager and AMP API.

**Status:** Has compilation errors due to missing `ActiveModelTrait` imports in service layer. Needs updates.

### sats-asset-manager-schema (WIP)
A shared library crate containing database migrations and entity definitions. This allows schema sharing between multiple applications in the ecosystem.

**Status:** Temporarily disabled in workspace. Requires service layer refactoring to resolve Rust orphan rule constraints.

## Building

Build the entire workspace:
```bash
cargo build
```

Build a specific project:
```bash
cargo build -p sats-asset-manager  # ✅ Working
cargo build -p sats-asset-manager-demo  # ⚠️ Needs fixes
```

## Running

Run the main application:
```bash
cd sats-asset-manager
cargo loco start
```

## Navigation

The `repo` function in `~/functions.zsh` has been updated to search nested directories:
```bash
repo sats-asset-manager  # Finds ~/Projects/sats-assets/sats-asset-manager
repo sats-asset-manager-demo
repo sats-asset-manager-schema
```

## Workspace Benefits

- **Unified dependency management**: Shared dependencies across all projects
- **Single build directory**: Faster incremental builds
- **Consistent versions**: All projects use the same versions of shared dependencies
- **Easier development**: Changes across multiple projects in one place

## Shared Dependencies

The workspace defines common dependencies including:
- `loco-rs` (v0.16.2) - Web framework
- `sea-orm` (v1.1.0) - Database ORM
- `tokio`, `serde`, `chrono`, `uuid` - Core utilities
- `amp-rust` (v0.0.3) - AMP API client

See `Cargo.toml` in the workspace root for the full list.
