# Digi Pravesh 2.0 — Existing Repository Inventory (Draft)

This draft records what the project can retain, what must change, and what must be added to the current Digi Pravesh Flutter app and Omniport backend. It is based on the repository branches and files listed under [Sources](#sources), the local project notes in `learn/old.md`, and the decisions in [proposal.md](proposal.md), [credential-and-presentation-format.md](credential-and-presentation-format.md), and [threat-model.md](threat-model.md).

The Flutter repository's `main` branch is the app baseline. For the backend, this inventory uses `dev`, which contains the app endpoints; its default `master` branch is a minimal skeleton. This is a planning inventory, not a claim that the proposed credential features already exist.

## 1. Flutter app — `Digi_Pravesh_Flutter`

### Keep

- The combined Gatekeeper and Admin app, including amenity selection/context and the existing responsive mobile/tablet layouts.
- Resident and visitor entry/exit journeys, including visitor purpose and host details.
- Admin log browsing, filtering, occupancy display, and CSV export as product capabilities.
- Existing navigation, reusable UI components, and scanner dependency where suitable. `mobile_scanner` already provides QR scanning.
- Secure local storage for app session material. Keep this separate from the new holder signing key: a stored bearer token is not a non-exportable P-256 key.

### Change

- Replace the `student:<identifier>` QR parser and online identity lookup with SD-JWT presentation scanning and local verification through the shared `credential_core` package.
- Replace the assumption that every scan needs a live Channel i/backend lookup. The verifier should use cached issuer keys, status data, and amenity policy while offline, then synchronize its logs and trust updates when connected.
- Change the scanned-identity display to show only claims required by the selected amenity policy and approved by the holder. Keep the existing resident/visitor decision only where verified claims and policy support it.
- Rework the entry/exit API calls to submit a result derived from a verified presentation, not treat an identifier or client-supplied mapping as proof of identity. Preserve visit continuity so an exit closes the corresponding open visit.
- Replace or adapt the current WebView OAuth flow where required by the approved system-browser OAuth flow. Keep Digi Pravesh Admin/Gatekeeper authorization distinct from wallet-holder credential enrollment.
- Review logging of API URLs, response bodies, and visit mappings. The current Flutter API services log request URLs, responses, or user mappings; remove personal credential data from diagnostic logs.
- Add state/dependency wiring with Riverpod and share credential-format/verification code through `credential_core`; the existing app currently uses direct static API services and StatefulWidgets, and does not declare Riverpod.

### Add

- Presentation verification: issuer signature and `kid`, SD-JWT disclosure hashes, holder key-binding proof and `sd_hash`, `aud`, `iat` freshness (which rejects replayed QRs), credential expiry, and Status List state.
- Offline cache and synchronization for trusted issuer keys, emergency revoked-key updates, Status Lists, amenity policies, and queued visit events. Apply the configured freshness rules and fail-closed behavior from the proposal.
- A clear verification result that names the failure reason and reveals only the minimum claims needed by the relevant gate flow.
- Device registration/sync acknowledgement for issuer-key rollover and emergency updates; identify the active verifier device to the backend.
- Test-vector-based checks using the same shared `credential_core` implementation as the wallet.

## 2. Omniport backend — `omniport-app-digi-pravesh` (`dev` branch)

### Keep

- The Django REST app boundary and the existing amenity-scoped Admin and Gatekeeper concepts and permissions.
- Django admin as the only planned MVP surface for designated central operators to write `AmenityMembership`: search by institutional employee ID, resolve it through an approved Omniport/Channel i directory lookup to the stable OAuth subject, create the DigiPravesh `Person` if needed, then create or deactivate the amenity-scoped Admin/Gatekeeper membership. Verifier/mobile APIs are read-only for memberships, and direct production database writes are restricted to controlled operations. The first operator requires controlled bootstrap, and the employee-ID-to-OAuth-subject lookup must be confirmed.
- The functional entry, exit, log, occupancy, and residence-check capabilities exposed by `http_urls.py`.
- Existing resident/visitor visit semantics: prevent duplicate open visits, record purpose/host for visitors, and retain enough information to pair entry with exit.
- Preserve both verifier-device and authenticated staff-session attribution on visit and scan records; resolve the responsible staff person and role through the session's amenity membership.
- Redis-backed recent/current/completed log behavior where it remains useful for fast occupancy and open-visit lookups.
- The existing Channel i integration as a source of authoritative person data for issuer enrollment and credential renewal.

### Change

- Stop using a QR-supplied person identifier followed by `get_user()` as the verifier's identity check. The current `views/user.py` and `views/log.py` fetch a person from Channel i; the new verifier must validate the signed presentation locally, including when offline.
- Change entry/exit APIs so the server receives a verifier-authenticated event and the minimum accepted claims/event fields. Do not trust a client-supplied `mapping` as proof that the credential passed verification. Define how offline queued events are authenticated, deduplicated, ordered, and reconciled before implementation.
- Preserve the current log/reporting features, but review stored/exported personal fields (name, branch, gender, role, host, visitor residence, purpose, and IDs). Retain only fields required for operations and assignment evaluation; avoid copying the full credential into logs.
- Replace free-text amenity strings with a proper amenity model/foreign key as identified in `learn/old.md`; preserve stable amenity identifiers for policy and `aud` configuration.
- Preserve the verifier staff sign-in sequence: use Channel i OAuth to authenticate, map the returned identity to DigiPravesh `Person`, check the person's amenity-scoped Admin or Gatekeeper assignment, then issue a separate DigiPravesh app-session token for later API requests. Keep wallet-holder OAuth enrollment separate from verifier staff authorization. Replace the current WebView flow with the approved system-browser OAuth flow while preserving this authentication/authorization sequence.
- Harden the existing gatekeeper/admin app-token lifecycle: issue revocable DigiPravesh sessions tied to the authorized amenity membership, with `expires_at` set exactly 12 hours after creation and no inactivity timeout; store only a token hash on the server and keep the returned token in Flutter secure storage. A fresh sign-in creates a new session token. On each request, validate the app session and confirm the membership is still active and authorized for that action. Do not use the Channel i OAuth access token as the verifier API bearer token.
- Update `user_details.py` mapping for credential issuance. Its current single `user_type` result (UG/PG/Staff) and exception-driven attribute access do not resolve the agreed Student, Faculty/Staff, and Residence credentials or multi-role rules. Multi-role handling is decided in the proposal: each eligible role gives its own credential, including two Faculty/Staff credentials for a person who is both FacultyMember and NonTeachingStaff.

### Add

- Credential issuer endpoints and jobs: OAuth enrollment, verified claim retrieval, Student/Faculty-Staff/Residence SD-JWT issuance and renewal, per-device holder public-key binding, eligibility checks, and device revocation/re-enrollment.
- An issuer ES256 signing integration backed by AWS KMS, with public-key JWKS publication, audit events, planned rollover, and the authenticated emergency revoked-`kid` update path described in the proposal and threat model.
- Status List generation and publication, credential-to-status-index tracking, admin revocation, and periodic renewal/sync support.
- Registered verifier-device records and authenticated sync acknowledgements for JWKS and emergency key updates; report devices that have not synced so the admin can follow up.
- Amenity policy configuration describing required claims, resident/visitor rules, and the stable verifier audience value shared with wallet configuration.
- An authenticated path to synchronize offline entry/exit events and update occupancy consistently after reconnect.
- The user-facing device-management/revocation flow described in the proposal, plus an issuer/admin workflow for reviewing enrollment and handling device/key incidents.

## 3. Cross-repository integration boundary

| Area | Existing behavior | Planned boundary |
|---|---|---|
| Holder identity | QR carries a static identifier; backend fetches profile data online. | Wallet presents a holder-bound SD-JWT presentation; verifier validates it locally. |
| Visit records | Flutter sends IDs and a serialized mapping to backend entry/exit endpoints. | Verifier sends a minimal, authenticated visit event; offline events queue and sync. |
| Issuance | Backend reads Channel i data during lookup. | Backend becomes the issuer and renews per-device credentials while eligibility remains valid. |
| Trust data | Online backend lookup supplies current profile data. | Verifier caches JWKS, signed Status Lists, policy, and emergency revoked-key state with configured freshness limits. |
| Shared code | No shared credential package in the existing Flutter app. | Wallet and verifier call `credential_core` for format encoding/decoding and verification rules. |

## 4. Items to confirm while implementing

- Final OAuth response fields and exact paths, particularly the derived fields documented in the proposal; validate against an approved OAuth response.
- The complete Omniport role catalog and its active-status values (multi-role handling itself is decided in the proposal).
- Exact offline event payload, verifier-device authentication, duplicate handling, and conflict behavior when several devices record visit changes offline.
- The minimum visit/log fields that must remain for current admin reports and CSV exports.
- Whether amenity policies and verifier audience values are configured in the backend, build environment, or both, and how the active policy reaches offline devices.
- How existing Redis data and open visits are migrated or kept compatible during rollout.

## Sources

- Flutter app repository, `main`: [Verkan39/Digi_Pravesh_Flutter](https://github.com/Verkan39/Digi_Pravesh_Flutter). Relevant files include `lib/src/components/qr_scanner.dart`, `lib/src/services/api/user_api.dart`, `lib/src/services/api/admin_api.dart`, `lib/src/services/api/auth_api.dart`, `lib/src/services/storage/secure_storage.dart`, `lib/src/models/user_visit.dart`, and `pubspec.yaml`.
- Omniport backend, `dev`: [Verkan39/omniport-app-digi-pravesh/tree/dev](https://github.com/Verkan39/omniport-app-digi-pravesh/tree/dev). Relevant files include `http_urls.py`, `views/user.py`, `views/log.py`, `views/auth.py`, `views/check_residence.py`, `utils/user_details.py`, `models/admin.py`, `models/gatekeeper.py`, and `redisdb/`.
- Local analysis notes: `learn/old.md`.
- Agreed project design: [proposal.md](proposal.md), [credential-and-presentation-format.md](credential-and-presentation-format.md), and [threat-model.md](threat-model.md).
