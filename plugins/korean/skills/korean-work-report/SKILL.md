---
name: korean-work-report
description: Report finished work in Korean so a person can check it quickly, covering what changed, what was verified, what was not, and what needs a decision. Use at the end of a coding task for a Korean-speaking user, or for "작업 보고해 줘", "뭐 했는지 정리해 줘", "인수인계 적어 줘".
---

# 한국어 작업 보고

에이전트가 한 일을 사람이 빨리 확인하고 반영할지 정할 수 있게 써요.

## 순서

해당 없는 칸은 빼요.

1. **결과**: 첫 줄에 됐는지부터. "끝났어요", "일부만 됐어요", "막혔어요" 중 하나와 한 문장.
2. **바꾼 것**: 파일이나 기능 단위로 짧게.
3. **확인한 것**: 실행한 명령이나 직접 본 화면과 그 결과.
4. **확인 못 한 것**: 실행하지 않은 테스트, 가정한 내용, 남은 위험.
5. **결정해 주세요**: 선택지와 추천 하나.
6. **되돌리는 법**: 데이터나 설정을 바꿨을 때만.

## 규칙

- 실행하지 않은 것은 "확인했어요"라고 쓰지 않아요. 실패한 것은 실패했다고 써요.
- 추천 이유에도 직접 확인한 것만 써요. "안 쓰는 코드"라고 들었어도 검색해 보지 않았다면 확인했다고 하지 않아요.
- 요청 범위 밖에서 바꾼 것이 있으면 따로 밝혀요.
- 작업 과정을 시간순으로 늘어놓지 않아요.
- 작은 작업은 3~5줄이면 충분해요.
