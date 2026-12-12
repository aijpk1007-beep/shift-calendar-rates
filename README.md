# shift-calendar-rates

## v2 (공무 허브 앱)

`v2/` 폴더는 공무 허브 앱이 읽는 기준 데이터입니다. 공식 값과 출처만 있고 개인 정보는 없습니다.

- `v2/manifest.json`: 버전, 바뀐 내용, 파일별 sha256
- 나머지 파일: 봉급표, 수당 기준, 시간외 단가(공식·산식), 공휴일, 연가일수표, 부산시 조직, 직군·직렬

앱은 manifest만 확인하고, 사용자가 승인하면 파일을 받아 sha256과 산식 재현 검사를 통과할 때만 적용합니다.
파일은 gongmu-hub 저장소의 `tools/build_refdata_v2.py`로 만듭니다. 루트의 `allowance-rates.json`은 예전 앱용입니다.
