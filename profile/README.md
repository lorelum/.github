<div align="center">
  <h1>Lorelum</h1>
  <p><b>Engineering knowledge infrastructure for AI coding agents.</b></p>
  <p>
    <a href="https://lorelum.com">Website</a> ·
    <a href="https://github.com/lorelum/lorelum">Core engine</a> ·
    <a href="https://github.com/lorelum/lorelum/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/lorelum/lorelum/discussions">Discussions</a>
  </p>
</div>

---

## What we're building

AI coding agents (Cursor, Claude Code, Codex, Windsurf…) are powerful but **context-blind to your team's hard-won engineering experience**. Today's fixes — `.cursorrules`, `AGENTS.md`, Skills — dump the whole ruleset into context at once, and attention decay means by message 20 the rules from message 1 are gone.

Lorelum turns team engineering knowledge into **discrete, retrievable, trigger-conditioned *Practices*** — injected into AI context **at the moment of need**, not all at once.

```
Old way  (.cursorrules / AGENTS.md):  dump everything at start → decays → drift by turn 20
Lorelum:                              query on demand → only relevant Practices → fresh each time
```

Our first product is a **structured engineering-knowledge layer** for AI coding: the Practice format, a retrieval engine (embed + metadata + graph), a decision graph (`decisions.yaml`), and a CLI (`lore`) / MCP server that any AI tool can call.

## The name

**Lorelum** = **Lore** (knowledge handed down through practice) + **Lum** (light, as in *lumen*).

The most valuable team knowledge isn't the big architecture decisions — it's the long-tail wisdom scattered across edge cases, performance thresholds, and "we tried it that way and it broke." Turning that *lore* into light AI agents can work by.

## Repositories

| Repo | What | Status |
|---|---|---|
| [`lorelum/lorelum`](https://github.com/lorelum/lorelum) | Core: CLI, local retrieval engine, local MCP server, Practice format | 🟡 Governance ready, implementation starting |
| *more to come* | Knowledge packs, endpoint server, SaaS platform, enterprise | Planned (see [roadmap](https://github.com/lorelum/lorelum#roadmap)) |

## Project status

🟡 **Early development.** No code yet — the specification, license architecture, and contributor agreements are in place. If you want to shape the direction of an AI-native engineering knowledge layer, [this is the moment](https://github.com/lorelum/lorelum/discussions).

## Open-core, done right

Lorelum is **open-core**:
- **Open source forever** — the core engine (Apache 2.0), knowledge packs (CC-BY-4.0), and self-hostable endpoint kernel (AGPL-3.0)
- **Closed source** — the managed SaaS platform and enterprise governance (SSO, audit, compliance)

The boundary: if it lets a developer run the full workflow offline on a personal laptop, it's open source. Paid tiers buy managed ops, collaboration, and compliance — never gated features.

See the [license architecture](https://github.com/lorelum/lorelum#license) for details.

## Get involved

- 💬 [Discussions](https://github.com/lorelum/lorelum/discussions) — ideas, questions, "hi"
- 🤝 [Contributing](https://github.com/lorelum/lorelum/blob/main/CONTRIBUTING.md) — how we work (issue-driven, design-first)
- 🐛 [Issues](https://github.com/lorelum/lorelum/issues) — bugs and feature requests

## Founded by

[**@TatsukiMeng**](https://github.com/TatsukiMeng) — open-source collaboration welcome.

---

<div align="center">
  <sub>把团队的工程经验，化作 AI 可以依循的光。</sub>
</div>
