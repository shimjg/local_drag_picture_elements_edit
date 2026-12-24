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

`https://ha.11q.kr/local_drag_picture_elements_edit`

이 페이지 자체의 HTML/JavaScript는 `S:\www\drag_picture_elements_edit\` 폴더에 존재하지 않았으므로, 이번 저장소에는 카드 YAML과 백업만 업로드합니다.

