---
id: 004
title: Plan without Feature
stage: general
date: 2025-12-01
surface: agent
model: gemini
feature: none
branch: main
user: user
command: /sp.plan
labels: ["error", "workflow"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - none
tests:
 - none
---

## Prompt

/sp.plan fill this according to project

## Response snapshot

Command failed. The `/sp.plan` command requires an active feature specification.
You are currently on the `master` branch and no feature specification was found.
Please use `/sp.specify <description>` first to define a feature (e.g., `/sp.specify "Setup initial documentation structure"`).

## Outcome

- ✅ Impact: Blocked invalid workflow execution.
- 🧪 Tests: N/A
- 📁 Files: No changes.
- 🔁 Next prompts: /sp.specify ...
- 🧠 Reflection: User persisted in planning without a spec. Guided back to specify.

## Evaluation notes (flywheel)

- Failure modes observed: Out of order command usage.
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): default
- Next experiment (smallest change to try): None
