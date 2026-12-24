# local_drag_picture_elements_edit

Home Assistant `picture-elements` 카드용 초기 설정 파일입니다. 카드 요소의 위치와 표시 설정을 수정한 YAML을 Lovelace 대시보드에 붙여 넣어 사용할 수 있습니다.

## 포함 파일

- `picture_card.yaml` — 현재 사용을 권장하는 초기 설정 파일
- `picture_card.bak` — 이전 상태로 되돌릴 때 사용하는 백업 파일

시간이 붙은 `picture_card_*.yaml` 파일들은 원본 폴더에 있는 변경 이력입니다. 처음 설치할 때는 필요하지 않으므로 저장소의 초기 구성에는 포함하지 않았습니다.

## 필요한 Home Assistant 구성요소

YAML에서 다음 custom card를 사용합니다.

- `custom:button-card`
- `custom:webrtc-camera`

HACS 또는 각 카드의 공식 설치 방법으로 먼저 설치해야 합니다. 설치되지 않은 카드는 화면에서 `Custom element doesn't exist` 오류로 표시될 수 있습니다.

## 설치 방법

1. 이 저장소에서 `picture_card.yaml`을 엽니다.
2. 파일의 `image:` 주소를 실제 배경 이미지 URL로 수정합니다.
3. `entity:` 값과 카메라 URL 등 개인 장치 값을 자신의 Home Assistant 환경에 맞게 수정합니다.
4. Home Assistant에서 대시보드를 편집합니다.
5. **카드 추가 → 수동(Manual)** 카드를 선택합니다.
6. `picture_card.yaml`의 전체 내용을 붙여 넣고 저장합니다.

또는 YAML 모드 대시보드에서 카드 정의가 들어갈 위치에 내용을 추가할 수 있습니다.

## 주요 동작

- `picture-elements`가 배경 이미지를 표시합니다.
- `custom:button-card` 요소는 엔티티의 상태를 표시하고 탭 동작으로 토글합니다.
- 길게 누르기는 `more-info` 대화상자를 엽니다.
- CSS 스타일은 아이콘, 이름, 상태, 배경 투명도와 위치를 제어합니다.
- `custom:webrtc-camera` 요소는 카메라 스트림을 표시합니다.

## 수정 시 주의사항

### 배경 이미지

```yaml
image: https://ha.example/local/images/background.png
```

`image:` 주소가 외부에서 접근 가능하거나 Home Assistant의 `/config/www`에 배치되어야 합니다.

### 요소 위치

각 요소의 위치는 일반적으로 다음과 같은 스타일로 조정합니다.

```yaml
style:
  left: 20%
  top: 30%
```

요소를 이동할 때 `left`, `top`, `transform` 값을 함께 확인하세요.

### 엔티티 변경

`entity:`는 실제 Home Assistant 엔티티 ID로 바꿔야 합니다.

```yaml
entity: light.example
```

개발자 도구의 **상태** 화면에서 정확한 엔티티 ID를 확인할 수 있습니다.

## 백업과 복구

수정하기 전에 현재 카드를 복사해 두세요. 문제가 생기면 `picture_card.bak` 내용을 복사해 복구할 수 있습니다.

저장 후 화면이 갱신되지 않으면 브라우저 새로 고침 또는 Home Assistant 프론트엔드 캐시 새로 고침을 수행하세요.

## 현재 원격 편집 페이지

사용 중인 편집 페이지:

`https://dns_url/local_drag_picture_elements_edit`

이 페이지 자체의 HTML/JavaScript는 `S:\www\drag_picture_elements_edit\` 폴더에 존재하지 않았으므로, 이번 저장소에는 카드 YAML과 백업만 업로드합니다.

## 화면별 사용 안내

### 1. 전체 편집 화면

![drag picture elements editor 전체 화면](docs/images/01-editor-overview.png)

상단에는 `view`, `yaml`, `yaml + view` 모드가 있습니다. 아래 도구 모음에서 실행 취소, 다시 실행, YAML 저장·불러오기·복사, 확대/축소, 격자, 위치 초기화를 사용할 수 있습니다.

### 2. YAML + 미리보기

![YAML과 미리보기 화면](docs/images/02-yaml-preview.png)

`yaml + view`는 왼쪽에 YAML 편집 영역을, 오른쪽에 실제 카드 미리보기를 동시에 표시합니다. YAML의 `name`, `entity`, `style`, 위치 값을 수정하면서 결과를 확인할 수 있습니다.

### 3. 버튼 카드 수정

![버튼 카드 수정 화면](docs/images/03-card-editor.png)

`버튼 카드수정` 메뉴에서는 선택한 `custom:button-card`의 속성을 편집합니다. 대표적으로 다음 항목을 수정할 수 있습니다.

- `name`: 화면에 표시되는 이름
- `entity`: Home Assistant 엔티티 ID
- `show_state`, `show_name`: 이름과 상태 표시 여부
- `size`: 아이콘 크기
- `tap_action`: 클릭 동작
- `top`, `left`, `width`, `height`: 위치와 크기

변경 후 `변경` 또는 `적용`을 사용하고, 필요하면 `Undo`로 되돌립니다.

### 4. 엔티티 검색·선택

![엔티티 검색 및 선택 화면](docs/images/04-entity-selector.png)

`entity` 편집 화면에서는 현재 엔티티와 검색 결과를 비교할 수 있습니다. 이름이나 엔티티 ID를 검색한 뒤 원하는 행의 `선택` 버튼을 누르면 해당 엔티티가 적용됩니다. `복사`와 `entity 적용` 버튼으로 검색 결과를 현재 카드에 반영할 수 있습니다.

## 권장 편집 순서

1. `picture_card.yaml`을 백업합니다.
2. 편집 페이지에서 `YAML 파일 열기` 또는 `서버 YAML 가져오기`를 사용합니다.
3. `yaml + view`에서 카드와 YAML을 동시에 확인합니다.
4. 요소를 드래그하거나 카드 수정 메뉴에서 속성을 변경합니다.
5. 엔티티가 잘못되면 `entity` 검색·선택 화면에서 다시 지정합니다.
6. `YAML 복사` 또는 `파일 저장`으로 결과를 보관합니다.
7. Home Assistant 대시보드에 적용한 후 브라우저를 새로 고칩니다.

