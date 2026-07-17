# Path Terminal SDK for iOS — Release Notes

Partner-facing notes for the compiled SDK distributed via the public release
repo (`Path-terminal-sdk-IOS-Release`) as XCFrameworks. Add the release repo
URL in Xcode's package manager; source stays private.

## 1.5.0 — 2026-07-17

First compiled (XCFramework) release — replaces the earlier source install.

- Full transaction set: sale (with tipping), refund, void, cancel, receipts.
- Pre-authorization flow: authorize now, capture or release later.
- Customer-display idle branding: push your merchant logo to the terminal.
- Connect-time login handshake (wire protocol v1.3).
- Backends included: Path POS Emulator over Wi-Fi/IP or Bluetooth, and
  Verifone terminals (Verifone PSDK bundled; device builds — the Verifone
  frameworks ship iOS device slices only).
- Products: `PathTerminalSDK`, `PathEmulatorAdapter`, `PathVerifonePSDKAdapter`,
  `PathDiagnostics`, `PathCoreModels`.
