<p align="center">
  <a href="https://starness.dev">
    <img src="https://starness.dev/og-image.png" alt="Starness — Statecharts for AI Agents, Harnesses, and Workflows" width="760" />
  </a>
</p>

<h1 align="center">Starness</h1>

<p align="center">
  <strong>Statecharts for AI agents, harnesses, and workflows.</strong><br />
  Verified before they run. Built-in diagrams. Shared as a single file.
</p>

<p align="center">
  <a href="https://starness.dev">Website</a> ·
  <a href="https://starness.dev/getting-started/install/">Docs</a> ·
  <a href="https://starness.dev/catalog/">Workflow Catalog</a> ·
  <a href="https://starness.dev/releases/">Releases</a>
</p>

---

**Starness** is a Rust runtime and statically typechecked Starlark DSL for deterministic control flow around non-deterministic AI — LLMs (`@starness/llm`), calibrated decision models (`@starness/decide`), ACP coding harnesses (`@starness/acp`), MCP servers (`@starness/mcp`), HTTP/CLI execution, OS Keychain secret hygiene, deterministic offline testing (`@starness/test`), and dual-target Terminal TUI + Web Studio UIs.

### Quick Install

```bash
# Homebrew (macOS / Linux)
brew install starness-dev/tap/starness

# Shell installer
curl -fsSL https://starness.dev/install.sh | sh

# Agent Skill (for coding agents)
npx skills add starness-dev/starness
```

### Repositories

| Repository | Description |
| :--- | :--- |
| [**`starness-dev/starness`**](https://github.com/starness-dev/starness) | Rust statechart runtime, typed Starlark DSL, CLI, Web Studio, docs, and verified workflow catalog |
| [**`starness-dev/homebrew-tap`**](https://github.com/starness-dev/homebrew-tap) | Official Homebrew tap for installing and upgrading `starness` |
