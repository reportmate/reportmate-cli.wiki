# Installation

There is one artifact: a statically-named `reportmate` binary. It has no
runtime dependencies, no installer, and no post-install configuration — put it
on your `PATH` and set the environment variables from [[Configuration]].

## Release binaries

Tagged releases build on GitHub Actions and attach one gzipped tarball per
target to the release. The build matrix at HEAD is:

| Target | Runner | Archive |
|---|---|---|
| `aarch64-apple-darwin` | macOS | `reportmate-aarch64-apple-darwin.tar.gz` |
| `x86_64-unknown-linux-gnu` | Linux | `reportmate-x86_64-unknown-linux-gnu.tar.gz` |
| `x86_64-pc-windows-msvc` | Windows | `reportmate-x86_64-pc-windows-msvc.tar.gz` |
| `aarch64-pc-windows-msvc` | Windows | `reportmate-aarch64-pc-windows-msvc.tar.gz` |

Two gaps worth knowing before you plan a rollout:

- **There is no Intel macOS (`x86_64-apple-darwin`) build.** Apple Silicon only.
  On an Intel Mac, build from source.
- **The binaries are unsigned and unnotarized.** No codesigning or notarization
  step exists in the release workflow. macOS Gatekeeper and Windows SmartScreen
  will treat a downloaded binary accordingly.

Each archive contains a single file: `reportmate` (or `reportmate.exe` on the
Windows targets). There is no checksum file and no package-manager
distribution — no Homebrew tap, no winget manifest, no `.deb` or `.msi`.

## macOS and Linux

Download the tarball for your target, extract it, and move the binary somewhere
on your `PATH`.

```
tar -xzf reportmate-aarch64-apple-darwin.tar.gz
sudo mv reportmate /usr/local/bin/reportmate
```

On macOS the binary is unsigned, so the first run may be blocked. Clear the
quarantine attribute:

```
xattr -d com.apple.quarantine /usr/local/bin/reportmate
```

Confirm it runs:

```
reportmate --version
```

## Windows

Extract `reportmate.exe` from the tarball and place it in a directory on your
`PATH`. Windows 10 and 11 ship `tar`, so no extra tool is needed.

```
tar -xzf reportmate-x86_64-pc-windows-msvc.tar.gz
```

Pick the `aarch64-pc-windows-msvc` archive on Arm devices.

## Build from source

You need a stable Rust toolchain. The crate targets edition 2021 and builds with
`cargo` alone; there is no build script and no vendored C dependency — TLS is
`rustls`, so there is no OpenSSL requirement.

```
git clone https://github.com/reportmate/reportmate-cli
cd reportmate-cli
cargo build --release
```

The binary lands at `target/release/reportmate`. The release profile strips
symbols and enables LTO.

Version strings come from the `RM_VERSION` environment variable at compile time,
which the release workflow sets from the git tag. A local build without it
reports the Cargo package version instead.

```
RM_VERSION=2026.09.03.1400 cargo build --release
```

## Upgrading

Replace the binary. There is no self-update command, no version check against
the server, and nothing on disk to migrate.
