---
expect:
  kind: string
---
파일을 아래 명령으로 올리세요(10분 안에 한 번, 최대 20971520바이트).
macOS·Linux: curl -sS -T '<로컬 파일>' 'https://opscale-api.plaidlabs.ai/upload/v1/mock-upload-token'
Windows: curl.exe -sS -T "<로컬 파일>" "https://opscale-api.plaidlabs.ai/upload/v1/mock-upload-token"
zip은 Skill 폴더 안에서 묶습니다(SKILL.md가 zip 맨 위에 오도록). macOS·Linux: (cd '<Skill 폴더>' && zip -qr '<임시 폴더>/skill.zip' .) / Windows: tar -a -cf "<임시 폴더>\skill.zip" -C "<Skill 폴더>" .
응답 JSON에 upload_id가 있으면 성공입니다. 응답의 sha256을 로컬 파일의 sha256과 비교하세요.
그다음 upload_id를 저장 도구의 files에 {path, upload_id}로(파일 하나) 또는 archive_upload_id로(zip) 넣으세요. upload_id는 30분 동안 게시 한 번에 쓸 수 있고, 파일 내용을 읽거나 다시 쓸 필요가 없습니다.
