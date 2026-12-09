# gemini-omo-skills

`mhc/omo` 스타일의 계획·실행·검증 워크플로우(`ultrawork`, `ulw-plan`, `ulw-execute`)를 **Gemini Task + Gemination Pro** 환경에 맞게 포팅한 사용자 스킬 모음입니다.

## 포함된 스킬

- **ultrawork** (`ultrawork/SKILL.md`): 결과 중심·증거 기반 엔지니어링 및 E2E 검증 디렉티브
- **ulw-plan** (`ulw-plan/SKILL.md`, `references/`, `scripts/`): 코드베이스 탐색 후 `.omo/plans/<slug>.md` 작업 계획을 작성하는 플래닝 컨설턴트
- **ulw-execute** (`ulw-execute/SKILL.md`): 작성된 `.omo/plans/` 계획을 git worktree, 병렬 서브에이전트, 독립 검증과 함께 끝까지 실행하는 오케스트레이터

## 사전 요구사항

- **Gemini** (사용자 스킬 등록 지원 환경)
- **Gemination Pro** MCP 연동 (로컬 파일, git worktree, 테스트·QA 명령 실행용)
- `ulw-plan` 스캐폴딩 스크립트(`scripts/scaffold-plan.js`) 실행 시 **Node.js** 또는 **Bun**

## 설치 방법

### 방법 1: Gemini 설치 프롬프트 (복사해서 그대로 붙여넣기)

아래 프롬프트를 Gemini 채팅창에 붙여넣으면 저장소를 내려받아 스킬을 자동으로 등록합니다.

```text
@gemination Pro GitHub의 Indosaram/gemini-omo-skills 저장소를 로컬 작업 폴더(예: ~/Documents/gemini-omo-skills)에 클론한 뒤, 안에 있는 ultrawork, ulw-execute, ulw-plan 세 스킬을 내 계정의 사용자 스킬로 모두 등록해줘.
- ultrawork와 ulw-execute는 SKILL.md 단일 파일 스킬로 저장하고
- ulw-plan은 references/와 scripts/를 포함한 멀티파일 스킬(skill_dir)로 저장해줘.
- 만약 현재 환경에서 멀티파일 skill_dir 저장이 지원되지 않으면, 내가 Skills 관리 UI에서 바로 업로드할 수 있도록 클론된 ulw-plan.zip 파일 경로를 알려줘.
```

### 방법 2: `.zip` 파일로 수동 등록

1. 이 저장소에서 `ultrawork.zip`, `ulw-execute.zip`, `ulw-plan.zip` 파일을 내려받습니다.
2. Gemini **Skills 관리 UI**에서 각 `.zip` 파일을 업로드해 등록합니다.

## 기본 사용 흐름

1. **계획 수립**: 작업 전 `ulw-plan`을 호출해 `.omo/plans/<slug>.md` 계획을 작성합니다.
2. **계획 실행**: 승인된 계획을 `ulw-execute <slug>`로 실행합니다. (`--worktree`, `--make-pr`, `--ship` 옵션 지원)
3. **고정밀 단독 작업**: 별도 계획 파일 없이 엄격한 구현·실표면 QA가 필요할 때 `ultrawork`를 활성화합니다.
