# 아기 슬라임 키우기 — As-built 기록

> 이 월드에 실제로 구현된 것의 현재 지도. 마일스톤을 넘어 유지됩니다.
> **AI/인수인계용 참조이지 기획 문서가 아닙니다.** ⚠️confirm = 사용자 확인이 필요한 추정.

## 현재 상태 (시스템별)

| 시스템 | 구현 형태 | 위치 | 메모 / 함정 |
|---|---|---|---|
| 맵 (집) | RectTile(`1`), 타일 레이어는 `visible=false`로 숨김 | `map/slimeroom.map` | 검증된 RectTile 템플릿에서 생성. **시작 맵** — `DefaultUserEnterLeaveLogic.StartPoint = /maps/slimeroom` (Maker가 `Global/defaultuserenterleavelogic.logic`에 저장). 옛 `map01`은 2026-12-02 삭제 |
| 방 배경 그림 | 맵 엔티티 `RoomBackdrop`(SpriteRenderer, 0.78배, (0,0.2), OrderInLayer -100) | `map/slimeroom.map` · `SlimeGameLogic.PaintOneBackground` · `SlimeConfig.RoomBg*` | ⚠️ **`BackgroundComponent.SpriteRUID`/`Type` 은 실행 중 못 씀**("no such field", 함수가 거기서 조용히 멈춤) → 그림 엔티티로 우회. 그라데이션은 뒤에 그대로. 밤 = 색 곱하기. 원본 `Art/Rooms/`. 미니게임 맵은 그라데이션 |
| 맵 (미니게임) | RectTile(`1`), 같은 템플릿 | `map/minigame.map` | 전용 맵. `TeleportToMapPosition`으로 왕복. 배경을 **두 맵 다** 칠해야 함(`PaintOneBackground`) |
| 펫 상태 (서버 권위) | `@Logic` | `MyDesk/Game/SlimeGameLogic.mlua` | 미터 4종·체중·나이·거품·불·방. 전부 `@Sync` |
| 튜닝 값 | `@Logic` | `MyDesk/Game/SlimeConfig.mlua` | **모든 숫자가 여기 한 곳**. `TimeScale = 1`(실시간, 출시값). 테스트할 때만 올리고 **되돌릴 것** — 오프라인 정산에도 곱해져서 100 으로 두고 하룻밤 끄면 100일치가 정산됨 |
| 아이템 데이터 | UserDataSet | `MyDesk/Data/ItemTable.csv` + `.userdataset` | `mode` 열이 `drop`(1회) / `scrub`(초당) 결정. 줄 추가 = 아이템 추가 |
| 펫 외형·반응 | `@Component` (모델에 부착) | `MyDesk/Pet/SlimeView.mlua` | 서버가 Scale·틴트·거품·점프 소유. 크기=**`SlimeGameLogic.SizeScaleOf(GrowthHours)`**(1.5→5.5배 곡선, M4 — "다 자람" 없음) × 체중=가로배율. cm·칭호(`SizeCmOf`·`SizeTitleTable.csv`)도 같은 곳. ⚠️ 크기를 3배 고정으로 가정하지 말 것 — 판정·그림자는 `RefScale` 기준 비례 |
| 펫 모델 | `.model` + 자식 `Foam` · `Deco` | `MyDesk/Models/Pets/BabySlime.model` | `TouchReceiveComponent(AutoFitToSize)` + `script.SlimeView`. 거품·장식 둘 다 자식이라 부모 Scale 추종. ⚠️ 자식을 추가하면 **두 맵 모두 재배치**해야 함 |
| 꾸미기 (장식) | **별도 표 `DecoTable`**(id·name·ruid·price·scale·x·y) + `@Sync WornDeco` | `MyDesk/Data/DecoTable.csv` · `SlimeGameLogic.GetDecoItems` | 슬롯 1개(하나만 착용). **상점 탭 안 작은 탭 [음식][장식][가구]**(가구는 "곧 열려요", 로드맵 M6) / **꾸미기 탭 = 옷장**(가진 것만, 탭=착용/해제). 장식은 한 번만 구매, 사면 바로 착용. 상점·옷장 칸은 `WireIndexSlots` 로 **"몇 번째 칸"에 한 번만** 연결하고 목록만 갈아끼움(다시 연결하면 핸들러 중복 → 입었다 벗었다 동시 발생). 렌더는 `SlimeView.ApplyDeco`. 입으면 `React("wear")` = 반짝 소리 + ×1.18 뽀잉, 벗으면 탭 소리만. ⚠️ 장식은 자식이라 몸 Scale 을 물려받음 → `ApplyScale` 이 체중/잠 비율을 **되돌려** 곱하고, `ApplyDecoTint` 가 밤 감광만 입힘. 몸 모양을 바꾸는 요소를 추가하면 여기도 같이 |
| 타이틀·오프닝 그림 | 사용자 업로드 sprite 5장 | `ui/SlimeHUD.ui` `TitleRoot/Bg`·`TitleRoot/Logo` · `TitleIntro/Scene/{Img,Band,Line}` · RUID는 `SlimeConfig.IntroImage1~3` | 원본 PNG는 **`Art/Title/`** (RootDesk 밖 백업). 기존 글자 제목 `TitleRoot/Title`과 부제 `Sub`는 숨김. ⚠️ **`TitleRoot/Logo` 크기·위치(약 1306×445, y≈212)는 사용자가 Maker에서 직접 맞춘 값** — 빌더로 다시 만들거나 덮어쓰지 말 것. 오프닝은 `TitleIntro`(검은 바탕) 위 `Scene`의 CanvasGroup만 장마다 페이드 |
| 슬라임 이름 | `@Sync SlimeName` + `RequestSetName` (서버가 `CleanName`으로 재정리) | `SlimeGameLogic` · `SlimeTitle`(창 `TitleName`) · `SlimeHUD`(상단 `TitleBox`) · 저장 `name` | 빈 이름 = 기본 이름(`SlimeConfig.DefaultSlimeName`). 오프닝 뒤 / 이름 없는 저장은 시작 버튼 뒤에 창. 최대 `NameMaxChars`=8 (UTF-8 글자 단위). ⚠️ 엔진에 금칙어 필터 없음 — 남에게 보이게 하면 재검토 |
| 배경음악 | 클라 `SlimeHUD.TickBgm` → `_SoundService:PlayBGM` | `SlimeConfig.Bgm*` | 우선순위: 타이틀 > 미니게임 맵 > 불 끔 > 방. **곡이 바뀔 때만** 호출(매 프레임 부르면 처음부터 재시작). `BgmVolume=0` 이면 끔 |
| HUD 게이지 | `@Component` | `MyDesk/UI/SlimeHUD.mlua` + `ui/SlimeHUD.ui` | 읽기 전용. Sliced 채움의 **폭**을 바꿔 표현 |
| 방·트레이·드래그·상점 | `@Component` | `MyDesk/UI/SlimeRoomUI.mlua` | 탭 6개(밥/샤워/잠/꾸미기/게임/상점). 슬롯은 빈 껍데기(트레이 12칸·상점 18칸) — CSV가 채움. **상점은 물건이 칸보다 많으면 첫 칸을 `Clone`해 늘림**(2026-12-03, 전에는 넘친 왕관 2개가 조용히 빠졌음). 밥/샤워 트레이는 아직 12칸 고정. **가로 끌기=스크롤 / 세로 끌기=집기**(문턱 22px), **상점은 탭=구매**. ⚠️ 방을 추가하면 `TrayOf`에도 넣어야 함 — 빠지면 조용히 밥 트레이가 와서 슬롯이 전부 (0,0)에 겹침 |
| 재고·구매 | `@Logic` (SlimeGameLogic 내) | `MyDesk/Game/SlimeGameLogic.mlua` | `@Sync string StockJson`(JSON 한 줄). `SyncTable`이 없어서 이렇게. 소모품/도구는 CSV `mode`에서 파생 |
| 저장·오프라인 정산 | `@Logic` | `MyDesk/Game/SlimeSave.mlua` | `_DataStorageService`. 입장 시 로드 / 2분 자동저장 / 퇴장 시 블로킹. **첫 방문은 errorCode 0 + 값 nil 로도 옴** — 둘 다 막아야 저장이 영구히 꺼지지 않음 |
| 랭킹 | `@Logic` (서버) + `@Component` (UI) | `MyDesk/Ranking/SlimeRanking.mlua` · `MyDesk/UI/SlimeRankUI.mlua` | `SortableDataStorage` 직접 (`rank_size` cm · `rank_mini` 점수). 키 = 프로필 코드, **태그 = 표시 이름**(조회 결과에 돌아옴 — 이름 따로 저장 안 함). 등록은 `SlimeSave` 로드 직후·Flush·미니게임 끝에서 **오를 때만**, 조회는 화면을 볼 때 + 60초 캐시 → `@Sync` JSON. 화면은 `SlimeHUD.ui` 의 `RankRoot`(오른쪽) — 게임 탭 = 미니게임 판, 다른 탭 = 크기 판 (둘 다 항상 보임) |
| 버튼 그림 (M4) | 사용자 업로드 sprite 12장 | `ui/SlimeHUD.ui` `RoomTabs/Tab*` · `ShopCats/Btn*` · `SleepPanel/BtnLight` · `GamePanel/BtnStart` | 원본 `Art/BabySlime_UI_12/Art/UI/`, 자르고 줄인 업로드본 `Art/BabySlime_UI_12/game/`. 9-slice 없이 **Simple + 그림 비율 크기**(탭 200×88, 분류 240×66, 불 386×120, 시작 400×120), 색 흰색, 글자는 `Padding.left` 로 아이콘 오른쪽. 불 버튼 그림은 `SlimeConfig.LightOn/OffButtonRuid` 로 `SlimeRoomUI` 가 상태 바뀔 때만 교체. 안 고른 상점 분류는 `ShopCatOffTint` |
| 패널 그림 (M4) | 사용자 업로드 sprite 7장 (9-slice 경계는 asset 속성 border_*) | `TitleBox` · `Meters` · `Meters/Row*/Bar` · `CoinBar` · `Meters/GrowthBar` · `RankRoot` · `RankRoot/Title` | 원본 `Art/BabySlime_UI_Panels_7/Art/UI/`, 업로드본 `…/game/`(표시 높이에 맞춰 줄여 테두리 1:1). Type 1(Sliced), 색 흰색. 게이지 채움은 트랙 안쪽 6px·높이 24 → `SlimeHUD.barFullWidth/barHeight` = 318/24. 스크립트 글자색은 `SlimeConfig.HudTextColor/AccentColor/WarnColor/GoodColor` |
| 미니게임 | `@Component` (UI) | `MyDesk/UI/SlimeMiniGame.mlua` | 목숨 3개·시간 무제한·코인. 낙하물은 UI 스프라이트 풀 10개, **끄지 않고 투명도로** 숨김. **점수·버틴 시간은 서버가 셈**(M4) — 클라가 보내는 값은 대조 로그용, 판 밖 끝내기·받기 연타는 무시 |
| 플레이어 | `Global/DefaultPlayer.model` 값 override | — | 아바타·조작 비활성, 카메라 정중앙(`cameraScreen 0.5,0.5`) |

## 상시 이슈 & 인수인계 규칙 *(제자리 갱신 — 새로 덧붙이지 말 것)*

| 이슈 / 규칙 | 대응 | 횟수 | 처음 → 마지막 |
|---|---|:-:|---|
| 모델에 컴포넌트·자식을 추가해도 **맵 인스턴스는 옛 목록을 미러링** | `MapBuilder.placeModel`로 재배치. 부분 미러링은 런타임에 **조용히 누락**(에러 없음) | 2 | 12-01 → 12-01 |
| Maker 스크립트 에디터 편집이 **디스크에 반영 안 됨** (AI가 같은 파일을 쓰거나 Refresh가 끼면) | `SlimeConfig`의 `OnBeginPlay` 로그로 실제 값 확인. 안 맞으면 파일에 직접 기록 | 1 | 12-01 |
| `maker_mouse_input`은 `ButtonComponent` 클릭·`UITouchReceive` 드래그 **둘 다 전달됨** | UI 입력은 AI가 직접 검증 가능 (도구 설명의 제한 문구보다 실제가 넓음) | 1 | 12-01 |
| 시뮬레이터는 **OS 커서를 못 움직임** | `_InputService:GetCursorPosition()` 경로는 AI가 검증 불가. 검사할 땐 모바일 경로(`isMobile=true`)로 바꿔 터치 이벤트로 측정 | 2 | 12-01 → 12-01 |
| `maker_mouse_input` 이 **세션 도중 입력을 아예 안 보내게 될 수 있음** | 새 UI 가 안 눌린다고 단정하기 전에, **이미 되던 버튼**을 같은 방식으로 눌러보고 그것도 안 되면 도구 문제. `stop`→`play` 로도 안 돌아오면 그 세션에서는 클릭 검증 포기 | 1 | 12-01 |
| UI 그룹을 **새로 만들면 입력이 안 잡힐 수 있음** | 원인 미해명. 새 전체화면 UI 는 **입력이 확인된 기존 `.ui` 그룹 안에** 만드는 쪽이 안전 (타이틀을 `SlimeTitle.ui` → `SlimeHUD.ui` 로 옮김) | 1 | 12-01 |
| **플레이는 Maker에 "열려 있는 맵"에서 시작** — `map01`이 열려 있으면 슬라임 없는 빈 맵에서 시작해 "슬라임이 안 보임" | 작업 시작 시 `maker_get_current_map` 확인 → `slimeroom`이 아니면 `set_map slimeroom` (`stop` 완료 후 edit 모드에서만 됨). ⚠️ 같은 원인으로 **실제 월드 시작 맵도 기본값 `/maps/map01`** 이었음 → `StartPoint`를 `slimeroom`으로 바꾸고(사용자 Maker 작업) `map01` 삭제. 맵을 새로 만들거나 이름을 바꾸면 `StartPoint`도 같이 확인 | 1 | 12-02 |
| **월드 터치(`TouchEvent`)는 위에 덮인 UI를 무시하고 들어옴** — 타이틀/오프닝 중 화면 가운데를 누르면 뒤의 슬라임이 찔림 | `SlimeView.IsTitleOpen()`(`SlimeConfig.TitleRootPath`가 켜져 있으면 무시). 새 전체화면 UI를 만들면 같은 문제가 생기므로 여기에 조건을 추가할 것 | 1 | 12-03 |
| **첫 Refresh 에 타입 에러가 한 번 뜨면 Maker 가 메모리의 `.ui` 에서 스크립트 컴포넌트를 떨어뜨림** — 빌드·런타임 에러 0인데 해당 UI 스크립트가 아예 안 돎 (12-03: `SlimeRoomUI`·`SlimeMiniGame`) | 플레이 전 `list_components -path World/ui/SlimeHUD -name Slime` 로 4개(SlimeHUD·SlimeRoomUI·SlimeMiniGame·SlimeTitle) 확인. 빠졌으면 UIBuilder 로 `.ui` 를 그대로 다시 써서 Refresh. ⚠️ 그 상태로 Maker 저장 금지(디스크에서도 지워짐). 상세 EngineeringNotes §2.19 | 1 | 12-03 |
| **껐다 켜는 UI는 켜지는 프레임에 이전 그림을 한 번 내보냄** (좌표 값은 정상) | 풀링되는 UI는 `Enable` 토글 금지 — 투명도로 숨기고 `RaycastTarget=false`. 상세 `Docs/BabySlime-EngineeringNotes.md` §2.8 | 1 | 12-01 |

## 로그

### 2026-12-07 M4 Phase 3 — 2차 그림 적용 (⏳ 보기 사용자 확인 대기)
- 사용자 그림 `Art/BabySlime_UI_2nd_7/` → 잘라서 `game/` 에 9장 업로드(계정 저장소). RUID는 `SlimeConfig`(RoomBgMiniGame · RankRow*/RankMedal* · CursorRuid/Offset), 게시판·리본 RUID만 SlimeHUD UI 파일에 박힘.
- 미니게임 맵: `map/minigame.map` 에 `RoomBackdrop`(slimeroom 과 같은 값) 추가 → `PaintOneBackground` 의 "minigame" 키가 이제 그림을 씀.
- 랭킹: `RankRoot` 460×560 게시판, 줄 `Row0~9` 에 띠 SpriteGUIRenderer + `Medal` 자식. `SlimeRankUI` 가 1~3위 메달/숫자 전환, `item.me` 면 연두 띠.
- 결과 창: 상태창 크림 패널 + 시작 버튼 그림.
- 커서: `SlimeHUD.OnBeginPlay`(PC만) `_InputService:SetCursor`.
- 참고: 새 RUID UI 그림은 처음 뜰 때 1초쯤 늦게 보임(로딩). 실패 아님.

### 2026-12-03 M4 Phase 3 — 버튼 그림 12장 적용 (⏳ 보기 사용자 확인 대기)

- 원본은 가로 1800~2200px + 바깥에 아주 옅은 픽셀 → alpha>16 기준으로 자르고 높이 180/140/240px 로 줄여 업로드(장당 60~180KB).
- 업로드는 presigned URL 로 PUT 후, 완료 호출에는 **쿼리 없는 URL** 만 넘겨도 됨(긴 토큰을 다시 보낼 필요 없음).
- 버튼이 그림 비율과 거의 같아 9-slice 대신 Simple + 비율 맞춘 크기. 글자는 같은 엔티티의 `TextGUIRendererComponent.Padding.left` 로 아이콘 오른쪽 영역에 둠(자식 엔티티 추가 없이, 기존 UUID 바인딩 유지).
- 상점 분류의 "고른 칸 노랑 칠"은 그림 위에서 탁해져 → 고른 칸 = 흰색(그림 그대로), 나머지 = `ShopCatOffTint`.

### 2026-12-03 M4 Phase 2 — 랭킹 (⏳ 화면 사용자 확인 대기)

- 저장 수단은 **직접**: 공식 패키지는 `PlayerDBManager` 로 저장을 따로 해서 `SlimeSave` 와 두 갈래가 됨.
- 저장소 `GetAndWait` 는 판에 내 줄이 없을 때 **errorCode 0 + 값 nil** 로 옴(사용자 저장과 같은 함정) → 첫 시도에서 `math.max(nil)` 로 터지며 **펫 저장 불러오기까지 멈춤**(저장은 안 됐음). 고침: nil = 0, 그리고 랭킹 읽기를 **펫 불러오기가 끝난 뒤**로 옮김.
- 태그는 `GetAndWait` 로는 못 읽어서, 접속마다 판 2개에 이름을 한 번씩 다시 씀(Set 2회/접속, 허용).
- **남은 것(사용자)**: 랭킹 패널 글자 크기(모바일), 최대 크기 슬라임과 패널이 살짝 겹치는 것.

### 2026-12-03 M3 → ⏳ 사용자 테스트 대기 / M4(밸런스·랭킹·출시) 시작

- M3 Phase 2 마무리: 착용음 "통통", 장식별 크기·위치(`DecoTable`), **안경 삭제**(비스듬한 아이콘이라 어색) → 장식 6종. 표에서 빠진 장식을 입은 저장은 `SlimeSave.LoadFor` 가 벗김. 밥·샤워 트레이에 빠져 있던 반투명 배경 추가.
- **M3에 남은 것(사용자 확인)**: 통통 소리 / 방 배경 6장 가독성 / 배경음악 4곡 / 구매→착용→재접속. M4 Phase 3 "출시 전 사용자 테스트 일괄"에서 함께 받음.
- **M4 착수 전 대조에서 찾은 것** (M4 Phase 1·3에 반영): ① 미니게임 점수·버틴 시간을 **클라가 보내고 서버가 그대로 믿음** — 코인도 이 값으로 지급 ② 게임 상태가 `@Logic` 하나라 **한 방에 2명이면 슬라임이 섞임** → 출시 시 최대 인원 1명. `WorldConfig.PlayerEntityAuthorityCheck` 는 이미 `true`(랭킹 패키지 조건 충족).
- 테스트 중 저장이 "되돌린 상태"가 아니었던 일: 원인은 **사용자가 그 사이 직접 플레이**(안경 구매 포함). 시험 상태를 되돌릴 땐 사용자 플레이와 겹칠 수 있음을 염두에.

### 2026-12-03 M3 Phase 2 — 상점 칸 · 착용 반응 · 장식 크기 (⏳ 사용자 테스트 대기)

- **상점에 왕관 2개가 안 나오던 버그**: 칸 18 < 물건 20. 매 실행 경고가 떴는데 Phase 1 검증에서 놓쳤음 → 칸이 모자라면 `Clone`으로 늘림.
- **입을 때 전용 반응**: 전에는 찌르기와 똑같은 소리·점프였음 → 반짝 효과음 + ×1.18 뽀잉. 벗기는 탭 소리만. 소리는 서버가 결과를 보고 냄(클라 중복 제거).
- **장식이 몸을 따라 찌그러지던 것**: 자식이라 체중(가로 ×1.35)·잠(눌림)을 그대로 받음 → 그 비율만 되돌려 곱함. 스크린샷 4조합으로 확인.
- **밤에 장식만 밝던 것**: 밤 감광을 장식에도. 더러움·배고픔 색은 장식엔 안 줌.
- 시험은 매번 원래 값을 저장해 두고 되돌린 뒤 `stop`(끌 때 저장되므로 순서가 중요).
- 세션 중 사용자가 "처음부터 다시"로 새로 시작함(나이 0.1시간, 이름 **푸딩이**).

### 2026-12-02 M3 Phase 2 — 이름 짓기 (🟡 사용자 입력 테스트 대기)

- 오프닝 3장 → **이름 짓기 창** → 게임. 이미 오프닝을 본 저장은 이름이 없으면 시작 버튼 뒤에 한 번 묻습니다.
- 이름은 서버 소유. 클라도 같은 `CleanName`으로 "비었나"만 미리 보고, 최종 정리는 서버가 다시 합니다(클라를 우회한 입력도 막힘).
- `<>` 제거: `TextGUIRenderer`가 리치텍스트라 `<color>` 같은 태그가 이름표에서 해석됩니다.
- `string.gsub`는 값을 2개 돌려줍니다. `(gsub(...))`로 감싸도 Maker 빌드 경고(LWA-1111)는 남고, `local s, n = ...`으로 받아야 사라집니다.
- `TextInputSubmitEvent`의 필드는 `Text`(대문자)입니다. 문서 예시의 `event.text`와 다르므로, 이벤트 대신 입력칸의 `.Text`를 직접 읽습니다.
- 금칙어 필터 API는 엔진에 없습니다. 지금은 본인에게만 보이니 괜찮고, 랭킹/광장에서는 다시 봐야 합니다(로드맵에 메모).
- **폰트**: `SlimeHUD.ui`의 글자 149개를 전부 `Bazzi`(배찌체)로 바꿨습니다. 새 글자를 추가할 때도 `Font: "Bazzi"`로 맞추세요(빌더 기본값은 `Default`). 엔진 내장 폰트는 `Default`/`Maple`/`Bazzi`/`Football` 4종입니다.

### 2026-12-01 M1 Phase 5 — 핸드오프 정리 (M1 ⏳ 사용자 테스트 대기)

- **맵 전수 검사**: `map01` · `slimeroom` · `minigame` 세 개 전부 열거·검사 → **템플릿 샘플 엔티티 0건**. 이 워크스페이스의 RectTile 템플릿은 샘플 몬스터를 애초에 안 들고 옴. `map01`(MapleTile, 미사용)은 **삭제 여부 사용자 확인 대기** — 현재 유지.
- **사운드**: 탭 전환 / 먹기 / 미니게임 받기·목숨 / 구매 성공·실패. 전부 `SlimeConfig` RUID. `UiVolume = 0` 이면 UI 소리만 꺼짐. ⚠️ 효과음 4종은 **귀로 확인 안 한 리소스** — 어색하면 RUID만 교체.
- **밸런스**: 미터 주기는 유지(12/16/18/24시간). **기초대사 1.2 → 0.5** — 1.2면 하루 안 보는 것만으로 체중이 29 빠져 구간이 매일 리셋되고, 이 게임의 핵심("돌본 흔적이 몸에 남는다")이 통째로 지워짐.
- **`TimeScale` 100 → 1**. 실측: 2초에 포만감 −0.0046(= 8.33/시간). 이게 출시값이고, 테스트로 올렸으면 **반드시 되돌려야** 함.
- M1 의 남은 항목은 **전부 사람이 판단할 것들**입니다 — 생김새 취향 / 모바일 가독성·터치감 / PC 배치 / `map01` 삭제 / 전체 루프 체감.

### 2026-12-01 M2 Phase 1 — 상점·재고 (경제 루프를 닫음)

- 공짜·무제한 → **코인으로 사서 쓰는** 구조. 미니게임이 주던 코인에 드디어 쓸 곳이 생김.
- 재고는 `아이템 id → 개수`. **소모품/도구 구분은 CSV `mode` 열에서 파생** — 열을 새로 만들면 `mode`와 어긋날 수 있고 어긋나면 어느 쪽이 맞는지 알 수 없음. 도구(비누·물·빗)는 1회 구매 영구.
- **MSW에 `SyncTable`이 없다.** `table`은 동기화 불가 → 서버가 JSON 문자열 한 줄(`StockJson`)로 내려보내고 클라는 표시만. 쓸 때는 id만 올려보냄(M1 규약 유지).
- 상점은 트레이와 **같은 슬롯·같은 좌우 스크롤**을 재사용. 다만 **상점은 탭=구매, 트레이는 끌기=사용** — 손가락 동작이 안 겹치게 갈라둠.
- 공식 패키지 안 씀: `shop-package`는 실제로 WorldShop(상품ID·기간·패스)이고 `PlayerDBManager`를 요구해 **저장 시스템이 둘이 됨**. `inventory-package`는 직업·장비까지 딸려옴.
- 막힘 방지: 시작 지급(도구 3종 + 사과 3 + 코인 60) + 미니게임은 언제나 공짜.
- ⚠️ **M1 Phase 5가 열린 채로 M2를 시작**했습니다(사용자 선택). `TimeScale`이 아직 **100**이라 상점 밸런스를 볼 때는 1로 내려야 감이 맞습니다.

### 2026-12-01 M2 Phase 2 — 손맛·밸런스 (⏳ 사용자 테스트 대기)

- 코인을 **좌상단에 상시 표시**. 상점에서만 보이면 "벌고 있다"는 감각이 안 생깁니다.
- 구매 피드백: 성공=반응+소리 / 실패=소리+**코인 숫자 0.7초 빨강**. 서버가 `BuyTick`(단조 증가)으로 알리고 클라가 한 번 반응 — `ReactionTick`과 같은 방식.
- **밸런스 구멍을 하나 메움**: 빗질이 초당 기분 +14 였는데 도구는 안 닳으므로 **기분이 사실상 공짜로 가득 참** → 기분용 음식(쿠키·사탕)을 살 이유가 사라지고, 사용자의 필수 요청(기분 미터 관리)이 무력화. 빗질 14→6 / 물 6→3 / 비누 3→2 로 낮춰 "시간"이라는 대가를 붙임.
- 수입/지출 계산을 `SlimeConfig` 주석에 명문화 (1판 ≈ 40코인, 하루 약 3~5판).
- ⏳ **남은 1건은 사용자 테스트**: 기계적 동작은 전부 확인했으나 **"벌이 대비 가격이 답답한가"** 는 사람이 판단해야 합니다. 볼 때는 `TimeScale`을 1로 내리고 보세요.

### 2026-12-01 Phase 2 완료 — 몸 변화 + 반응

- 나이 → 전체 Scale(72h에 3.0→4.8), 체중 → 가로 Scale 4구간(0.85~1.35). 둘을 곱해 적용 — 같은 나이라도 통통/홀쭉이 달라 보이는 게 이 게임의 핵심 훅.
- 슬라임 터치 반응: 월드 엔티티라 `TouchReceiveComponent`+`TouchEvent`. 찌르면 점프+소리+기분(1.5초 쿨다운).
- 상태 틴트(더러움/배고픔), 불 끄면 펫도 어두워짐.
- Kinematicbody 그림자는 Scale을 안 따라가 `SlimeView`가 비례 보정.
- 잠방 불 끄기 = 수면. `LightsOff`는 **전역 상태**라 다른 방에 가도 유지 → Phase 3 오프라인 정산이 그대로 읽을 수 있음.
- 턴 중 사용자 요청으로 두 번 구조 변경: ① 데이터/튜닝을 CSV + `SlimeConfig`로 분리(상시 규약, GDD §7) ② 욕실을 1회 드롭 → **문지르기(scrub)** 로 교체.
- ⚠️ **Phase 1은 아직 `⏳ 사용자 테스트 대기`**: 모바일 실기기 가독성·터치감 1건이 `🟡`. Phase 3 이후 몰아서 확인하기로 사용자와 합의됨.
