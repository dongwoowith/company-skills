# company-skills

회사 엔진(온톨로지)을 **공유 링크로 연결한 AI**가 쓰는 스킬이에요. 스킬 하나 `company`에 세 흐름이 들어 있어요.

| 흐름 | 이렇게 말하면 | 하는 일 |
|---|---|---|
| 작업 | "회사 엔진으로 해 줘", "/company" | 프로젝트 고르기 → 맥락·할 일 → 짧은 인터뷰 → 팩에서 근거 → 계획 → 만들기 → 확인 → 보고 → 할 일·기록 남기기 |
| 조사 | "조사해 줘", "자료 찾아 줘" | 질문 정하기 → 회사 팩 먼저 → 모자란 것만 바깥 원문을 받은 그대로 넣기 |
| 카드 | "팩 만들어 줘", "9칸으로 정리해 줘" | 원문 문장을 그대로 골라 9칸을 달아 역할 팩 만들기 |

## 1. 회사 엔진 연결(먼저)
받은 공유 링크(`…/s/cml_…/mcp`)를 AI 앱의 MCP 커넥터 주소에 통째로 붙여 넣어요. 로그인은 없어요.
**이 링크는 비밀번호와 같아요.** 화면·채팅·문서에 붙이지 말고, 새어 나갔으면 바로 관리자에게 알려 끊어요.
- Claude 앱: 설정 › 커넥터 › 사용자 지정 커넥터 추가
- ChatGPT: 설정 › 앱과 커넥터 › 고급에서 개발자 모드 켜기 › 만들기 › 주소에 링크, 인증 없음
- Codex·Claude Code·Antigravity·Gemini CLI: MCP 설정의 주소(`url`·`serverUrl`)에 링크

## 2. 스킬 설치(판 `v1` 고정)

| 에이전트 | 넣을 곳 | 부르는 법 |
|---|---|---|
| Claude Code | `~/.claude/skills/company/` | `/company` 또는 말로 |
| Codex | `~/.codex/skills/company/` | 말로(스킬 목록에서 company) |
| Antigravity·Gemini CLI·그 밖의 Agent Skills 지원 에이전트 | `~/.agents/skills/company/` | 말로 |
| Claude 앱(claude.ai) | 설정 › 기능 › 스킬에 [릴리스 v1](https://github.com/dongwoowith/company-skills/releases/tag/v1)의 `company.zip` 올리기 | 말로 |
| ChatGPT 등 스킬 폴더가 없는 앱 | 프로젝트 지침에 `skills/company/SKILL.md` 본문 붙여 넣기 | 말로 |

Claude Code
```bash
d=$(mktemp -d) && git clone --depth 1 --branch v1 https://github.com/dongwoowith/company-skills.git "$d" && rm -rf ~/.claude/skills/company && mkdir -p ~/.claude/skills && cp -R "$d/skills/company" ~/.claude/skills/ && rm -rf "$d"
```
Codex
```bash
d=$(mktemp -d) && git clone --depth 1 --branch v1 https://github.com/dongwoowith/company-skills.git "$d" && rm -rf ~/.codex/skills/company && mkdir -p ~/.codex/skills && cp -R "$d/skills/company" ~/.codex/skills/ && rm -rf "$d"
```
Antigravity·Gemini CLI 등
```bash
d=$(mktemp -d) && git clone --depth 1 --branch v1 https://github.com/dongwoowith/company-skills.git "$d" && rm -rf ~/.agents/skills/company && mkdir -p ~/.agents/skills && cp -R "$d/skills/company" ~/.agents/skills/ && rm -rf "$d"
```

받은 판 확인: v1의 `skills/company/SKILL.md` sha256은 `537a01d6b8b702475396c158c5358b99588c5aa6390ee22801773c5c3b8e95fe`이고, 릴리스의 `company.zip` 안에는 이 파일 하나만 들어 있어요.
```bash
shasum -a 256 ~/.claude/skills/company/SKILL.md
```

## 할 수 있는 것
공유 링크의 단계에 따라 달라요. 처음에 AI가 `company_guide`로 확인해요.
- 보기: 공유받은 팩에서 찾고 읽기
- 기여: 보기 + 바깥 원문·AI 글·9칸 카드 넣기. 넣은 것은 **대기**에 있다가 관리자가 확인해 메인 팩으로 올리거나(여러 사람이 쓸 수 있을 때) 대기에 두거나 반려해요.
- 프로젝트 함께 권한: 그 프로젝트의 할 일 잡기·끝내기·기록 남기기
