Vendored wasm-pack 0.15.0 with a one-line change to `binary.js` so its installer uses tar v8's
`input` option instead of piping into a Node.js stream. Upstream still pins tar 7; this unblocks the
root `tar` override (>=8.1.2) for CVE remediation. Remove when wasm-pack publishes tar 8 support.