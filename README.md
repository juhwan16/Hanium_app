# Hanium Safety Monitoring App

Wi‑Fi CSI 기반 센서 신호를 활용해 보호자가 어르신의 상태를 확인하고 위험 알림에 대응할 수 있도록 만든 **Flutter 프로토타입**입니다.

> 이 저장소는 시연·개발 목적의 앱과 로컬 mock 서버를 포함합니다. 실제 의료·안전 판단 시스템으로 검증된 제품이 아니며, CSI 모델의 정확도 평가 결과를 주장하지 않습니다.

## What it demonstrates

- 보호자 / 피보호자 화면 흐름
- 집 평면도 위의 위치·자세·위험 상태 표시
- WebSocket 기반 상태 갱신과 위험 알림 흐름
- Jetson edge client가 보낼 수 있는 `/sensor/update` JSON 계약
- Firebase Cloud Messaging(FCM) 기반 푸시 알림 연동 구조
- 실제 장비가 없어도 확인 가능한 mock 시나리오와 관리자 화면

## Architecture

```text
Wi‑Fi CSI sensor nodes
        ↓
Jetson edge / CSI processing
        ↓  status JSON
Local API & WebSocket server
        ↓
Flutter guardian / care-recipient app
        ↓
Optional FCM push notification
```

Jetson 측 CSI 수집·검증 코드는 [Hanium_jetson](https://github.com/juhwan16/Hanium_jetson)에서 별도로 관리합니다.

## Tech stack

- **App:** Flutter / Dart
- **Realtime:** WebSocket, HTTP
- **Notifications:** Firebase Messaging
- **Development server:** Node.js mock server
- **Edge integration:** Jetson-compatible JSON client contract

## Run locally

### 1. Start the development server

```powershell
cd server
.\run_mock_server_node.cmd
```

### 2. Run the Flutter app

```powershell
flutter pub get
flutter run --dart-define=SERVER_URL=http://10.0.2.2:8000
```

For a physical device or another machine, pass its reachable server URL through `SERVER_URL`.

## Current scope

- The app and mock-server flow are implemented for development and demos.
- The repository provides an integration path for Jetson/CSI outputs, but a trained CSI model and its validation dataset are **not** included here.
- Firebase service-account credentials and local environment files must stay outside the repository.

## Privacy & security notes

- Do not commit FCM service-account JSON, API keys, device tokens, addresses, phone numbers, or captured sensor data.
- Use synthetic or consented data only for demos.
- Before any real deployment, define authentication, access control, retention, and encryption requirements.

## Related repositories

- [Hanium_jetson](https://github.com/juhwan16/Hanium_jetson) — CSI receiver, capture validation, and edge-pipeline scaffolding
- [Hanium_fastApi](https://github.com/juhwan16/Hanium_fastApi) — early FastAPI/FCM experiment

## Repository status

Actively developed prototype. The README intentionally distinguishes implemented demo/integration features from future model validation work.