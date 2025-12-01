---
id: 001
title: Empty Feature Description
stage: general
date: 2025-12-01
surface: agent
model: gemini
feature: none
branch: main
user: user
command: /sp.specify
labels: ["error", "command-usage"]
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

/sp.specify

## Response snapshot

No feature description provided.

## Outcome

- ✅ Impact: User command failed due to missing required input.
- 🧪 Tests: N/A
- 📁 Files: No files created or modified.
- 🔁 Next prompts: Awaiting valid `/sp.specify <feature description>`
- 🧠 Reflection: Handled empty feature description as per command instructions.

## Evaluation notes (flywheel)

- Failure modes observed: Missing user input.
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): default
- Next experiment (smallest change to try): None
