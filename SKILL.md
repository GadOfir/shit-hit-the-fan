---
name: shit-hit-the-fan
description: >
  Emergency triage router. When something breaks, categorize the symptom, scope the
  blast radius, probe once, then route to the skill that fixes it. General-purpose:
  map the categories to whatever skills your project has. Works standalone.
argument-hint: "[what broke]"
disable-model-invocation: true
---

# Shit Hit The Fan — SOS Triage Router

When everything is on fire, this tells you which skill to reach for next.
It does not fix anything itself — it categorizes, scopes, and routes.

## Invocation — user-only for now

`disable-model-invocation: true`. **You** invoke this, deliberately, when something
breaks. The agent does not auto-trigger it.

> **Automate later.** Once you have run real incidents through this router and trust
> its category→skill mapping, flip `disable-model-invocation` to `false` so triage
> fires automatically on failure signals. Keep it user-only until the system is tested.

## Standalone-first

This router works with zero other skills installed — it will still categorize, scope,
and hand you a plain-language "go fix X here" report. The routes below are **advisory**:
route to a sibling *if you have it*, otherwise route to your own equivalent skill.

## The protocol

1. **Categorize** — what kind of failure is this?
2. **Scope** — blast radius: one user, one workspace, everyone.
3. **Probe** — gather ONE datapoint that confirms the fix direction.
4. **Route** — hand the scope report to the skill that owns the fix.

## Category → skill routing (advisory)

Map each symptom to a skill you actually have. Suggested wiring when the Kingdom
siblings are installed — otherwise substitute your own:

| Symptom | Route to (if installed) | Fallback |
|---|---|---|
| Rules broken / contract drift | CONTRACTX (walk + gap) | Your rules doc |
| Recurring / structural debt | TechDebt (`scan`) | Manual code review |
| Bad agent session, needs a lesson | Agent Retro | Post-mortem notes |
| Needs a real plan before fixing | GodsPlan | Your planning doc |
| GUI / Infra / Workflow / Data | Your project's domain skill | Manual fix |

If none is installed, the router still delivers steps 1–3 as a written triage report.

## Customize

This is a template skeleton. Edit the category rows to match your project's real
domains and skills. The router is the skeleton — you add the muscles.
