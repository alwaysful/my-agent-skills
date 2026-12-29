# 설치 방법

`core/`가 아니라 `adapters/`에서 쓰는 서비스의 폴더를 고른다.

## Claude

**Claude Code**

```bash
git clone https://github.com/alwaysful/my-agent-skills
mkdir -p ~/.claude/skills
cp -r my-agent-skills/adapters/claude/* ~/.claude/skills/
```

- 같은 이름의 스킬이 이미 있으면 덮어쓰므로 먼저 확인한다.
- 하나만 설치하려면 `*` 대신 스킬 이름을 쓴다.
- 한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/`에 복사한다.

- `concept-workbook`은 설치한 뒤 `[내 문제 목록 시트 주소]`를 자기 구글 시트 주소로 바꾼다. 시트가 없으면 그 항목을 지운다. 이미 쓰고 있는 concept-workbook에는 덮어쓰지 않는다. 시트 주소가 지워진다.

**Claude 앱**: SKILL.md를 대화에 첨부하고 "이 스킬을 저장하게 해 줘"라고 한 뒤, 나오는 카드에서 저장한다. 카드에는 SKILL.md만 저장된다.

## ChatGPT

둘 중 하나로 한다.

- **붙여 넣기**: `adapters/chatgpt/스킬이름/prompt.txt`의 내용을 전부 복사해 새 대화에 붙여 넣고, 설치 버튼이 나오면 누른다.
- **올리기**: 플러그인(Plugins) > 스킬(Skills) > 추가(Add)에서 `SKILL.md`를 올린다.

메뉴가 없으면 요금제나 계정 때문일 수 있다.

## Gemini 앱

둘 중 하나로 한다.

- **붙여 넣기**: `adapters/gemini/스킬이름/prompt.txt`의 내용을 전부 복사해 새 채팅에 붙여 넣는다.
- **올리기**: 웹이나 Mac 앱의 맞춤설정 > 스킬 > 만들기 > 업로드에서 스킬 폴더를 올린다.

## 설치한 뒤

"이런 스킬 있어?"(find-skills)나 "이 대화를 스킬로 만들어줘"(session-to-skill)라고 말해서 불리는지 확인한다.
