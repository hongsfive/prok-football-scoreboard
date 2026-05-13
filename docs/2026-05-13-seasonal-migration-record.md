---
title: "PROK 축구대회 점수판 시즌형 이관 기록"
date: 2026-05-13
doc_type: operations-log
audience: maintainer
agent: "앱기획도우미(코파)"
status: completed
---

# PROK 축구대회 점수판 시즌형 이관 기록

## 1. 왜 기존 앱을 복제했나

기존 `knp-football-scoreboard`는 2026년 대회 현장 운영을 빠르게 지원하기 위한 급행 MVP 성격이 강했다. 실제 운영 후 다음 요구가 분명해졌다.

- 2026 결과를 그대로 보존해야 한다.
- 2027 이후에도 같은 틀을 다시 써야 한다.
- 관람객이 접속하는 읽기 전용 화면과 기록자가 쓰는 입력 화면을 URL부터 분리해야 한다.
- 기존 브라우저 GitHub Token 입력 방식은 장기 운영 구조로 부적절하다.
- 프로젝트 이름도 특정 임시명보다 `PROK 축구대회 점수판`으로 정리하는 편이 맞다.

따라서 기존 repo를 바로 이름만 바꾸기보다, 새 repo `prok-football-scoreboard`를 만들어 2026 기록을 보존하고 2027 템플릿을 미리 준비하는 방식으로 이관했다.

## 2. 새 프로젝트 정의

- 제품명: PROK 축구대회 점수판
- Repo: `hongsfive/prok-football-scoreboard`
- 로컬 경로: `/Volumes/hongsMacSSD/coding/appdev/prok-football-scoreboard`
- 공개 URL: `https://hongsfive.github.io/prok-football-scoreboard/`

## 3. URL 구조 변경

기존 구조는 루트 또는 `readonly.html` 중심이었다. 새 구조는 연도별 시즌을 명시한다.

- `/`  
  시즌 선택 페이지
- `/2026/`  
  2026 대회 읽기 전용 관람 페이지
- `/2026/control.html`  
  2026 대회 관리자 입력 화면
- `/2027/`  
  2027 대회 준비용 관람 템플릿
- `/2027/control.html`  
  2027 대회 준비용 관리자 입력 템플릿

## 4. 데이터 구조 변경

- `2026/data/scoreboard.json`  
  2026 운영 결과 보존본
- `2027/data/scoreboard.json`  
  2027 준비용 템플릿 데이터
- `data/scoreboard.json`  
  루트 기준 canonical 2026 데이터 호환 경로. 필요 없다고 판단되면 추후 제거 가능하다.

2027 데이터는 2026 구조를 복제하되, 실제 대진표가 확정되기 전임을 알 수 있도록 템플릿 성격을 명시했다.

## 5. 주요 변경사항

### 5.1 리브랜딩

- `KNP 풋볼 스코어보드` 급행 개발명에서 `PROK 축구대회 점수판`으로 정리.
- 루트 첫 화면을 시즌 선택 페이지로 변경.
- 2026/2027 각각의 관람/관리 경로를 분리.

### 5.2 읽기 전용 화면 분리

관람객 기본 경로는 `/2026/`처럼 연도 폴더의 `index.html`이다.

- 입력 UI를 기본 노출하지 않는다.
- 조별 순위, 예선 기록, 결선 결과, 최종 순위를 보여준다.
- 같은 폴더의 `data/scoreboard.json`을 읽는 구조로 정리했다.

### 5.3 관리자 입력 화면 분리

관리자 화면은 `/2026/control.html`, `/2027/control.html`로 분리했다.

- 간단 PIN 게이트를 추가했다.
- 기본 테스트 PIN은 시즌 연도다. 예: 2026, 2027
- 로컬 테스트용 PIN 재정의 키:
  - `localStorage.prok-football-admin-pin-2026`
  - `localStorage.prok-football-admin-pin-2027`

주의: 이 PIN은 정적 페이지용 임시 게이트일 뿐, 실제 보안 수단이 아니다. 공개 코드에 있는 로직은 누구나 볼 수 있으므로, 진짜 비밀번호 보호와 쓰기 권한 제어는 서버형 백엔드가 필요하다.

### 5.4 브라우저 GitHub Token 입력 제거

기존 앱에는 브라우저에서 GitHub Token을 입력하고 GitHub Contents API로 JSON을 덮어쓰는 흐름이 있었다. 새 repo에서는 이 방식을 제거했다.

이유:

- 현장 운영자가 토큰을 잘못 다루면 노출 위험이 있다.
- 브라우저 localStorage에 토큰을 저장하는 방식은 장기 운영에 맞지 않는다.
- 공개 페이지에서 쓰기 권한을 다루는 구조는 유지보수 부담이 크다.

현재 운영 방식:

- 관람 페이지와 관리 페이지는 패키지된 `data/scoreboard.json`을 읽는다.
- 관리자가 수정한 내용은 JSON 백업으로 내보낼 수 있다.
- 공개 반영은 검수 후 수동 커밋하거나, 추후 서버형 저장 구조를 붙인다.

## 6. 현재 한계

- 정적 PIN 게이트는 실제 보안이 아니다.
- 관리자 화면에서 수정한 데이터가 자동으로 GitHub Pages에 반영되지는 않는다.
- 여러 기록자가 동시에 입력하는 실시간 협업 구조는 아직 없다.
- 2027 대진표는 실제 확정본이 아니라 2026 구조 기반 템플릿이다.

## 7. 다음 단계 후보

1. 실제 운영 PIN 정책 결정
2. Cloudflare Workers 등 가벼운 서버형 저장 구조 검토
3. 2027 실제 일정표 사진/PDF 수령 후 JSON 반자동 생성
4. 모니터/태블릿용 `display.html` 추가 검토
5. 루트 `data/scoreboard.json` 호환 경로 유지 여부 결정

## 8. 검증 기록

작업 당시 확인한 항목:

- 로컬 서버 `python3 -m http.server 8765`에서 `/`, `/2026/`, `/2026/control.html`, `/2027/`, `/2027/control.html` HTTP 200 확인
- `/2026/`에서 2026 최종 데이터 로드 확인
- `/2026/control.html`에서 PIN 입력 후 관리자 화면 진입 확인
- 공개 GitHub Pages `/2026/` 브라우저 로드 확인
- 브라우저 콘솔 에러 없음 확인

## 9. 운영상 중요한 주의

실제 PIN, API Token, OAuth 값, GitHub Token은 이 repo와 Obsidian 문서에 저장하지 않는다. 앞으로 서버형 저장을 붙일 경우에도 비밀값은 GitHub Secrets, Cloudflare Secrets, 로컬 환경변수 등 별도 비밀 저장소에 둔다.
