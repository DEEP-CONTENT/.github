<div align="center">

<!-- Optional banner: drop a 1280×320 PNG at .github/profile/banner.png and uncomment -->
<!-- <img src="profile/banner.png" alt="Deep Content" /> -->

# Deep Content

**For a new era of knowledge work.**

The AI division of [Heise](https://www.heise.de/) — bringing generative AI into the workflows of mid- and large-sized enterprises, with the data protection, compliance, and governance that real-world use demands.

[Website](https://deep-content.io/) · [The Decoder](https://the-decoder.com/) · [Heise Group](https://www.heise.de/)

</div>

---

## What we build

We help organizations adopt generative AI as part of how their teams actually work — not as a side experiment.

| Product | What it does |
|---|---|
| **heise KI Pro** | Strategic AI consulting, training, and a community platform anchored by *The Decoder*. |
| **heise I/O** | Central enterprise platform for managing generative AI workflows with data protection, compliance, and quality governance. |
| **heise AI App** | Social-media content generator for marketing teams who need fast, on-brand output across channels. |

Learn more at [deep-content.io](https://deep-content.io/).

---

## Open source

This is where we share the tooling we build for ourselves and our customers — the parts that work better in the open.

### 🧭 [skill-advisor](https://github.com/DEEP-CONTENT/skill-advisor)

> Auto-route every Claude Code prompt to the right skill, subagent, or slash command — silently, locally, with zero API keys.

A `UserPromptSubmit` hook for [Claude Code](https://claude.com/claude-code) that matches every prompt you type against your installed skill, subagent, and slash-command library, then nudges Claude toward the best fit. Embedding-only by default (~0.3 s warm), with an optional LLM judge for higher-precision routing. Lifecycle-aware: drives a `planning → implementation → review → correction → complete` arc for substantive tasks.

- 🔒 **Local-first** — embeddings via `fastembed`, no API keys, no external services
- 🧩 **Bring-your-own library** — scans `~/.claude/skills/`, plugin marketplaces, and any roots you configure
- ♻️ **Fail-safe** — any error or budget overrun exits silent; your prompt always reaches the model
- 📊 **Opt-in telemetry** — local JSONL with hashed prompts; dead-skill detection out of the box

```bash
git clone https://github.com/DEEP-CONTENT/skill-advisor.git && cd skill-advisor
uv tool install .
skill-advisor install
```

[Read the full docs →](https://github.com/DEEP-CONTENT/skill-advisor#readme)

---

## Working with us

- **Enterprise AI projects, consulting, and platform access:** [deep-content.io](https://deep-content.io/)
- **Open source issues and contributions:** open an issue or PR on the relevant repo
- **General contact:** [dev@deep-content.io](mailto:dev@deep-content.io)

---

<div align="center">

<sub>Part of the <a href="https://www.heise.de/">Heise Group</a> · Hannover, Germany</sub>

</div>
