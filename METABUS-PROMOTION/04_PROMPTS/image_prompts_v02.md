# IMAGE PROMPTS — V02 (실제 사용본)

> 원본: `~/Desktop/metaBus_GPT_이미지_프롬프트_V02.txt` (2026-11-20) 을 그대로 옮김. 스토리보드 V02 16컷 기준.
> 이 파일이 기준이며, `image_prompts.md` 의 컷별 프롬프트는 v0.6 기록이다.

```text
metaBus 홍보영상 · GPT 이미지 프롬프트 (스토리보드 V02 · 16컷 기준)
작성 2026-11-20 · 아직 없는 이미지 21장

[공통 규칙]
- 크기: 가로 1536x1024 (16:9 대용). 3·4번만 세로 1024x1536
- 인물 컷은 [첨부] 이미지를 꼭 함께 넣기 (얼굴 · 의상 일관성)
- 이미지에 글자 · 로고 넣지 않음 (알림 UI · 초대 카드 · 로고는 코드로 합성)
- 저장 위치: 1·2번은 02_CHARACTER/refs/, 나머지는 05_PRODUCTION/images/
- 순서: 캐릭터 시트(1·2) → 틸트 짝(3·4) → S05 체험 컷 → S01~S03 → S04_C01

======================================================================
01. 서윤 우주복 시트
저장: 02_CHARACTER/refs/CHAR_01_seoyun_space.png
첨부: CHAR_01_seoyun_uniform.png, CHAR_01_seoyun_skier.png

Stylized 3D Pixar-like character turnaround sheet of the same 18-year-old Korean girl as the reference images, shoulder-length straight black hair, slim build, wearing a sleek lavender and white space suit with soft rounded panels, a clear transparent bubble helmet that shows her face and hair clearly, lavender gloves and boots. Front, side and back views plus a close-up of her face inside the helmet. Plain white background, soft studio light, no text, no logos, no real space agency patches.

======================================================================
02. 준호 현실 의상 시트 (V02 확정 의상)
저장: 02_CHARACTER/refs/CHAR_02_junho_office_v02.png
첨부: CHAR_02_junho_office.png (얼굴 기준으로만 사용)

Realistic 3D character turnaround sheet of the same 29-year-old Korean office worker man as the reference image, short slightly messy black hair, average build, faint dark circles, light stubble, wearing a white dress shirt, navy tie, black slacks and an employee ID badge on a lanyard. Front, side and back views plus a face close-up. Plain white background, soft studio light, no text, no logos.

======================================================================
03. S04_C02 틸트업용 · 처마 → 하늘 (세로 1024x1536)
저장: S04_C02_tilt_up.png
첨부: S04_C01_A_bg_temple.png

tall vertical image for a camera tilt-up, high-quality stylized 3D animation style, warm golden natural light, bottom third: the curved wooden eaves of a Korean mountain temple seen from below, top two thirds: an open, bright pale blue sky with soft white clouds and no objects, the sky smoothly filling the upper part of the frame, no text, no logos

======================================================================
04. S04_C02 틸트다운용 · 하늘 → 슬로프 꼭대기 서윤 (세로 1024x1536)
저장: S04_C02_tilt_down.png
첨부: CHAR_01_seoyun_skier.png, S04_C01_B_bg_ski_resort.png, 03번 결과
※ 03번과 위쪽 하늘의 색 · 구름이 같아야 컷이 안 보임

tall vertical image for a camera tilt-down, high-quality stylized 3D animation style, Pixar-like character design, warm golden natural light, top half: the same bright pale blue sky with soft white clouds as the reference sky, bottom half: the top of a snowy ski slope with a vast mountain view, a stylized teenage Korean girl in a lavender and white ski suit, helmet, goggles and ski poles standing ready at the edge, full body, centered, no text, no logos

======================================================================
05. S04_C02 준호 염주 손 POV
저장: S04_C02_junho_pov.png
첨부: CHAR_02_junho_monk.png

high-quality stylized 3D animation film still, Pixar-like style, warm golden natural light, first-person POV looking down at his own hands holding wooden prayer beads, charcoal and light gray monk robe sleeves, standing at the open doorway of a Korean mountain temple, soft morning light, 16:9 composition, hands centered within a vertical 9:16 safe area, no text

======================================================================
06. S05_C01 장갑 · 폴 클로즈업
저장: S05_C01_gloves.png
첨부: CHAR_01_seoyun_skier.png

high-quality stylized 3D animation film still, Pixar-like style, bright sunlight on snow, close-up of a teenage girl's lavender ski gloves tightening their grip on ski poles at the top of a snowy slope, sparkling powder snow, 16:9 composition, hands centered within a vertical 9:16 safe area, no text, no logos

======================================================================
07. S05_C01 급정지 눈보라
저장: S05_C01_stop.png
첨부: CHAR_01_seoyun_skier.png, S05_C01_ski_run.png

high-quality stylized 3D animation film still, Pixar-like character design, sparkling sunlight, a stylized teenage Korean girl in a lavender and white ski suit skidding to a sudden sideways stop on a snowy slope, a thick wall of powder snow spraying toward the camera and covering most of the frame, side view, 16:9 composition, key subject centered within a vertical 9:16 safe area, no text, no logos

======================================================================
08. S05_C02 법당 합장
저장: S05_C02_prayer.png
첨부: CHAR_02_junho_monk.png, S04_C01_A_bg_temple_hall.png

high-quality stylized 3D animation film still, Pixar-like character design, soft warm light, inside a traditional Korean Buddhist temple hall with a golden Buddha statue, colorful dancheong painted beams, lotus lanterns and a wooden floor, a young Korean monk in charcoal and light gray robes standing before the statue with his palms pressed together in prayer, side medium shot, calm and peaceful, 16:9 composition, key subject centered within a vertical 9:16 safe area, no text, no logos

======================================================================
09. S05_C02 절
저장: S05_C02_bow.png
첨부: CHAR_02_junho_monk.png, S04_C01_A_bg_temple_hall.png, 08번 결과

same temple hall and the same young monk as the reference, now slowly bowing deeply toward the golden Buddha statue, side medium shot slightly closer, soft warm light and drifting incense smoke, 16:9 composition, key subject centered within a vertical 9:16 safe area, no text, no logos

======================================================================
10. S05_C03 달 MOON DRIFT
저장: S05_C03_moon.png
첨부: 01번 결과 (CHAR_01_seoyun_space.png)

high-quality stylized 3D animation film still, Pixar-like character design, the same teenage Korean girl in a lavender and white space suit with a clear bubble helmet showing her face, floating gently above the gray surface of the moon after a light jump, body slowly turning in zero gravity, the Earth glowing blue in the distance in a vast starry black sky, mysterious and peaceful, medium wide shot, 16:9 composition, key subject centered within a vertical 9:16 safe area, no text, no logos

======================================================================
11. S05_C04 헤드라이트 접근 (달 → 레이싱 빛 매치 컷)
저장: S05_C04_headlight.png
첨부: CHAR_02_junho_racer.png, PROP_racecar.png

high-quality stylized 3D animation film still, low angle at track level on a racing circuit at dusk, a white, black and blue race car with the number 01 rushing toward the camera, its bright headlights glowing like stars in the center of the frame, motion blur, no real brand or sponsor logos, 16:9 composition, headlights centered within a vertical 9:16 safe area

======================================================================
12. S05_C04 카메라 앞 통과
저장: S05_C04_passby.png
첨부: CHAR_02_junho_racer.png, PROP_racecar.png, 11번 결과

high-quality stylized 3D animation film still, the same white, black and blue race car number 01 driven by a stylized young Korean racer in a white, black and blue racing suit speeding past directly in front of a low trackside camera, the car body filling the frame with heavy motion blur, sparks of light, dusk, no real brand or sponsor logos, 16:9 composition

======================================================================
13. S05_C05 돔 야구장 응원 (기존 NEEDS_FIX 배경 대체)
저장: S05_C05_stadium.png
첨부: CHAR_01_02_cheer_fan.png, MASCOT_01.png
※ 응원 유니폼 색(보라 · 노랑)은 브랜드 색으로 가정

high-quality stylized 3D animation film still, Pixar-like character design, inside a bright domed baseball stadium full of cheering crowds under stadium lights, a teenage Korean girl and a young Korean man in matching purple and yellow cheering jerseys with the cute cream-colored cat-like mascot in a purple conductor cap and uniform standing between them, all three waving cheering sticks joyfully with big smiles, wide shot moving toward them, confetti, no real team, sponsor or broadcaster logos, no text on the scoreboard, 16:9 composition, key subjects centered within a vertical 9:16 safe area

======================================================================
14. S01_C01 서윤의 공부방
저장: S01_C01.png
첨부: CHAR_01_seoyun_uniform.png, S01_C01_bg_room.png

cinematic realistic 3D render, photorealistic film still, anamorphic lens look, shallow depth of field, cool desaturated blue-gray color grading, low saturation, soft film grain, quiet and heavy mood, late night in a small teenage study room, desk piled with workbooks, a single warm desk lamp against the dark room, an 18-year-old Korean high school girl with shoulder-length straight black hair and a white school uniform shirt has put down her pen and is gazing tiredly out of the dark window, medium close-up, 16:9 cinematic composition, key subjects centered within a vertical 9:16 safe area, no text, no logos

======================================================================
15. S01_C02 준호의 퇴근길
저장: S01_C02.png
첨부: 02번 결과 (CHAR_02_junho_office_v02.png), S01_C02_bg_busstop.png

cinematic realistic 3D render, photorealistic film still, anamorphic lens look, shallow depth of field, cool desaturated blue-gray color grading, low saturation, soft film grain, quiet and heavy mood, a bus stop in a Seoul business district after work, cold city lights and office towers, a 29-year-old Korean office worker man in a white dress shirt, navy tie, black slacks and an ID badge standing with slightly slumped shoulders, glancing around wearily, then checking his smartphone, wide shot, 16:9 cinematic composition, key subjects centered within a vertical 9:16 safe area, no text, no logos

======================================================================
16. S02_C01 폰 화면 (초대 카드는 코드로 합성)
저장: S02_C01.png
첨부: 없음

cinematic realistic 3D render, photorealistic film still, shallow depth of field, cool desaturated color grading, extreme close-up of a smartphone screen seen straight on, held in a hand in the dark, the screen glowing with a soft warm golden light, gentle floating light particles, a clean empty area in the center of the screen for a glass invitation card to be added later, no text, no UI, no logos, 16:9 composition, phone centered

======================================================================
17. S02_C02 A 서윤 터치
저장: S02_C02_A.png
첨부: CHAR_01_seoyun_uniform.png

cinematic realistic 3D render, photorealistic film still, shallow depth of field, cool desaturated color grading, close-up of the 18-year-old Korean girl's finger tapping a button on her smartphone at her desk at night, the moment of the tap releasing a soft warm golden glow that spreads from the screen and lights her surprised face, gentle and mysterious, subtle floating light particles, not sci-fi, no neon, 16:9 composition, key subjects centered within a vertical 9:16 safe area, no text on screen, no logos

======================================================================
18. S02_C02 B 준호 터치
저장: S02_C02_B.png
첨부: 02번 결과 (CHAR_02_junho_office_v02.png)

cinematic realistic 3D render, photorealistic film still, shallow depth of field, cool desaturated color grading, close-up of the 29-year-old Korean office worker's finger tapping a button on his smartphone at a night bus stop, a soft warm golden glow spreading from the screen and lighting his surprised face, gentle and mysterious, subtle floating light particles, not sci-fi, no neon, 16:9 composition, key subjects centered within a vertical 9:16 safe area, no text on screen, no logos

======================================================================
19. S03_C01 셔틀 등장
저장: S03_C01.png
첨부: 01_VISUAL/brand/metabus.png, metabus2.png

low angle cinematic wide shot of the front of a rounded futuristic shuttle bus emerging from a wall of soft warm golden light, royal indigo body with periwinkle highlights and glowing yellow accent lines, the silhouette becoming clear as the light fades, a real space beginning to turn magical, volumetric light, 16:9 cinematic composition, bus front centered within a vertical 9:16 safe area, leave the front and side panels clean with no text or logo

======================================================================
20. S03_C02 마스코트 환영
저장: S03_C02.png
첨부: MASCOT_01.png, metabus.png, CHAR_01_seoyun_uniform.png, 02번 결과 (CHAR_02_junho_office_v02.png)

cinematic medium wide shot of the front and open door of a rounded futuristic royal indigo shuttle bus with yellow accent lines, a cute cream-colored cat-like mascot with brown patches around big brown eyes, whiskers, long striped tail, purple conductor cap with yellow M emblem, purple double-breasted uniform and yellow scarf standing at the door giving a cheerful salute, a teenage girl and a young office worker seen from behind in the foreground, strong yet soft warm light pouring out of the open door, realistic humans with a stylized 3D mascot, 16:9 cinematic composition, key subjects centered within a vertical 9:16 safe area, no text, keep the mascot design exactly as the reference

======================================================================
21. S04_C01 준호의 산사 (빛이 걷히며 바로 각자의 세계로 · 11-20 변경)
저장: S04_C01.png
첨부: CHAR_02_junho_monk.png, S04_C01_A_bg_temple.png
※ 서윤은 이 컷에 나오지 않음 (S04_C02 틸트 끝에서 첫 공개)
※ 법당 문 앞 자리가 03번 틸트업의 처마로 이어지므로 같은 산사 배경을 첨부

high-quality stylized 3D animation film still, Pixar-like character design, warm golden natural light, soft volumetric light, a bright wall of light slowly clearing to reveal the quiet courtyard of a Korean mountain temple at dawn with mist over the mountains, a young Korean monk in charcoal and light gray robes holding wooden prayer beads standing calmly in front of the open temple hall doorway, cinematic wide shot, 16:9 cinematic composition, key subject centered within a vertical 9:16 safe area, no text, no logos

======================================================================
[이미 있어서 제외]
- 준호 기존 회사원 시트(네이비 정장, V02 의상 확정으로 기준 제외)
- 스키 활강 S05_C01_ski_run.png / 레이싱 질주 S05_C02_racing.png
- 배경 5장(공부방, 정류장, 산사 외부 · 법당, 스키장) → 위 컷의 첨부용
- S06 엔딩 3컷은 코드(HTML) 제작이라 GPT 이미지 불필요

######################################################################
[수정본 · 2026-11-20 검수 결과 다시 뽑을 3장]
같은 파일명으로 덮어쓰기
######################################################################

R1. S05_C05 돔 야구장 응원 (13번 수정)
저장: S05_C05_stadium.png (덮어쓰기)
첨부: CHAR_01_02_cheer_fan.png, MASCOT_01.png, CHAR_01_seoyun_uniform.png, CHAR_02_junho_office_v02.png
문제: 전광판 · 배너에 실제 구단 로고(DOOSAN BEARS), 9:16에서 두 사람이 잘림, 유니폼이 응원 레퍼런스(흰 저지 · 네이비)와 다름, 얼굴이 만화풍

high-quality stylized 3D animation film still, Pixar-like character design with the same faces as the reference images, inside a bright domed baseball stadium full of cheering crowds under stadium lights, the teenage Korean girl and the young Korean man wearing white cheering jerseys with navy trim exactly like the reference, the cute cream-colored mascot in a purple conductor cap, purple uniform and yellow scarf standing between them, all three grouped tightly together in the center of the frame waving glowing cheering sticks with big smiles, medium-wide shot, confetti, the scoreboard shows only abstract glowing shapes, no team names, no animal logos, no real team, sponsor or broadcaster logos, no readable text anywhere, 16:9 composition, all three characters fully inside a vertical 9:16 safe area in the center

======================================================================
R2. S05_C01 장갑 · 폴 클로즈업 (06번 수정)
저장: S05_C01_gloves.png (덮어쓰기)
첨부: CHAR_01_seoyun_skier.png
문제: 두 손이 화면 양 끝이라 9:16에서 잘림

high-quality stylized 3D animation film still, Pixar-like style, bright sunlight on snow, first-person close-up of a teenage girl's lavender ski gloves gripping ski poles, both hands close together near the center of the frame, ski tips visible below, snowy slope and mountains beyond, sparkling powder snow, 16:9 composition, both hands fully inside a vertical 9:16 safe area in the center, no text, no logos

======================================================================
R3. S05_C03 달 MOON DRIFT (10번 수정)
저장: S05_C03_moon.png (덮어쓰기)
첨부: CHAR_01_seoyun_space.png
문제: 투명 헬멧 밖으로 머리카락이 나옴

high-quality stylized 3D animation film still, Pixar-like character design, the same teenage Korean girl in a lavender and white space suit with a clear sealed bubble helmet, all of her hair fully inside the helmet, her face clearly visible, floating gently above the gray surface of the moon after a light jump, body slowly turning in zero gravity, the Earth glowing blue in the distance in a vast starry black sky, mysterious and peaceful, medium wide shot, 16:9 composition, key subject centered within a vertical 9:16 safe area, no text, no logos

======================================================================
[확인 필요]
- S03_C01 버스: 해결 (11-22) — 확정 버스 소품 02_CHARACTER/refs/PROP_bus.png(코치형, 로열 인디고 + 흰 띠 + 노란 전면 라이트바)와 같은 디자인이라 통과. 앞으로 버스가 나오는 컷은 PROP_bus.png 첨부
- S04 빛 연결: S04_C01(황금빛 새벽) ↔ S04_C02_tilt_up(한낮 파란 하늘) — 코드 색 보정으로 맞출 예정
```
