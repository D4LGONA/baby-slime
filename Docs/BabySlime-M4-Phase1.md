# 아기 슬라임 키우기 — M4 Phase 1 상세 계획

> 🔖 **AI 참고 — 이어서 작업하나요?** 새 세션에서 계속하려면 **먼저 `msw-planning` 스킬을 로드**하고 resume 흐름으로 들어오세요(`Archive/As-built.md` + GDD 읽기 → 상태 복원). 이 문서만 보고 바로 편집하지 마세요. **작업을 구현하거나 `⬜/🟡/✅` 상태를 바꾸기 전에 스킬의 `references/build-management.md`를 전문(IN FULL) 읽으세요.**
> 상위 문서: `BabySlime-M4-GDD.md` · 이 Phase의 목표: **작게 태어나 끝없이 크는 슬라임 + 믿을 수 있는 미니게임 점수** (Phase 2 랭킹의 두 점수를 준비)
> **참고할 스킬 (이 Phase)**: `msw-scripting`(+ `references/verify-checklist.md`) · `msw-general`(`references/dataset.md` — 새 CSV) · `msw-ui-system`(HUD 글자만, `.ui` 구조 변경 없음 예정)

## 상태 체크리스트

> 상태: ⬜ 미착수 · 🟡 구현됨(미검증) · ✅ 검증 완료. 사람이 봐야 하는 항목은 🟡 + "needs user test" 로 남깁니다.

- ✅ 1. 끝없는 성장 곡선 (화면 크기 + cm) — 실측 0/24/72/168/336/720시간 → 1.5 / 2.22 / 3.29 / 4.5 / 5.25 / 5.49배, cm 10/34/82/178/346/730
- 🟡 2. 크기에 딸린 것들 보정 (그림자 · 터치 위치 · 끌어다 주기 · 미니게임 판정) 그림자 보정(12-04): 몸 크기에 그대로 비례 → `(크기/3)^0.6` 로 덜 커지게 + 옅게(진하기 0.8 → 0.45), Config `ShadowGrowthPower`·`ShadowColor`. 실측 최대 크기 그림자 0.94×0.43칸(배율 1.83 → 1.44) ⚠️ needs user test: 큰 슬라임 그림자가 이제 괜찮은지 / 작은 슬라임에 먹이 놓기·받기 손맛
- 🟡 3. 성장 단계별 모습 점검 (처음 / 1 · 3 · 7 · 14 · 30일) — 처음·30일(최대 체중) 스크린샷 완료: 둘 다 이름표·버튼과 안 겹침, 처음 크기에도 리본 보임 곡선 값은 2026-12-04 사용자 확정(1.5/5.5/121 · 10cm + 잘 돌본 1시간당 1cm) ⚠️ needs user test: 처음 크기에서 모바일로 찌르기·장식이 괜찮은지
- 🟡 4. 크기 칭호 표 + HUD "칭호 · cm" + 칭호가 바뀔 때 축하 반응 — 경계 넘을 때 서버 1회·HUD 반짝 1회, 불러오기는 조용히, 되돌리면 축하 없음 확인 칭호 이름·구간은 2026-12-04 초안대로 확정(0/30/100/300/1000cm) 축하 소리를 레벨업 효과음으로 교체(12-04, `51c0090f…`, 약 3.4초) ⚠️ needs user test: 축하 소리가 어울리는지 귀로 확인
- 🟡 5. 미니게임 점수·시간·코인을 서버가 계산 — 조작 3종 막힘 확인(안 도는데 끝내기→무시 / 받기 100연타→3만 인정 / 99999점 전송→서버 값 4점·3.1초) ⚠️ needs user test: 실제로 몇 개 받는 한 판에서 서버·클라 점수가 같은지 (AI는 슬라임을 조종 못 해 0점 판만 확인)

## 작업 상세

### 1. 끝없는 성장 곡선
- **목표**: "다 자람"이 없어지고, 화면 크기는 처음에 빠르게, 갈수록 느리게 커짐. 크기 숫자(cm)는 상한 없이 오름.
- **바꿀 곳**
  - `Game/SlimeConfig.mlua`: `BaseScale`·`GrowthFactor`·`FullGrownHours` → **`ScaleMin = 1.5` · `ScaleMax = 5.5` · `ScaleTauHours = 121` · `StartSizeCm = 10` · `CmPerCareHour = 1`** (주석에 곡선 표 1·3·7·14일 적기). 시작 로그 `[VRF] SlimeConfig loaded` 에도 새 값.
  - `Game/SlimeGameLogic.mlua`: 계산을 **한 곳**에 둠 — `method number SizeScaleOf(number growthHours)` · `method number SizeCmOf(number growthHours)` (서버·클라 둘 다 부를 수 있게 ExecSpace 미지정). 클라 표시와 서버 크기가 같은 식을 쓰도록.
  - `Pet/SlimeView.mlua` `ApplyScale`: `age` 계산을 `SizeScaleOf` 로 교체. 0.01 단위 반올림·체중·잠·뽀잉·장식 보정은 그대로.
- **데이터**: 저장 키 `growth`(=`GrowthHours`) 그대로. 저장 형식 변경 없음.
- **완료 기준 (AI 확인)**: `GrowthHours` 를 0 / 24 / 72 / 168 / 336 으로 바꿔 넣으면 Scale 이 1.5 / 2.2 / 3.3 / 4.5 / 5.2 근처(체중 보정 전), 로그 `[VRF] growth scale=… cm=…`.
- **선행**: 없음.

### 2. 크기에 딸린 것들 보정
지금 코드는 슬라임 크기를 **`BaseScale`(3) 고정값으로 가정**하는 곳이 있어, 크기가 1.5~5.5 로 넓어지면 어긋납니다.
- `SlimeView.ApplyScale` 그림자: `k = sizeScale / BaseScale` → 기준 크기 3 을 `ShadowRefScale` 로 Config 에 두고 사용.
- `UI/SlimeRoomUI.mlua:1041`(끌어다 줄 때 슬라임 몸통 중심) · `UI/SlimeMiniGame.mlua:259`(미니게임 슬라임 높이): `0.26 * BaseScale` → **실제 현재 Scale.y** 를 읽어서 계산.
- 미니게임 받기 판정 폭 `MiniGameCatchHalfWidth`(150px) · 높이(110): 미니게임 맵의 슬라임도 같은 크기를 따름 → 작은 슬라임은 판정이 그림보다 넓고, 큰 슬라임은 좁아짐. **판정을 크기에 비례**하게(기준 크기 3 에서 150/110).
- **완료 기준 (AI 확인)**: 크기 1.5 와 5.5 에서 ① 아이템을 슬라임 몸통에 놓으면 먹음 ② 미니게임에서 슬라임 그림 가장자리에 닿은 낙하물만 받힘 — 스크린샷 + 로그.
- **선행**: 1.

### 3. 성장 단계별 모습 점검
- **방법**: `GrowthHours` 를 직접 넣어 처음 / 1 · 3 · 7 · 14 · 30일 모습을 **밥방·잠방(불 끔)·꾸미기(왕관 착용)** 에서 스크린샷. 체중 최대(가로 ×1.35)도 1장. 스크린샷은 한 박자 늦으므로 **두 번씩**.
- **볼 것**: ① 처음(1.5배)에 장식이 알아보이는지 ② 최대 × 통통이 상단 이름표·하단 아이템 목록과 안 겹치는지 ③ 하루 차이가 눈에 띄는지. 안 맞으면 `ScaleMin`·`ScaleMax`·`ScaleTauHours` 만 조정.
- **끝나면**: 시험 전 값으로 되돌리고 `stop`(끌 때 저장되므로 순서 중요). `TimeScale = 1` 확인.
- **완료 기준**: 스크린샷 세트를 사용자에게 보여주고 값 확정 → GDD §8 "성장 계수" 를 **결정**으로. 모바일 터치 크기는 **needs user test**.
- **선행**: 1, 2.

### 4. 크기 칭호 + HUD
- **데이터**: 새 UserDataSet `Data/SizeTitleTable.csv` (+ `.userdataset`, `dataset.md` 절차) — 열 `id,minCm,title,#memo`. 초안(곡선 기준, 잘 돌봤을 때):

  | minCm | 칭호 | 도달 시점 |
  |---|---|---|
  | 0 | 아기 슬라임 | 처음 |
  | 30 | 꼬마 슬라임 | 약 1일 |
  | 100 | 어른 슬라임 | 약 4일 |
  | 300 | 거대 슬라임 | 약 12일 |
  | 1000 | 전설의 슬라임 | 약 41일 |

  표 이름은 Config `SizeTitleTableName`. 구간·이름은 3번 점검 후 사용자와 확정.
- **HUD** (`UI/SlimeHUD.mlua` `TickGrowth`): "다 자랐어요" / "(13% 자람)" 제거 → **"꼬마 슬라임 · 42cm"**. 성장이 멈췄거나 느릴 때는 지금처럼 색과 문구로 알림(예: "성장 멈춤 - 돌봐주세요 · 42cm"). cm 은 정수로.
- **축하 반응**: 서버가 칭호 구간이 올라간 순간을 감지(`TitleTick` 단조 증가, `ReactionTick` 과 같은 방식) → 클라가 HUD 문구 반짝 + 효과음 + 슬라임 뽀잉. 오프라인 정산으로 여러 단계를 넘었으면 한 번만.
- **완료 기준 (AI 확인)**: `GrowthHours` 를 구간 경계 바로 앞 → 뒤로 넘기면 문구가 바뀌고 `[VRF] title up …` 로그 1회. 저장·재접속 뒤에 축하가 다시 안 나옴.
- **선행**: 1.

### 5. 미니게임 점수를 서버가 계산
- **지금**: 클라가 `RequestMiniGameEnd(score, survivedSeconds)` 로 보낸 값을 서버가 그대로 믿고 코인·최고 점수에 씀 → 랭킹(Phase 2)·코인 조작 가능.
- **바꿀 곳** (`Game/SlimeGameLogic.mlua`)
  - `RequestMiniGameStart`: 서버 시각 기록(`miniStartTime`), 서버 카운터 `miniCatches = 0`.
  - `RequestMiniGameCatch`: 미니게임 중일 때만, **직전 받기와 간격이 `MiniGameSpawnIntervalMin × 0.8` 보다 짧으면 무시**(낙하물이 그보다 빨리 생기지 않음). 인정되면 `miniCatches + 1`.
  - `RequestMiniGameEnd`: 점수 = `miniCatches`, 버틴 시간 = 서버 시각 차이. 클라 값은 `[VRF]` 로그로 **대조만**(차이가 크면 경고 로그). 코인·최고 점수는 서버 값으로.
  - 클라(`UI/SlimeMiniGame.mlua`) 결과 화면은 **자기 값 그대로** 둠 — 정상 플레이에서는 서버 값과 같고, 코인·최고 기록은 서버 값으로만 정해짐. 차이가 나면 서버가 `client/server mismatch` 경고 로그.
- **완료 기준 (AI 확인)**: ① 정상 플레이 1판 — 서버/클라 점수 일치 로그 ② `RequestMiniGameEnd(99999, 9999)` 직접 호출 → 서버 값으로 계산됨 ③ `RequestMiniGameCatch` 연타 100회 → 대부분 무시됨.
- **선행**: 없음 (1~4 와 독립).

## 위험 / 주의

- **`TimeScale` 원복**: 시간 경과 확인은 `TimeScale` 대신 **`GrowthHours` 를 직접 넣는 방식**으로 — `TimeScale` 을 올린 채 끄면 오프라인 정산에 곱해져 저장이 망가짐(As-built).
- **사용자 저장**: 시험 전 `GrowthHours`·체중·장식을 기록하고 되돌린 뒤 `stop`. 사용자가 사이에 직접 플레이할 수 있음(12-03 사례).
- **크기 계산식 중복 금지**: 서버 Scale · HUD cm · 칭호가 각자 계산하면 어긋남 → 1번의 함수 두 개만 사용.
- **장식 위치**: 장식은 자식이라 몸 Scale 을 따라감 → 크기가 바뀌어도 머리 위치 유지(현재 구조). 단, 1.5배처럼 작을 때 장식이 너무 작아 보이면 `DecoTable` 값이 아니라 `ScaleMin` 으로 조정.
- **미니게임 맵 슬라임**도 `SlimeView` 를 쓰므로 같은 크기를 따름 — 맵 두 개 모두 확인.
- **`@Sync` 값 매 프레임 쓰기 금지**: 칭호 틱·cm 은 바뀔 때만 씀.
