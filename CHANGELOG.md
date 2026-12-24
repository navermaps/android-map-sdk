# 3.24.3

Release Date: 2026-12-23

### 개선

- 위성·하이브리드 지도의 메모리 사용량 감소
- 좌표를 자주 바꾸는 짧은 `PolylineOverlay`의 성능 개선

# 3.24.2

Release Date: 2026-11-25

### 버그 수정

- `InfoWindow`나 `GroundOverlay`를 지도에서 제거할 때 간헐적으로 크래시가 발생하는 문제 수정
- 클러스터러의 최대 줌 레벨을 21로 지정하면 앱이 종료되는 문제 수정
- `NaverMapSdk#METADATA_NAME_CACHE_LOCATION`으로 캐시 위치를 바꾼 뒤 이전 위치의 캐시 파일이 지워지지 않고 남는 문제 수정

# 3.24.1

Release Date: 2026-11-09

### 개선

- 성능 및 안정성 개선
- SDK 운영 로그 수집 항목 정리
  - 현재 수집 항목: SDK 버전, 앱 패키지명, 앱 버전, 인증에 사용된 클라이언트 키 식별자, 사용 중인 지도 유형, 라이트 모드 사용 여부, 기기 OpenGL ES 지원 버전
  - 서비스 안정성 확인 및 오류 진단 목적으로만 활용

# 3.24.0

Release Date: 2026-09-09

### 개선

- 성능 및 안정성 개선

### Deprecated

- 라이트 모드 지원 종료 예정
  - `NaverMap#isLiteModeEnabled()`, `NaverMap#setLiteModeEnabled()`
  - `NaverMapOptions#liteModeEnabled()`, `NaverMapOptions#isLiteModeEnabled()`

### 버그 수정

- `NaverMapOptions#useTextureView(true)` 사용 시 카메라 등을 쓰고 돌아오면 앱이 종료되거나 지도가 검게 남는 문제 수정
- `NaverMap#setMaxTilt()`, `NaverMap#setMinZoom()`, `NaverMap#setMaxZoom()` 호출 시 카메라 애니메이션이 중단되거나 화면이 갱신되지 않는 문제 수정

# 3.23.3

Release Date: 2026-07-13

### 개선

- 성능 및 안정성 개선

# 3.23.2

Release Date: 2026-03-30

### 버그 수정

- `UiSettings#setLogoClickEnabled(false)` 지정 시 로고 클릭이 비활성화되지 않는 문제 수정

# 3.23.1

Release Date: 2026-01-26

### 개선

- 성능 및 안정성 개선

# 3.23.0

Release Date: 2025-09-22

### 새로운 기능

- 지도 데이터의 출처를 가져오는 기능 제공
  - `NaverMap.OnAttributionChangeListener`
  - `NaverMap#addOnAttributionChangeListener()`, `NaverMap#removeOnAttributionChangeListener()`
  - `NaverMap#attributions`

### 개선

- 지도 데이터에 대한 출처 표기 추
- 축척 바의 위치를 우측으로 조정
- 범례, 법적 공지, 오픈소스 라이선스 액티비티에서 Edge to Edge 대응

### 버그 수정

- 일부 심벌이 어긋난 위치에 렌더링되는 현상 수정

# 3.22.1

Release Date: 2025-07-28

### 개선

- 마커 캡션에 더 많은 이모지 지원

### 버그 수정

- 마커 캡션에 이모지가 포함되면 의도되지 않은 위치에서 줄바꿈이 일어나는 현상 수정
- 커스텀 스타일링 적용 후 심벌을 피킹하면 크래시가 발생하는 문제 수정

# 3.22.0

Release Date: 2025-06-20

### 새로운 기능

- 위치 오버레이 아이콘의 투명도를 지정하는 기능 제공
  - `LocationOverlay#iconAlpha`
  - `LocationOverlay#subIconAlpha`

### 버그 수정

- `CameraAnimation` 적용 시 최종 카메라 상태의 정밀도가 떨어지는 현상 수정

# 3.21.0

Release Date: 2025-03-20

### 새로운 기능

- 네이버 클라우드 플랫폼 키 ID 인증 방식 지원
  - `NaverMapSdk.NcpKeyClient`
  - `com.naver.maps.map.NCP_KEY_ID` 메타데이터
- 커스텀 스타일링 기능 추가
  - `NaverMapOptions.customStyleId()`
  - `NaverMap#customStyleId`

# 3.20.0

Release Date: 2024-11-25

### 새로운 기능

- 지도 렌더링에 대한 상태 및 이벤트 리스너 추가
  - `NaverMap.OnMapRenderedListener`
  - `NaverMap#addOnMapRenderedListener()`, `NaverMap#removeOnMapRenderedListener()`
  - `NaverMap#isFullyRendered`, `NaverMap#isRenderingStable`
- 지도 최초 로딩에 대한 상태 추가
  - `NaverMap#isLoaded`
- 폴리곤 오버레이의 테두리를 점선으로 지정하는 속성 추가
  - `PolygonOverlay#setOutlinePattern(int...)`

# 3.19.1

Release Date: 2024-08-08

### 개선

- 16KB 페이지 크기 지원

# 3.19.0

Release Date: 2024-07-25

### 새로운 기능

- 콘텐츠 패딩 변경 시 원인을 전달할 수 있도록 `reason` 파라메터 추가
  - `NaverMap#setContentPadding(int, int, int, int, int)`
  - `NaverMap#setContentPadding(int, int, int, int, boolean, int)`
- 콘텐츠 패딩 변경으로 인해 카메라가 움직였음을 의미하는 `CameraUpdate.REASON_CONTENT_PADDING` 추가

### 개선

- `reason` 파라메터를 지정하지 않고 콘텐츠 패딩 변경 시 원인을 `CameraUpdate.REASON_DEVELOPER`에서 `CameraUpdate.REASON_CONTENT_PADDING`으로 변경

### 버그 수정

- `MultipartPathOverlay`에 `colorParts`를 지정하지 않으면 크래시가 발생하는 문제 수정

# 3.18.0

Release Date: 2024-03-18

### 새로운 기능

- 마커 클러스터링 기능 추가
  - `Clusterer`
- 내비게이션용 위성 지도 유형 추가
  - `NaverMap.MapType#NaviHybrid`

### 개선

- 최소 SDK 레벨 21(버전 5.0)로 변경

### 버그 수정

- `setStopGesturesEnabled(false)` 지정시 잘못된 시점에 `OnCameraIdleListener#onCameraIdle()`이 호출되는 문제 수정
- `NaverMap.forceRefresh()`가 제공되지 않는 문제 수정

# 3.17.0

Release Date: 2023-07-18

### 새로운 기능

- 지도를 강제 새로고침하는 메서드 추가
  - `NaverMap#forceRefresh()`

### 개선

- AndroidX 적용
- play-services-location 21.0.1로 버전업
- 네트워크 요청에 Brotli 압축 지원
- `FusedLocationSource.isCompassEnabled` 지정시 화면의 회전 방향을 반영하도록 개선

### 버그 수정

- `InfoWindow`를 지도에서 제거한 후 다시 지도에 추가할 때 간혹 노출되지 않는 문제 수정

# 3.16.2

Release Date: 2023-02-07

### 버그 수정

- `ArrowHeadPathOverlay`의 클릭 리스너가 호출되지 않는 문제 수정

# 3.16.1

Release Date: 2022-12-19

### 개선

- 서버 오류로 인해 인증 실패시 캐시된 지도가 로드되도록 개선

### 버그 수정

- `NaverMap.pickAll()`에서 `radius`가 `0`일 때 일부 오버레이 및 심벌이 피킹되지 않는 오류 수정
- `Align.BottomLeft`와 `BottomRight`가 거꾸로 적용되는 문제 수정
- 간헐적으로 더블 탭 제스처가 무시되는 문제 수정

# 3.16.0

Release Date: 2022-09-02

### 새로운 기능

- `NaverMap.setContentPadding()`에 카메라 좌표를 유지하도록 하는 선택적 파라메터 추가
- 카메라 이동 종료 이벤트를 지연시키는 기능 추가
  - `NaverMap#isCameraIdlePending`

### 버그 수정

- 특정 상황에서 원 핑거 줌 제스처 입력시 더블 탭으로 인식되는 문제 수정

# 3.15.0

Release Date: 2022-04-27

### 새로운 기능

- 4x MSAA를 활성화하는 기능 추가
  - `NaverMapOptions#msaaEnabled()`

### 개선

- 초기 로딩 속도 향상

### 버그 수정

- 지도 서피스가 생성되기 전에 `onLowMemory()`가 호출되면 크래시가 발생하는 오류 수정

# 3.14.1

Release Date: 2022-03-29

### 버그 수정

- `NaverMapOptions.useTextureView(true)` 지정시 낮은 빈도로 크래시가 발생하는 오류 수정
- 특정 상황에서 `PathOverlay`의 끝 부분이 잘못 렌더링되는 오류 수정
- 지도 배경 이미지를 변경해도 기존 이미지가 노출되는 오류 수정

# 3.14.0

Release Date: 2022-01-24

### 새로운 기능

- 지도 최초 로딩에 대한 이벤트 리스너 추가
  - `NaverMap.OnLoadListener`
  - `NaverMap#addOnLoadListener()`, `NaverMap#removeOnLoadListener()`

### 개선

- 로딩 속도 및 데이터 사용량 개선

### 버그 수정

- `MultipartPathOverlay`에 잘못된 좌표가 지정되면 크래시가 발생하는 오류 수정
- `MapView`를 윈도우에서 제거한 후 다시 추가하면 일부 오버레이가 나타나지 않는 오류 수정

# 3.13.0

Release Date: 2021-10-13

### 새로운 기능

- 지도의 최대 기울기 각도를 제한하는 옵션 추가
  - `NaverMap#maxTilt`, `NaverMapOptions#maxTilt()`
- 화살표 오버레이를 지도 배경에서 띄워 표현하도록 하는 옵션 추가
  - `ArrowheadPathOverlay#elevation`

### 개선

- 도로명 심벌 표현 개선
- 화살표 오버레이의 꺾임 부분 표현 개선

### 버그 수정

- 콘텐츠 패딩 지정시 `CameraUpdate#scrollBy()`에 오차가 발생하는 오류 수정
- `onLowMemory()` 호출시 낮은 빈도로 크래시가 발생하는 오류 수정

# 3.12.0

Release Date: 2021-06-02

### 새로운 기능

- 스냅숏 촬영시 지도 컨트롤을 제외시키는 옵션 추가
  - `NaverMap#takeSnapshot(boolean)`

### 개선

- 카메라의 화각 상향
- 카메라의 최대 틸트 63도로 상향
  - `NaverMap#MAXIMUM_TILT`

### 버그 수정

- `symbolScale` 및 / `symbolPerspectiveRatio` 변경시 심벌이 즉시 재배치되지 않는 현상 수정
- 도로명 심벌이 카메라 이동시마다 좌우로 반복해 반전되는 현상 수정
- 내비 지도에서 일부 심벌이 나타나지 않는 현상 수정
- 멀티스크린 환경에서 일부 오버레이의 크기가 잘못 나타나는 현상 수정

# 3.11.0

Release Date: 2021-02-17

### 새로운 기능

- 마커 캡션이 `isHideCollidedCaptions`이 `true`인 다른 마커와 겹치더라도 항상 노출되도록 하는 옵션 추가
  - `Marker#isForceShowCaption`
- 지도의 컨텍스트를 반환하는 속성 추가
  - `NaverMap#context`

### 개선

- 심벌 겹침 처리 로직 개선

### 버그 수정

- 뷰의 크기가 `0`으로 측정되면 `OverlayImage.fromView()`에서 크래시가 발생하는 오류 수정

# 3.10.2

Release Date: 2021-01-05

### 버그 수정

- `symbolPerspectiveRatio`가 반대로 동작하는 오류 수정
- 투 핑거 제스처시 카메라가 움직이지 않아도 `OnCameraChangeListener#onCameraChange()`가 호출되는 오류 수정
- `MapFragment`가 소멸될 때 검은 화면이 나타나는 현상 수정

# 3.10.1

Release Date: 2020-11-06

### 개선

- 네트워크가 원활하지 않을 때 인증 타임아웃이 지나치게 자주 발생하는 현상 수정

# 3.10.0

Release Date: 2020-10-14

### 새로운 기능

- 콘텐츠 패딩을 포함한 영역을 반환하는 `NaverMap#coveringBounds` / `NaverMap#coveringRegion` 추가

### 개선

- 성능 및 안정성 개선

### 버그 수정

- `MapView`를 윈도우에서 제거한 후 다시 추가하면 크래시가 발생하는 오류 수정
- 콘텐츠 패딩을 변경한 후 `OnCameraIdleListener#onCameraIdle()`이 호출되지 않는 오류 수정
- 지도가 처음 로딩될 때 검은 화면이 나오는 현상 수정
- 카메라를 움직일 때 줌 레벨을 변경하지 않더라도 미세하게 변경되는 현상 수정
- `isHideCollidedSymbols`가 `true`인 마커와 심벌이 겹칠 때 간혹 심벌이 나타나는 현상 수정

# 3.9.1

Release Date: 2020-08-21

### 개선

- 지도에 나타나는 심벌의 밀도 개선

### 버그 수정

- 지도를 클릭하면 카메라 이동이 없어도 `OnCameraIdleListener#onCameraIdle()`이 호출되는 현상 수정

# 3.9.0

Release Date: 2020-07-21

### 새로운 기능

- 마커 보조 캡션의 최소/최대 줌 레벨을 주 캡션과 별도로 지정할 수 있도록 속성 제공
  - `Marker#subCaptionMinZoom` / `Marker#subCaptionMaxZoom`

### 개선

- 타일에 변경이 없으면 `TileCoverHelper.Listener#onTileChanged()`가 호출되지 않도록 개선

### 버그 수정

- 지적편집도 활성화시 지도를 틸트하지 않아도 3D 건물이 보이는 현상 수정
- 스크롤 제스처를 비활성화해도 일부 제스처에 의해 카메라의 위치가 변경되는 현상 수정
- `MapView`가 생성되자마자 `onDestroyView()`가 불리면 크래시가 발생하는 오류 수정

# 3.8.0

Release Date: 2020-04-10

### 새로운 기능

- `FusedLocationSource`가 활성화되어 있는지에 대한 상태 속성 추가
  - `FusedLocationSource#isActivated`
- `FusedLocationSource`가 활성화되기 직전에 후킹하는 기능 추가
  - `FusedLocationSource.ActivationHook`, `FusedLocationSource#activationHook`

### 개선

- 마커간 우선순위가 동일할 경우 아이콘이 먼저 자리를 잡은 후 캡션이 자리를 잡도록 개선
- 마커 캡션의 오프셋에 음수를 지정할 수 있도록 개선
- 카메라 이동이 연속적으로 일어날 때에는 `OnCameraIdleListener#onCameraIdle()`이 호출되지 않도록 개선

### 버그 수정

- `Marker#subCaptionRequestedWidth`를 변경해도 보조 캡션의 너비가 즉시 변경되지 않는 현상 수정
- `LatLngBounds`가 클 때 `CameraUtils.getFittableZoom()` 및 `CameraUpdate.fitBounds()`에 오차가 발생하는 오류 수정
- 인터넷이 오프라인일 때 캐시가 되어있더라도 심벌이 나타나지 않는 현상 수정

# 3.7.1

Release Date: 2020-03-09

### 버그 수정

- `OnCameraIdleListener#onCameraIdle()`이 자주 호출되는 현상 수정

# 3.7.0

Release Date: 2020-01-29

### 새로운 기능

- 지도의 줌 레벨과 오버레이의 최소/최대 줌 레벨이 동일할 때 오버레이를 보일지 여부를 지정하는 기능 추가
  - `Overlay#isMinZoomInclusive` / `Overlay#isMaxZoomInclusive`
- 특정 영역이 화면에 온전히 보이는 최대 줌 레벨을 반환하는 유틸리티 메서드 추가
  - `CameraUtils#getFittableZoom()`

### 개선

- 경로선 진척률을 음수로 지정할 수 있도록 개선
  - `PathOverlay#progress` / `MultipartPathOverlay#progress`

### 버그 수정

- 지도를 터치하면 카메라가 이동하지 않았는데도 `OnCameraIdleListener#onCameraIdle()`이 호출되는 오류 수정
- 카메라의 영역을 제한하고 영역 바깥쪽에서 제스처로 지도를 스크롤하면 카메라가 잘못된 위치로 이동하는 현상 수정

# 3.6.2

Release Date: 2019-12-02

### 버그 수정

- 정보 창을 마커에 열 경우 간헐적으로 지도와 마커 간의 싱크가 맞지 않는 현상 수정
- 경로선이 간헐적으로 심벌 위에 나타나는 현상 수정
- 일부 도로 번호가 비뚤게 나타나는 현상 수정
- 일부 지도 옵션 변경시 `OnOptionChangeListener#onOptionChange()`가 호출되지 않는 오류 수정

# 3.6.1

Release Date: 2019-09-30

### 버그 수정

- 지도 데이터가 올바르게 캐시되지 않는 오류 수정
- `CameraUpdate.Finish`/`CancelCallback` 내에서 `Finish`/`CancelCallback`을 지정하면 무시되는 오류 수정

# 3.6.0

Release Date: 2019-09-20

### 새로운 기능

- 마커 캡션의 최소/최대 줌 레벨을 아이콘과 별도로 지정할 수 있는 기능 추가
  - `Marker#captionMaxZoom`, `captionMinZoom`
- 마커 캡션이 다른 요소와 겹칠 경우 동적으로 다른 곳에 배치하는 옵션 추가
  - `Marker#getCaptionAligns()` / `setCaptionAligns()`
- 마커가 충돌되어 사라지더라도 자신의 영역을 유지하도록 하는 옵션 추가
  - `Marker#isOccupySpaceOnCollision`
- 경로선과 겹치는 마커, 캡션, 지도 심벌을 숨기는 기능 추가
  - `PathOverlay#isHideCollidedSymbols` / `isHideCollidedMarkers` / `isHideCollidedCaptions`
  - `MultipartPathOverlay#isHideCollidedSymbols` / `isHideCollidedMarkers` / `isHideCollidedCaptions`
- 카메라 이동 트랜지션 취소 시 원인을 전달할 수 있도록 `reason` 파라메터 추가
  - `NaverMap#cancelTransitions(int)`

### 개선

- `GroundOverlay`, `InfoWindow`에 더 큰 이미지를 사용할 수 있도록 개선
- 메모리 사용량 개선

### 버그 수정

- `PolylineOverlay`의 `capType`, `joinType`이 적용되지 않는 오류 수정
- `NaverMapOptions#useTextureView(true)` 지정시 크래시가 발생하는 오류 수정
- `onDestroy()`를 부르기 전에 지도 뷰가 윈도우에서 떨어져나갈 경우 ANR이 발생하는 현상 수정
- `PolylineOverlay`에 일부 크랙이 발생하는 현상 수정
- `extent`를 지정하고 지도를 빠르게 패닝하면 지도가 잘못된 방향으로 이동하는 현상 수정
- 마커가 충돌되어 사라지는 중에 충돌하지 않는 곳으로 위치를 변경하면 하면 페이드인이 일어나는 현상 수정
- 지도 회전시 일부 심벌이 번쩍이는 현상 수정
- 지도 뷰의 높이가 작을 때 경로선 패턴이 나타나지 않는 현상 수정
- 높이가 너비보다 큰 이미지를 경로선 패턴으로 사용하면 패턴이 부자연스럽게 나타나는 현상 수정

# 3.5.0

Release Date: 2019-08-07

### 새로운 기능

- 배경 지도를 그리지 않는 지도 유형 추가
  - `NaverMap.MapType#None`
- 밝은/어두운 기본 배경색을 각각 상수로 제공
  - `NaverMap#DEFAULT_BACKGROUND_COLOR_LIGHT`, `NaverMap#DEFAULT_BACKGROUND_COLOR_DARK`

### 개선

- `PolygonOverlay`의 외곽선 퀄리티 개선
- 성능 및 데이터 사용량 개선

### 버그 수정

- `PolygonOverlay`의 `holes`를 지정할 경우 일부 영역이 비정상적으로 렌더링되는 오류 수정
- `onMapReady()` 내에서 `locationTrackingMode`를 `Follow`나 `Face`로 지정하면 `NoFollow`로 바뀌는 오류 수정
- 경로의 길이가 매우 긴 경우 `GeometryUtils#getProgress()`의 오차가 큰 오류 수정
- 일부 지도 심벌이 경로선 아래에 나타나는 현상 수정
- 남/북극을 초과하는 영역에 배경색이 적용되지 않는 현상 수정
- 일부 아랍 문자가 노출되지 않는 현상 수정

# 3.4.0

Release Date: 2019-06-07

### 새로운 기능

- 지도가 소멸했는지 여부를 나타내는 속성 추가
  - `NaverMap#isDestroyed`

### 개선

- 성능 및 안정성 개선

### 버그 수정

- `onMapReady()`가 호출되기 전에 액티비티의 상태 저장이 일어날 경우 상태 복구시 크래시가 발생하는 오류 수정
- `MapFragment`가 백스택에 들어있을 경우 지도의 상태가 올바르게 저장되지 않는 오류 수정
- 마커 캡션에 일부 잘못된 이모지가 노출되는 오류 수정
- 액티비티 재시작시 지도 배경이 까맣게 나타나는 현상 수정
- 메모리가 부족할 때 일부 지도 심벌 텍스트가 노출되지 않는 현상 수정

# 3.3.0

Release Date: 2019-04-08

### 새로운 기능

- 유형이 다른 오버레이간의 겹침 우선순위를 지정하는 기능 추가
  - `Overlay#globalZIndex`
- 마커 아이콘에 색상을 덧입히는 기능 추가
  - `Marker#iconTintColor`

### 개선

- 심벌 렌더링 성능 개선

### 버그 수정

- 빌딩 레이어 그룹(`NaverMap#LAYER_GROUP_BUILDING`)이 기본적으로 비활성화되어 있는 오류 수정
- 지도를 터치한 후 지도 뷰 바깥까지 드래그할 경우 카메라가 이상한 위치로 이동하는 오류 수정
- 일부 디바이스에서 지도에 검은 세로줄이 나타나는 오류 수정
- 특정 심벌 피킹시 간혹 크래시가 발생하는 오류 수정

# 3.2.1

Release Date: 2019-02-22

### 개선

- 지도 로딩 속도 및 데이터 사용량 개선

### 버그 수정

- 디바이스 해상도가 `DENSITY_LOW`인 디바이스에서 크래시가 발생하는 오류 수정
- `MapFragment`를 백스택에 넣은 후 액티비티가 백그라운드로 전환되면 크래시가 발생하는 오류 수정
- 액티비티 재시작시 간헐적으로 크래시가 발생하는 오류 수정
- 마커 캡션에 이모지 사용시 간헐적으로 크래시가 발생하는 오류 수정

# 3.2.0

Release Date: 2019-02-14

### 새로운 기능

- `Projection` 인스턴스 없이도 위도, 줌 레벨별 축척을 구할 수 있도록 메서드 추가
  - `Projection#getMetersPerDp()`
- 공공기관용 네이버 클라우드 플랫폼 지원
  - `NaverMapSdk.NaverCloudPlatformGovClient`

### 개선

- 오버레이의 비트맵을 오버레이가 화면에 나타나는 순간에 백그라운드에서 디코딩하도록 개선
- 마커 캡션에 이모지를 넣을 수 있도록 개선

### 버그 수정

- `isHideCollidedSymbol`이 `true`인 마커를 추가/삭제할 때 심벌이 재배치되지 않는 현상 수정
- 줌 변경시 지도 심벌이 겹쳐나오는 현상 수정
- 지도 로딩시 검은 화면이 잠깐 나타났다 사라지는 현상 수정
- 앱이 백그라운드에 있을 때 지도 API를 호출하고 포그라운드로 전환하면 화면이 즉시 갱신되지 않는 오류 수정
- 롤리팝 미만 디바이스에서 `OverlayImage.fromResource()`로 벡터 드로어블을 지정할 경우 예외가 발생하는 오류 수정

# 3.1.0

Release Date: 2019-01-16

### 새로운 기능

- 마커 아이콘과 다른 마커 간 겹침시 숨김 옵션 추가
  - `Marker#isHideCollidedMarkers`
  - `Marker#isForceShowIcon`
- 특정 실내지도 뷰를 노출하도록 요청하는 기능 추가
  - `NaverMap#requestIndoorView()`
- `FusedLocationSource`에 사용자의 마지막 위치를 반환하는 메서드 추가
  - `FusedLocationSource#getLastLocation()`
- 사용자의 위치 변경에 대한 이벤트 리스너 추가
  - `NaverMap.OnLocationChangeListener`
  - `NaverMap#addOnLocationChangeListener()`, `NaverMap#removeOnLocationChangeListener()`
- 지도 컨트롤을 커스텀하게 배치할 수 있도록 기본 컨트롤을 API로 제공
  - `com.naver.maps.map.widget` 패키지
- 네이버 로고 위치 변경 기능 제공
  - `UiSettings#logoGravity`, `NaverMapOptions#logoGravity()`
  - `UiSettings#setLogoMargin()`, `NaverMapOptions#logoMargin()`
- 경로선에서 특정한 좌표에 가장 근접한 지점의 진척률을 반환하는 유틸리티 메서드 추가
  - `GeometryUtils#getProgress()`
- 콘텐츠 패딩을 `NaverMap` 객체 생성 전에 지정 가능하도록 `NaverMapOptions`에 옵션 추가
  - `NaverMapOptions#contentPadding()`
- 렌더링 FPS 제한 기능 추가
  - `NaverMap#fpsLimit`, `NaverMapOptions#fpsLimit()`

### 개선

- 메인 스레드가 아닌 다른 스레드에서 오버레이의 메서드 호출시 즉시 예외가 발생하도록 변경
- `@Nullable`인 오버레이 게터/세터 일부의 널 가능성 애너테이션을 `@NonNull`로 변경
  - 파라메터 타입을 `@NonNull`로 변경: `Marker#setCaptionText()`, `Marker#setSubCaptionText()` 
  - 반환 타입을 `@NonNull`로 변경: `GroundOverlay#getImage()`, `InfoWindow#getAdapter()` 
- 마커 캡션으로 잘못된 문자를 지정하더라도 크래시가 발생하지 않도록 개선
- `CircleOverlay`의 테두리 퀄리티 개선
- SDK 내에서 사용하는 문자열에 다국어 대응 추가
- SDK 사용 인증시 인터넷 연결이 되지 않을 경우 인증 실패로 간주하지 않고 연결을 기다리도록 개선

### 버그 수정

- `InfoWindow#open()`을 여러 마커에 대해 호출시 크래시가 발생하는 오류 수정
- `MapType`이 `Satellite`일 때 지상, 폴리라인, 폴리곤, 경로선 오버레이가 나타나지 않는 오류 수정
- 폴리곤 오버레이의 `holes`를 먼저 지정하고 `coords`를 나중에 지정하면 내부 홀이 그려지지 않는 오류 수정
- 액티비티 재시작시 콘텐츠 패딩이 보존되지 않는 오류 수정
- 간헐적으로 일부 심벌 캐릭터가 이상한 문자로 노출되는 현상 수정
- 줌 레벨 변경시 심벌 사이즈가 부자연스럽게 커졌다 작아지는 현상 수정
- 마커 추가시 페이드 인 애니메이션이 무조건 발생하는 현상 수정
- 일부 구형 디바이스에서 지도 배경이 깨지는 현상 수정

# 3.0.0

Release Date: 2018-11-12
