---
name: korean-prose
description: Write or fix Korean docs, PRs, UI copy and comments.
version: 0.0.0-8d77a12-hermes.2
author: JellyBrick (JellyBrick), ported by Hermes Agent
license: Apache-2.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [korean, writing, style, translationese, i18n, docs]
    upstream: https://github.com/JellyBrick/korean-prose-skill @ 8d77a12
---

# korean-prose

## Hermes notes

- **Skill root (`$SKILL_ROOT`)**: `${HERMES_SKILL_DIR}`. Hermes substitutes this skill's absolute directory when the skill loads (same as `skill_dir` from `skill_view`). Every `$SKILL_ROOT/...` path in this skill and its reference files is relative to it. Before the first `terminal` command run `export SKILL_ROOT="<that path>"`, and put a literal `SKILL_ROOT=<path>` line in every `delegate_task` context (children never see this file).
- **Container terminal backends**: if `terminal` runs in a docker/remote sandbox where that host path does not exist, use the path where the Hermes home is mounted inside the sandbox (e.g. host `<HERMES_HOME>/skills/...` -> `/hermes-home/skills/...` when the profile home is mounted at `/hermes-home`). Confirm with `ls "$SKILL_ROOT/SKILL.md"` before running scripts.
- The upstream Gemini drafting step (the `prose.ts` client via OpenRouter / Google AI Studio / Antigravity) is removed in this port. The Hermes agent drafts and edits directly, applying `references/style.md`. No API key or extra provider is needed.
- Scope: general-purpose Korean prose (commit/PR text, README and technical docs, i18n/UI strings, error messages, multi-line code comments). For AI-tell removal of finished long prose use `humanize-korean`; for novels use `novel-studio`.

자연스럽고 일관된 한국어 산문을 작성하거나 교정합니다. 커밋과 PR 본문, README와 기술 문서, i18n 다국어 문구와 UI 문구, 에러 메시지, 여러 줄 코드 주석이 대상입니다. "한국어로 써 줘", "말투를 고쳐 줘", "PR 본문을 작성해 줘", "번역투를 없애 줘", "i18n 문구를 다듬어 줘" 같은 요청과 한국어 산문을 새로 쓰거나 다듬는 모든 상황에서 사용합니다. 짧은 한 줄 주석과 변수명에는 사용하지 않습니다.

## 문체 규약 확인

한국어 산문을 작성하기 전에 적용할 문체 규약을 확인하세요.

1. 현재 작업 디렉터리에 `docs/korean-style.md`가 있으면 해당 규약을 우선 적용하세요.
2. 저장소 규약이 없으면 기본 문체 규약 `references/style.md`를 `read_file`로 읽어 적용하세요.
3. 한 문서 안에서 해요체와 습니다체를 섞지 마세요.

## 코드 및 로직 관련 문장 리서치

코드 안에서 사용되거나 코드 및 로직과 맞물려 있는 문장(예: i18n 다국어 문구, UI 컴포넌트 텍스트, 에러 및 유효성 검증 메시지, CLI 출력, 여러 줄 주석, 코드 변경을 설명하는 기술 문서와 PR 본문)을 작성하거나 수정할 때는 문장만 따로 떼어 다루지 마세요. 초고를 쓰기 전에 `search_files`와 `read_file`로 저장소에서 아래 맥락을 먼저 조사하세요.

1. **실제 사용 위치와 UI 요소 확인**: 해당 문구나 i18n 키, 상수가 실제로 호출되거나 렌더링되는 컴포넌트와 함수 위치를 검색하세요. 버튼 라벨, 모달 제목과 본문, 토스트 알림, 입력창 하단 오류, 빈 화면 안내 중 어디에 표시되는지 파악하세요.
2. **발생 조건과 전후 동작 파악**: 어떤 분기 조건(권한 부족, 네트워크 실패, 입력값 초과, 저장 완료 등)에서 노출되는 문구인지, 사용자가 직전에 무엇을 했고 직후에 어떤 행동을 해야 하는지 코드 로직을 확인하세요.
3. **보간 변수와 단위 확인**: `{name}`, `{count}`, `%s`, `${limit}` 같은 플레이스홀더에 실제로 어떤 값과 단위가 들어가는지 확인하세요. 들어가는 값에 따라 조사와 서술어가 자연스럽게 이어져야 합니다.
4. **주변 문구와 용어 통일**: 같은 화면이나 인접한 i18n 키에서 이미 사용 중인 용어, 호칭, 어미 형태(해요체, 습니다체, 명사형)를 수집해 일관성을 유지하세요.

PR 본문처럼 변경 내용을 설명하는 글은 `terminal`로 `git diff --stat`, `git log` 등을 확인해 실제 변경 사실에 근거해 쓰세요.

## 작성 절차

1. 출력 매체와 자리(예: `GitHub PR 본문`, `회원 탈퇴 확인 모달 본문`, `결제 실패 토스트 알림`, `버튼 이름`, `내부 개발 문서`)를 구체적으로 정하세요. 문체 구분표(`references/style.md`의 "독자에 따른 문체 구분")로 어미를 결정합니다.
2. 리서치한 맥락과 문체 규약을 바탕으로 초고를 작성하세요.
3. 아래 "결과 검증" 항목으로 초고를 점검하고 고친 뒤 결과를 전달하세요. 파일 안의 문구를 고칠 때는 `patch`로 해당 줄만 바꾸세요.

짧은 한 줄 주석이나 변수명처럼 절차가 과한 작업은 바로 처리하세요.

## 결과 검증

모델이 저장소의 파일 경로, 줄 수, 동작을 지어낼 수 있으므로 원본 자료와 대조하여 사실관계를 확인하세요. 숫자와 고유명사, 코드 내 플레이스홀더(`{name}`, `%s` 등)가 누락되거나 바뀌지 않았는지도 함께 검증하세요.

- 입력과 참고 자료로 뒷받침되지 않은 주장, 수치, 출처, 임의의 담당 주체를 추가하지 않았는지 확인하세요.
- 주어가 빠져 수행 주체가 모호해지지 않았는지, 앞 문장에 대상이 없는 지시어(`그 기준`, `이를 통해` 등)로 내용을 건너뛰지 않았는지 확인하세요.
- `단순히 A가 아니라 B다`, `A보다 B에 가깝다` 같은 불필요한 대조 구문이나 내용 없는 선언형 문장(`핵심은 분명합니다`, `중요한 것은 ~입니다`)이 남아 있지 않은지 확인하세요.
- `~를 함께 봅니다` 같은 모호한 포괄 동사, `결을 살리다`나 `밀도를 더하다` 같은 추상어 조합, 지나치게 사전적인 한자어 합성어의 반복이 없는지 확인하세요.
- 관계 설명 없는 기계적인 세 항목 나열, 조사와 어미를 떼어내고 명사만 붙여 쓴 어색한 간결체, 과도한 볼드체와 기호가 없는지 확인하세요.
- UI 문구는 실제 표시되는 화면 자리와 전후 흐름에 맞으면서도 사용자에게 필요한 친절함을 유지하는지 확인하세요.

em-dash나 en-dash가 포함되어 있으면 그대로 출력하지 마세요. 공백 하이픈, 쉼표, 콜론으로 고친 뒤 다시 검증하세요.

## Pitfalls

- `references/style.md`는 평어체(`~한다`)를 금지합니다. 이 규약은 기술 문서·UI·커밋용입니다. 소설, 에세이처럼 평어체가 자연스러운 글에는 이 스킬을 쓰지 말고 `novel-studio` 또는 `humanize-korean`을 쓰세요.
- 저장소에 `docs/korean-style.md`가 있으면 기본 규약보다 우선합니다. 둘이 충돌하면 저장소 규약을 따르세요.

## Verification

- 결과물에 em-dash(—)·en-dash(–)가 0개인지 `search_files`로 확인합니다(파일 결과물일 때).
- 원문 대비 숫자, 고유명사, 플레이스홀더가 모두 그대로인지 대조합니다.
- 한 문서 안에 해요체와 습니다체가 섞이지 않았는지 확인합니다.
