---
name: korean-release-notes
description: Write Korean release notes from commits and pull requests for the people who use the app. Use for "릴리스 노트 써 줘", "변경 내역 정리해 줘", "업데이트 안내문 써 줘", or when preparing a release or changelog in Korean.
---

# 한국어 릴리스 노트

## 모으기

- 마지막 태그부터 지금까지를 봐요: `git describe --tags --abbrev=0`, `git log <태그>..HEAD`.
- 제목만으로 뜻을 알 수 없으면 diff나 PR을 읽어요. 짐작해서 쓰지 않아요.
- 저장소에 CHANGELOG가 있으면 그 형식을 따라요.

## 나누기

내용이 없는 칸은 빼요.

1. **업데이트 전에 확인하세요**: 호환이 깨지는 변경, 다시 설정해야 하는 것 (있을 때만, 맨 위)
2. **새로워진 것**
3. **달라진 것**
4. **고친 문제**

## 쓰는 법

- 코드가 아니라 사용자가 느끼는 변화를 해요체로 써요. "재시도 로직 리팩터링" 대신 "업로드가 끊겨도 이어서 올려요".
- 사용자에게 영향이 없는 정리, 의존성 갱신, 테스트 변경은 빼요.
- 한 항목은 한 줄. 사용자가 할 일이 있으면 함께 적어요.
- 사용자가 무엇이 달라지는지 알 수 없는 항목("성능 개선", "이것저것 수정" 같은 것)은 본문에 한 줄도 넣지 않아요. 본문 아래 "확인 필요" 목록에만 적어요.
