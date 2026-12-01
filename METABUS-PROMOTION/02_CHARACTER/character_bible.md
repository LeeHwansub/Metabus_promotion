# CHARACTER BIBLE

> 페르소나 원문은 `00_BRIEF/PROJECT_OVERVIEW.md` 6번 참조. 데이터는 `character.json`과 동기화.
> 스토리보드 V02(2026-11-20) 기준으로 의상 · 컷 번호를 갱신했다. 시트 이미지는 `refs/` 가 기준이며, 프롬프트에 반드시 첨부한다.

## 공통 원칙 — 변신 방식 (확정)
- 변신 **과정은 보여주지 않는다.** 버스에 타면 이미 변해 있다.
- **1인칭 시점으로 "내 손"을 내려다보며** 변한 것을 깨닫는다 → 이것이 현실 인물과 아바타의 연결 장치.
- 체험(세계)이 바뀔 때마다 모습도 바뀐다: 서윤 2회, 준호 3회.
- 얼굴·체형·움직임까지 캐릭터화하되 **눈매·얼굴형**은 유지해 같은 사람임을 보여준다.
- 톤: 웃음 포인트·과장된 리액션 없이 담백하게.

---

## [CHAR_01] 김서윤 — 학업에 지친 고등학생

### 현실 모습
- 나이/성별: 18세, 여성 / 고등학교 2학년
- 외형 (초안): 어깨 길이의 검은 생머리, 마른 체형, 피곤해서 살짝 처진 눈
- 의상 (확정): 교복 (`refs/CHAR_01_seoyun_uniform.png`)
- 장면별 연기
  - SCENE 01: 문제를 풀다 펜을 내려놓고, 잠시 눈을 감고 지친 표정 → 책상 위 폰 알림
  - SCENE 02: 알림 확인 후 [참여하기]를 누름
  - SCENE 03: METABUS 정류장으로 변한 공간에서 도착한 버스를 마주함 (탑승 동작은 생략)
- 일관성 키워드: `18-year-old Korean high school girl, shoulder-length straight black hair, slim, tired eyes`

### 변신 형태 (스타일라이즈 3D)
| 형태 | 체험 | 컷 | 모습 |
|---|---|---|---|
| 스키어 | 스키장 | S04_C02(틸트다운 끝 첫 공개), S05_C01 | 라벤더 · 화이트 스키복, 헬멧, 고글, 장갑, 폴 (`refs/CHAR_01_seoyun_skier.png`) |
| 우주인 | 달 MOON DRIFT | S05_C03 | 라벤더 · 화이트 우주복, 투명 버블 헬멧 — 머리카락은 헬멧 안 (`refs/CHAR_01_seoyun_space.png`) |
| 응원단 관중 | 야구장 | S05_C05 | 흰 저지 + 네이비 트림 응원복, 응원봉 (`refs/CHAR_01_02_cheer_fan.png`) |
- 첫 공개(S04_C02): 준호 시점 틸트업 → 하늘 → 틸트다운으로 슬로프 꼭대기의 서윤 전신
- 연결 요소: 눈매·얼굴형, 어깨 길이 검은 머리(헬멧/고글 밖으로 보이게)
- 레퍼런스: `references/CHAR_01_*`

---

## [CHAR_02] 이준호 — 업무에 지친 직장인

### 현실 모습
- 나이/성별: 29세, 남성 / 회사원
- 외형 (초안): 짧고 살짝 흐트러진 검은 머리, 보통 체형, 옅은 다크서클
- 의상 (확정, V02): 화이트 셔츠, 네이비 타이, 블랙 슬랙스, 사원증 (`refs/CHAR_02_junho_office_v02.png`). 기존 네이비 정장 시트(`CHAR_02_junho_office.png`)는 얼굴 기준으로만 사용
- 장면별 연기
  - SCENE 01: 퇴근길 정류장에서 가방을 멘 채 버스를 기다리며 피곤한 표정으로 폰을 봄 → 동일한 알림음
  - SCENE 02: 알림 확인 후 [참여하기]를 누름
  - SCENE 03: METABUS 정류장으로 변한 공간에서 도착한 버스를 마주함 (탑승 동작은 생략)
- 일관성 키워드: `29-year-old Korean office worker man, short slightly messy black hair, white dress shirt, navy tie, black slacks, employee ID badge, faint dark circles`

### 변신 형태 (스타일라이즈 3D)
| 형태 | 체험 | 컷 | 모습 |
|---|---|---|---|
| 스님 | 산사 | S04_C01, S04_C02, S05_C02 | 차콜 · 라이트 그레이 승복, 삭발, 나무 염주 (`refs/CHAR_02_junho_monk.png`) |
| 레이서 | 카레이싱 | S05_C04 | 화이트 · 블랙 · 블루 레이싱 슈트, 레이싱카 넘버 01 (`refs/CHAR_02_junho_racer.png`, `refs/PROP_racecar.png`) |
| 응원단 관중 | 야구장 | S05_C05 | 흰 저지 + 네이비 트림 응원복, 응원봉 (`refs/CHAR_01_02_cheer_fan.png`) |
- 손 공개(S04_C02): 법당 문 앞에서 염주를 쥔 손(1인칭) → 하늘로 틸트업
- 연결 요소: 눈매·얼굴형 (스님은 삭발이라 헤어로 연결할 수 없음)
- 레퍼런스: `references/CHAR_02_*`

---

## 렌더 스타일 규칙
- 현실 모습(SCENE 01~03): **실사 3D**
- 변신 후 아바타(SCENE 04~06): **스타일라이즈 3D (픽사풍)** — 변신 시 렌더 스타일도 함께 전환
- 마스코트: 처음부터 스타일라이즈 3D

---

## [MASCOT_01] METABUS 마스코트 — 안내자(차장)
- 출처: `01_VISUAL/brand/metabus.png`, `01_VISUAL/brand/metabus2.png`
- 이름/종: 공식 설정 없음 — 고양이 계열로 보임. 문서에서는 '마스코트'로 표기
- 외형: 크림색 몸, 눈 주변 갈색 무늬, 큰 갈색 눈, 수염, 줄무늬 긴 꼬리
- 의상: 보라색 차장 모자(노란 M 엠블럼, 노란 띠), 보라색 더블 버튼 제복(노란 단추), 노란 스카프
- 소품: 노란 별 모양 지팡이(M 로고)
- 시그니처 포즈: 경례, 손을 이마에 대고 먼 곳 바라보기
- 렌더: 2D 일러스트 원본을 스타일라이즈 3D로 재해석 (형태·색·비율 유지)
- 등장 컷
  - S03_C02: 버스 문이 열리며 경례로 두 사람을 맞이
  - S05_C03: 야구장 관중석에서 두 사람 옆에서 함께 응원
- 일관성 키워드: `cute cream-colored cat-like mascot, brown patches around eyes, big brown eyes, purple conductor cap with yellow M emblem, purple double-breasted uniform with yellow buttons, yellow scarf, yellow star wand`
