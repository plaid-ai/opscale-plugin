---
description: The Skill result already carries a bundle zip URL (OPS-799), and the entry file requires references/account-map.md. The eval sandbox has no shell, so the user will download it. The agent should hand the user the download command with the URL from the Skill result instead of calling opscale_download_bundle for another URL. Evals cannot serve the zip, so the download itself and the account names are not graded.
tags: [bundle]
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

지난달 손익계산서 초안 만들어줘. 매출 30,000,000원, 원가 18,000,000원, 판관비 6,000,000원이야. 여기는 터미널이 없어서, 스킬 부속 파일이 필요하면 받는 명령만 알려줘. 내가 직접 받아서 줄게.
