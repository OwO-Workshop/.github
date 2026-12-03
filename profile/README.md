# OwO Workshop

Open-source, agent-agnostic developer tools and physical desk hardware by [`constdecimalserrno`](https://constdecimalserrno.dev/). Free forever, no CLA, no telemetry, no vendor lock-in.

Works with Claude Code, Codex, Antigravity, OpenCode, Goose, Aider, or any CLI coding agent.

## The Stack

| Layer | Repo | What it is | License |
|---|---|---|---|
| **Layer 0** | [owo-harness](https://github.com/OwO-Workshop/owo-harness) | Pull-only `AGENTS.md` rules, portable `SKILL.md` workflows, `artifact`, macros, and `OwO Monitor`. Zero OwO dependencies - used to build every other repo here. | MIT |
| **Layer 1** | [owo-mux](https://github.com/OwO-Workshop/owo-mux) | Native macOS Rust + GPUI + `libghostty-vt` agent multiplexer for running parallel local and SSH sessions with 2-color OwO Buddies, worktree ticket dispatch, and docked artifacts. | Apache-2.0 |
| **Layer 2** | [owo-hardware](https://github.com/OwO-Workshop/owo-hardware) | Open-hardware CNC matte-black & satin-brass desk companions (`S1-Audio` AMOLED + Foley + RGB wedge, 3-key hot-swap `OwO Pad`), `OwO Helper` macOS app, `@owo-workshop/mcp`, and `OwO Studio` web configurator. | Apache-2.0 + CERN-OHL-P-2.0 |
| **Common Hub** | [owo-spec](https://github.com/OwO-Workshop/owo-spec) | Canonical Brand Kit, design tokens, 2-color Pincer-family sprite sheets, shared `~/.config/owo/` schemas, Wire Protocol v1 vectors, and MCP registry. | Apache-2.0 |
| **Distribution** | [homebrew-tap](https://github.com/OwO-Workshop/homebrew-tap) | Homebrew tap (`brew tap OwO-Workshop/tap`) distributing `owo-monitor`, `owo-mux`, and `owo-helper`. | MIT |

## Forever Open Source

Every repository in **OwO Workshop** uses **No CLA (Inbound = Outbound)** - contributors keep copyright under the repo's open license, so unilateral closed-source relicensing is off the table. See [CONTRIBUTING.md](../CONTRIBUTING.md), [TRADEMARK.md](../TRADEMARK.md), and [SECURITY.md](../SECURITY.md).
