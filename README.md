# hermes-korean-writing-skills

[Hermes Agent](https://github.com/NousResearch/hermes-agent)용 한국어 글쓰기 스킬 세 가지입니다. 공개된 Claude Code 스킬·플러그인을 Hermes에서 동작하도록 옮겼습니다. 문체 규칙과 분류표는 원본 그대로 두고, 경로·도구 호출·하위 에이전트 실행 방식만 Hermes에 맞게 바꿨습니다.

| 스킬 | 용도 | 원본 | 라이선스 |
|---|---|---|---|
| [`korean-prose`](skills/korean-prose) | 범용: README·기술 문서, 커밋·PR 본문, UI·i18n 문구, 코드 주석 | [JellyBrick/korean-prose-skill](https://github.com/JellyBrick/korean-prose-skill) @ `8d77a12` | Apache-2.0 |
| [`humanize-korean`](skills/humanize-korean) | 범용: 완성된 한국어 글의 AI 티 제거 (사실·수치 보존, 소설 제외) | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) v2.4.8 @ `382d899` | MIT |
| [`novel-studio`](skills/novel-studio) | 소설 전용: 한국 웹소설 기획·설계·집필·윤문·재작성 | [MJbae/awesome-novel-studio](https://github.com/MJbae/awesome-novel-studio) @ `bb72065` | Apache-2.0 |

## 설치

```bash
hermes skills install bytecakelake/hermes-korean-writing-skills/skills/korean-prose
hermes skills install bytecakelake/hermes-korean-writing-skills/skills/humanize-korean
hermes skills install bytecakelake/hermes-korean-writing-skills/skills/novel-studio
```

새 세션부터 스킬 목록에 나타납니다. `humanize-korean`의 스크립트는 Python 3 표준 라이브러리만 씁니다.

## Hermes용으로 바꾼 점

- **하위 에이전트**: Claude Code의 `Agent(...)` 호출은 `delegate_task`로 바꿨습니다. 에이전트 팀과 피어 메시징(`TeamCreate`/`SendMessage`)은 Hermes에 없어서, 오케스트레이터가 파일로 결과를 넘기는 라운드 방식으로 다시 구성했습니다. 역할과 단계 순서는 원본과 같습니다.
- **경로**: `${CLAUDE_SKILL_DIR}`·`${CLAUDE_PLUGIN_ROOT}` 대신 `$SKILL_ROOT`(= Hermes의 `${HERMES_SKILL_DIR}`)를 씁니다. 도커 터미널 백엔드에서 경로를 바꾸는 방법은 각 `SKILL.md`의 "Hermes notes"에 있습니다.
- **구조**: `novel-studio`는 원본의 스킬 10개와 에이전트 18개를 스킬 하나로 묶고, 워크플로우는 `references/workflows/`, 에이전트 프롬프트는 `references/agents/`에 두었습니다.
- **제외**: `korean-prose`의 외부 Gemini 초고 스크립트처럼 Hermes에서 필요 없는 것은 뺐습니다.

스킬마다 `PORTED-FROM`에 바꾼 파일과 뺀 파일을 적었고, Apache-2.0 원본에는 `NOTICE`를 붙였습니다.

## 검증 (2026-12-09)

- `humanize-korean` 표준 경로를 처음부터 끝까지 실행했습니다: 사전 점수 → 진단 → 윤문 → 서법·어휘 복원 → 게이트 → 마무리 점검 → 게이트 재검사. 마지막 게이트(P5)는 마무리 점검 단계에서 생긴 서법 손실을 실제로 잡아냈습니다.
- `novel-studio` 윤문 1단계(rule-checker)를 테스트 원고로 실행해 금지 표현, 캐릭터 말투, 침묵 묘사, 번역투·AI 문체 위반을 줄 단위로 찾는 것을 확인했습니다.
- 아직 실행해 보지 않은 경로: `novel-studio`의 집필·설계·재작성 다중 라운드, `humanize-korean`의 장문 분할(heavy) 경로.

## 라이선스

각 스킬 폴더의 `LICENSE`가 해당 스킬에 적용됩니다(원저작자 표기 유지). 이 저장소에서 새로 작성한 파일(README 등)은 Apache-2.0입니다.
