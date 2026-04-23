The `default` Cargo feature no longer enables `rdkafka?/gssapi`, so local dev builds
(`cargo build`, `make build`) skip linking GSSAPI/Kerberos SASL and no longer require
`libsasl2-dev` / `cyrus-sasl` to be installed. Release targets are unaffected: the
`vendored` feature now explicitly opts into both `rdkafka?/gssapi` and
`rdkafka?/gssapi-vendored`, and every release entry point (`default-cmake`,
`default-musl`, `target-x86_64-unknown-linux-gnu`, etc.) inherits `vendored`.

If you need GSSAPI support in a local build, add `--features vendored` (or a narrower
`--features rdkafka?/gssapi`).

authors: pront
