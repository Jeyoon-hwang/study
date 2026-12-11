# 통합 대시보드

노션 DB(프로젝트·기록·마일스톤)를 매시간 읽어 GitHub Pages에 게시하는 정적 사이트.

- `site/` — 페이지 (`index.html`, `data.json`)
- `scripts/fetch-notion.mjs` — 노션 API → `site/data.json`
- `.github/workflows/deploy.yml` — 매시간 갱신·배포

필요한 것: 저장소 Secret `NOTION_TOKEN` (노션 내부 통합 토큰, 3개 DB에 연결 필요).

## 시험·수행 현황판
- 노션 「마일스톤」에 종류(시험/수행)·과목·날짜를 넣으면, 6주(42일) 안으로 들어오는 순간 대시보드 맨 위에 현황판이 뜬다. 완료 체크·결과를 넣으면 반영

## 일기도
- 기입도(선 없음): 기상청 ASOS + GTS SYNOP(BUFR·TAC) + 선박·부이, 모두 해면기압. 지점 좌표 `data/wmo_stations.csv`
- `scripts/kma-charts.mjs`: 기상청 분석일기도(지상 3시간·850/700/500/300hPa 12시간) 최신본 → `site/charts/`, 대시보드 「오늘의 일기도」. Secret `KMA_KEY` 사용

## 자동 기록
- 섀도 TAF 목표: 심층 분석 500개 (기록 DB「심층」 체크분만 집계, 2027-02-28 점검 60개)
- 체크 시트: `sheets/make_sheets.py` → `site/sheets.pdf` (S1 공부, W1 기상 훈련, E1 시험·수행, T1 섀도 TAF·일기도 채점)
- 시트·사진·녹음을 구글 드라이브 「기록함」에 올리면 매일 22:50 Claude 예약 작업이 판독해 노션 「기록」에 입력
- `scripts/verify-wx.mjs`: METAR/TAF 기록을 aviationweather.gov 실제 METAR와 비교해 채점 → `data/verify.json`
- 섀도 TAF 「내 값」에 지점(`stn`)·시작 시각(`start`)이 없으면 채점하지 않고 대시보드에 「확인 필요」로 표시 (노션에서 고치면 다음 실행에 채점)
- 섀도 TAF 보관함: `taf/연도/YYYYMMDD_HHZ_지점.json`에 원본과 채점을 하나씩 저장 (자세한 규칙은 `taf/README.md`)
- TAF 브리핑 모델: ECMWF·GFS·JMA MSM (KMA LDPS·GDPS는 Open-Meteo에서 계속 빈 값이라 뺌)

## 오늘의 할일 탭
- 상단 탭 「오늘의 할일」(주소 끝 `#todo`) — 토익스피킹(12/12 진주) + 2학기 기말(12/31) 통합 일정
- 일정 원본: `scripts/make_plan.py` → `python scripts/make_plan.py` 로 `site/plan.json` 재생성
- 체크 표시는 브라우저(localStorage)에 저장 — 기기마다 따로
