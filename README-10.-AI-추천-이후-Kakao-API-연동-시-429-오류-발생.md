##  AI 추천 이후 Kakao API 연동 시 429 오류 발생

### ❗️ 문제

AI 성향 분석 후 해당 성향에 맞는 장소명을 카카오 키워드 검색 API로 조회하는 과정에서, 다수의 연속 호출로 인해 HTTP 429 (Too Many Requests) 오류가 발생. 결과적으로 장소 추천이 정상적으로 노출되지 않거나 앱이 멈춘 것처럼 보이는 현상이 나타남.

---

### 🔍 원인

- AiTypeSelectPopup 내 onComplete 콜백 함수가 비동기 함수임에도 Future<void> 타입이 아닌 void로 선언되어 있어 await 없이 호출되었고, 이로 인해 race condition 및 중복 호출이 발생함.
- Kakao API는 초당 호출 수 제한이 존재하는데, 이러한 동시 요청이 제한을 초과하며 오류를 유발한 것임.

---

### 🛠 해결 방법

- onComplete 시그니처를 Future<void> Function(String typeCode)로 명확히 선언하고, 호출부에서 await widget.onComplete(...) 형태로 호출하여 비동기 흐름을 명시적으로 제어.
- 호출 시점에는 EasyLoading.show()를 통해 로딩 상태를 고정, 중복 요청을 UX 레벨에서 차단.
- 동시에, AiService 레이어에서는 내부적으로 분당 최대 5회까지 요청을 제한하는 쿼터 관리 로직(call count + reset timer) 을 구현하여, 전반적인 호출 안정성을 확보함.

---

### 💡 알게 된 점

- 비동기 콜백 함수는 명확한 타입 지정과 await 호출이 필요함.
- 외부 API는 호출 제한이 존재하므로 요청 흐름 제어가 필수적임.
- UX 측면에서 중복 요청 방지 및 로딩 상태 관리가 필요함.
