# Mitos plugin examples

Each guest is a standalone package using the experimental plugin interface in
the Mitos draft stack. JSON notes is an asset-only package.

| Package | Commands |
| --- | --- |
| [Go](go) | Run package tests or the test under the cursor and annotate failures. |
| [Flash](flash) | Jump to labelled character matches in the viewport. |
| [Text tools](text-tools) | Wrap selections. |
| [JSON notes](json-notes) | A theme, language association, queries, and LSP settings. |

Download a package archive from [Releases](https://github.com/mitos-editor/plugins/releases)
and run `ms --install-plugin <archive>`. Restart Mitos to pick up themes or
language contributions. Use `:plugin-reload` for newly installed commands.

Install the Rust guest target with `rustup target add wasm32-unknown-unknown`.
Open this repository in Mitos, trust it with `:workspace-trust`, and run
`:plugin-dev ./go`, `:plugin-dev ./flash`, or `:plugin-dev ./text-tools`.
Run the same command after modifying a guest to build and load the replacement.

For distribution, build the guest with `cargo build --locked --release --target
wasm32-unknown-unknown` from its package directory. The package README names the
Wasm file to pass to `wasm-tools component new`. Ship the resulting
`plugin.wasm` next to `plugin.toml`, then run
`ms --package-plugin <package-directory> <archive.tar.gz>`. Attach the archive
to a GitHub Release.
