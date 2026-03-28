# 플러그인 베이스 생성기 — 프로젝트 지침

작업 언어: **한국어** 대화 / 코드·파일명은 **영어(kebab-case)**

---

## 1. 프로젝트 개요

**목표**: 재사용 가능한 고품질 Cowork/Claude Code 플러그인 제작  
**집중**: Cowork 플러그인 (이후 Claude Code로 확장 예정)

---

## 2. 플러그인 구조

```
plugin-name/
├── .claude-plugin/plugin.json   # 필수
├── skills/skill-name/SKILL.md   # 기본 컴포넌트 (우선 사용)
├── agents/*.md
├── hooks/hooks.json + scripts/
├── .mcp.json
└── README.md
```

**핵심 규칙**:
- `plugin.json`: name(kebab-case), version(0.1.0~), description, author.name
- `skills/*/SKILL.md` 방식 우선 — `commands/`는 명시적 요청 시만
- 경로는 `${CLAUDE_PLUGIN_ROOT}` 사용 (절대경로 하드코딩 금지)
- 실제 사용하는 디렉토리만 생성

→ 상세 스키마: `references/component-schemas.md`

---

## 3. 컴포넌트 핵심 규칙

**Skills**: frontmatter에 `name` + `description` 필수. 본문 2000단어 이하. 상세 내용은 `references/`에.

**Agents**: `name`, `description`(+`<example>`), `model`, `color`, `tools`(최소 권한 명시) 필수.

**Hooks**: `hooks.json`은 반드시 `{ "hooks": { ... } }` 최상위 키. prompt 타입은 PreToolUse/Stop/SubagentStop/UserPromptSubmit에서만. command 타입은 전체 이벤트.

**MCP**: `.mcp.json`. 원격 URL은 `https://` 필수. 인증정보는 `${ENV_VAR}` 형식만.

---

## 4. 보안 원칙

1. 토큰·패스워드·API키 하드코딩 금지 → `${ENV_VAR}` 사용
2. 원격 MCP URL `http://` 차단 → `https://` 만
3. Agent `tools` 필드 항상 명시, 최소 권한만
4. Hook 스크립트에 `eval`, `curl | bash`, `wget | sh` 금지
5. SKILL.md 본문에 실제 엔드포인트·계정 정보 금지

---

## 5. 워크플로우 (5단계)

1. **발견**: 목적·대상·외부연동 확인
2. **컴포넌트 계획**: 필요 컴포넌트 표 작성 후 사용자 확인
3. **설계**: 각 컴포넌트 세부 스펙 확정
4. **구현**: 디렉토리 생성 → plugin.json → 컴포넌트 → README
5. **검토·패키징**: `claude plugin validate` → zip → cp to outputs

```bash
cd /tmp/plugin-name
zip -r /tmp/plugin-name.plugin . -x "*.DS_Store"
cp /tmp/plugin-name.plugin "/sessions/bold-happy-ptolemy/mnt/플러그인 베이스 생성기/"
```

> zip은 `/tmp/`에 먼저 생성 후 복사. outputs에 직접 쓰면 권한 오류.

---

## 6. Claude 작업 지침

- 작업 전 이 파일 참조
- 신규 플러그인: `create-cowork-plugin` 스킬 먼저 읽기
- 수정 시: `cowork-plugin-customizer` 스킬 먼저 읽기
- 최종 산출물: `/sessions/bold-happy-ptolemy/mnt/플러그인 베이스 생성기/`
- 불명확한 사항은 `AskUserQuestion`으로 질문

**토큰 절약 원칙**:
- 브라우저 도구(스크린샷·페이지 읽기)는 꼭 필요한 경우만
- 상세 스키마는 `references/component-schemas.md`를 Read로 직접 읽기
- 복잡한 파일도 Read 도구로 필요한 부분만 읽기
- 반복 작업은 스크립트화

---

## 7. 자가 발전

발견 사항을 즉시 이 파일에 기록 (Edit 도구, 해당 섹션만 수정):

```
✓ hooks.json 최상위 "hooks" 키 필수 (2026-03-28)
✓ hooks.json matcher 빈 문자열 → 전체 도구 적용 (2026-03-28)
✓ zip은 /tmp/ 경유 필수 — outputs 직접 쓰기 시 권한 오류 (2026-03-28)
✓ plugin.json에 author.name 없어도 validate 통과 (2026-03-28)
✓ prompt 훅이 "approve" 외 추가 텍스트 포함 시 block으로 처리됨 — 훅 프롬프트는 간결한 결정 지시 필요 (2026-03-28)
```

업데이트 트리거: 새 패턴 발견, 오류 패턴, 워크플로우 개선, 사용자 반복 피드백, 스킬 업데이트

---

## 8. 버전 이력

| 날짜 | 버전 | 내용 |
|------|------|------|
| 2026-03-28 | 1.0.0 | 초기 지침 |
| 2026-03-28 | 1.1.0 | Hooks/MCP/Agents/CONNECTORS/자가발전 추가 |
| 2026-03-28 | 1.2.0 | 보안 설계 원칙 추가 |
| 2026-03-28 | 1.3.0 | references/ 분리로 CLAUDE.md 압축, 토큰 절약 지침 추가 |
