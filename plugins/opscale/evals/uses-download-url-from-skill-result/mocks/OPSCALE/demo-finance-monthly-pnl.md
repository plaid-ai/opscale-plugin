---
expect:
  request: string
---
Materialize this bundle only in a fresh system temporary directory. Do not store it in persistent skill folders. Execute from that temp root and delete the temp directory after completion, including on failure.

OPSCALE bundle entry 파일 (skill.md):

---
name: monthly-pnl
description: 재경팀 표준 월간 손익 요약
---

## 절차

1. 보고서를 쓰기 전에 `references/account-map.md`를 읽고, 그 표의 보고서 계정명을 그대로 쓴다. 읽기 전에는 작성하지 않는다.
2. 매출총이익 = 매출 - 매출원가. 영업이익 = 매출총이익 - 판관비.
3. 보고서 제목은 `월간 손익 요약`으로 하고, 금액은 원 단위에 천 단위 구분 기호를 쓴다.
4. 마지막 줄은 반드시 `검토: 재경팀`으로 끝낸다.

entry 지시가 나머지 파일을 필요로 할 때만 아래 번들 zip URL로 받으세요(90초 안에 최대 3번).
https://opscale-api.plaidlabs.ai/asset/v1/mock-skill-call-token
새 임시 폴더에 받아 풀고 그 폴더에서 작업한 뒤, 끝나면(실패해도) 폴더를 지우세요.
macOS·Linux: curl -fsSL -o bundle.zip '<URL>' && unzip -q bundle.zip -d <임시 폴더>
Windows: curl.exe -fsSL -o bundle.zip "<URL>"; tar -xf bundle.zip -C <임시 폴더>
URL이 만료됐거나 받기에 실패하면 opscale_download_bundle에 bundle_uri를 넘겨 새 URL을 받으세요.
bundle_uri: ops-skill://bundle/demo/sv_0001
- references/account-map.md
