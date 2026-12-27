# 테트리스 (Tetris) 진행 상황

## 목표
- `docs/t_plan.md` 및 `docs/t_spec.md`에 따라 `games/tetris/`에 1:1 AI 대전 테트리스 웹 게임을 구현한다.

## 완료 항목
- [x] HTML 기본 구조 작성 (`games/tetris/index.html`)
- [x] CSS 스타일링 및 반응형 적용 (`games/tetris/style.css`)
- [x] JavaScript 게임 로직·AI·DOM 연동 구현 (`games/tetris/script.js`)
- [x] 게임 종료 후 별명·점수 Supabase 저장 UI 및 중복 클릭 방지 구현 (`lib/scores.js`의 `saveScore` 재사용)
- [ ] 브라우저 실행 테스트 및 체크리스트(CT01~CT10, UI-C01~UI-C05, 점수 저장 정상/예외 확인) 검증

## 변경 파일
- `games/tetris/index.html`: 난이도 선택·시작/재시작 헤더, 플레이어/AI 듀얼 보드, Hold/Next/점수/콤보/공격 대기 게이지, 상태 배너(`aria-live="polite"`), 게임 종료 후 점수 저장 폼(`#score-save-box`), `script.js` ES 모듈 전환, 모바일 터치 컨트롤러, PC 키보드 안내 구성
- `games/tetris/style.css`: 다크 네온 아케이드 테마, 공격 대기 빨간 바+숫자 병행, `44×44px` 이상 터치 버튼, 점수 저장 폼(`.score-save-box`, `.text-input`, `.save-status-message`) 스타일, 모바일/PC 반응형 적용
- `games/tetris/script.js`: 기존 테트리스 게임 로직 유지, `../../lib/scores.js`의 `saveScore` 연동, `phase === "GAME_OVER"` 및 `player.score` 기반 점수 저장, `isSaving`·`scoreSaved`로 중복 클릭 및 같은 판 중복 저장 차단
- `docs/t_progress.md`: 점수 저장 연동 완료 항목 및 테스트 결과 기록

## 테스트 결과
- **실행 성공**: 없음 (정적 코드·경로·DOM ID 일치 검토 완료)
- **실패**: 없음
- **미실행**: 로컬 환경에 Node.js 및 브라우저 자동화 도구(`chrome_devtools`)가 없어 문법 실행 검사, 브라우저 동작·반응형 테스트(CT01~CT10, UI-C01~UI-C05) 및 Supabase 실제 저장 요청 테스트를 실행하지 못함

## 다음 작업
- Vercel 배포 또는 로컬 HTTP 서버에서 `games/tetris/index.html` 실행 후 게임 종료 → 별명 입력 → 점수 저장(정상 저장, 빈 별명 예외, 저장 버튼 연타 시 중복 요청 차단, 다시 시작 시 초기화) 확인
- 개발자 도구(320, 360, 390, 768, 1024, 1440px)에서 두 보드 겹침·가로 스크롤 여부 및 모바일 터치/PC 키보드 조작 확인
