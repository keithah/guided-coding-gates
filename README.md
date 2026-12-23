# guided-coding-gates

An agent skill (SKILL.md, Agent Skills format) that applies requirement-to-test gating, event-triggered guards, a fresh-eyes review and a bounded repair pass to coding work.

Adapted from the ideas in the PathGuided "Workhorses" preprint (Ryan Mahoney, Dec 2026, not peer reviewed): https://pathguided.com/reports/workhorses. This is an independent write-up of the method, not the pi-modulator software.

## Install

```bash
# Command Code
cmd skills add keithah/guided-coding-gates --global

# Most other CLIs (Claude Code, Codex, Gemini CLI, Cursor, ...)
npx skills add keithah/guided-coding-gates -g

# Manual (Codebuff, Command Code and others read ~/.agents/skills)
git clone https://github.com/keithah/guided-coding-gates ~/.agents/skills/guided-coding-gates
```
