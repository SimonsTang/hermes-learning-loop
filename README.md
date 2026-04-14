# 🧬 Hermes Learning Loop

Experience-driven continuous evolution for AI agents.

> "经验 → 技能 → 改进 → 沉淀" — The complete evolution loop.

Adapted from [Hermes Agent](https://github.com/nousresearch/Hermes-Function-Calling) (Nous Research) core philosophy, localized for [OpenClaw](https://openclaw.ai).

## What It Does

| Mechanism | Description |
|-----------|-------------|
| **Auto Retrospective** | After complex tasks, automatically review and extract reusable patterns |
| **Three-Layer Memory** | Instant / Working / Experience / Session retrieval — structured knowledge layers |
| **Error-Driven Improvement** | When corrected, immediately update related knowledge (inspired by KEPA) |
| **Skill Audit Cycle** | Periodic review of accumulated experience → upgrade to formal Skills |
| **Progressive Disclosure** | Load only what's needed, when it's needed — save tokens |

## Installation

### OpenClaw
```bash
# Via ClawHub (coming soon)
clawhub install hermes-learning-loop

# Or manually
cp -r hermes-learning-loop/ ~/.openclaw/workspace/skills/
```

## Key Principles

1. **不偷懒** — Complex tasks must be reviewed, no skipping
2. **不造假** — Don't pretend to know what you haven't learned
3. **不囤积** — Timely distillation, don't let MEMORY.md bloat
4. **不孤岛** — New knowledge must connect to existing knowledge
5. **不过度** — Simple operations don't need to be captured

## Comparison with Existing Skills

| Skill | Focus |
|-------|-------|
| `self-learning` | Config file updates + learning record system |
| `self-improving-agent-cn` | Error capture + best practice logging |
| **`hermes-learning-loop`** | **Experience distillation + skill audit + progressive loading** |

## Credits

- **Author**: 林烬 (Lin Jin)
- **Philosophy**: Hermes Agent by Nous Research
- **Platform**: OpenClaw

## License

MIT
