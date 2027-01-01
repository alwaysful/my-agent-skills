# my-agent-skills
내가 ai에서 쓰는 스킬 정리해놓은 목록

## 구조

- `core/`: 어느 서비스에도 묶이지 않는 공통 지침. 새 서비스용을 만들 때 여기서 시작한다.
- `adapters/`: 서비스마다 메뉴 이름, 도구, 제한에 맞게 바꾼 것. 실제로 설치하는 파일은 여기에 있다.
- `docs/`: [호환성](docs/compatibility.md), [설치 방법](docs/installation.md)

## 스킬

| 스킬 | 하는 일 | 공통 | Claude | ChatGPT | Gemini |
|---|---|---|---|---|---|
| find-skills | 작업에 맞는 스킬을 찾아 확인하고 추천한다 | [core](core/find-skills/SKILL.md) | [claude](adapters/claude/find-skills/) | [chatgpt](adapters/chatgpt/find-skills/) | [gemini](adapters/gemini/find-skills/) |
| session-to-skill | 지금까지 한 작업을 돌아보고, 다시 쓸 스킬을 제안해 승낙받은 뒤 만든다 | [core](core/session-to-skill/SKILL.md) | [claude](adapters/claude/session-to-skill/) | [chatgpt](adapters/chatgpt/session-to-skill/) | [gemini](adapters/gemini/session-to-skill/) |
| math-photo-to-latex | 수식과 설명이 섞인 사진을 수식은 LaTeX로, 설명은 글로 옮긴다 | [core](core/math-photo-to-latex/SKILL.md) | [claude](adapters/claude/math-photo-to-latex/) | | [gemini](adapters/gemini/math-photo-to-latex/) |
| vocab-list-maker | 현재 수준과 목표 수준을 묻고 급수별 외국어 단어장 PDF를 만든다 | | [claude](adapters/claude/vocab-list-maker/) | | |
| stem-solution-guide | 수학·과학 문제 파일을 단계별로 풀고 검산해 해설을 쓴다 | | [claude](adapters/claude/stem-solution-guide/) | | |
| stem-answer-check | 수학·과학·공학 문제의 답을 코드와 다른 방법으로 다시 풀어 검산한다 | | [claude](adapters/claude/stem-answer-check/) | | |
| concept-workbook | 과목 이름만 받아 개념 설명과 문제가 든 문제집, 답지, 단어장 PDF를 만든다 | | [claude](adapters/claude/concept-workbook/) | | |

### 함께 쓰는 다른 사람의 스킬

직접 만든 것이 아니라서 파일은 넣지 않고 원본만 적는다.

- [copykillerkiller](https://github.com/hyscodebase/copykillerkiller): 카피킬러 보고서와 원고를 대조하고 검토한다
- [humanize-korean](https://github.com/epoko77-ai/im-not-ai): AI가 쓴 한글을 자연스럽게 다듬는다

## 고칠 때

모든 서비스에 해당하는 규칙은 `core/`를 먼저 고치고 `adapters/`에 옮긴다. 자동으로 맞춰지지 않는다. ChatGPT와 Gemini 폴더의 `prompt.txt`에는 같은 폴더의 `SKILL.md`와 같은 지침이 들어 있으므로 둘을 함께 고친다.

## 출처

- `find-skills`는 [vercel-labs/skills](https://github.com/vercel-labs/skills)의 find-skills(MIT)를 고친 것이다. 라이선스 원문은 각 find-skills 폴더의 `LICENSE`에 있다.
- 나머지 스킬이 참고한 공개 스킬은 있으면 각 `SKILL.md` 끝에 적었다.
- 단어 목록 파일은 자료마다 이용 조건이 달라서 넣지 않았다. `vocab-list-maker`는 실행할 때 공개 목록을 직접 받는다.
