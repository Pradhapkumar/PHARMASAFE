# PharmaSafe Mobile

Flutter field-operations client for **PharmaSafe Intelligence**, built with Riverpod, GoRouter, Dio, and `mobile_scanner`.

## Features

- Live QR & barcode batch verification (`/scanner`, `/scan-result`)
- Batch journey inspection & supply-chain tracking (`/batch/:id`, `/supply-chain`, `/search`)
- Point-of-sale dispensing guard (`/pos-sale`)
- Delivery tracking & reverse-return creation (`/delivery-tracking`, `/return-create`)
- Disposal workflow & Dead Batch Registry alerts (`/disposal-workflow`, `/dead-batches`, `/alerts`)

## Setup & Running

```bash
flutter pub get
flutter run
```

### API Host Configuration

Update `AppConstants.defaultHost` in [lib/core/constants.dart](lib/core/constants.dart) depending on your target environment:

- **Cloud (Render)**: `pharmasafe-2.onrender.com` (uses HTTPS)
- **Android Emulator**: `10.0.2.2:8000`
- **Physical Device via USB (`adb reverse tcp:8000 tcp:8000`)**: `127.0.0.1:8000`

> Note: Local HTTP (`10.0.2.2` / `127.0.0.1`) requires cleartext traffic permissions in debug builds only.
