# Backlog

## Hardening candidates: v1.1.0

- [ ] `server` `npm test` 스크립트(`node --test test/`)가 Node 22+에서 디렉터리 인자를 모듈로 해석해 실패함 — 로컬 Node 24 개발자는 테스트를 못 돌림 — `server/package.json`
- [ ] 포크에서 GitHub Actions 워크플로가 꺼져 있어 PR에 CI가 돌지 않음 — 머지 전 자동 검증 없음 — 저장소 Actions 설정
- [ ] `App.tsx`의 `handleGlobalUpload`가 선언 전에 useEffect에서 참조됨(lint 경고) — 드래그 업로드 핸들러가 오래된 클로저를 잡을 수 있음 — `frontend/src/App.tsx:195`
- [ ] 프런트엔드 번들 단일 청크가 500kB 초과 — 휴대폰 첫 접속 로딩 지연 — `frontend` 빌드 설정
- [ ] `install-service-windows.bat`이 서버 `node_modules`가 없을 때 설치하지 않음(`start.ps1`과 다름) — 새 체크아웃에서 서비스가 시작 직후 죽음 — `install-service-windows.bat`
