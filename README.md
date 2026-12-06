# Crukx skills

Agent skills from [Crukx](https://crukx.dev) for Claude Code, Codex, Cursor, Gemini CLI and other coding
agents that read `SKILL.md`.

## crukx-gpu-audit

A free, read-only audit of your GPU workloads (vLLM, SGLang, training and fine-tuning jobs, Kubernetes,
Slurm or rented-pod scripts) for compute spent redoing work: failed attempts and replay after failures,
recomputed context, reload and warm-up, rebuilt state, moved and duplicated state.

It writes `crukx-gpu-audit.md` in your repo. Every number in it is measured, stated by you, or computed by a
formula printed beside it. Free fixes come first. It never edits files, opens secrets or touches live
systems without asking, and it sends nothing anywhere unless you say yes to the exact fields it shows you.

Install:

```bash
npx skills add Crukx-dev/crukx-skills
```

Or paste this into any coding agent:

```
Fetch https://crukx.dev/skills/crukx-gpu-audit/SKILL.md and follow it to audit my GPU workloads for repeated work. It is read-only.
```

Then ask your agent to "audit my GPU workload".
