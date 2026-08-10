# Path Terminal SDK for iOS — Release Notes

Partner-facing notes for the compiled SDK distributed via the public release
repo (`Path-terminal-sdk-IOS-Release`) as XCFrameworks. Add the release repo
URL in Xcode's package manager; source stays private.

## 1.7.1 — current

Verifone terminals only. Nothing changes for the Path POS Emulator backends.
Version numbers 1.6.0 and 1.7.0 were never released for iOS — 1.7.1 aligns the
iOS SDK with the Android and Windows family, and all three carry the same
behaviour.

**The amounts you get back are now the terminal's, not your own request.**
Every figure on a completed sale used to be the base plus whatever tip the POS
asked for. That is only right when the terminal changes nothing — and a
customer who adds a tip on the terminal's own screen changes it. The card was
debited more than the result reported, and the books came up short by the tip.
`TransactionResult` now carries what the terminal says it took, read off the
receipt it hands back. Where the terminal gives no figure, the request is still
used as the fallback. (The tip is clamped into the charged total without ever
throwing — a terminal printing a refund total as "-5.00" gives a wrong-ish
number at worst, never an exception mid-payment.)

**Tips are the terminal's screen now, not a menu we render.** A sale sent with
`promptForTip` and no gratuity lets the terminal run its own tip flow — its
percentages, its "Other" keypad, its "No tip" — which is the flow customers
already know. Those options are terminal configuration (VHQ:
`Merchant.TipEnabled`, `TipPercentages`, `TipCustomOptionEnabled`) and cannot
be set per sale by a POS. The SDK's own preset menu is still there for
emulators and terminals without a tip screen: set `terminalTipScreen: false`.

**"No tip" can now mean no tip.** With no tip and no service charge there is
nothing to send, so the terminal would ask anyway — the long-standing "why does
it ask when I said no tip" complaint. `sendZeroGratuity: true` sends an
explicit zero and the terminal stays quiet. Proven on a VP100/VG100 (via the
shared adapter behaviour); off by default, so turn it on once a zero-tip sale
completes on your own estate.

**The payment-type menu before every sale is gone.** Terminals were stopping on
a four-way choice — Card or Mobile / Manual / Mail Order / Phone Order — because
our request offered manual key-entry on every transaction. Card-present methods
only now (chip, contactless card, contactless phone, magstripe), so there is
nothing to choose and the terminal goes straight to "present your card". This
takes a step out of every sale *and* every refund. Manual key-entry is still
available for estates that need it: `allowKeyedEntry: true`.

**Opt-in capture of the PSDK's internal diagnostic log to a file** —
`VerifoneTerminalConfig(psdkLogging: PsdkLogging(filePath:))`. This is the
evidence Verifone's PSDK self-assessment reviews; off-device integrations
write no PSDK log without it. **Off by default: existing integrations that
don't set it are unchanged.** (Size cap is in KiB — the PSDK's unit.)

All of it is source-compatible: recompile against 1.7.1 as usual when bumping.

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
