<p align="center"><img src="assets/banner.ko.svg" alt="pado-skills: 한국어로 일하는 팀을 위한 에이전트 스킬" width="100%"></p>

<p align="center"><a href="README.md">English</a> &nbsp;|&nbsp; <b>한국어</b></p>

코딩 에이전트는 한국어를 이미 잘해요. 흔들리는 건 형식이에요. 한 화면에서 말투가 바뀌고, 리뷰에 심각도가 없고, "다 됐어요"라는 보고에 실행해 보지 않은 것이 빠져 있어요. 그게 불편해서 만든 작은 스킬 6개예요.

## 설치

**Claude Code**

```
/plugin marketplace add WRL-SPR/pado-skills
/plugin install korean@pado-skills
```

**Pado:** 에이전트 연결 → 찾아보기 → 출처에 `WRL-SPR/pado-skills`를 더해요. 설치할 때 Pado가 스킬 파일을 검사해요.

## 한국어 스킬

요청이 맞으면 알아서 불려 와요.

| 스킬 | 이렇게 말하면 | 이렇게 해 줘요 |
|---|---|---|
| [korean-code-review](plugins/korean/skills/korean-code-review/SKILL.md) | "코드 리뷰해 줘" | 심각도, 실패 시나리오, 합쳐도 되는지 의견 |
| [korean-commit-pr](plugins/korean/skills/korean-commit-pr/SKILL.md) | "커밋해 줘" | 저장소의 기존 형식을 따르는 메시지 |
| [korean-work-report](plugins/korean/skills/korean-work-report/SKILL.md) | "뭐 했는지 정리해 줘" | 바꾼 것, 확인한 것, 확인 못 한 것 |
| [korean-release-notes](plugins/korean/skills/korean-release-notes/SKILL.md) | "릴리스 노트 써 줘" | 사용자가 느끼는 변화로 쓴 안내 |
| [korean-ux-writing](plugins/korean/skills/korean-ux-writing/SKILL.md) | "문구 다듬어 줘" | 하나로 맞춘 말투, 할 일이 보이는 오류 메시지 |
| [korean-privacy-check](plugins/korean/skills/korean-privacy-check/SKILL.md) | "개인정보 점검해 줘" | 조항 번호가 붙은 점검표 (법률 자문 아님) |

## 추천 플러그인

제가 만든 것이 아니에요. 각 저장소에서 내려받고, 확인한 버전으로 고정해 뒀어요.

| 플러그인 | 하는 일 | 설치 전에 알아 두세요 |
|---|---|---|
| [ponytail](https://github.com/DietrichGebert/ponytail) v5.4.0 | 최소 수정, 군더더기 검토 | Claude Code에서는 **코드를 실행하는 훅이 함께 설치**되고 모든 세션에서 켜지며, `~/.config/ponytail/`에 작업 기록을 남겨요. 끄기: `/ponytail off` |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | 저장소 전체 보안 감사 | 전체 감사는 몇 시간과 수십 달러가 들 수 있어요. 원 저장소는 컨테이너에서 실행하라고 권해요. |

## 효과가 있나요?

작은 시험으로 본 솔직한 답: 스킬이 있으나 없으나 모델이 찾는 버그는 비슷해요. 차이는 일관성이에요. 말투, 심각도 표시, 구조, 확인하지 않은 것을 밝히는지. 과제와 기록은 [evals](evals/README.md)에 있어요.

## 스킬 더하기

`plugins/korean/skills/<이름>/SKILL.md`를 만들고 맨 위에 `name`과 `description`을 적은 뒤, `.claude-plugin/marketplace.json`에 경로를 더하고 `evals/`에 시험 과제를 넣어요. 여기 스킬에는 글만 담아요. 스크립트나 내려받는 명령은 넣지 않아요.

## 라이선스

한국어 스킬은 [MIT](LICENSE)예요. 추천 플러그인은 각 라이선스를 따라요 (둘 다 MIT).
