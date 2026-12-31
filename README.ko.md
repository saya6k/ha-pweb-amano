# PWEB Amano — Home Assistant 통합구성요소

[![Built with Claude Code](https://img.shields.io/badge/Built%20with%20Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/code)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**PWEB**(아마노코리아 관리사무소 시스템) 아파트/오피스텔 관리 포털용 Home Assistant 커스텀 통합구성요소입니다 — `https://a12345.pweb.kr` 같은 사이트가 대상입니다. 공개 API가 없어 아이디/비밀번호로 로그인한 뒤 사이트의 HTML을 파싱합니다.

## 현재 상태

할인(discount) 화면이 구현되어 있습니다: 잔여 할인 잔액, 등록 내역, 그리고 현재 주차된 차량에 대한 즉시 실행 액션이 포함됩니다. 일반 대시보드 데이터(공지사항, 관리비 등)는 해당 페이지 구조를 아직 확인하지 못해 현재 범위에서는 제외되어 있습니다.

5분마다 폴링되는 엔티티:

- **Last sync** — 마지막으로 로그인 및 조회에 성공한 시각입니다.
- **Discount balance** — 잔여 할인 잔액(원)입니다.
- **Discount registration status** — 사이트 관리자가 구성한 전체 할인 종류 목록을 `available_discount_types` 속성으로 함께 제공합니다.
- **Refresh** 버튼 — 즉시 폴링을 실행합니다.

선택적으로, 설정 시 또는 설정 → 기기 및 서비스 → PWEB Amano → Configure에서 특정 차량 번호판을 추적하도록 지정하면 번호판별로 별도 기기가 생성되고 다음 항목이 추가됩니다:

- **Parking history** 캘린더 — 각 방문의 실제 입차~출차 기간을 표시합니다.
- **Vehicle entry/exit** 이벤트 — "entry"는 해당 번호판의 등록 내역이 처음 확인될 때 발생하며, "exit"는 차량이 출차 처리될 때 실시간으로 발생합니다.

즉시 실행 가능한 서비스 2가지도 제공됩니다:

- **`pweb_amano.register_discount`** — 현재 주차된 차량(번호판 기준, 추적 중인 내 차량으로 한정되지 않음)에 할인 유형을 등록합니다.
- **`pweb_amano.list_unregistered_vehicles`** — 현재 주차되어 있지만 아직 할인이 등록되지 않은 차량 목록을 조회합니다.

### 음성 비서 / LLM 도구

설정된 사이트마다 별도의 LLM API(**Amano Parking — `<site name>`**)가 등록되며, 이를 대화 에이전트에 명시적으로 연결하여 사용합니다(공용 Assist API에는 추가되지 않습니다). **설정 → 음성 비서**에서 에이전트를 편집하고 LLM API 선택란에서 해당 항목을 고르면, 할인 잔액과 오늘 사용량 확인, 할인 미등록 주차 차량 목록 조회, 주차 중인 차량 할인 등록, 특정 기간의 주차 내역(입차/출차 시각) 조회의 4가지 도구를 사용할 수 있습니다. Home Assistant 2026.10 이상이 필요합니다.

<!-- ha-marketplace:exclude-start -->
## 설치 (HACS)

1. HACS → Integrations → ⋮ → Custom repositories → 이 저장소를 "Integration"으로 추가합니다.
2. **PWEB Amano**를 설치하고 Home Assistant를 재시작합니다.
<!-- ha-marketplace:exclude-end -->

## 설정

1. 설정 → 기기 및 서비스 → 통합구성요소 추가 → **PWEB Amano**.
2. 포털 주소에서 숫자 lot-area 코드(예: `a12345.pweb.kr`의 경우 `12345`)를 입력하고, 감지된 사이트 이름을 확인한 뒤 아이디와 비밀번호를 입력합니다.
3. 필요하면 추적할 차량 번호판을 바로 나열합니다 — 나중에 Configure에서 추가하거나 수정할 수도 있습니다.

<!-- ha-marketplace:exclude-start -->
## 개발

```bash
scripts/setup     # 최초 실행 — config/에 HA 및 의존성 설치
scripts/develop   # 이 통합이 마운트된 상태로 :8123 포트에서 HA 실행
```
<!-- ha-marketplace:exclude-end -->

## 보안

비밀번호는 포털 자체 로그인 페이지의 동작과 동일하게 클라이언트 측에서 SHA-256으로 해시된 뒤 전송됩니다. 평문으로 로그에 남거나 config entry 이외의 곳에 저장되지 않습니다.
