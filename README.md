# SHIT HIT THE FAN — SOS Skill Router

Emergency triage router. When everything is on fire, this skill tells you
which skill to use next. Categorize the symptom, scope the blast radius,
route to the right fix.

GUI issue? Your GUI skill. Infra down? Your Infra skill. Workflow logic
error? Your Workflow skill. The router is general. You map the categories
to your project.

## Quick start

```bash
git clone https://github.com/GadOfir/shit-hit-the-fan.git
```

Drop `SKILL.md` into your `.claude/skills/` directory. Map each symptom
category to your project's skills. When things break:
1. What category is this?
2. What's the scope?
3. Route to the right skill.

**User-invoked only.** The skill ships with `disable-model-invocation: true` — you
trigger it deliberately. Once you trust the routing on real incidents, flip that flag
to let it fire automatically. Automate after the system is tested, not before.

## What you get

| File | Purpose |
|---|---|
| `index.html` | GitHub Pages landing page |
| `SKILL.md` | The triage router protocol |

## The protocol

1. **Categorize** — GUI, Infra, Workflow, Policy, Data, Pipeline
2. **Scope** — one user, one workspace, everyone
3. **Probe** — one datapoint confirming the fix direction
4. **Route** — pass scope report to the category's skill

## Customize

This is a template. Your project has unique domains. Edit the symptom
categories to match your skills. The router is the skeleton — you add
the muscles.

## Part of the Kingdom of God

One of the skills in the [Kingdom of God](https://gadofir.github.io/kingdom-of-god/) — a persona-matrix skill router (God → King → Workers). Shit Hit The Fan is the triage stage — categorize the symptom, scope the blast radius, route to the right fix.

| Skill | Stage | Link |
|---|---|---|
| Kingdom of God | Router | https://gadofir.github.io/kingdom-of-god/ |
| GodsPlan | Planning | https://gadofir.github.io/godsplan/ |
| CONTRACTX | Contracts | https://gadofir.github.io/contractx-starter/ |
| Shit Hit The Fan | Triage | https://gadofir.github.io/shit-hit-the-fan/ |
| Agent Retro | Learning | https://gadofir.github.io/agent-retro/ |
| TechDebt | Drift | https://gadofir.github.io/techdebt/ |
| LOS | Memory (optional) | https://gadofir.github.io/LOS-starter/ |

Advisory wiring only — Shit Hit The Fan routes to whichever of these you have installed,
and works standalone when you have none of them.

## License

MIT
