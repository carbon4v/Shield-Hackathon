# opulOS Shield — PART 9: Verified Communication (native iOS, credit-safe steps)

> **READ FIRST — HOW TO RUN THIS PROMPT**
> Split into independent STEPS. Run ONE step per message. After each step, STOP,
> confirm it builds and the existing app still works, then paste the next step in
> a NEW message. Do NOT auto-continue. Each step is self-contained: if credits run
> out, whatever finished still works. NEVER leave a step half-done — if you can't
> finish it fully, revert it so the app stays in its last working state.

> **CONTEXT (applies to every step):** opulOS Shield is a WORKING SwiftUI iOS app.
> Existing & functional: tabs (Verify, Check Message, Contacts); SwiftData
> `TrustedContact`; RFC 6238 TOTP engine; SMS verification; on-device Foundation
> Models scam analysis; App Intents/Siri/Share/Widget; layered auth
> (callback-primary, Face ID, HMAC shared-secret challenge). This part ADDS
> verified communication, preferring NATIVE iOS frameworks throughout.

> **NATIVE-FIRST PRINCIPLE:** Use Apple-native frameworks wherever possible —
> Secure Enclave (`SecKeyCreateRandomKey` + `kSecAttrTokenIDSecureEnclave`),
> CryptoKit, CloudKit, CoreLocation, MultipeerConnectivity, LocalAuthentication,
> NearbyInteraction. No third-party crypto, networking, or backend.

> **RULES EVERY STEP:**
> - DO NOT modify, rename, refactor, or delete any existing file, type, view,
>   model, or function. ADD new files only. Reuse existing logic by CALLING it.
> - The existing HMAC shared-secret handshake MUST remain working as the fallback
>   verifier. New crypto is added ALONGSIDE it, never replacing it.
> - End every step by confirming ALL existing flows still work. If anything broke,
>   revert this step.
> - Each step must leave the app fully working and buildable on its own.

---

## STEP 1 — OTP gate before verification (alone, then STOP)

Add `Services/VerifiedHandshake.swift`. In the EXISTING Verify tab, for a known
contact, add a two-step flow:
1. OTP: the other user reads back / enters the current rotating code (reuse
   EXISTING TOTP). Proceed ONLY if it matches — proves their app is open now.
2. Placeholder "Proceeding to secure check…" (no crypto yet).
Use the EXISTING shield-check animation for the OTP result. Confirm existing flows
unaffected. Build, run, verify. STOP.

## STEP 2 — Wire existing HMAC crypto after the OTP gate (alone, then STOP)

After OTP passes, automatically run the EXISTING HMAC shared-secret challenge.
Verified only if BOTH OTP and crypto pass. Use existing shield-check animation for
the combined result. Reuse existing crypto as-is. Confirm existing flows
unaffected. Build, run, verify. STOP.

## STEP 3 — Secure Enclave key verifier (NATIVE, added alongside HMAC) (alone, then STOP)

Add `Services/SecureEnclaveVerifier.swift`. This is a NATIVE, hardware-backed
verifier added as an ALTERNATE to the HMAC one — do NOT remove or change HMAC.
- On first run, generate a device key pair INSIDE the Secure Enclave
  (`SecKeyCreateRandomKey` with `kSecAttrTokenIDSecureEnclave`). Private key never
  leaves the chip. Store/reference via Keychain.
- Verification: challenger sends a random nonce → responder signs it with its
  Secure-Enclave private key → challenger verifies the signature against the
  responder's stored PUBLIC key. Only that physical device can produce a valid
  signature.
- Public-key exchange for now: via the EXISTING QR pairing channel (store the
  contact's public key on `TrustedContact` via a NEW field added in an extension —
  do not modify the existing model file).
- Add a per-contact flag for which verifier is active; default remains HMAC, with
  Secure Enclave used when a public key is present. HMAC stays the fallback.
- Real device only (Secure Enclave is unavailable in Simulator — guard + notice).
Confirm existing flows unaffected. Build, run, verify on a real device. STOP.

## STEP 4 — CloudKit distance pairing (NATIVE, works with no physical contact) (alone, then STOP)

Add `Services/CloudPairing.swift` using CloudKit (no custom server). Lets two
distant Shield users exchange PUBLIC keys without being physically together.
- Use a CloudKit shared record (or shared zone) between the two iCloud users to
  exchange ONLY public keys + display name. Private keys NEVER leave their device.
- After exchange, both store each other's public key on the local `TrustedContact`
  (via the extension field from Step 3) and can verify at ANY distance using the
  Step 3 Secure Enclave verifier.
- Public keys are safe to share; nothing secret transits. Add the comment.
- Keep QR pairing (Step 3) working too — CloudKit is the additive distance option.
Confirm existing flows unaffected. Build, run, verify. STOP.

## STEP 5 — Location as a supporting signal (alone, then STOP)

Additive. If both users granted CoreLocation (opt-in), display a coarse "location
consistent / mismatch" line beside the verification result. Supporting signal
only, never sole proof, never blocks verification, compared on-device, never
stored or uploaded. Add the comment. Confirm existing flows unaffected. Build,
run, verify. STOP.

## STEP 6 — In-app proximity connection via MultipeerConnectivity (alone, then STOP)

New files/target only. Establish a device-to-device MultipeerConnectivity
connection between two nearby Shield users (no server, no VoIP certs, no WebRTC).
For THIS step, just connect and exchange a hello over the data channel; show
connection state on a new additive screen. Confirm existing flows unaffected.
Build, run, verify on two devices. STOP.

## STEP 7 — Auto-verify on connect + Open mode (alone, then STOP)

When the MultipeerConnectivity connection opens, AUTOMATICALLY run verification
(Secure Enclave if public keys present, else HMAC) over the data channel. Show
"Verified" / "Not verified" for the session with the shield-check animation. This
is **Open mode**. A device without valid keys must visibly fail. Confirm existing
flows unaffected. Build, run, verify. STOP.

## STEP 8 — Strict mode + security setting (alone, then STOP)

Add a per-user security-mode setting (UserDefaults; additive settings section):
- **Open:** connect regardless, show verified/not (Step 7).
- **Strict:** connection only completes if verified; otherwise refuse.
Confirm existing flows unaffected. Build, run, verify. STOP.

---

## EXPLICITLY EXCLUDED (never build here)
- No photo/selfie verification (static images are trivially deepfaked).
- No live carrier-call interception (impossible on iOS).
- No WebRTC / full VoIP / PushKit (roadmap — long-distance calling).
- No third-party crypto/networking libraries (native only).

## NATIVE FRAMEWORKS USED (for the pitch)
Secure Enclave (hardware key storage) · CryptoKit · CloudKit (serverless distance
pairing) · CoreLocation (supporting signal) · MultipeerConnectivity (proximity
connection) · LocalAuthentication (Face ID) · on-device Foundation Models.

## PRIORITY IF CREDITS GET TIGHT
Steps 1–2 highest value (OTP→crypto, reuses what you have). Step 3 (Secure Enclave)
and Step 4 (CloudKit distance pairing) are the strong NATIVE differentiators — do
these next if time allows. Step 5 is a quick add. Steps 6–8 (proximity verified
connection) are flashier but bigger — only if everything above is solid. Each step
stands alone; stopping after any completed step leaves a working app.
