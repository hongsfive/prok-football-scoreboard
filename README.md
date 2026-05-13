# PROK 축구대회 점수판

한국기독교장로회(PROK) 전국목회자 축구대회를 위한 시즌형 정적 점수판입니다.

## URL 구조

- `/` — 시즌 선택 페이지
- `/2026/` — 2026 대회 읽기 전용 관람 페이지
- `/2026/control.html` — 2026 대회 관리자 입력 화면
- `/2027/` — 2027 대회 준비용 관람 템플릿
- `/2027/control.html` — 2027 대회 준비용 관리자 입력 템플릿

## 데이터

- `data/scoreboard.json` — 루트 기준 canonical 2026 데이터 경로
- `2026/data/scoreboard.json` — 2026 운영 결과 보존본
- `2027/data/scoreboard.json` — 2027 준비용 템플릿 데이터

## 관리자 PIN 정책

현재 `control.html`은 정적 GitHub Pages 위에서 동작하므로 간단 PIN 게이트만 제공합니다.

- 기본 테스트 PIN은 해당 시즌 연도입니다. 예: 2026, 2027
- 로컬 PIN 재정의 키: `localStorage.prok-football-admin-pin-2026`, `localStorage.prok-football-admin-pin-2027`
- 실제 운영 PIN은 공개 코드/문서에 저장하지 않습니다.
- 이 PIN 게이트는 정적 페이지용 임시 장치이며 실제 비밀값 보호 수단이 아닙니다.
- 진짜 비밀번호 검증과 공개 반영 자동화는 서버형 백엔드 도입 후 연결합니다.

## 운영 메모

2026은 기록 보존용, 2027은 실제 대진표 확정 전 템플릿입니다. 2027 일정표가 확정되면 코파/길동이 사진/PDF를 기준으로 JSON 데이터를 생성·검수한 뒤 교체하는 방식을 권장합니다.

## 이관 기록

- `docs/2026-05-13-seasonal-migration-record.md` — 기존 앱을 복제한 이유, URL/데이터 구조 변경, PIN/토큰 정책, 검증 기록
