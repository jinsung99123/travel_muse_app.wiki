## Flutter Calendar 날짜 선택 기능 트러블슈팅

## - 문제 요약

Flutter에서 `TableCalendar` + `Riverpod` 조합으로 날짜 범위 선택 기능을 구현 중,

두 날짜 선택 후 **다시 날짜를 선택해도 반응이 없는 문제** 발생.

---

## - 원인 분석

- 기존 조건에서 `startDay`와 `endDay`가 모두 있을 때만 범위 초기화
- 이로 인해, 한 번 범위를 선택한 후 다시 선택할 수 없음

---

## - 수정 과정

```dart
void selectDay(DateTime selectedDay, DateTime newFocusedDay) {
  if (state.startDay == null || state.endDay != null) {
    state = state.copyWith(
      startDay: selectedDay,
      endDay: null,
      focusedDay: newFocusedDay,
    );
  } else if (selectedDay.isBefore(state.startDay!)) {
    state = state.copyWith(
      startDay: selectedDay,
      endDay: state.startDay,
      focusedDay: newFocusedDay,
    );
  } else if (selectedDay == state.startDay!) {
    state = state.copyWith(
      startDay: selectedDay,
      endDay: null,
      focusedDay: newFocusedDay,
    );
  } else {
    state = state.copyWith(
      endDay: selectedDay,
      focusedDay: newFocusedDay,
    );
  }
}

- 개선 결과 요약

<table>
  <thead>
    <tr>
      <th>상황</th>
      <th>기존 동작</th>
      <th>수정 후</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>날짜 두 번 선택 후 재선택</td>
      <td>무반응</td>
      <td>범위 재설정 가능</td>
    </tr>
    <tr>
      <td>날짜 역순 클릭</td>
      <td>범위 오류</td>
      <td>자동으로 순서 교정</td>
    </tr>
    <tr>
      <td>같은 날짜 다시 클릭</td>
      <td>무시됨</td>
      <td>범위 초기화</td>
    </tr>
  </tbody>
</table>


- 정리

- 날짜 선택 로직은 사용자 경험에 직결됨
- `startDay`, `endDay`를 유연하게 초기화하는 조건 설계가 중요
- 상태 관리 구조는 유지하면서 조건 분기만 정교하게 다듬으면 해결 가능
