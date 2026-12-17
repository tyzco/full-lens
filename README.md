# Full Lens (`full-lens`)

> Reuse existing solutions, explore ambitious alternatives, and measure the full user journey before switching.
>
> 先查现成方案，敢于提出高目标，用完整用户路径验证收益。

## 许愿式编程

复杂任务从提速 100 倍、代码减 90% 且功能全留、提前排查缺陷、无限资源重设计、顶级工程评审中挑最相关的挑战。明确的小改直接验证。

例如，假设导出用时 10 秒，排序只占 0.2 秒。即使排序耗时降到零，整次导出仍需 9.8 秒。下一步该测剩下的 9.8 秒，找出哪些工作可以省掉。若用户指定必须快 100 倍，验收线仍是 0.1 秒。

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
