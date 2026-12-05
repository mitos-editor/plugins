# Mitos plugin examples

Each directory is a standalone Rust guest with its own Cargo manifest, lockfile,
plugin manifest, and WIT contract. The packages use the experimental WebAssembly
plugin interface in the Mitos draft stack.

| Package | Commands |
| --- | --- |
| [Go](go) | Run package tests or the test under the cursor and annotate failures. |
| [Flash](flash) | Jump to labelled character matches in the viewport. |
| [Text tools](text-tools) | Wrap selections. |

Install the Rust guest target with `rustup target add wasm32-unknown-unknown`.
Open this repository in Mitos, trust it with `:workspace-trust`, and run
`:plugin-dev ./go`, `:plugin-dev ./flash`, or `:plugin-dev ./text-tools`.
Run the same command after modifying a guest to build and load the replacement.

For distribution, build the guest with `cargo build --locked --release --target
wasm32-unknown-unknown` from its package directory. The package README names the
Wasm file to pass to `wasm-tools component new`. Ship the resulting
`plugin.wasm` next to `plugin.toml` in a directory named for the package under
the user's Mitos `plugins` directory.
