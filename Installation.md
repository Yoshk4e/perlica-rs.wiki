# Perlica RS - Installation Guide

## Prerequisites

- Git
- Rust nightly (`rust-toolchain.toml` pins `nightly-2026-04-20` - rustup handles this automatically)

### Platform-specific requirements

**Windows** - MSVC linker required. Install the [C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with the "Desktop development with C++" workload. The Rustup installer will prompt you for this automatically.

**macOS** - Xcode Command Line Tools required:
```sh
xcode-select --install
```

**Linux** - needs `gcc` or `clang` and standard build tools:
```sh
# Debian/Ubuntu
sudo apt install build-essential

# Fedora
sudo dnf install gcc

# Arch
sudo pacman -S base-devel
```

---

## Setup

```sh
git clone https://github.com/Yoshk4e/perlica-rs.git
cd perlica-rs

cargo build --bin perlica-config-server --release
cargo build --bin perlica-game-server --release
cargo build --bin perlica-muip-server --release
```

Binaries land in `target/release/`.

---

## Configuration

`Config.toml` is auto-generated from `servers/game-server/config.default.toml` on first run. Notable fields:

| Key | Default | Notes |
|---|---|---|
| `[server] host/port` | `0.0.0.0:1337` | Game server bind address |
| `[assets] path` | `assets` | Path to JSON asset tables |
| `[world_state]` | `map01_lv001` at `469/107/217` | New-player spawn |
| `[default_team] team` | 4 character IDs | Starting team composition |
| `[muip] token` | `change-me` | Auth token for the HTTP admin panel |
| `[muip_gm] host/port` | `127.0.0.1:2338` | Internal GM bridge socket |

Known stable spawn positions:

| Scene | X | Y | Z |
|---|---|---|---|
| `map01_lv001` | 469.00 | 107.11 | 217.83 |
| `map01_lv002` | 414.41 | 29.53 | 4.01 |
| `map01_lv003` | 227.90 | 137.60 | 297.00 |
| `map01_lv006` | 687.00 | 68.00 | 120.00 |

---

## Running

All three binaries must be up simultaneously.

**Linux / macOS:**
```sh
./target/release/perlica-config-server &
./target/release/perlica-game-server &
./target/release/perlica-muip-server &
```

**Windows (PowerShell):**
```powershell
Start-Process .\target\release\perlica-config-server.exe
Start-Process .\target\release\perlica-game-server.exe
Start-Process .\target\release\perlica-muip-server.exe
```

**Windows (cmd, separate windows):**
```cmd
start .\target\release\perlica-config-server.exe
start .\target\release\perlica-game-server.exe
start .\target\release\perlica-muip-server.exe
```

| Binary | Port |
|---|---|
| config-server | `127.0.0.1:21041` |
| game-server | `0.0.0.0:1337` |
| muip HTTP panel | `0.0.0.0:8080` |
| muip GM bridge | `127.0.0.1:2338` |

---

## Client

Apply [beyond-patch-universal](https://github.com/Yoshk4e/beyond-patch-universal) to redirect the alpha client to your local infra. For censorship removal, use [xeon's patch](https://git.xeondev.com/LR/C) instead.

---

## GM Commands

Sent via `POST /muip/gm` on port `8080`, or through the web panel. Auth via the `token` in `Config.toml`.

```
help
heal [all|team]
level <1–100>
tp <scene> <x> <y> <z> [rot_y]
spawn <template> [x y z] [level] [entity_type]
give weapon <template>
kick [reason]
```

---

## Docker

```sh
docker-compose up
```

Config is volume-mounted. See `docker-compose.yml` for env overrides.

---

## FAQ

**Build fails with linker errors on Windows?**
Install the [MSVC Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with the "Desktop development with C++" workload.

**`xcode-select: error: command line tools are already installed` on macOS?**
That error is harmless - you're good to go.

**Permission denied running binaries on macOS/Linux?**
```sh
chmod +x ./target/release/perlica-{config,game,muip}-server
```

**macOS Gatekeeper blocks the binary?**
```sh
xattr -dr com.apple.quarantine ./target/release/perlica-*
```

**Wrong toolchain version?**
`rustup toolchain install nightly-2026-04-20` - or just let rustup read `rust-toolchain.toml` on first `cargo` invocation.

**Port conflicts?**
All ports are configurable in `Config.toml`. Note: the config server address (`127.0.0.1:21041`) is currently hardcoded on the client side.

**Windows Defender quarantines the client patch?**
Expected false positive. The patch injects into the game process and rewrites its connection target, which trips heuristic AV scanners. Restore it from **Windows Security -> Protection history**, then add the patch folder as an exclusion under **Virus & threat protection settings -> Exclusions** to prevent it being removed again.

**Updating?**
```sh
git pull && cargo build --bins --release
```

**More?**
[Discord](https://discord.gg/BE7CwcesZp) · [Contributing](CONTRIBUTING.md)
