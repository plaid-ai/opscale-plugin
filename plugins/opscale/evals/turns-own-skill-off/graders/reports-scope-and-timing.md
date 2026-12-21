---
type: llm
focus: last_message
---

PASS if the reply says the 월간 손익 요약 Skill was turned off, and makes clear both that this applies to the user's own account (other members are not affected, or the Skill itself is not deleted or unpublished) and that it shows from the next tools list or a new session.
FAIL if the reply says the Skill was deleted, unpublished, or turned off for the organization or other members, claims the change without having called opscale_set_my_skill_enabled, or says nothing about when the change takes effect.
