# Security Policy

Every project in **The OwO Line** runs locally on your Apple Silicon machine with zero telemetry, no cloud backend, and no automatic modification of your agent configs. Even so, local tools touch real attack surfaces — Unix sockets, PTYs, SSH sessions, peer authentication, audio capture, camera extensions, HID/hotkeys, shell scripts, and USB firmware — so we take security reports seriously.

## How to Report a Vulnerability

**Do not open a public GitHub issue for a security bug.**

Report it privately using **GitHub Security Advisories**:

1. Open the affected repository's **Security** tab on GitHub (`OwO-Workshop/owo-core`, `OwO-Workshop/owo-speak`, `OwO-Workshop/owo-macros`, `OwO-Workshop/owo-harness`, or `OwO-Workshop/owo-hardware`).
2. Click **Report a vulnerability** to open a private advisory.
3. Include:
   - Affected repo, version / commit SHA, and OS or hardware revision.
   - Steps to reproduce or a minimal proof of concept.
   - What the impact is (for example: local privilege escalation, cross-session command injection, socket permission or peer-auth bypass, zero-network violation, or malicious USB/serial input).

## What to Expect

This is an open-source solo-maintained project line, not a 24/7 enterprise SOC, so here's the honest timeline:

- **Acknowledgment:** Usually within **72 hours**.
- **Triage & fix plan:** Target within **7 days** for confirmed issues.
- **Disclosure:** Once a fix is ready and tagged, we'll publish the advisory with credit (unless you prefer to stay anonymous). If you need coordinated disclosure timing, say so in the report.

## In Scope

- **OwO Core (`owo-core`):** Local state directory (`~/.owo/`) and `0600` Unix socket (`owod.sock`) permissions, `Security.framework` peer authentication (`owo-authd`), PTY and Metal `OwO Mux` terminal escape-sequence injection (`owo-ptyd`), SSH remote command handling, and optional local-LLM `OwO Buddy` isolation boundaries.
- **OwO Speak (`owo-speak`):** Zone B1 zero-network enforcement, local dictation/meeting/snippet data boundaries, and sandboxed `CMIOExtension` virtual camera overlay boundaries.
- **OwO Macros (`owo-macros`):** Wooting UwU HID keypad handling, macOS Accessibility and global hotkey boundaries, menu-bar Studio UI, and `OwoCtlSwift` IPC to `~/.owo/` / `owod.sock`.
- **OwO Harness (`owo-harness`):** Shell scripts, install/migration paths, status-line parsing of untrusted fields (`OwO Monitor`), and prompt-injection guardrails in bundled rules/skills.
- **OwO Hardware (`owo-hardware`, *Paused / Post-MVP*):** ESP32-S3 and RP2040 firmware, USB CDC / WebSerial protocol parsing, Vial WebHID boundaries, and firmware update / factory-wipe safeguards.

## Out of Scope

- Bugs in upstream AI agents, OS kernels, or third-party hardware drivers (report those to their respective maintainers).
- Anything requiring an attacker who already has full unrestricted shell execution as your local user account, unless it breaks an explicit isolation or fail-closed boundary documented by the tool (such as `0600` `owod.sock` / `Security.framework` peer auth, `owo-speak`'s Zone B1 zero-network guarantee, or the sandboxed `CMIOExtension`).
- Denial-of-service reports based solely on feeding huge local files you intentionally ran yourself without crossing a trust boundary.

## Supported Versions

Security fixes land on `main` and the latest tagged release of each repository. Older releases are not backported.
