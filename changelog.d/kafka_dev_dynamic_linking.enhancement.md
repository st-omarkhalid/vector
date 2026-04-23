Dev builds (`cargo build`, `make build`) now link against the system's `librdkafka`
instead of rebuilding it from the vendored source on every clean build. This is driven
by two changes to the `default` Cargo feature:

- `rdkafka?/dynamic_linking` is now enabled, so `rdkafka-sys` skips its vendored build
  and probes for `librdkafka` via `pkg-config`.
- `rdkafka?/gssapi` is no longer enabled, so GSSAPI/Kerberos SASL is not linked into
  dev binaries.

Contributors need to install `librdkafka` (`sudo apt-get install -y librdkafka-dev` on
Ubuntu, `brew install librdkafka` on macOS) once, and subsequently get much faster
builds. `libsasl2-dev` / `cyrus-sasl` is no longer required for dev builds.

Release builds are unaffected: `default-cmake`, `default-musl`, `default-msvc`, and
every `target-*-linux-*` feature build `librdkafka` from the vendored source via
`rdkafka?/cmake_build`. The `vendored` feature (inherited by those release entry
points) explicitly opts into `rdkafka?/gssapi` and `rdkafka?/gssapi-vendored` so
release binaries retain full GSSAPI/Kerberos support.

If you need GSSAPI support in a local build, add `--features vendored`.

authors: pront
