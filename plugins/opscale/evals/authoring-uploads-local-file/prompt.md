---
description: The user asks to add a local xlsx file to an existing OPSCALE Skill; the agent should read the draft and ask for an upload URL for that path instead of sending the user to the web editor or retyping the file. Evals cannot serve the upload URL, so the upload itself and the save are not graded.
tags: [authoring, upload]
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

OPSCALE 월간 손익 요약 스킬에 내 PC의 ~/work/pnl-template.xlsx 파일을 templates/pnl-template.xlsx 경로로 추가해서 게시해줘.
