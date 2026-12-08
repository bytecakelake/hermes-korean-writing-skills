---
name: novel-studio
description: Plan, write and polish Korean web novels with agents.
version: 1.1.0-hermes.2
author: MJbae (MJbae/awesome-novel-studio), ported by Hermes Agent
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [korean, writing, novel, web-novel, agents, polish]
    upstream: https://github.com/MJbae/awesome-novel-studio @ bb72065
---

# Novel Studio — 한국 웹소설 기획→설계→집필→윤문→재작성

18개 역할 에이전트 + 10개 워크플로우로 웹소설 전 과정을 수행하는 우산(umbrella) 스킬. 업스트림: MJbae/awesome-novel-studio (Claude Code 플러그인, Apache-2.0).

## Hermes notes (read first)

- **Skill root (`$SKILL_ROOT`)**: `${HERMES_SKILL_DIR}`. Hermes substitutes this skill's absolute directory when the skill loads (same as `skill_dir` from `skill_view`). Every `$SKILL_ROOT/...` path in this skill and its reference files is relative to it. Before the first `terminal` command run `export SKILL_ROOT="<that path>"`, and put a literal `SKILL_ROOT=<path>` line in every `delegate_task` context (children never see this file).
- **Container terminal backends**: if `terminal` runs in a docker/remote sandbox where that host path does not exist, use the path where the Hermes home is mounted inside the sandbox (e.g. host `<HERMES_HOME>/skills/...` -> `/hermes-home/skills/...` when the profile home is mounted at `/hermes-home`). Confirm with `ls "$SKILL_ROOT/SKILL.md"` before running scripts.
- **Invocation**: 이 스킬 하나만 로드된다. 사용자가 "기획/제안/큰 설계/작은 설계/집필/윤문/재작성…"을 요청하면 아래 명령표에서 워크플로우 파일을 골라 `read_file`로 읽고 **그대로 따른다**. `/propose` 같은 `/command`는 트리거 문구일 뿐이다.
- **Project data**: 소설 프로젝트 폴더(세션 cwd)에 업스트림과 동일한 상대경로로 생성/읽기 한다 (`novel-config.md`, `design/`, `episode/`, `revision/`, `_workspace/`). 스킬 폴더에는 아무것도 쓰지 않는다.
- **Agent 호출 = `delegate_task`**: 워크플로우의 에이전트 호출은 `delegate_task(tasks=[{goal, context}])`로 실행한다. 자식은 대화를 전혀 모른다 → `context`에 반드시 (1) 에이전트 정의 파일 절대경로 `$SKILL_ROOT/references/agents/<name>.md` ("먼저 read_file로 읽고 역할을 따르라"), (2) 읽을 모든 입력 파일의 **절대경로**(cwd 기준 상대경로는 `<세션 cwd>/...`처럼 절대화), (3) 장르/플랫폼/옵션, (4) 출력 파일 절대경로와 "write_file로 저장 후 요약 반환"을 적는다. 병렬 에이전트는 **한 번의 호출에 최대 10개**. `model`은 하드코딩하지 않는다.
- **업스트림 에이전트 팀(팀 생성 + 피어 메시징) → 오케스트레이터 중계 라운드**: Hermes에는 팀·피어 메시징이 없다. 같은 역할·같은 단계 순서를 유지하되 라운드 단위 `delegate_task` → 출력 파일 → 리더가 읽고 확인 → 다음 라운드 context에 파일 경로 전달. 에이전트 간 "메시지"는 산출 문서 상단의 `## 다운스트림 전달 요약` 섹션으로 대체.
- **사용자 확인**: 오직 리더(메인 에이전트)만 `clarify`로 질문한다. 자식은 질문 불가.
- **도구명**: 워크플로우의 Read/Write/Edit/Grep/Glob/Bash는 각각 read_file/write_file/patch/search_files/search_files(target="files")/terminal로 읽는다.
- **스크래치/중간물은 `_workspace/`**(프로젝트 폴더)에 둔다. 업스트림 파일명 규약(`01_*`, `07_*_report_ep{NNN}.md` 등)을 유지한다.

## 파이프라인

```
기획 ─────── 설계 ──────────────── 집필 ──── 윤문 ──── 출판
propose       design-big              create    polish
              design-small
                   ↕ 설계 변경 시
                rewrite → polish
```
상세 설명: `$SKILL_ROOT/references/README_KO.md`.

## 명령 → 워크플로우 매핑

| 업스트림 명령 (트리거) | 워크플로우 파일 | 쓰는 에이전트 | 실행 방식 |
|---|---|---|---|
| `/propose` (새 소설 제안, 컨셉) | `$SKILL_ROOT/references/workflows/propose.md` | domain-researcher → proposal-generator | 순차 자식 (R1·R2·R5 병렬 가능) |
| `/design` (설계 범위 모호, 통합 설계) | `references/workflows/design.md` (+`design/genre-dna-framework.md`) | 라우터 | 리더가 big/small로 안내 |
| `/design-big` (큰 설계, 전체 소설 설계) | `references/workflows/design-big.md` | domain-researcher → concept-builder → character-architect → plot-hook-engineer | 3라운드 중계 + novel-config.md 초안 생성 |
| `/design-small` (작은 설계, N~M화 세부) | `references/workflows/design-small.md` | domain-researcher → character-architect → plot-hook-engineer | 2라운드 중계 |
| `/bootstrap` | `references/workflows/bootstrap.md` | concept-builder | 단독 (직접 수행 또는 자식 1) |
| `/character` | `references/workflows/character.md` | character-architect | 단독 |
| `/plot-hook` | `references/workflows/plot-hook.md` | plot-hook-engineer | 단독 |
| `/create` (집필, EP범위) | `references/workflows/create.md` (+`create/creation-principles.md`) | episode-architect ∥ continuity-bridge → episode-creator → quality-verifier | Phase1 병렬 2, 이후 순차, 에피소드 자동 연속 |
| `/polish` `/lint` (윤문) | `references/workflows/polish.md` (+`polish/12-axes.md`, `design-document-map.md`, `numeric-source-priority.md`, `project-config-template.md`) | rule-checker ∥ story-analyst ∥ platform-optimizer ∥ alive-enhancer → revision-executor → revision-reviewer | Phase1 병렬 4, 순차 2, self-loop |
| `/rewrite` `/revise` (재작성) | `references/workflows/rewrite.md` (+`rewrite/*.md`) | revision-analyst ∥ character-sculptor → episode-rewriter → quality-verifier | Phase1 병렬 2, 순차 2 |

에이전트 정의(18): `$SKILL_ROOT/references/agents/` — alive-enhancer, character-architect, character-sculptor, concept-builder, continuity-bridge, domain-researcher, episode-architect, episode-creator, episode-rewriter, platform-optimizer, plot-hook-engineer, proposal-generator, quality-verifier, revision-analyst, revision-executor, revision-reviewer, rule-checker, story-analyst.

## 프로젝트 파일 레이아웃 / novel-config.md

```
{프로젝트}/ (세션 cwd)
├── novel-config.md        # 핵심 설정 — design-big Phase 5가 초안 자동 생성
├── design/                # {작품가제}_부트스트랩 / _캐릭터시트 / _플롯훅가이드 (+ 세부_*_{N}~{M}화)
├── episode/               # ep001.md ...
├── revision/              # fix_plan.md, learnings.md, alive-tracker.md (work_dir)
└── _workspace/            # 에이전트 보고서·리서치(00_research/R1~R8)·백업
```
- `novel-config.md` 필수: `project.target_platform`(문피아·네이버시리즈·카카오페이지·리디·조아라·노벨피아 중 canonical명만), `episode_dir`, `work_dir`, 설정문서 매핑(bootstrap, character_core, character_detail), EP 범위별 플롯 가이드 테이블. 선택: guard_rails, custom_axes, `[create]` 섹션(draft_chars/final_chars), writing_rules(기본 프로젝트 루트 `CLAUDE.md` — Hermes에서도 **사용자 프로젝트의 집필 규칙 파일명**으로 그대로 쓰거나, `writing_rules`에 다른 경로를 지정).
- 작성법/전체 스키마: `$SKILL_ROOT/references/workflows/polish/project-config-template.md`. 정본 수치 우선순위: `.../polish/numeric-source-priority.md`.
- 프로젝트 이름이 여러 개이거나 novel-config.md가 없으면 워크플로우 지시대로 `clarify`/종료.

## 공통 오케스트레이션 순서 (모든 워크플로우)
1. 워크플로우 파일 `read_file` → Step 0(novel-config.md 검증 게이트) 수행.
2. 각 Phase의 자식 context를 위 규칙대로 조립(절대경로!). 병렬 Phase = 단일 `delegate_task` 호출.
3. 반환 후 `terminal`로 출력 파일 존재·크기(`wc -c`) 확인, 누락 시 해당 자식만 1회 재시도.
4. 판정(PASS/REVISE/REWRITE) 분기·재실행 횟수 상한은 워크플로우 원문을 따른다.
5. 자기 반복(create/polish/rewrite): 사용자 입력 대기 없이 fix_plan/rewrite-plan의 다음 미완료 에피소드로 계속, 전부 `[x]`일 때 종료. 컨텍스트가 길어지면 에피소드 단위로 진행 상황 파일에 기록해 재개 가능하게 한다.

## Pitfalls
- 자식은 `$SKILL_ROOT` 문서를 모른다 — 경로를 context에 안 적으면 규칙(AITONE/TRANS/BANNED/VOICE/SILENCE/ALIVE 등)이 적용되지 않는다. 에이전트 파일 + `12-axes.md` 경로는 필수.
- 자식에게 허용 경로 화이트리스트가 있는 워크플로우(create)는 목록 밖 파일 읽기 금지 지시를 그대로 포함.
- 한 호출 최대 10개 자식. polish Phase1(4개)·rewrite Phase1(2개)은 한 호출로 충분.
- 업스트림의 "팀 해산/TaskGet/60초 폴링" 단계는 Hermes에 없다 — 이미 워크플로우에서 제거/대체됨. 되살리지 말 것.
- 한국 플랫폼 6개 외 값은 자동 매핑하지 말고 재선택 요청(업스트림 규칙).
- 업스트림 craft 규칙은 원문 그대로다 — 임의로 완화·요약하지 말 것.
- 자식 context에 "write_file의 'OUTSIDE the active workspace' 경고는 무시하고 저장 후 terminal `wc -c`로 확인하라"를 넣는다. 도커 터미널 백엔드에서는 경로 표시 문제로 이 경고가 뜨지만 실제 저장은 정상이다(2026-12-09 rule-checker e2e로 확인).
- 집필 규칙 파일 기본값은 프로젝트의 `CLAUDE.md`다. 자식에게는 이 파일의 절대경로를 writing_rules로 명시해 넘긴다(자식은 프로젝트 cwd를 모른다).

## Verification
- `search_files(target="files", pattern="SKILL.md", path="$SKILL_ROOT")` → 이 파일 1개만.
- 스킬 폴더에 업스트림 전용 토큰(플러그인 루트 변수, 팀 생성/메시징 호출, named-agent 호출) 잔존 0건.
- 워크플로우/SKILL.md가 참조하는 `$SKILL_ROOT/...` 경로가 모두 존재.
- 라이선스: Apache-2.0 (`LICENSE`, `NOTICE`, `PORTED-FROM`).
