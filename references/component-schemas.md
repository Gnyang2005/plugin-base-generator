# 컴포넌트 상세 스키마

> CLAUDE.md의 간략 규칙을 보완하는 상세 참조 문서. 필요 시에만 읽는다.

---

## plugin.json

```json
{
  "name": "plugin-name",          // kebab-case, 소문자
  "version": "0.1.0",             // semver
  "description": "목적 설명",
  "author": { "name": "Juyoung" },
  "keywords": ["tag1", "tag2"],   // 선택
  "homepage": "https://...",      // 선택
  "repository": "https://...",    // 선택
  "license": "MIT"                // 선택
}
```

---

## SKILL.md

```markdown
---
name: skill-name          # 디렉토리명과 일치
description: >
  This skill should be used when the user asks to "do X", "create Y",
  or needs guidance on Z. Handles A, B, C.
metadata:
  version: "0.1.0"
---

# Skill Name

## Overview
핵심 설명 (짧게)

## Steps
1. 단계별 지시
2. ...

## References
- See references/detail.md for detailed specs
```

**규칙**: description은 "This skill should be used when..." 형식. 본문 2000단어 이하.

---

## agents/*.md

```markdown
---
name: agent-name          # 3-50자, 소문자+하이픈
description: |
  Use this agent when the user asks for X or wants Y.

  <example>
  Context: 상황 설명
  user: "요청 예시"
  assistant: "I'll use the agent-name agent to..."
  <commentary>이유 설명</commentary>
  </example>

model: inherit            # inherit | sonnet | opus | haiku
color: blue               # blue | cyan | green | yellow | magenta | red
tools: ["Read", "Grep"]   # 항상 명시 (최소 권한)
---

에이전트 시스템 프롬프트...
```

**색상 가이드**: blue/cyan=분석, green=성공, yellow=검증, red=보안, magenta=생성

---

## hooks/hooks.json

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "확인 지시문...",
            "timeout": 30
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/scripts/load-context.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/scripts/check.sh",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

**이벤트 목록**: PreToolUse, PostToolUse, Stop, SubagentStop, SessionStart, SessionEnd, UserPromptSubmit, PreCompact, Notification

**훅 타입**:
- `prompt`: Stop, SubagentStop, UserPromptSubmit, PreToolUse에서만 지원
- `command`: 모든 이벤트 지원

**Command 결정값** (stdout):
```json
{ "decision": "approve" }
{ "decision": "block", "reason": "이유" }
{ "decision": "ask_user" }
```

---

## .mcp.json

```json
{
  "mcpServers": {
    "server-name": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/servers/server.js"],
      "env": { "API_KEY": "${API_KEY}" }
    },
    "remote-sse": {
      "type": "sse",
      "url": "https://mcp.example.com/sse"
    },
    "remote-http": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": { "Authorization": "Bearer ${API_TOKEN}" }
    }
  }
}
```

---

## CONNECTORS.md (외부 배포 시만)

```markdown
# Connectors

Plugin files use `~~category` as a placeholder for whatever tool the user connects.

| Category        | Placeholder         | Options                         |
| --------------- | ------------------- | ------------------------------- |
| Chat            | `~~chat`            | Slack, Microsoft Teams, Discord |
| Project tracker | `~~project tracker` | Linear, Asana, Jira             |
```

---

## commands/*.md (레거시 — 신규 플러그인 사용 지양)

```markdown
---
description: 설명 (60자 이하)
allowed-tools: Read, Grep, Bash(git:*)
argument-hint: [file-path]
model: sonnet
---

@$1 파일에서 다음을 수행하라:
- 항목 1
```

지원 치환: `$ARGUMENTS`, `$1`·`$2`, `@path`, `` !`cmd` ``
