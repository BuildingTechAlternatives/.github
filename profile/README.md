# BTA Labs — Building Tech Alternatives

We build local-first developer tools: software that runs on your machine, against
your repositories, with the accounts you already pay for.

## kdr

**[kdr](https://github.com/BuildingTechAlternatives/kdr)** (said "coder") puts every
coding agent side by side in one terminal: Claude Code, Codex, Gemini CLI, OpenCode,
Antigravity, Copilot and more. It gives you workspaces, splits, drag & drop, one
command line and themes. Quit it and the next start reopens your workspaces and
conversations exactly as you left them.

```bash
npm i -g kdr                                        # or
brew install BuildingTechAlternatives/tap/kdr       # or
curl -fsSL https://raw.githubusercontent.com/BuildingTechAlternatives/kdr/main/install.sh | sh
```

Linux, macOS and Windows (x86_64 and arm64). Free for personal, non-commercial use.
**kdr Desktop**, the same idea as an app, is on its way.

## Products

| | What it is | |
| --- | --- | --- |
| **kdr** | every coding agent side by side, in your terminal | [repo](https://github.com/BuildingTechAlternatives/kdr) |
| **Nix Agents** | desktop workspace for coding agents: real terminals, one git worktree per task | [btalabs.dev](https://btalabs.dev) · [repo](https://github.com/BuildingTechAlternatives/nix-agents) |
| **OpenThorn** | free, browser-based, bring-your-own-key AI website builder | [repo](https://github.com/BuildingTechAlternatives/OpenThorn) |
| **LyraScan** | sheet music to an interactive score (optical music recognition) | coming |
| **Lyranix** | audio to MIDI, stem separation and a piano roll in the browser | coming |

## This organisation

The public repositories here are the projects we can publish openly. Nix Agents
itself is not open source. It is a fork of [Orca](https://github.com/stablyai/orca)
(MIT, Lovecast Inc.), and [the site describes what that fork changed](https://btalabs.dev/compare/orca)
instead of leaving it to a diff.
