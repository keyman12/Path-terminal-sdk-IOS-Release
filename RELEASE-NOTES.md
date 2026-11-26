# Path Terminal SDK for iOS — Release Notes

Partner-facing notes for the compiled SDK distributed via the public release
repo (`Path-terminal-sdk-IOS-Release`) as XCFrameworks. Add the release repo
URL in Xcode's package manager; source stays private.

## 2.0.2 — 2026-10-15 (awaiting tag)

**A tip chosen on a Verifone machine with its receipts switched off was not recorded.** The SDK read what the machine took (the total and the tip) only off the receipt it hands back. A machine with receipts switched off hands back none, so the SDK reported the amount the till asked for: the card was debited the tip and the till never knew. Found on a VP100 with the Android SDK on 15 October 2026; the iOS adapter read the receipt the same way. The SDK now reads the payment's own approved total and gratuity when there is no receipt. Nothing changes in the SDK's surface.

## 2.0.1 — 2026-09-08

**A tip chosen on a Clover machine was charged twice.** When the customer picked
a tip on the Clover's own screen, the SDK sent Clover the sale total with the
tip already inside it and the tip beside it as well. Clover adds the two, so a
£5.00 sale with a £1.00 tip charged the card £7.00 while the till recorded
£6.00 — found on a live Flex on 7 September. The SDK now sends the sale amount
on its own with the tip beside it, and reads the amount Clover reports as the
sale amount plus the tip. Any integration that takes tips on Clover should move
to this release before its next tipped sale. Nothing changes in the SDK's
surface.

## 2.0.0 — 2026-09-04

iOS skips 1.8.0 and 1.9.0. Everything the Android SDK shipped in those two
releases lands on iOS in one step here, together with the Clover backend that
headlines Android's 2.0.0. Proven end to end on real hardware — a Clover Flex
and Mini against the Clover sandbox, from an iPad — before this tag was cut.

**Add the `PathCloverAdapter` product to use Clover.** It is a separate product,
like the Verifone adapter, so an integration that never uses Clover carries no
Clover code.

**What the live day taught the SDK (all in this release).** A receipt for a
payment the till just took is built from that payment at once, with no second
trip to the machine. The shop's list of machines is asked for once and kept for
two minutes (asking on every connect earned a rate limit). The two merchant
switches, `allowCredit` and `duplicateWarnings`, can be changed on a connected
adapter and take effect immediately. `resetTerminal()` works without a live
session — a stranded machine will not grant one — finds the machine's own
identity if the till's remembered serial belongs to another machine, recognises
a busy machine as itself, and says plainly whether the machine accepted the
clear, with the reason when it did not. A till that cannot reach Clover to
renew its key keeps using a key that has not yet expired, and a renewal that
never reached Clover is reported as a connection problem, never as a dead
pairing. `CloverTransportError` reads as a sentence wherever it surfaces.

**Known at release.** The bundled sandbox device certificate expires on
2026-10-11 — supply a fresh one through `deviceCaOverridePath` before then, or
update. Production EU and NA need their own device-certificate bundle (the same
override path) and a live shop; pre-authorisation on EU production is
capability-flagged off until proven.

**Clover joins the family (the `v2` branch — the reason 2.0.0 exists).** One
SDK, three backends — the Path emulator, Verifone, and now **Clover (Wi-Fi)**:
an EPOS written against `PathTerminal` switches between them by swapping the
adapter it hands over, and nothing else changes. The new `PathCloverAdapter`
product talks REST Pay Display directly to the machine on the shop's own
network (plain HTTPS to port 12346, trust anchored to Clover's own device
certificate authority, which ships inside the SDK). Mirrored from the Android
2.0.0 line, where it was proven end to end on a Flex and a Mini; the iOS build
is compiled for the iPhone/iPad simulator and covered by 127 unit tests, and
its own live proof on the bench is still to come before this version is
published.

**Signing a shop up is one approval.** The till shows a QR code
(`CloverQrCode`); the shop owner scans it and approves once in their own
browser; the till then holds the shop's own keys in the Keychain — nobody
copies credentials by hand, and the keys refresh themselves (each pair
remembers the app that minted it). The reverse exists too: `forgetMerchant()`
hands the keys back and clears the till. Nothing is stored unless the approval
succeeds, and every way a sign-up can end is named — a staff login that cannot
grant access is told apart from a closed browser.

**A shop with several machines just works.** Attach each terminal by typing
its address — the SDK asks the address which of the shop's machines it is and
adopts the serial. Clover binds a payment to the terminal that took it, so
follow-ons (capture, refund, void) are **routed over the LAN to the owning
machine automatically** — the operator stays where they are, and the borrowed
machine tidies its own screen afterwards (and is left alone if it is busy with
its own customer).

**New operations that arrived with the Clover work, on every backend's
surface:** `credit(request:)` (a standalone refund to a card with no sale
behind it — gated off by default; backends without it refuse rather than
pretend), `resetTerminal()` (clear a stranded machine, checking with the
acquirer first — `TerminalResetResult` says whether money moved), and a
challenges surface — when the bank queries an approved payment,
`TransactionResult.challenge` carries the question and the till decides.
Basket display on Clover is deliberately a no-op for 2.0.0 (Pay Display draws
its own order screen).

**Line items: the customer watches their basket build on the terminal.** New
on `PathTerminal` and every adapter: `showBasket(lines:totalMinor:)` and
`clearBasket()`. Send the whole basket each time — the SDK works out what
changed and keeps the terminal's display in step. A `BasketLine` carries id,
name, quantity, `unitPriceMinor`, `taxMinor` and an optional sku/description,
all amounts in minor units. Prices are GROSS — the price the customer pays —
with `taxMinor` stating the VAT already inside them; `totalMinor` is the till's
own figure and the terminal does no arithmetic of its own. Tax is stated only
when there is some, never asserted as zero. Verifone terminals draw the basket
(the estate must have Verifone's `Terminal.ShowBasketUpdates` enabled) and so
does the Path POS Emulator (firmware 1.7.0+, wire v1.6); every other backend
accepts the calls and quietly does nothing, so a till may call them
unconditionally. A basket update never tears the session down, and an empty
basket opens none.

**Refund with no original sale ("unlinked refund").** Omit
`originalTransactionId` — or pass it blank — and the refund credits whatever
card is presented, linked to nothing. The amount is mandatory and must be
positive. Until now the Verifone backend refused a refund without an original;
this is the standalone credit Verifone's self-assessment tests 3.01–3.03 ask
for. Nothing checks it against an earlier transaction, so gate it in the till
(a supervisor belongs in front of it).

**Transaction recovery on Verifone.** `getTransactionStatus(requestId:)` is now
a real query against the terminal's own records rather than a stub: after a
timeout or a crash, ask what actually happened and branch on the answer. The
PSDK never sees the Path request id, so it returns the terminal's LAST
transaction — check the amount and timestamp before treating it as yours. (The
emulator backend matches the request id exactly.)

**Emulator backend: Cancel no longer fights the transaction it is cancelling.**
On both BLE and Wi-Fi transports a cancel sent during the card wait used to be
refused with an adapter fault (the adapter holds one response slot per command).
A cancel now goes out at once; the waiting transaction resolves as cancelled,
and a real result racing in first still wins.

**Emulator backend: logos that survive the upload.** A photo-like image
inflates under the emulator's run-length encoding and killed the upload
mid-stream on the Pico. Images are now posterized (and, if need be, shrunk)
until they stream like a logo, and long streams are paced for the Pico's flash.
A real logo is untouched.

**Carried from Android 1.8.0** — on iOS `main` since August, never released:
follow-on link tokens (`TransactionResult.linkToken` +
`importTransactionLink`) so a different till can refund, void or settle what
this one took; honest timeouts (`timeout_unconfirmed`, and the Verifone
adapter's `onLateCompletion` for a host that honours an operation after the
till gave up); pacing of host-only follow-ons; and a keepalive that tells the
truth (`getDeviceInfo` pre-flights the device state instead of answering from
the PSDK's cache).

Upgrading: source-compatible. The two new adapter methods have do-nothing
defaults, so custom adapters compile unchanged. One behaviour change to
notice: `refund()` with no original now runs (as an unlinked refund) instead
of throwing a validation error.

## 1.7.1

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
