# caddyrust, as changed for Planloupe

[Planloupe](https://planloupe.app) reads DWG, DXF and STL files with [caddyrust](https://github.com/manu14357/caddyrust), a Rust library under the Mozilla Public License 2.0. This repository holds the files of the library that differ in the app, as section 3.2 of the license asks.

- The original: caddyrust 0.2.1, commit [`25f500b`](https://github.com/manu14357/caddyrust/tree/25f500b).
- `Cargo.toml` and `src/`: the changed files, whole and in their places. Every other file of the library is the original one.
- `caddyrust.patch`: the same changes as a patch. To get the library that is in the app, run `patch -p1 < caddyrust.patch` in a checkout of the original commit.

The files stay under the [Mozilla Public License 2.0](LICENSE). See also the [third-party notices](THIRD_PARTY_NOTICES.md) of the library.
