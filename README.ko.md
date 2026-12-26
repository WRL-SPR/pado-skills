<p align="center"><img src="assets/banner.ko.svg" alt="pado-skills: Pado를 위한 멀티 에이전트 오케스트레이션 스킬" width="100%"></p>

<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>한국어</b></p>

제가 만들고 있는 IDE **Pado**에서 코딩 에이전트 여럿을 함께 돌리기 위한 스킬이에요. Claude Code나 Codex 같은 CLI의 에이전트가 자기 역할을 알고, 서로 부딪히지 않게 일을 넘기도록 해요. 평소에 쓰는 개발 스킬도 함께 담았어요.

스킬 본문은 영어이고, 답은 쓰는 언어로 해요.

## Pado 오케스트레이션

[pado-orchestration](plugins/pado/skills/pado-orchestration/SKILL.md)은 세션에 실제로 있는 것을 보고 역할을 골라요.

| 역할 | 언제 | 에이전트가 하는 일 |
|---|---|---|
| 조정자 | `board_add`가 있는 Pado 팀 도구 | 작업판에 일을 나눠 올리고, 작업자를 더하기 전에 묻고, 반복 확인하지 않아요 |
| 계획자 | Pado가 계획을 청할 때 | JSON 목록으로만 답하고 아무것도 고치지 않아요 |
| 작업자 | Pado의 할 일 안내문 | 맡은 파일만 고치고 `Result:` 또는 `Blocked:`로 끝내요 |
| Pado 없이 | 팀 도구가 없을 때 | 작업 복사본을 나누고, 파일 주인은 하나, 하나씩 합쳐요 |

**아닌 것:** Pado는 지금 비공개이고, 스킬만으로는 에이전트가 새로 뜨지 않아요. 팀 도구는 Pado 앱이 붙여 주고, `pado-cli`는 설치 파일에 없어 Pado 소스에서 빌드해요.

## 설치

**Claude Code**

```
/plugin marketplace add jinquell/pado-skills
/plugin install pado@pado-skills
/plugin install dev@pado-skills
```

**Pado:** 에이전트 연결 → 찾아보기 → 출처에 `jinquell/pado-skills`를 더해요. 설치할 때 Pado가 스킬 파일을 검사해요.

## 개발 스킬

말투가 흔들리고, 리뷰에 심각도가 없고, 완료 보고에서 안 돌려 본 것이 빠지는 게 불편해서 만들었어요. 요청이 맞으면 알아서 불려 와요. 언어별 규칙은 `references/` 파일에 두고 필요할 때만 읽어요 (지금은 한국어).

| 스킬 | 이렇게 말하면 | 이렇게 해 줘요 |
|---|---|---|
| [review-code](plugins/dev/skills/review-code/SKILL.md) | "코드 리뷰해 줘" | 심각도, 실패 시나리오, 합쳐도 되는지 의견 |
| [commit-pr](plugins/dev/skills/commit-pr/SKILL.md) | "커밋해 줘" | 저장소의 기존 형식을 따르는 메시지 |
| [work-report](plugins/dev/skills/work-report/SKILL.md) | "뭐 했는지 정리해 줘" | 바꾼 것, 확인한 것, 확인 못 한 것 |
| [release-notes](plugins/dev/skills/release-notes/SKILL.md) | "릴리스 노트 써 줘" | 사용자가 느끼는 변화로 쓴 안내 |
| [ux-writing](plugins/dev/skills/ux-writing/SKILL.md) | "문구 다듬어 줘" | 하나로 맞춘 말투, 할 일이 보이는 오류 메시지 |
| [privacy-check](plugins/dev/skills/privacy-check/SKILL.md) | "개인정보 점검해 줘" | 점검표, 한국 서비스면 조항 번호까지 (법률 자문 아님) |

## 추천 플러그인

제가 만든 것이 아니에요. 각 저장소에서 내려받고, 버전을 고정해 뒀어요.

| 플러그인 | 하는 일 | 설치 전에 알아 두세요 |
|---|---|---|
| [ponytail](https://github.com/DietrichGebert/ponytail) v5.4.0 | 최소 수정, 군더더기 검토 | Claude Code에서는 **코드를 실행하는 훅이 함께 설치**되고 모든 세션에서 켜지며, `~/.config/ponytail/`에 작업 기록을 남겨요. 끄기: `/ponytail off` |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | 저장소 전체 보안 감사 | 전체 감사는 몇 시간과 수십 달러가 들 수 있어요. 원 저장소는 컨테이너에서 실행하라고 권해요. |

## 효과가 있나요?

가벼운 모델로 한 번씩 돌린 작은 시험에서는, 차이가 통찰보다 형식에서 났어요. 오케스트레이션 스킬이 있으면 계획의 순서 표기가 Pado가 읽을 수 있는 모양으로 나왔고, 요청만 한 작업자를 시작했다고 말하지 않았어요. 개발 스킬은 찾는 버그는 비슷하고 말투, 심각도 표시, 구조, 확인 안 한 것을 밝히는 점이 나아졌어요. 과제와 기록은 [evals](evals/README.md)에 있어요.

## 스킬 더하기

`plugins/<플러그인>/skills/<이름>/SKILL.md`를 영어로 만들고 맨 위에 `name`과 `description`을 적은 뒤, `.claude-plugin/marketplace.json`에 경로를 더하고 `evals/`에 시험 과제를 넣어요. 여기 스킬에는 글만 담아요. 스크립트나 내려받는 명령은 넣지 않아요.

## 라이선스

Pado 스킬과 개발 스킬은 [MIT](LICENSE)예요. 추천 플러그인은 각 라이선스를 따라요 (둘 다 MIT).
