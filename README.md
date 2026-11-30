# 청진클린 비서실 현황판 — 운영 메모

- 공개 URL: https://shingi0114-hub.github.io/cheongjin-office/
- 저장소: https://github.com/shingi0114-hub/cheongjin-office (공개, `main` 브랜치 `/` 루트 → GitHub Pages)
- 이 폴더가 작업 사본이다(`origin/main` 추적 중).

## 내용 고칠 때
1. `status.json`만 수정한다(화면 구조는 `index.html`).
   - `updated_at`을 현재 KST 시각으로 갱신
   - `notice`(오늘의 한마디), `summary`, `assistants`, `dongsaeng_items`, `channels`, `routines`, `pending_decisions`
2. `git add -A && git commit -m "..." && git push` → 1~2분 뒤 Pages 자동 반영
3. 반영 확인: `curl -s -o /dev/null -w '%{http_code}\n' https://shingi0114-hub.github.io/cheongjin-office/status.json`

## 꼭 지킬 것
- 공개 페이지다. 고객사 상호, 원장·대표 실명, 전화번호, 계좌·견적 금액, 계정 아이디·비밀번호, 상세 주소는 넣지 않는다.
- 사장님 성함은 쓰지 않고 '청진클린'으로만 표기.

## 권한 메모
- 이 GitHub 연결은 저장소 생성(`POST /user/repos`), Pages 활성화(`POST /repos/{o}/{r}/pages`), 워크플로 파일 푸시(`workflows` 권한)가 모두 403이다.
  - Pages는 사장님이 저장소 Settings → Pages에서 한 번 켜 두었고, 그 뒤로는 푸시만으로 갱신된다.
  - 새 저장소를 또 만들 일이 있으면 사장님이 github.com/new에서 직접 만들어야 한다.

## 파일
- `index.html` — 탭(홈/루틴/체크), 채널 카드 토글, `fetch('./status.json?t=' + Date.now())`, 10분 자동 갱신, 실패 시 안내 문구
- `status.json` — 현황 데이터
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon.svg` — 홈 화면 추가(PWA)
