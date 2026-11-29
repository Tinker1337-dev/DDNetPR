# DDNetPR — Server-First Plugin Platform for DDNet++ (v11.7.0 LTS)

![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Tinker1337-dev/DDNetPR/ci.yml)
![Static Badge](https://img.shields.io/badge/DDNet%2B%2B_Core-C%2B%2B20-00599C?logo=cplusplus&label=DDNet%2B%2B%20Core&color=00599C)
![Static Badge](https://img.shields.io/badge/Rust-Edition_2024-orange?logo=rust)
![GitHub Release](https://img.shields.io/github/v/release/Tinker1337-dev/DDNetPR)
![Static Badge](https://img.shields.io/badge/license-MIT-blue)

**DDNetPR** turns a **DDNet++ (C++20)** game server into a modular **Rust** platform. Write custom game modes, mini-games, economy systems, and real-time `OnSnap` visuals in **Rust (Edition 2024)**.

---

## Why DDNetPR?

Normally, adding a new game mode or mechanic to Teeworlds / DDNet means editing C++ internals, recompiling the entire server, and kicking everyone online on every tweak.

DDNetPR separates the heavy 50 Hz physics & netcode from your gameplay logic:

```text
┌─────────────────────────┐         FIFO / Log IPC         ┌─────────────────────────┐
│   DDNet-Server (C++20)  │ ◄────────────────────────────► │  ddnet_plugins (Rust)   │
│  - 50Hz Physics & Snap  │   server.fifo / server.log     │  - Async Event Router   │
│  - Virtual Entity Pools │                                │  - Visual Pool Isolator │
└─────────────────────────┘                                └───────────┬─────────────┘
                                                                        ▼
                                      ┌──────────────────────────────────────┐
                                      │ Standalone Rust plugins / ddnet_sdk  │
                                      └──────────────────────────────────────┘
```

- **Hot-Reload Without Kicking Players:** Update or restart any single plugin in ~1 second while players stay in-game.
- **Crash Isolation:** If a plugin panics, the supervisor restarts it automatically — the C++ server never crashes.
- **No `OnSnap` Collisions:** Each plugin gets isolated pools for virtual pickups, lasers, tees, and floating world texts.
- **Vanilla Client Compatible:** Custom scoreboards, HUD lines, laser freeze, and floating cosmetics work on stock DDNet 0.6/20.x clients.

---

## What's Included Out of the Box

- **Dynamic Game Modes & Map Rotation (`plugin_gamemode`):** Race, Block, FNG, TDM, and CS 2D.
- **City RP & Lobby Economy (`plugin_city`, `plugin_hub`):** Persistent key-value storage, jobs, salaries, coins, and player stats.
- **Mini-Games & Spells (`plugin_potato`, `plugin_sunstrike`):** Mini-games and custom raycast abilities.
- **Staff & Builder Suite (`plugin_mod`, `plugin_super`, `plugin_brush`, `plugin_build`, `plugin_build_tee`, `plugin_katana`):** Role-based moderation and builder tools.
- **Operations (`plugin_perf`, `plugin_reboot`):** Tick/IPC profiling and scheduled restarts.

---

## Repository Structure

```text
DDNetPR/
├── core/                         # C++20 patch for DDNet++
├── crates/
│   ├── ddnet_sdk/               # Rust SDK
│   ├── ddnet_plugins/           # IPC router, visual isolator, supervisor
│   └── ddnet-plugin-template/   # Plugin starter template
├── plugins/                     # Ready-to-use Rust plugins
├── docs/                        # Installation and SDK documentation
├── scripts/setup.sh             # Interactive server setup wizard
└── .github/workflows/           # CI and release packaging
```

---

## Quick Start

### 1. Prebuilt Linux x86_64 Bundle

Download `ddnetpr-v11.7.0-lts-linux-x86_64.tar.gz` from the [Releases](../../releases), extract it, and run:

```bash
tar -xzf ddnetpr-v11.7.0-lts-linux-x86_64.tar.gz
cd ddnetpr-v11.7.0-lts-linux-x86_64
./setup.sh
./start.sh
```

Stop the server with:

```bash
./stop.sh
```

### 2. Build from Source

```bash
cargo build --release --workspace
```

Patch and build the C++20 server core:

```bash
git clone https://github.com/DDNetPP/DDNetPP
git -C DDNetPP checkout 4e458fa81
git -C DDNetPP submodule update --init --recursive
git -C DDNetPP apply ../core/ddnetpr_core_v11.7_lts.patch
cmake -S DDNetPP -B DDNetPP/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCLIENT=OFF -DSERVER=ON
cmake --build DDNetPP/build -j$(nproc)
```

---

## Known Issues / Известные проблемы

> **Status:** runtime issues below require live-server reproduction and end-to-end tests. Items that affect build/release quality may be fixed in later commits, but should remain visible until CI or runtime tests confirm a fix.

- CI runs `cargo check --workspace --all-targets` and `cargo test --workspace`, but does not enforce formatting or Clippy. It also does not run the C++ patch in a separate release matrix.
- The C++ patch is currently unverified for some fresh DDNetPP checkouts and requires runtime stress tests for login limits, deep freeze, spectator isolation, and player/session reuse.
- `scripts/setup.sh` runs interactively and updates `sv_name`, port, RCON password, and map configuration without a backup or confirmation-before-overwrite workflow.
- Setup does not fully validate all system dependencies or supported distributions before modifying server configuration.
- RCON/password values can remain in shell history or terminal transcripts when setup is run manually.
- Relative paths such as `build_admins.txt`, `plugins_kv.db`, and logs depend on the manager working directory. Start the manager from the server directory or bind these paths to an explicit server config directory.
- Text-based FIFO/log IPC remains fragile: field parsing and escaped fields must cover all nickname, chat, map, and account variants.
- Map changes do not always guarantee an atomic reset of every plugin's visual pools and transient state.
- `!auth_admin` from older documentation may differ from the current account-role workflow; use role-based staff permissions and verify the active account DB entry.
- Installation docs contain different binary names and directory names across release, source, and setup documentation; instructions have not passed a clean Ubuntu end-to-end installation test.
- Prebuilt Linux x86_64, source build, Windows, macOS, and minimal VPS installations are not uniformly tested.
- Plugin CS uses `/tmp/ddnet_cs_active.flag`, which is OS-specific and may retain state outside normal plugin lifecycle cleanup.
- Plugin CS uses fixed X/Y positions and plant locations designed for `BlmapChill`; it is not yet map-independent.
- Plugin CS uses one large `FastTick` loop and manual state resets. It requires 64-CID stress tests covering disconnect/reconnect, repeated map changes, and all round transitions.
- Several plugins retain state by nickname or CID; nickname changes, CID reuse, and reconnect races can leave stale session state unless every cleanup path is tested together.
- C++ login-rate-limit, deep-freeze, weapon-input, and spectator isolation changes do not yet have dedicated CI/runtime coverage.
- The FIFO/DB protocol can be impacted by ambiguous separators (`|`, `=`, `;`) and extremely large values. IPC payloads and DB list/prefix values need bounded, escaped, or length-prefixed serialization.
- SDK methods that reject invalid CID, score, coordinate, weapon, or visual IDs may silently perform no action instead of returning a caller-visible error.
- Integer operations in plugin economy and database counters are not validated everywhere against overflow. `i64` and `i32` limits need checked arithmetic and regression tests.
- A documented limitation is that live runtime behavior can differ from unit tests because FIFO/event ordering and C++ 50 Hz ticks are timing-dependent.

For implementation details and proposed fixes, see the repository history and open audit notes. Before deployment, run at least:

```bash
cargo test --workspace
cargo build --release --workspace
./start.sh
```

Then test account login, plugin start/stop/reload, 64-player CID reuse, reconnect, map changes, RBAC, DB isolation, CS 2D round transitions, and setup in a clean container/VM.

---

## Writing a Plugin with `ddnet_sdk`

```rust
use ddnet_sdk::prelude::*;

ddnet_sdk::plugin! {
    name: "hello_ddnet",
    desc: "Minimal DDNetPR plugin example",
    admin: false,
    priority: Priority::Normal,
    cmds: [("hello", "", "Greet the server")],
    state: {
        greetings: u64 = 0,
    },
    handle(api, ev) {
        match ev {
            Event::Chat { player, message, .. } if message.trim() == "!hello" => {
                greetings += 1;
                api.whisper(&player, &format!("Hello! Total greetings: {}", greetings));
            }
            Event::TeamChange { player, team, .. } => {
                api.say(&format!("{} switched to team {}", player, team));
            }
            _ => {}
        }
    }
}
```

---

## Documentation

- [`docs/00_INSTALL_FROM_SCRATCH.md`](docs/00_INSTALL_FROM_SCRATCH.md) — source installation
- [`docs/01_SDK_REFERENCE.md`](docs/01_SDK_REFERENCE.md) — SDK reference
- [`docs/02_ADMIN_AND_PLUGINS.md`](docs/02_ADMIN_AND_PLUGINS.md) — plugin and role administration
- [`docs/PluginWriterPrompt.md`](docs/PluginWriterPrompt.md) — AI plugin prompt

---

## License

Licensed under the [MIT License](LICENSE). Built on top of [DDNet++](https://github.com/DDNetPP/DDNetPP) and [DDraceNetwork](https://ddnet.org).
