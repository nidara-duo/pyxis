# pyxis

[![Tests](https://github.com/nidara-duo/pyxis/actions/workflows/ci.yml/badge.svg)](https://github.com/nidara-duo/pyxis/actions/workflows/ci.yml) [![Autoupdate](https://github.com/nidara-duo/pyxis/actions/workflows/autoupdate.yml/badge.svg)](https://github.com/nidara-duo/pyxis/actions/workflows/autoupdate.yml)

Personal [Scoop](https://scoop.sh) bucket for Windows x64 (`64bit`) software from GitHub releases.

*Pyxis* (πυξίς) — an ancient Greek box/vessel for keeping personal things in one place.

## Usage

Add the bucket and install packages:

```pwsh
scoop bucket add pyxis https://github.com/nidara-duo/pyxis
scoop install pyxis/rake
```

## Packages

| Package | Description | Upstream |
| :--- | :--- | :--- |
| `ardia` | Free, open-source Chromium browser with Arc's sidebar, Dia's polish, and built-in uBlock Origin | [ardia-browser/ardia](https://github.com/ardia-browser/ardia) |
| `argus` | A modern task manager for Windows, built with Rust and GPUI Kit | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) |
| `concat` | The open-source CapCut alternative (with MCP) | [jub0t/Concat](https://github.com/jub0t/Concat) |
| `cooplex` | Классическая головоломка-экшен с кооперативом на Rust + Bevy: кампания из 50 уровней и 22 классических набора | [nidara-duo/cooplex](https://github.com/nidara-duo/cooplex) |
| `deskdive` | Native desktop control for AI agents and coding tools | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) |
| `gemini-cli` | An open-source AI agent that brings the power of Gemini directly into your terminal | [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| `glint` | A fast file explorer for Windows: every folder's size, instant search across NTFS drives, and ripgrep search inside files | [shadijhade/glint](https://github.com/shadijhade/glint) |
| `goose` | Open source AI agent for coding, research, and automation (CLI) | [aaif-goose/goose](https://github.com/aaif-goose/goose) |
| `herdr` | Desktop app for terminals and coding agents | [herdrdev/herdr-app](https://github.com/herdrdev/herdr-app) |
| `imgpui` | Minimalist, GPU-accelerated desktop image viewer written in Rust with GPUI | [nidara-duo/imgpui](https://github.com/nidara-duo/imgpui) |
| `kilocode` | The AI coding agent built for the terminal | [Kilo-Org/kilocode](https://github.com/Kilo-Org/kilocode) |
| `mangodisk` | Safety-first disk cleaner and space analyzer with duplicate cleanup, app uninstall, and system optimization | [harry0703/MangoDisk](https://github.com/harry0703/MangoDisk) |
| `moli` | Best headless browser for AI agents. Lite, Fast, High-Compatibility. Built in Rust | [lexmount/moli](https://github.com/lexmount/moli) |
| `montesuma-rs` | The Treasures of Montezuma (Сокровища Монтесумы) match-3 game in Rust + macroquad | [nidara-duo/montesuma-rs](https://github.com/nidara-duo/montesuma-rs) |
| `paopao-rs` | «Зимние парочки» — новогодняя игра на Rust и macroquad | [nidara-duo/paopao-rs](https://github.com/nidara-duo/paopao-rs) |
| `rake` | Scoop-compatible package manager for Windows written in Rust | [nidara-duo/rake](https://github.com/nidara-duo/rake) |
| `rscode` | Visual Studio Code rebuilt in Rust | [rokartur/rscode](https://github.com/rokartur/rscode) |
| `sculta` | Pure-Rust 3D modeling engine for AI agents (CLI + MCP server) | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) |
| `verus` | Verified Rust for low-level systems code | [verus-lang/verus](https://github.com/verus-lang/verus) |
| `zuma-rs` | Новогодняя Зума — аркада в духе Zuma Deluxe на Rust с процедурной графикой, звуками и музыкой | [nidara-duo/zuma-rs](https://github.com/nidara-duo/zuma-rs) |

## Updates

GitHub Actions (`.github/workflows/autoupdate.yml`) checks upstream GitHub releases every 6 hours (and on manual `workflow_dispatch`), validates each updated manifest against Scoop's schema, and commits changes one package per commit (`<app>: Update to version <version>`).

Manifests disable built-in self-updates and background update checks so updates are managed exclusively via Scoop (`scoop update`).

To check a manifest locally:

```pwsh
.\bin\checkver.ps1 rake
```
