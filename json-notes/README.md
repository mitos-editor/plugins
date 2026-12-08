# JSON notes

This asset-only package contributes a theme, an association for `*.mitosjson`
files, JSON highlights, and a language server definition. It uses the editor's
existing JSON grammar. The server definition uses
`vscode-json-language-server` when it is on your PATH.

Package the directory with
`ms --package-plugin ./json-notes json-notes.tar.gz`.
Install it with `ms --install-plugin json-notes.tar.gz` and restart Mitos.
Open a `*.mitosjson` file to try the language, or select `json-notes` as your
theme.
