<div align="center">

<h1>halofetch</h1>

<p>A system fetch for Linux and Windows. Put your distro's ASCII logo between two panels, or keep live stats above the shell you're typing in.</p>

<p><a href="#installation">Install</a> · <a href="#configuration">Make it yours</a> · <a href="#screenshots">Gallery</a> · <a href="DOCS.md">Technical guide (PT-BR)</a></p>

<a href="assets/classic-wide.png"><img src="assets/classic-wide.png" width="880" alt="Classic layout: a colored distro logo between two columns of system information" /></a>

<p>
  <a href="https://github.com/mafuzyk/halofetch/releases/latest"><img src="https://img.shields.io/github/v/release/mafuzyk/halofetch?style=flat-square&color=8B5CF6&labelColor=1a1025" alt="Latest release" /></a>
  <a href="https://github.com/mafuzyk/halofetch/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/mafuzyk/halofetch/ci.yml?style=flat-square&color=8CCFA8&labelColor=1a1025&label=CI" alt="CI status" /></a>
</p>

</div>

## Installation

**Linux or Windows (x86-64):** [Download a release](https://github.com/mafuzyk/halofetch/releases/latest). On Linux, choose the static `musl` archive unless you specifically want the glibc build. On Windows, unzip the `windows-msvc` archive and put `halofetch.exe` in a directory on your `PATH`. Neither needs Rust.

<details>
<summary>Linux: download v3.3.0 and check its SHA-256</summary>

Run these commands in an empty directory. The last step puts the binary in `~/.local/bin`; make sure that directory is on your `PATH`.

```sh
version=v3.3.0
archive=halofetch-$version-x86_64-unknown-linux-musl.tar.gz
base=https://github.com/mafuzyk/halofetch/releases/download/$version
curl -fLO "$base/$archive" &&
  curl -fLO "$base/$archive.sha256" &&
  sha256sum -c "$archive.sha256" &&
  tar -xzf "$archive" halofetch &&
  install -Dm755 halofetch "$HOME/.local/bin/halofetch"
```

</details>

**Nix (with flakes):** try one fetch without installing it in your profile:

```sh
nix run github:mafuzyk/halofetch -- fetch
```

<details>
<summary>Nix profile, NixOS and Home Manager</summary>

To keep the binary in your profile, run `nix profile install github:mafuzyk/halofetch`. In a flake configuration, add `inputs.halofetch.url = "github:mafuzyk/halofetch"`, then import either `halofetch.nixosModules.default` or `halofetch.homeManagerModules.default` and set `programs.halofetch.enable = true`. Both modules install the package without changing your shell hooks. Update through Nix; `halofetch update` won't replace a Nix-managed binary.

</details>

<details>
<summary>Build from source with Cargo</summary>

```sh
git clone https://github.com/mafuzyk/halofetch.git
cd halofetch
cargo build --release --locked
```

On Linux, the executable is `target/release/halofetch`; on Windows, `target/release/halofetch.exe`.

</details>

## Modes

Once the binary is on your `PATH`, start with:

```sh
halofetch fetch
```

That prints one fetch and returns you to the prompt. If you want to keep the numbers on screen while you work, run `halofetch monitor`. Your shell runs below the live panel; `Ctrl+Q` closes the monitor. To watch without starting another shell, use `halofetch fetch --watch` and press `q` to leave.

## Configuration

Run `halofetch config` in a terminal to open the editor. Move fields between panels, swap the logo, or pick a palette and see the result before saving. `F2` opens the full-screen preview; `Ctrl+S` saves and exits. Running plain `halofetch` in an interactive terminal also opens the editor if there's no configuration yet.

The default `classic` layout puts the logo in the middle. Try `halofetch fetch --scene side` to move it to the left, or `halofetch fetch --scene dashboard` for boxed gauges. Passing `--scene` only changes that run.

For a PNG instead of ASCII, use `halofetch --image ~/Pictures/logo.png fetch` in a terminal that supports Kitty graphics. Unsupported terminals fall back to the character logo. The monitor and watch mode use character art.

### Fastfetch migration

Preview the import first:

```sh
halofetch config import-fastfetch --dry-run
```

It reads your standard fastfetch JSONC file and reports any modules or logo types it can't map. Run the same command without `--dry-run` to write the configuration. To find the active file afterwards, use `halofetch config path`.

### Start with your shell

Run `halofetch init fish` once to show a fetch when you open an interactive fish shell. Substitute `bash`, `zsh` or `sharky` for another supported shell. Undo it with `halofetch init fish --remove`, using the same shell name.

## Screenshots

[![Live monitor: system readings above an interactive shell](assets/monitor.png)](assets/monitor.png)

<details>
<summary>Open the rest of the gallery</summary>

![Dashboard layout with boxed resource gauges](assets/dashboard.png)

![Classic layout across four terminal panes](assets/classic-panes.png)

![Classic fetch with the shell prompt visible](assets/fetch.png)

</details>

## Commands

| If you want to… | Run |
| --- | --- |
| Find a palette, then try it | `halofetch preset list`, then `halofetch preset apply dracula` |
| Browse the art | `halofetch logos list`, then `halofetch logos show arch` |
| Work with a separate profile | `halofetch -c ./test.json config`, then `halofetch -c ./test.json fetch` |
| Time collection and rendering locally | `halofetch benchmark` |
| See every option for one command | `halofetch fetch --help` |

### JSON output

```sh
halofetch --format json | jq '.system.cpu'
```

Version 2 of the JSON schema has `system` for fields and `gauges` for numeric readings. Disabled or unavailable fields can be absent; don't assume every machine has a battery or a GPU sensor.

### Windows

Use the same `fetch`, `monitor` and `config` commands on Windows 10 or 11. The default configuration lives at `%APPDATA%\halofetch\config.json`. Windows Terminal shows character art rather than Kitty images.

## Benchmarks

On the project's reference NixOS machine, a static fetch took **58 ms** at the median, against **147 ms** for fastfetch 2.70.0. Both were set to show the same 13 modules. This is one machine's result, not a promise about yours.

<details>
<summary>Test setup and limits</summary>

The reference system ran Linux 7.2.15-zen1 on x86-64. Each command had five warmups and 30 measured runs, with no image, no halofetch cache, and output redirected to `/dev/null`. The timed harness isn't in this repository. The ANSI p95 was 60 ms for halofetch and 151 ms for fastfetch. Through `sharky -c exec`, the medians were 59 ms and 145 ms respectively. Halofetch JSON measured 58 ms median and 64 ms p95; fastfetch JSON wasn't compared.

The package counts measure different things: halofetch counts distinct Nix packages in profile manifests and direct references; fastfetch counts the profile closures, including dependencies.

</details>

## Documentation

The [technical guide (Português)](DOCS.md) covers field names, the config schema, image protocols, shell hooks and platform differences. When reporting a layout problem, include the terminal, shell and scene you used.

### Development

```sh
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --all
```

### License

halofetch is [GPL-3.0-or-later](LICENSE). The embedded ASCII art comes from fastfetch's MIT-licensed collection. The [logo credits](logos/README.md) document the source and changes; [third-party notices](THIRD_PARTY_NOTICES.md) include the license.
