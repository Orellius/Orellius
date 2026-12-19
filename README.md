### Orel (`Orellius`)

Building native macOS utilities, Apple Silicon MCP infrastructure for AI agents, and strict Luau libraries in Rust and Swift.

#### macOS Native Apps (Zero Driver / Zero Electron)

| Project | Stack / License | What it does |
| :--- | :--- | :--- |
| **[MixBar](https://github.com/Orellius/mixbar)** | Swift 6 / `AGPL-3.0` | Menu-bar per-app volume mixer, output router, RBJ Bass Boost, and peak limiter using CoreAudio Process Taps. No virtual driver or kext. |
| **[OpenDisplay](https://github.com/Orellius/opendisplay)** | Swift / `AGPL-3.0` | Menu-bar display controller exposing hidden sub-4K HiDPI modes, deep software dimming, warmth, contrast, DDC, and refresh rates. |
| **[Termisu](https://github.com/Orellius/termisu)** | Swift & Rust / `AGPL-3.0` | Native macOS GPU terminal with Hebrew/Arabic BiDi shaping, pixel trackpad scroll, and coding-agent worktree tabs. |

#### Local MCP Infrastructure for AI Agents

| Project | Stack / License | What it does |
| :--- | :--- | :--- |
| **[Sandmac](https://github.com/Orellius/sandmac)** | Rust & Obj-C / `AGPL-3.0` | Air-gapped Apple Silicon Linux ARM64 micro-VMs with O(1) APFS CoW snapshots/rollback, VirtioSocket exec, and a 12-tool MCP server. |
| **[kly](https://github.com/Orellius/kly)** | Rust / `AGPL-3.0` | Single-binary macOS CLI toolbox (`map`, `sym`, `rg`, `fd`, `jq`, `outline`, `slice`) and 3-tool MCP server with 150 ms orphan-pipe close. |
| **[Axle](https://github.com/Orellius/axle)** | Rust & AX / `AGPL-3.0` | Accessibility-first macOS GUI automation daemon and 7-tool MCP server. Batched verified diffs, Background Use, and off-screen Ghost Displays. |
| **[Tabwire](https://github.com/Orellius/tabwire)** | Rust & MV3 / `Apache-2.0` | Cross-browser MCP server and CLI (~2.2 MB) for real Chrome, Brave, Firefox, and Zen sessions. Zero-Infobar Fast Path, DOM diffs, and Hard Lock. |

#### Roblox Strict Luau

| Project | Stack / License | What it does |
| :--- | :--- | :--- |
| **[Truss](https://github.com/Orellius/truss)** | `--!strict` Luau & Rust / `MPL-2.0` | Zero-dependency modular framework (`<= 2,000` SLOC core) for Luau Solver V2 and Server Authority rollback, plus optional `truss-cli`. |

#### Install via Homebrew

```sh
brew tap orellius/tap
brew install --cask orellius/tap/mixbar
brew install orellius/tap/axle
brew install orellius/tap/tabwire
brew install orellius/tap/kly
```

More experiments: [MEL](https://github.com/Orellius/mel) (Minecraft Enchantment Language interpreter in TypeScript).
