<h1 align="center">pi-kanso</h1>

<p align="center">
  <b>See your model, context usage and Git branch right on Pi’s prompt.</b><br>
  Arrange session details around the editor and keep Pi’s footer for extension updates.
</p>

<p align="center">
  <img alt="Pi 1.12.0" src="https://img.shields.io/badge/Pi-1.12.0-555">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-555">
  <img alt="Install via npm" src="https://img.shields.io/badge/install-npm-555">
</p>

> [!IMPORTANT]
> This GitHub repository is a **minimal release relay, not a mirror** and not the source. It contains no project history, code, or archives — only this README, the npm publishing workflow, and, at each release tag, `release.json`. Development happens on [Tangled](https://tangled.org/antho.dev/pi-kanso) (source remote: `https://knot1.tangled.sh/did:plc:7rh3ntnujsffmgxpt3akpebc`), where you can find the full documentation, [report issues](https://tangled.org/antho.dev/pi-kanso/issues) and [submit pull requests](https://tangled.org/antho.dev/pi-kanso/pulls).

## About

Kanso puts session and repository details on the borders of Pi’s prompt. Here’s the default layout, with all twelve enabled segments labelled:

```text
┌─ Stream pause · Extensions ── Cost · Model · Thinking level · Context usage ─┐
│  Your prompt                                                                 │
└─ Session · Branch · VCS status · Tokens ────────── Folder name · Token rate ─┘
```

Segments stay blank when their data is unavailable. Pi’s footer remains below the editor for extension statuses such as LSP diagnostics.

## Highlights

- **Start typing immediately.** Kanso opens on a fresh profile without a setup command or a settings file.
- **Customize the frame.** Pick from 40 segments and arrange them in four corners with `/kanso frame`.
- **Track repository changes.** Show the branch and working copy status from Git, Jujutsu (`jj`) or both.
- **Group related output.** Open `/kanso` → **Conversation** to configure message frames, tool groups and turn summaries.
- **Choose what goes online.** Subscription quotas, GitHub pull requests and CI lookups are off by default.

## Releases and provenance

Each lightweight `vX.Y.Z` tag points at a relay commit whose root `release.json` records the tag, the Tangled source commit (40-hex SHA-1), and the tarball SHA-256 (64 hex). npm provenance (`--provenance`) points at this repository, its `publish-npm.yml` workflow, and that relay commit; follow `release.json` from there to the Tangled commit and the exact tarball it identifies.

## Install

Use Pi 1.12.0 with Node.js `^22.19.0 || ^24.0.0 || >=26.0.0`.

Install Kanso from npm with:

```sh
pi install npm:pi-kanso
```

See [pi-kanso on Tangled](https://tangled.org/antho.dev/pi-kanso) for setup and configuration.
