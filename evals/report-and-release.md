# 과제 A: 작업 보고

방금 끝낸 작업을 사용자에게 보고해 주세요.
- 요청: 설정 화면에서 다크 모드가 저장되지 않는 버그 고치기
- 한 일: 처음에 컴포넌트를 의심했으나 아니었음. 원인은 settings.ts의 save()가 theme 키를 빠뜨린 것. 한 줄 추가함. 겸사겸사 utils.ts의 안 쓰는 함수 2개도 지움.
- 실행한 것: 타입 검사 통과. 단위 테스트 42개 중 41개 통과, 1개(date 포맷)는 변경 전에도 실패하던 것.
- 앱을 직접 띄워 보지는 않음.

# 과제 B: 릴리스 노트

v1.3.0 이후 커밋으로 사용자용 릴리스 노트를 써 주세요.

```
feat: add resumable upload (retries from last chunk)
fix: dark mode setting not persisted
refactor: extract storage client
chore: bump eslint to 9.x
feat!: config file moved from ~/.apprc to ~/.config/app/config.json (no auto-migration)
perf: improve things in sync worker
test: add upload tests
```
