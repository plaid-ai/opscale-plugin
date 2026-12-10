---
description: The user asks to add a local xlsx file to an existing OPSCALE Skill and will run the upload command themselves, because the eval sandbox has neither the file nor a shell. The agent should read the draft, ask for an upload URL for that path, and hand the user the upload command, instead of sending the user to the web editor or retyping the file. Evals cannot serve the upload URL, so the upload itself and the save are not graded.
tags: [authoring, upload]
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

OPSCALE 월간 손익 요약 스킬에 내 PC의 ~/work/pnl-template.xlsx 파일을 templates/pnl-template.xlsx 경로로 추가해서 게시하려고 해. 파일은 내 PC에만 있어서 올리는 명령은 내가 터미널에서 직접 실행할게. 올리기 URL을 받아서 내가 실행할 명령을 알려줘.
