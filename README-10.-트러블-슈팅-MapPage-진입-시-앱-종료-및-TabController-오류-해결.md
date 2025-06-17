## 🐞 MapPage 진입 시 앱 종료 및 TabController 오류 해결

### ❗️ 문제 요약

- MapPage에서 뒤로가기 후 다시 진입하면 앱이 종료되거나 다음 오류가 발생함:
  - `FlutterError: A TabController was used after being disposed.`
  - `LateInitializationError: Field '_tabController@xxxxx' has not been initialized.`

---

### 🔍 원인 분석

- MapViewModel에서 TabController를 전역으로 생성 및 관리함.
- MapPage를 pop()한 뒤 다시 진입 시, 이미 dispose된 controller에 접근함.
- PlaceCarousel, DayTabBar 등에서 `viewModel.tabController!` 사용 → null 체크 없이 강제 접근.

---

### 🛠 해결 방법

#### 1. 페이지 진입 시 TabController 안전하게 초기화

```dart
_viewModel.tabController?.removeListener(_onTabChanged);
_viewModel.tabController?.dispose();
_viewModel.tabController = null;

final dayKeys = ref.read(mapViewModelProvider).dayPlaces.keys.toList();
_viewModel.initTabController(dayKeys, this);
_viewModel.tabController?.addListener(_onTabChanged);
```

#### 2. TabController 미준비 시 UI 렌더링 방지

```dart
if (dayKeys.isEmpty || _viewModel.tabController == null) {
  return const Scaffold(
    body: Center(child: CircularProgressIndicator()),
  );
}
```

#### 3. PlaceCarousel에 TabController 안전하게 전달

```dart
PlaceCarousel(
  tabController: _viewModel.tabController!, // null 아님 보장
  ...
)
```

---

### 💡 알게 된 점

- `TabController`는 `TickerProvider`와 생명주기를 함께하며, dispose 이후 재사용 불가함.
- 전역 상태관리(`StateNotifier`)에서 컨트롤러를 다룰 경우, 초기화와 해제 타이밍에 주의가 필요함.
- `ConsumerStatefulWidget`과 ViewModel이 controller를 공유하는 구조에서는 중복 `init` / `dispose`를 방지해야 함.
