아기 슬라임 키우기 — 필수 UI 이미지 12종

Art/UI/ 안에 BabySlime-UI-ArtPrompts.md의 필수 파일명대로 PNG 12개가 들어 있습니다.
글자는 게임 UI에서 겹쳐 표시하는 구성입니다. 모든 PNG에는 실제 RGBA 투명도가 있습니다.

구성
- 방 탭 6개: tab_food, tab_bath, tab_sleep, tab_deco, tab_game, tab_shop
- 상점 분류 3개: shopcat_food, shopcat_deco, shopcat_furniture
- 행동 버튼 3개: btn_light, btn_light_off, btn_start

게임 적용 메모
- 이 파일들은 고해상도 생성 원본입니다. 원본 캔버스 픽셀 크기와 문서의 게임 내 표시 크기는 다릅니다.
- 문서대로 투명 여백 정리 및 9-slice 설정 후 표시 크기를 적용하세요.
- 일부 원본의 바깥 여백에는 매우 낮은 알파값의 픽셀이 남아 있습니다. 여백 범위를 검출할 때 alpha > 16을 기준으로 삼으면 주요 버튼 외곽을 찾는 데 도움이 됩니다. 실제 외곽선의 안티앨리어싱은 보존하세요.
- 방 탭 글자는 오른쪽 영역에, 상점 분류와 행동 버튼 글자는 더 넓은 오른쪽 영역에 배치하세요.
- 조명 on/off는 각각 여백을 정리한 뒤 동일한 표시 크기와 위치에 맞춰 사용하세요.
- 선택 항목인 slot_card, tray_bar, panel_box, icon_coin은 이 필수 12종 묶음에 포함되지 않습니다.
