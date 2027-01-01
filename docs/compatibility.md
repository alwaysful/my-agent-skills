# 호환성

2026-12-29 기준. 서비스의 메뉴와 요금제는 바뀔 수 있다.

## 스킬별

| 스킬 | Claude | ChatGPT | Gemini |
|---|---|---|---|
| find-skills | 있음 | 있음, 실행 시험 안 함 | 있음, 실행 시험 안 함 |
| session-to-skill | 있음 | 있음, 실행 시험 안 함 | 있음, 실행 시험 안 함 |
| math-photo-to-latex | 있음, 실제 사진 시험 안 함 | 없음 | 있음, 실행 시험 안 함 |
| vocab-list-maker | 있음 | 없음 | 없음 |
| stem-solution-guide | 있음 | 없음 | 없음 |
| stem-answer-check | 있음 | 없음 | 없음 |
| concept-workbook | 있음 | 없음 | 없음 |

`vocab-list-maker`는 파이썬 스크립트로 단어 목록과 글꼴을 인터넷에서 받아 PDF를 만든다. 스크립트가 인터넷에 접속하지 못하는 서비스에서는 그대로 쓸 수 없다. `concept-workbook`도 PDF를 만들 때 파이썬, Chromium, 인터넷이 필요하다.

## 서비스별 차이

| | Claude | ChatGPT | Gemini 앱 |
|---|---|---|---|
| 스킬 형식 | SKILL.md | SKILL.md | SKILL.md |
| 추가하는 곳 | Claude Code는 `~/.claude/skills/` | 플러그인(Plugins) > 스킬(Skills) > 추가(Add) | 맞춤설정 > 스킬 > 만들기 |
| 스크립트 | Claude Code에서 실행 가능 | 일반 채팅에서는 실행되지 않을 수 있음 (공식 문서로 확인 못 함) | 인터넷 접속은 막힘 |
| 주의할 점 | 앱에서는 `npx skills add`로 계정에 추가되지 않음 | 개인 요금제에서 쓸 수 있는지 요금제 페이지와 도움말의 설명이 다름 | Canvas, Deep Research와 함께 쓸 수 없음 |

## 참고

- ChatGPT: [요금제](https://chatgpt.com/pricing/), [스킬 도움말](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- Gemini: [스킬 도움말](https://support.google.com/gemini/answer/17094296), [제한 사항](https://support.google.com/gemini/answer/18977944)
