# my-agent-skills
내가 ai에서 쓰는 스킬 정리해놓은 목록

## 스킬

| 스킬 | 하는 일 | Claude | ChatGPT | Gemini |
|---|---|---|---|---|
| vocab-list-maker | 현재 수준과 목표 수준을 묻고 급수별 외국어 단어장 PDF를 만든다 | [SKILL.md](claude/vocab-list-maker/SKILL.md) | | |
| stem-solution-guide | 수학·과학 문제 파일을 단계별로 풀고 검산해 해설을 쓴다 | [SKILL.md](claude/stem-solution-guide/SKILL.md) | | |
| session-to-skill | 지금까지 한 작업을 돌아보고 다시 쓸 스킬을 제안해 승낙받은 뒤 만든다 | [SKILL.md](claude/session-to-skill/SKILL.md) | [프롬프트](chatgpt/session-to-skill.txt) | [프롬프트](gemini/session-to-skill.txt) |
| find-skills | 작업에 맞는 스킬을 찾아 확인하고 추천한다 | [SKILL.md](claude/find-skills/SKILL.md) | [프롬프트](chatgpt/find-skills.txt) | [프롬프트](gemini/find-skills.txt) |

## 쓰는 방법

- **Claude Code**: `claude/` 안의 스킬 폴더를 `~/.claude/skills/`에 복사한다. 한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/`에 넣는다.
- **ChatGPT, Gemini**: 프롬프트 파일의 내용을 전부 복사해 새 대화에 붙여 넣으면 스킬을 만들어 준다. 두 앱에서 직접 실행해 보지는 않았다.

## 출처

- `find-skills`는 [vercel-labs/skills](https://github.com/vercel-labs/skills)의 find-skills(MIT)를 줄이고 고친 것이다. 라이선스 원문은 [claude/find-skills/LICENSE](claude/find-skills/LICENSE)에 있다.
- `session-to-skill`과 `stem-solution-guide`가 참고한 공개 스킬은 각 SKILL.md 끝에 적었다.
- 단어 목록 파일은 자료마다 이용 조건이 달라서 넣지 않았다. `vocab-list-maker`는 실행할 때 공개 목록을 직접 받는다.
