# MOLIT Korea Eco-Friendly Vehicle Registration Data (EVALL)

국토교통부 「자동차등록현황보고」 시·도별 자동차등록현황에서 **친환경차(HEV·BEV·FCEV)** 부분을 추출해 만든 웹 대시보드용 데이터입니다.

- `data.json` — 이비올(EvAll) 국토부 친환경차 등록현황 웹 대시보드가 불러오는 데이터 파일
- 기준 시점: 2017-03 ~ 2026-10 (40개 시점, 2026-09까지 분기 / 2026-10 월간)
- 구성: 16개 시도(전남·광주 통합) × 4개 차종(승용/승합/화물/특수) × 2개 용도(비사업자/사업자) × 4개 지표(전체/HEV/BEV/FCEV)
- 임베드 위치: 아임웹 홈페이지 「친환경차 등록현황 대시보드」 (`DATA_URL`)

```json
{ "v": "2026-10",
  "periods": ["2017-03", "..."],
  "regions": ["서울", "부산", "..."],
  "types": ["승용","승합","화물","특수"],
  "uses": ["비사업용","사업용"],
  "metrics": ["tot","hev","bev","fcev"],
  "data": { "2026-10": [[전체,HEV,BEV,FCEV], ...] } }
```

`data[시점]` 배열의 순서는 **지역 → 차종 → 용도** 이며, 각 원소는 `[전체, HEV, BEV, FCEV]` 4개 숫자입니다.
자료 출처: 국토교통부 통계누리 「자동차등록현황보고」 · 가공: EVALL (Electric Vehicle Academy & Learning Lab)

## `chargers.json` — 전국 전기차 충전기 현황 (2026-12 추가)

무공해차 통합누리집(ev.or.kr) 「충전소 목록」을 시간 단위로 내려받아, 웹 대시보드에서
**다차원 교차 필터**를 즉시 계산할 수 있도록 미리 집계한 큐브 파일입니다.

- `meta` — `updated_at`(데이터 기준 시각), `total`(총 충전기 수), `stations`, `operators`, `cube_rows`
- `dims` — `region`(16개 시도, 전남·광주 통합) · `sigungu`(398개 [지역idx, 시군구]) · `operator`(147) ·
  `type` · `status` · `facilityL` · `facilityS` · `convenience` · `speed`(출력등급) ·
  `capMode`(단독/동시/멀티) · `openness`(완전개방/조건부·제한/입주민·관계자 전용) · `hours`(24시간 여부)
- `rows` — `[r, sg, op, tp, st, fl, fs, cv, sp, md, opn, h, count]` (dims 인덱스 + 충전기 수)
- `rows` 의 `count` 합계 = `meta.total` (2026-12-02 13시 기준 527,855기)

재생성: `python3 build_chargers_json.py --download -o chargers.json`
(스크립트는 이비올 작업 폴더 `work/ev_chargers/build_chargers_json.py`)
자료 출처: 무공해차 통합누리집(ev.or.kr) · 가공: EVALL
