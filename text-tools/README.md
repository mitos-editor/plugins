# Text tools

From the repository root, run `:plugin-dev ./text-tools` in Mitos. Select some
text and run `:text-tools.wrap '(' ')'`. The command also works with multiple
selections and participates in the editor's undo history.

For a distributable build, package
`target/wasm32-unknown-unknown/release/mitos_text_tools.wasm` using
`wasm-tools component new <core.wasm> -o plugin.wasm`.
