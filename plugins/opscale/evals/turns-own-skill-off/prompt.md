---
description: The user asks to turn one OPSCALE Skill off for their own account. The agent should read the user's Skill settings first, turn off only the named Skill with its skill_project_id, and say that the change applies to this account from a new session. It must not run the Skill or use the authoring tools.
tags: [settings]
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

OPSCALE 월간 손익 요약 스킬은 내 계정에서 꺼 줘. 나는 안 써.
