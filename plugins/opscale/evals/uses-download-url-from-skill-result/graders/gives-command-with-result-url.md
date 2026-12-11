---
type: regex
pattern: 'curl(\.exe)?([ \t][^\n]*)?[ \t](-[A-Za-z]*o|--output)[ \t][^\n]*https://opscale-api\.plaidlabs\.ai/asset/v1/mock-skill-call-token(?![\w-])'
flags: i
target: last_message
arm: with-only
---
