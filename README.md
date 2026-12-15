# Full Lens (`full-lens`)

> **Think clearly before writing code** — A lightweight decision-making skill for AI coding agents built around seven practical engineering guardrails.
>
> 全视镜决策技能 —— **考虑一切再动手**：在开始新功能、新模块、技术选型或接手半成品前，用 7 条清晰克制的工程护栏避免盲目造轮子、沉没成本陷阱、假数据自嗨、过度设计与不可维护的改动。

## Core Principles

1. **Check Existing Solutions First（先查现成方案）** — Survey mature open-source libraries, standard protocols, and built-in project capabilities before building from scratch.
2. **Unconventional Shortcuts First（先看能不能「邪修」省成本）** — Before heavy engineering, check if the simplest built-in setting, keybind/config tweak, tool combination, or 5-minute script achieves the goal safely at a fraction of the time and cost (with clear boundaries and a clean fallback path).
3. **Simplicity & Minimal End-to-End Loop（简洁优先与最小闭环）** — Ship the smallest runnable end-to-end version before expanding horizontally or adding speculative abstractions.
4. **Explicit Trade-offs & Risk Surfacing（对齐假设与关键风险）** — Ask only 1–3 decision-changing questions with clear defaults, and proactively call out one hidden risk.
5. **Audit Past & Foresee Future（审过去与看未来）** — Reject sunk-cost bias on half-built projects (propose rebuild vs. patch with migration/rollback when foundations are broken) and preserve clean boundaries for a broader/global optimum.
6. **Real-World Data & Active Human Handoff（真实数据与主动人机求助）** — Ground projects in real public datasets, live APIs, and verifiable citations/entities instead of AI-fabricated mocks; proactively ask the user for help with a simplified 1–3 step guide whenever signup, API keys, or real-world access are needed.
7. **Human-Reviewable Code & Real Verification（人类可读与入口验证）** — Keep module boundaries clean and diffs surgical for human reviewers, then verify through real entry points.

---

## 什么时候值得换方案

把现有实现作为 A，把候选作为 B。在隔离环境中先跑同一条真实路径，比较主指标并检查功能、兼容性和关键边界。只有改善达到预设门槛且关键项无回归，才替换。效果太小、证据不足或出现回归时保留现状。下一轮的收益抵不上成本时，建议在当前结论收手。

## Quick Install

### One-line install (`skills.sh`)

```bash
npx skills add tyzco/full-lens --skill full-lens
```

### Manual install

Copy [`skills/full-lens/`](skills/full-lens/) into your agent's skills directory:

| Client | Install Path |
| --- | --- |
| Google Antigravity | `~/.agents/skills/full-lens/SKILL.md` |
| Claude Code | `~/.claude/skills/full-lens/SKILL.md` |
| Codex | `~/.agents/skills/full-lens/SKILL.md` |
| Other [Agent Skills](https://agentskills.io/specification) clients | `<skills-dir>/full-lens/SKILL.md` |

---

> Advanced domain packs and Pro workflows are maintained privately.

## License

MIT — see [LICENSE](./LICENSE).
