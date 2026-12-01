# 아기 슬라임 키우기 — Phase 1 상세 계획

> 🔖 **AI 참고 — 이어서 작업하나요?** 새 세션에서 이 빌드를 계속하려면 **먼저 `msw-planning` 스킬을 로드**하고 그 resume 흐름으로 들어오세요(`Archive/As-built.md` + GDD 읽기 → 상태 복원). 이 문서를 일반 구현 요청처럼 보고 바로 편집하지 마세요. **작업을 구현하거나 `⬜/🟡/✅` 상태를 갱신하기 전에는 반드시 스킬의 `references/build-management.md`를 전문(IN FULL) 읽으세요** (상태 규칙 · 완료 절차 · 계획 변경 흐름).
> 상위 문서: `BabySlime-M1-GDD.md` · **이 Phase의 목표**: 슬라임이 화면에 보이고, 미터가 시간에 따라 떨어지며, 먹이기 버튼을 누르면 게이지가 회복된다 — "플레이되는 최소 빌드".

## 이 Phase에서 참조할 스킬

구현 세션은 아래를 **먼저** 로드/읽으세요. 작업별 세부 지정은 각 작업 항목 아래에 있습니다.

| 스킬 | 읽을 reference | 쓰는 곳 |
|---|---|---|
| `msw-general` (Foundation) | `platform.md`, `workspace.md`, `entity.md`, `authoring.md` | 전 작업 공통 |
| `msw-general` | **`platform-rect.md`** (전문) | RectTile ↔ `KinematicbodyComponent`, `SpeedFactor`, 타일 충돌 |
| `msw-general` | `builder-protocol.md`(core) + **`builder-protocol-map.md`** | T1·T2·T6 (`.map` 읽기/배치/이름 변경) |
| `msw-general` | **`model.md`** + `builder-protocol.md`(core) + **`builder-protocol-model.md`** | T5 (`BabySlime.model` 작성) |
| `msw-ui-system` (Foundation) | SKILL.md + **`component-api.md`** + **`runtime-patterns.md`** + `../msw-general/references/builder-protocol-ui.md` §3 | T8·T9 (HUD, 버튼) |
| `msw-scripting` | SKILL.md + **`references/verify-checklist.md`** | T7·T9·T10 (모든 `.mlua` 작업) |
| `msw-search` | `references/resource/search.md` | T4 (슬라임 스프라이트 RUID) |
| `msw-sprite-ruid` | (reference 없음) | T5 (찾은 RUID를 렌더러에 적용) |
| `msw-painter` | `references/size-guide.md` + `references/style-chunky-pixel.md` | T4 대체 경로 (적합 리소스가 없을 때만) |
| `msw-defaultplayer` | (reference 없음) | T7 (아바타 숨김 · 조작 비활성) |

---

## 상태 체크리스트

> 상태: `⬜ 미착수` · `🟡 구현됨(미검증)` · `✅ 검증 완료`
> 전부 `⬜`에서 시작. 만들면 `🟡`, **검증이 통과한 뒤에만** `✅`.
> AI가 직접 검증할 수 없는 항목은 "needs user test" 메모와 함께 `🟡`로 남기고, 사용자 보고를 받으면 갱신.

- ✅ **T1** 작업 맵의 `TileMapMode` 확인 — `map01` = `0` MapleTile (기획과 불일치 확인)
- ✅ **T2** RectTile 템플릿으로 `map/slimeroom.map` 신규 생성  *(계획 수정 — GDD §9 참조)*
- ✅ **T3** 활성 맵을 `slimeroom`으로 전환
- 🟡 **T4** 슬라임 스프라이트 RUID 확보 — `mob/0210100.img` 팩의 `stand` 애니클립 `50faf654ee5d479cb2958edce9feaef0`  ⚠️ **needs user test**: 생김새가 마음에 드는지 (취향 미수집 — AI가 판단 불가)
- ✅ **T5** `BabySlime.model` 작성 — `model://babyslime`, 3컴포넌트, validate 0건
- ✅ **T6** 슬라임을 맵 중앙에 배치 — `/maps/slimeroom/BabySlime`, Position `(0, -0.8, 0)`, Scale `(3,3,1)`. 플레이 화면에서 실제 렌더 확인
- ✅ **T7** 플레이어 아바타 숨김 + 조작 비활성 — 화면에 아바타 없음, `[LEA-3004]` 0건
- ✅ **T8** `SlimeGameLogic` — 미터 4종이 서로 다른 속도로 하락, 0에서 clamp, 기분 가속 페널티까지 로그로 확인
- 🟡 **T9** HUD `.ui` — 게이지 4종 + 바인딩 전부 해석, lint 클린  ⚠️ **needs user test**: 모바일 실기기 가독성·터치 크기 (AI가 판단 불가)
- ✅ **T10** *(재정의 — 2026-12-01 계획 변경)* **방 전환 시스템** — 밥방 / 샤워방 탭 + 방별 배경(`ChangeBackgroundByGradient`) + 트레이 전환. 탭 클릭·배경 전환 모두 확인
- ✅ **T11** **아이템 7종 + 서버 권위 효과 테이블** — 음식 4종(사과·호빵·케이크·고기) / 세정 3종(비누·물·빗질). `RequestUseItem(itemId)`로 효과 적용, 미지의 id는 거부
- ✅ **T12** **드래그해서 슬라임에게 주기** — 실제 드래그 입력 → 고스트 추적 → 월드↔UI 투영 히트 테스트 → RPC. 명중/빗나감/탭만 3경우 전부 확인

> **이전 T10("먹이기 버튼 1개")은 폐기되었습니다.** 사용자가 "진짜 Pou처럼 드래그"를 요청 → 버튼 방식은 설계에서 제거(`.ui` 엔티티·`OnFeedClick`·`RequestFeed` 삭제). 당시 검증된 RPC 왕복은 `RequestUseItem(itemId)`로 이어집니다. GDD §9 기록.

**의존 순서**: T1 → T2 → T3 → T4 → T5 → T6 → T7 → T8 → T9 → T10
(T4는 T1~T3과 병행 가능. T8은 T5~T7과 병행 가능.)

---

## 선행 결정 — 구현 시작 전에 확정할 것

### D1. 미터 상태의 권위: 서버 vs 클라이언트  → **서버 권위 권장**

- **권장**: 미터 4종을 `@Logic`의 `@Sync` 속성으로 **서버에 두고**, UI 버튼은 클라이언트에서 **서버 함수를 호출**합니다. HUD는 동기화된 값을 읽어 표시합니다.
- **이유**: `_DataStorageService`(Phase 3 저장)는 서버 쪽이고, 미터가 클라이언트에만 있으면 Phase 3에서 전부 옮겨야 합니다. 지금 서버로 잡으면 Phase 3이 거의 공짜가 됩니다.
- **주의**: `.ui` 엔티티는 **클라이언트 전용**입니다 — 서버에서 접근하면 `nil`입니다. `@ExecSpace` 구분은 `msw-scripting` SKILL.md 필독.

### D2. 슬라임에 `KinematicbodyComponent`를 넣을지  → **넣는다**

- Phase 1의 슬라임은 제자리에 있고 스케일만 변하므로 **엄밀히는 Body가 불필요**합니다(`platform.md` §8.5 — 정적 장식은 Body 없어도 됨).
- 그래도 넣는 이유: **Phase 4 미니게임**에서 슬라임을 좌우로 움직일 가능성이 높고, RectTile 맵에서 Body 없는 동적 엔티티는 나중에 `[LEA-3004]`로 물립니다. 지금 넣는 비용은 0입니다.
- 설정: `SpeedFactor`는 기본값 `(1,1)` 유지(**절대 `(0,0)`으로 덮지 말 것**), 나머지 기본값 유지.

---

## 작업 상세

### T1. 작업 맵의 `TileMapMode` 확인  ✅

> **결과 (2026-12-01)**: `map/map01.map`의 `getTileMapMode()` = **`0` (MapleTile)** — 기획이 정한 RectTile(`1`)과 불일치. 사용자 Maker 전환을 요청하는 대신 T2에서 **신규 RectTile 맵 생성**으로 해결했다(파괴적 모드 전환 불필요).

- **목표**: `map/map01.map`의 `MapComponent.TileMapMode`가 **숫자 `1`(RectTile)** 임을 확인한다. 아니면 사용자 전환을 받아낸다.
- **필요 시스템·컴포넌트**: `MapBuilder.read("map/map01.map").getTileMapMode()`
- **데이터 / UI**: 없음
- **완료(검증) 기준**:
  - `getTileMapMode()`가 **`1`을 반환**한다 → 통과 (AI 검증 가능)
  - `0` 또는 `2`면 → **사용자에게 Maker 작업을 안내**: Hierarchy 창 → 맵 엔티티 우클릭 → **Switch RectTileMap** → 저장. 그 뒤 `maker_refresh_workspace` → `getTileMapMode()` 재확인이 `1`일 때 통과. ⚠️ **needs user test**: 모드 전환은 사용자만 가능
  - ⛔ **AI가 `.map` JSON의 `TileMapMode` 값을 직접 쓰는 것은 금지** (타일 컴포넌트 교체·지형 변환이 Maker 내부 처리)
- **의존성**: 없음 (이 Phase의 첫 작업)
- **참조 스킬**: `msw-general` → `builder-protocol.md`(core) + `builder-protocol-map.md`, `platform.md` §4, `platform-rect.md` §1

> ⚠️ **이 작업을 건너뛰고 다음으로 가지 마세요.** 0/1/2는 물리·이동·충돌·지형 스택 전체를 바꿉니다. 값을 모르는 상태에서 모델/배치/스크립트를 만들면 무음 실패로 돌아옵니다.

---

### T2. RectTile 템플릿으로 `map/slimeroom.map` 신규 생성  ✅

> **계획 수정** — 원안은 "`map01` 이름 변경 + 사용자가 Maker에서 RectTile로 전환"이었다. GDD §9에 기록.

- **목표**: `TileMapMode = 1`인 게임용 맵을 확보한다. **사용자 Maker 작업 없이.**
- **필요 시스템·컴포넌트**: `MapBuilder.fromTemplate(MapBuilder.templatePath("rect"), "slimeroom")` → `write("map/slimeroom.map")`
- **결과 (2026-12-01)**:
  - `map/slimeroom.map` 생성 — `getTileMapMode()` = **`1`**, 타일 **112개** 이미 깔림, `SpawnLocation` 포함, **샘플 몬스터 0개**(깨끗한 템플릿)
  - 엔티티 5개: `slimeroom`(루트) / `Background` / `MapleMapLayer` / `RectTileMap` / `SpawnLocation`
  - **섹터 등록 불필요** — 이 워크스페이스에는 `Global/SectorConfig.config`가 **없고**, 맵이 `map/` 폴더에서 자동 인식된다(`maker_refresh_workspace` 후 `set_map slimeroom`이 성공)
  - `map01`은 **손대지 않고 남겨둠** → Phase 5의 "안 쓰는 템플릿 맵 삭제/유지 사용자 확인" 대상
- **완료(검증) 기준** — 전부 통과:
  - `getTileMapMode()` = `1` ✅
  - `maker_refresh_workspace` = `ok` ✅ / `maker_build_logs` = **0건** ✅
  - `maker_get_current_map`의 `id`(`4e0574e7-1658-4b74-af9e-0056c0ec5ad5`)가 파일 루트 엔티티 id와 일치 ✅
- **의존성**: T1
- **참조 스킬**: `msw-general` → `builder-protocol-map.md` §1.3.1(신규 맵), `builder-protocol.md`(core) §0

---

### T3. 활성 맵을 작업 맵으로 전환  ✅

> **결과 (2026-12-01)**: `set_map slimeroom` → `Changed map to 'slimeroom'.` / `maker_get_current_map` = `slimeroom`, 편집 모드.

- **목표**: Maker에서 열려 있는(활성) 맵을 작업 맵으로 옮겨, 이후 엔티티/타일 편집과 스크린샷이 **올바른 맵**에 떨어지게 한다.
- **필요 시스템·컴포넌트**: `maker_run_command` → `set_map slimeroom` (**편집 모드에서만**)
- **완료(검증) 기준**: `maker_get_current_map`이 작업 맵 이름을 반환 (AI 검증 가능)
- **의존성**: T2
- **참조 스킬**: `msw-general` → `workspace.md`
- ⚠️ 이건 금지된 `TileMapMode` 전환이 **아닙니다**. 조용히 건너뛰면 이후 작업이 엉뚱한 맵에 들어갑니다.

---

### T4. 슬라임 스프라이트 RUID 확보

- **목표**: 슬라임의 **실제 보이는 외형**을 확보한다. `SpriteRUID`가 빈 문자열이면 **오류 없이 화면에 안 보입니다**.
- **필요 시스템·컴포넌트**: `msw-search`의 검증된 검색 파이프라인
- **데이터 / UI**: 없음
- **완료(검증) 기준**:
  - 사용할 RUID 문자열이 확보됨 + 어떤 리소스인지(이름·종류: `sprite` / `animationclip`) 기록됨
  - `animationclip`이면 `SpriteRUID`에 직접 넣어 **루프 재생** 가능 (`msw-sprite-ruid`)
  - ⚠️ **needs user test**: "이 생김새가 마음에 드는지"는 취향 문제 — 사용자에게 후보 2~3개를 보여주고 고르게 할 것. 사용자 취향 미수집 상태(GDD §8)
- **의존성**: 없음 (T1~T3과 병행 가능)
- **참조 스킬**: `msw-search` → `references/resource/search.md` (없으면 `references/resource/detail.md` / `browse.md`)
- **대체 경로**: 적합한 리소스가 **하나도** 없을 때만 `msw-painter`로 직접 그림 → `references/size-guide.md` + `references/style-chunky-pixel.md`
- ⛔ `msw-mcp`의 `asset_search_resources`를 직접 호출하지 말 것 — `msw-search` 스킬이 올바른 파이프라인으로 보내줍니다.

---

### T5. `BabySlime.model` 작성

- **목표**: 슬라임의 엔티티 템플릿. 이후 스케일 변화(Phase 2)와 미니게임 이동(Phase 4)이 전부 여기에 붙는다.
- **필요 시스템·컴포넌트**:
  - 저장 위치: **`RootDesk/MyDesk/Models/Pets/BabySlime.model`** (`Models/` 바로 아래 금지 — 타입별 하위 폴더 규칙)
  - `TransformComponent` — `Scale`이 Phase 2의 체중·사이즈 반영 지점
  - `SpriteRendererComponent` — **`SpriteRUID` = T4의 RUID** (빈 문자열 금지), `SortingLayer` / `OrderInLayer` 설정
  - `KinematicbodyComponent` — D2 결정에 따라 포함, `SpeedFactor` 기본값 `(1,1)` 유지
  - `.model`의 `EntryKey` = `model://babyslime` (소문자)
- **데이터 / UI**: 없음
- **완료(검증) 기준**:
  - `maker_refresh_workspace` → `maker_build_logs`에 모델 관련 오류 없음
  - `ModelBuilder`로 다시 읽어 `SpriteRUID`가 비어 있지 않음을 확인
  - `EntryKey` / `Id` / `Name` 3개 식별자가 일관됨 (builder가 처리)
- **의존성**: T4 (RUID 필요)
- **참조 스킬**: `msw-general` → **`model.md`**(전문, 템플릿 카탈로그 + 3-식별자 규칙) + `builder-protocol.md`(core) + `builder-protocol-model.md`; `msw-sprite-ruid`
- ⛔ `.model` **원시 JSON 직접 편집·조회 금지**. `ModelBuilder`만 사용. `model.md`를 읽지 않고 builder를 호출하면 값 메타데이터 누락 등으로 **조용히 깨진 모델**이 나옵니다.

---

### T6. 슬라임을 맵 중앙에 배치

- **목표**: 플레이하면 슬라임이 **화면 중앙에 보인다**.
- **필요 시스템·컴포넌트**: `MapBuilder.read(...)` → `placeModel("babyslime", ...)` → `write(...)` → `maker_refresh_workspace`
- **좌표**: **world unit** (1 unit = 100 px). PC 가시 범위 12.8 × 7.2, 모바일 9.6 × 5.4. 카메라가 `(0,0)`이면 중앙은 `(0, 0, z)` 근처 — **픽셀 값(수백 단위)을 넣으면 100배 어긋납니다**.
- **완료(검증) 기준**:
  - `MapBuilder.snapshot()` / `listEntities()`에 슬라임 엔티티가 보이고 `componentNames`가 모델과 동기
  - `play` → `maker_console_logs`에 `[LEA-3004]` / `[LWA-3019]` 없음
  - 화면에 실제로 보이는지 확인 — 필요 시 `screenshot` (사용자 요청 또는 좌표 식별 목적일 때만)
- **의존성**: T3, T5
- **참조 스킬**: `msw-general` → **`entity.md`**(Entity Work Preflight) + `builder-protocol-map.md`, `platform.md` §5(좌표)·§6(렌더 순서)·§7(RUID)
- ⚠️ **타일맵 엔티티의 `Transform`은 잠겨 있습니다**(`[LWA-3047]`). 슬라임은 타일맵 엔티티의 **자식이 아니라 맵 루트의 형제**로 두세요.

---

### T7. 플레이어 아바타 숨김 + 조작 비활성

- **목표**: 한 화면 UI 구성이므로 아바타가 보이거나 움직이지 않는다.
- **필요 시스템·컴포넌트**:
  - `PlayerControllerComponent.Enable = false` (입력 차단)
  - 아바타 렌더러 비활성 (`AvatarRendererComponent` / 관련 렌더러)
  - ⚠️ `MovementComponent`를 **제거하지 마세요** — 충돌/이벤트가 깨집니다 (`platform.md` §4). `Enable = false`로 끄는 방식만 사용
- **데이터 / UI**: 없음
- **완료(검증) 기준**:
  - `play` → 방향키/터치로 아바타가 **움직이지 않음**
  - 화면에 아바타가 **보이지 않음**
  - `maker_console_logs`에 `[LEA-3004]` 없음 (Body를 잘못 건드리지 않았다는 증거)
  - `[VRF]` 로그로 `Enable` 값이 실제 `false`가 되었음을 남길 것
- **의존성**: T6
- **참조 스킬**: `msw-defaultplayer`; `msw-scripting` SKILL.md + `verify-checklist.md`; `msw-general` → `platform.md` §4(DefaultPlayer가 Body 3종을 모두 포함하는 구조)

---

### T8. `SlimeGameLogic` — 미터 4종 + 시간 경과 하락

- **목표**: 포만감 / 청결 / 기분 / 체력이 **플레이 중 시간에 따라 떨어진다**. (오프라인 정산은 Phase 3)
- **필요 시스템·컴포넌트**:
  - **`@Logic`** `RootDesk/MyDesk/Game/SlimeGameLogic.mlua` — 월드 세션 전체를 살아야 하므로 맵 `@Component`가 아님 (GDD §5)
  - `@Sync` 속성 4개 (`number`): `fullness` / `hygiene` / `mood` / `energy`, 각각 0~100, **초기값 100**
  - `OnUpdate(delta)`에서 초당 하락률 적용, **0에서 clamp** (음수 금지 · 사망 없음)
  - 기분 가속 하락: 다른 미터가 임계치 이하면 `mood` 추가 하락 (GDD §4.1)
  - 서버 권위 (D1) — 하락 계산은 서버, 값은 `@Sync`로 클라이언트에 전달
  - `.mlua` 작성 후 **`maker_refresh_workspace`로 `.codeblock` 생성** (쌍이 없으면 등록 안 됨)
- **데이터 / UI**: 하락률은 **상수 하드코딩** (GDD §7 — M1은 값이 적어 데이터셋 불필요). 구체 수치는 Phase 5 밸런스 패스에서 확정하므로, **한곳에 모아 이름 붙인 상수**로 둘 것
- **완료(검증) 기준**:
  - `maker_build_logs`에 스크립트 오류 없음
  - `play` → `maker_console_logs`에서 `[VRF]` 로그로 **4개 값이 시간에 따라 감소**하는 것 확인 (`OnBeginPlay` 진입 마커 + 주기적 값 로그)
  - 값이 **0 아래로 내려가지 않음**을 로그로 확인
  - 검증은 **턴당 런타임 사이클 1회**로 묶을 것 (작업마다 play 반복 금지)
- **의존성**: 없음 (T5~T7과 병행 가능). 단 검증은 T6 이후가 편함
- **참조 스킬**: `msw-scripting` SKILL.md(전문) + **`references/verify-checklist.md`**(전문); `msw-general` → `platform.md` §3(`.mlua`+`.codeblock` 쌍)
- ⚠️ `@Logic` vs `@Component` 선택 근거: *"다른 맵으로 가도 계속 돌아야 하나?"* → 펫 상태는 **예** → `@Logic`

---

### T9. HUD `.ui` — 미터 4게이지

- **목표**: 상단에 미터 4개가 **게이지로 보이고**, T8의 값과 연동되어 줄어든다.
- **필요 시스템·컴포넌트**:
  - `.ui` 파일 `ui/SlimeHUD.ui` — **반드시 `UIBuilder`(`msw_ui_builder.cjs`)로 생성**
  - 게이지: `SpriteGUIRendererComponent` + **`FillAmount`**(0~1) — 미터값/100을 넣음
  - 레이블/수치: `TextGUIRendererComponent` (정렬 기본값 함정 주의 — `UpperLeft(0)`이 박혀 있으면 `MiddleCenter(4)`로)
  - 배치: 상단 anchor 프리셋 사용. `Position` 직접 설정 **금지** — `anchoredPosition`만
  - 트리는 **중첩**으로: 게이지 묶음(아이콘 + 바 + 수치)이 한 부모를 공유해야 블록 단위로 움직임
  - 바인딩: `b.write(path, { bind: {...} })` 또는 `injectBindings(...)`로 **`.mlua` 속성 기본 UUID 자동 주입** (사용자에게 Maker 드래그 요청 금지)
  - 읽기 측 `@Component` — `.ui` 엔티티에 붙여 `@Sync` 값을 읽어 `FillAmount` 갱신
- **데이터 / UI**: 위 참조
- **완료(검증) 기준**:
  - `write()` 시 **자동 실행되는 `ui_lint.cjs`가 통과** (strict 기본 ON)
  - `preview_ui_layout.cjs`로 레이아웃 시각 확인 + 터치 타겟 경고 없음
  - `maker_refresh_workspace` → `play` → 게이지가 **눈에 보이게 줄어듦** (`[VRF]` 로그로 `FillAmount` 갱신 확인)
  - ⚠️ **needs user test**: 모바일 실기기에서의 가독성·크기는 AI가 검증 불가 (Phase 3의 양 플랫폼 확인 항목과 묶어도 됨)
- **의존성**: T8
- **참조 스킬**: `msw-ui-system` SKILL.md + **`component-api.md`**(`FillAmount` / `AlignmentType` 등 — `.mlua`에서 UI 필드 접근 전 필수) + **`runtime-patterns.md`**(HP 바 패턴이 그대로 적용) + `ui-fundamentals.md` §9(모바일·터치) + `../msw-general/references/builder-protocol.md`(core) + `builder-protocol-ui.md` §3·§3.6
- ⛔ **`.ui` 원시 JSON 편집·grep 금지.** 읽기도 `UIBuilder.read/find/listEntities`로. `cat`/`Get-Content`/`rg`는 가드에 막힙니다.
- ⚠️ `.ui` 엔티티는 **클라이언트 전용** — 서버에서 접근하면 `nil`, RPC도 안 됩니다 (`runtime-patterns.md` Runtime UI Caveats).

---

### T10. 먹이기 버튼 → 포만감 회복

- **목표**: 버튼을 누르면 포만감이 올라가고 **게이지에 즉시 반영**된다. 이 Phase의 "플레이된다"를 증명하는 항목.
- **필요 시스템·컴포넌트**:
  - `ui/SlimeHUD.ui`(또는 별도 버튼 바 UIGroup)에 **`ButtonComponent`** 노드 추가 — `UIBuilder.button()`
  - **터치 타겟 88×88 이상** (모바일 지원)
  - `ButtonClickEvent` 핸들러 → **서버 함수 호출**(D1) → `SlimeGameLogic`에서 `fullness` 증가 + clamp(≤100)
  - 포만감이 가득이면 거부 (GDD §4.4) — 토스트/연출은 선택, M1에서는 로그로도 충분
  - ⚠️ **UI 입력은 `ButtonComponent`**, 월드 입력은 `TouchReceiveComponent`. 바꿔 쓰면 입력이 **조용히 전부 사라집니다**
- **데이터 / UI**: 먹이 1종, 효과는 상수 (포만감 `+X`, 체중은 Phase 2에서 추가)
- **완료(검증) 기준**:
  - `play` → 버튼 클릭(`maker_mouse_input`) 또는 **`maker_execute_script` 한 번으로 핸들러 직접 호출** → `[VRF]` 로그에 `fullness` 증가가 찍히고 게이지가 올라감
  - 입력 경로 자체가 검증 대상이 아니면 **`maker_execute_script` 프로브 1회를 선호** (입력 시뮬레이션 체인보다 호출 수가 적음)
  - 100에서 **clamp**되는 것 확인
  - 버튼 클릭 사운드 제안 — `msw-ui-system` `references/ui-sound.md` (적용은 Phase 5, 제안은 여기서)
- **의존성**: T8, T9
- **참조 스킬**: `msw-ui-system` → `component-api.md`(ButtonComponent) + `runtime-patterns.md`(팝업/버튼 핸들러) + `ui-sound.md`; `msw-scripting`(ExecSpace · 이벤트) + `verify-checklist.md`; `msw-general` → `entity.md`("TouchReceiveComponent vs ButtonComponent")

---

## 위험 / 주의 (이 단계의 무음 실패 지점)

| 위험 | 증상 | 예방 |
|---|---|---|
| **`TileMapMode` ↔ Body 불일치** | 오류 없이 안 움직임, 또는 `[LEA-3004] MissingComponent : ... 'KinematicbodyComponent'` | T1을 **먼저** 끝낸다. RectTile(`1`) → `KinematicbodyComponent` 고정 |
| **`SpriteRUID` 빈 문자열** | 엔티티가 **오류 없이 안 보임** | T4에서 실제 RUID 확보 후 T5에서 주입. 플레이스홀더 `1705e3c5b2c146ac9a699f96fb067408`는 최후 수단 |
| **좌표 100배 오류** | 슬라임이 화면 밖으로 사라짐 | 1 unit = 100 px. 중앙은 `(0,0)` 근처 — 픽셀 값(수백) 금지 |
| **`.mlua`만 만들고 끝** | 스크립트가 등록되지 않음 | `maker_refresh_workspace`로 `.codeblock` 생성. `.codeblock` **직접 작성 금지** |
| **`.ui` 원시 JSON 편집** | UUID·ValueType·`@components` 일관성 붕괴, 조용한 누락 | `UIBuilder`만 사용. 읽기도 builder로 |
| **`.model` 원시 JSON 편집** | 값 메타데이터 누락, 식별자 불일치 | `ModelBuilder`만 사용. 호출 전 `model.md` 전문 필독 |
| **서버에서 UI 접근** | `nil` 반환 | `.ui`는 클라이언트 전용. ExecSpace 확인이 실패 시 **1번 점검 항목** |
| **타일맵 엔티티 자식으로 배치** | `Position`이 refresh 후 `(0,0,z)`로 되돌아감, `[LWA-3047]` | 슬라임은 맵 루트의 **형제**로 |
| **`SpawnByModelId(..., nil)`** | 런타임 오류 / `[LWA-3019]` | `parent`에 `self.Entity.CurrentMap` 전달. M1 Phase 1은 `.map` 배치라 해당 없으나 Phase 4에서 주의 |
| **`SpeedFactor`를 `(0,0)`으로 덮음** | 전혀 못 움직임 | 기본값 `(1,1)` 유지 |
| **검증을 작업마다 play** | 호출 수 폭증 · 컨텍스트 낭비 | `[VRF]` 로그를 심어두고 **턴당 런타임 사이클 1회**로 전부 수집 |
| **`Global/`에 새 파일 생성** | Maker가 인식하지 않음 | `RootDesk/MyDesk/` 하위에만. `SectorConfig.config`는 **값만** 수정 |

---

## 검증 기록 (2026-12-01, 런타임 사이클 1회)

`stop → clear_logs → refresh → build_logs(0건) → play → console_logs → probe → stop`

| 증거 | 결과 |
|---|---|
| 서버 `[VRF] SlimeGameLogic.OnBeginPlay meters=100/100/100/100` | ✅ `@Logic`이 서버에서 기동 |
| 클라 `[VRF] SlimeHUD.OnBeginPlay btnFeed=true fills=truetruetruetrue logic=true` | ✅ UI 바인딩 9개 전부 해석, `_SlimeGameLogic` 접근 가능 |
| `[VRF] meters full=99.9953 hyg=99.9977 mood=99.9969 energy=99.9965` | ✅ 실시간 속도로 4종이 **각자 다른 비율로** 하락 |
| `DebugSetTimeScale(900)` 이후 `full=96.01 → 3.87` | ✅ 가속 하락 정상 |
| 배고픔 29.06(<30) 진입 시점에 기분 하락이 −2.79/2초 → −3.46/2초로 변화 | ✅ **기분 가속 페널티 작동** |
| `mood=0.0`이 이후 계속 0.0 유지 | ✅ **0에서 clamp, 음수·사망 없음** |
| `[VRF] RequestFeed ok fullness 6.3691 -> 31.3691` | ✅ 클라 → 서버 RPC, 정확히 `FeedFullnessGain=25` |
| `[VRF] SlimeHUD gauges fillWidth=319.98` | ✅ 게이지 폭 리사이즈 반영 |
| 플레이 화면 | ✅ 슬라임 중앙 렌더, 게이지 4색, 아바타 비표시, 미터 블록이 좌상단 예약 영역 회피 |
| `maker_build_logs` | ✅ 전 과정 **0건** |

### 2차 사이클 (2026-12-01, 드래그·방 전환 추가분)

| 증거 | 결과 |
|---|---|
| `[VRF] SlimeRoomUI.OnBeginPlay handlers=23 ghost=true trays=truetrue` | ✅ 탭 2 + 슬롯 7×3 이벤트 = 23개 전부 연결 |
| `[VRF] RequestSetRoom ok room=food` / `room=bath` (서버) | ✅ 방별 배경 그라데이션 적용 |
| 플레이 화면 2장 | ✅ 밥방 = 따뜻한 주황 / 샤워방 = 물빛 파랑, **플레이스홀더 체커보드 사라짐** |
| `dragEnd item=bath_soap overSlime=true` → `hyg 87.08 → 100.0` | ✅ 명중 시 적용 (+25, 100에서 clamp) |
| `dragEnd item=food_cake overSlime=false` → `RequestUseItem` **호출 없음** | ✅ 빗나가면 적용 안 됨 |
| `dragEnd item=food_cake overSlime=true` → `full 74.04 → 94.04` | ✅ 아이템별 효과가 다름 (케이크 +20 포만감 / 비누 0 포만감) |
| `dragEnd item=food_meat ignored (tap without drag)` | ✅ 끌지 않은 탭은 무시 |
| **실제 마우스 드래그** → `dragBegin`/`dragEnd` 스택이 `WireTray` → `dropTest dx=0.48 dy=24.73` → `hyg 76.39 → 100.0` | ✅ **입력부터 서버 반영까지 전 경로**. 월드↔UI 투영 오차 0.5px |
| **실제 탭 버튼 클릭** → `SelectRoom` 스택이 `OnBeginPlay` 클로저 | ✅ `ButtonComponent` 클릭도 시뮬레이터로 전달됨 |
| `maker_build_logs` | ✅ **0건** |

> 📌 **지난 턴 기록 정정**: "`maker_mouse_input`이 엔진 UI를 클릭하지 못해 버튼 탭은 AI가 검증 불가"라고 적었으나, 실제로는 `ButtonComponent` 클릭과 `UITouchReceiveComponent` 드래그 **둘 다 시뮬레이터로 전달됩니다**. 앞으로 UI 입력은 AI가 직접 검증할 수 있습니다.

**발견 사항 2건**
1. ~~**바닥이 템플릿 기본 체커보드(자홍/보라)**~~ → **2차 사이클에서 해결됨.** 방 전환 작업과 같은 문제였습니다. 해법: `RectTileMap` 엔티티를 `visible=false`로 숨기고(타일 데이터·컴포넌트는 보존) 방마다 `BackgroundComponent.ChangeBackgroundByGradient`로 칠합니다. 타일 페인팅(MapBuilder 커버리지 밖)도, 배경 스프라이트 검색도 필요 없습니다.
2. **`DebugTimeScale`** — `SlimeGameLogic`의 dev 전용 프로퍼티(기본값 `1`, 런타임 변경은 파일에 남지 않음). 미뤄둔 기능이 아니라 검증·밸런싱 도구이므로 체크리스트 항목이 아닙니다. Phase 5 밸런스 패스에서 그대로 사용하세요.

## 이 Phase가 끝나면

- Phase 1 전 항목 `✅` → **Phase 완료 정리 절차**(`build-management.md`의 *Completed-stage cleanup*)를 돌립니다: GDD §6에 상태 반영 → `Archive/As-built.md` 기록 → 로드맵 갱신 → **이 문서 삭제**.
- `🟡`로 남은 "needs user test" 항목(T1 전환 / T4 생김새 / T9 모바일 가독성)이 있으면 이 문서는 **`Docs/`에 남습니다** (`⏳ user-test boundary`).
- 다음은 **Phase 2 — "돌본 흔적이 몸에 남는다"**. 체중 → 가로 스케일, 나이 → 전체 스케일. 이 게임의 차별점이 거기서 나옵니다.
