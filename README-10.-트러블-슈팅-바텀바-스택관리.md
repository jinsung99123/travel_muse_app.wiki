## Flutter 하단바 스택 관리 트러블슈팅 가이드

## - 목적

하단 바를 사용할 때, **불필요한 페이지 스택 중첩을 방지**하고,  
홈으로 돌아가기 기능을 자연스럽게 만들기 위한 설계 가이드입니다.

---

## - 문제 1: 모든 페이지 전환을 `pushReplacement`로 처리하면 홈도 사라짐

### - 현상

- 모든 페이지 전환 시 `pushReplacement` 사용  
- → 스택에 항상 하나의 페이지만 존재  
- → 뒤로가기를 누르면 앱이 종료됨

### - 해결 방법

- 홈(index 0)으로 이동 시에는 **스택을 비워 기존 홈으로 돌아가기**  
- 다른 페이지는 `pushReplacement`로 전환

### - 코드 예시

```dart
if (index == 0) {
  Navigator.of(context).popUntil((route) => route.isFirst);
  return;
}
```
- 문제 2: 홈 → 다른 페이지 → 홈 → 다른 페이지로 가면 홈이 여러 개 쌓임

- 현상  
  홈 탭도 `push`하거나 `pushReplacement`하면 새로운 인스턴스가 계속 생김  
  → 홈이 중복되어 스택에 여러 번 쌓임

- 해결 방법  
  홈 탭 선택 시, 기존 페이지 스택을 모두 비우고 원래 홈으로 복귀  
  `popUntil((route) => route.isFirst)`로 루트만 남김

---

- 문제 3: 중간 페이지가 남아서 뒤로가기 시 예상치 못한 이동 발생

- 현상  
  홈 → 일정 → 마이페이지 후 뒤로가기 시, 일정으로 이동  
  사용자 입장에서는 바로 홈으로 가야 자연스러움

- 해결 방법  
  홈이 아닌 페이지들은 항상 `pushReplacement`로 이동해서 이전 페이지 제거

---

- 전환 전략 요약

| 탭 이름                         | 이동 방식           | 구현 방법                            |
|----------------------------------|----------------------|---------------------------------------|
| 홈 (index 0)                    | 스택 정리 후 홈 유지 | `popUntil((route) => route.isFirst)` |
| 일정 목록, 추천명소, 마이페이지 | 현재 페이지 교체     | `pushReplacement()` 사용              |

---

- 핵심 로직 예시

```dart
void _onItemTapped(int index) {
  if (index == currentIndex) return;

  if (index == 0) {
    // 홈: 기존 스택을 유지한 채 첫 화면으로 이동
    Navigator.of(context).popUntil((route) => route.isFirst);
    return;
  }

  ref.read(bottomBarProvider.notifier).state = index;

  Widget page;
  switch (index) {
    case 1:
      page = const PlanListPage();
      break;
    case 2:
      page = const RecommendedPlacesListPage();
      break;
    case 3:
      page = const MyPage();
      break;
    default:
      return;
  }

  Navigator.pushReplacement(
    context,
    MaterialPageRoute(builder: (context) => page),
  );
}
```