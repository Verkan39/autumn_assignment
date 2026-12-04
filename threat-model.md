# Threat Model (Draft v1)

This draft covers the MVP threats named in the Channel i Wallet and Digi Pravesh 2.0 assignment. It describes the planned controls and their limits for review. It assumes the issuer, wallet, and verifier use the shared credential format and verification rules as in [`credential-and-presentation-format.md`](credential-and-presentation-format.md).

## Assets and trust boundaries

- **Credential claims:** role, student or staff attributes, residence details, validity, and photo hash.
- **Holder key:** the P-256 private key used to prove that a presentation comes from the enrolled device.
- **Issuer signing key:** signs credentials and Status Lists; compromise can undermine trust in newly issued credentials and status data.
- **Verifier state:** trusted issuer keys, cached Status Lists and amenity policies, and locally recorded presentation nonces and entry logs.
- **Boundaries:** Channel i/OAuth to the issuer; issuer to wallet; wallet QR to gatekeeper; verifier to local storage; and offline verifier to later synchronization.

## Threats and planned mitigations

| Threat | Planned mitigation | Residual risk / limitation |
|---|---|---|
| **Forged credential** | Digi Pravesh verifies the issuer's ES256 signature using a trusted, cached JWKS and an allowlist of expected algorithms. Unknown issuers or key IDs are rejected. Planned key rollover follows the staged procedure below. | A verifier offline during key rotation may not know a new key until it syncs. Trust also depends on secure issuer-key management. |
| **Modified claim or disclosure** | Each disclosed claim is checked against its salted digest in the issuer-signed SD-JWT. The holder's Key Binding JWT also contains `sd_hash`, binding the proof to the exact credential and selected disclosures. Any changed value or disclosure fails verification. | This does not protect claims that the issuer itself signed incorrectly. |
| **Screenshot or recorded QR replayed later** | The Key Binding JWT's signed `iat` records QR generation time. The verifier rejects proofs older than the configured maximum age (proposed 30 seconds) and applies a small future-clock allowance. The QR refresh interval is configurable and initially 30 seconds. A local cache rejects a nonce already accepted by that verifier. | A copied QR may still be accepted during its short freshness window. Offline gatekeepers cannot share nonce records, so the same QR may be accepted once on multiple devices. A two-minute-old QR is rejected by the freshness check. |
| **Credential copied to another phone** | Each credential is bound through `cnf.jwk` to the enrolled phone's P-256 public key. The private key is generated as non-exportable in Android Keystore or Apple Secure Enclave. The verifier requires a valid holder Key Binding JWT signed by the matching private key. On Android, query the key's security level and record whether it is hardware-backed. | Android Keystore can use secure hardware when the device supports the required key configuration; otherwise the key may be software-backed. For the MVP, accept a Keystore-managed non-exportable key either way, while documenting its security level. A copied credential alone is insufficient, but a compromised OS or unlocked device could still enable key use. |
| **Stolen unlocked phone** | Require biometric or device-PIN authentication before each presentation; block screenshots on the QR screen; hide sensitive content in app-switcher previews and notifications. The user can revoke a lost device through the web flow, after which the issuer marks its credentials revoked and updates the Status List. | An attacker who can use the already-unlocked device or bypass its local protections may present credentials until the device is revoked and a verifier receives the updated Status List. |
| **Revoked credential used at an offline verifier** | The verifier checks the credential's index against a signed, cached Token Status List and displays time since its last successful sync. It attempts a background sync every three hours (`STATUS_LIST_SYNC_INTERVAL_HOURS=3`) and accepts the cached list for up to 24 hours after a successful sync (`STATUS_LIST_MAX_OFFLINE_AGE_HOURS=24`, also expressed through the token's `ttl`). This profile omits the optional `exp` claim; after the 24-hour limit, verification fails closed until sync succeeds. | While offline, the verifier cannot learn about revocations made after its last sync. A revoked credential may still be accepted during the 24-hour freshness window. |
| **Malicious verifier asks for or collects excess data** | Amenity policies request only the claims needed for that flow. Before every presentation, the wallet shows the requested fields with human-readable labels and requires holder confirmation; a local history records the fields and verifier when known. | The holder can decline, but if they approve disclosure, the verifier can copy or retain the revealed data. The wallet cannot technically prevent misuse after disclosure. |
| **Compromised issuer signing key** | Keep the issuer private key in AWS KMS, out of the database and Git; restrict and audit signing access. On suspected compromise, stop signing with that key, create a replacement, remove the compromised public JWK from JWKS, and publish a revoked-`kid` update through the authenticated issuer HTTPS API. Gatekeepers reject any credential using a revoked `kid`, even if its public key remains in local cache. | Removing a key from the live JWKS does not update an offline verifier's cached copy. Each gatekeeper must fetch and persist the API update; until then, an offline device may trust the compromised key. This assumes the issuer server and TLS trust remain intact. Short credential lifetimes limit exposure but do not eliminate it. |

## Issuer signing-key custody

- Generate and use the production issuer signing key through AWS KMS as an HSM-backed `ECC_NIST_P256` key with `ECDSA_SHA_256`. The issuer backend calls the KMS signing operation; private-key material is not placed in environment variables, the database, or Git.
- Give the issuer's AWS service identity permission to sign only with the active key. Restrict key creation, rotation, disabling, and destruction to authorized key administrators; require the planned admin approval for cutover.
- Keep development, test-vector, and production keys separate. Publish only public keys through JWKS.
- Audit signing requests and key lifecycle events by key ID, actor/service identity, time, action, and outcome. Keep personal credential claims and private-key material out of those logs.
- Configure the AWS region, service identity, IAM roles, availability/recovery behavior, and audit retention during deployment.

## Issuer signing-key rollover

### Planned rotation

1. Generate `K2` in the protected signing service, assign a new `kid`, and audit the key event.
2. Add `K2`'s public JWK to JWKS over HTTPS while `K1` remains active. Allow 48 hours for gatekeepers to sync. Each installation acknowledges through an authenticated API only after verifying and durably storing the expected `kid` and key thumbprint.
3. After 48 hours, if any active registered device has not acknowledged, keep `K1` active and email the device IDs, amenities, and last-sync times to the official issuer mailbox in `ISSUER_ALERT_EMAIL`. Rotation waits an authorised admin approval hereafter.
4. Once an authorized admin approves, sign new credentials with `K2`. Stop signing with `K1`, but keep its public key in JWKS and old credentials in wallets until all `K1` credentials expire. Then remove `K1` from JWKS and disable/destroy its private key after the rollback and audit period.

**Offline limit:** an unacknowledged gatekeeper can verify unexpired `K1` credentials during the overlap, but cannot verify `K2` credentials until it syncs. The API must bind acknowledgements to registered devices and the expected `kid`/thumbprint; an alert does not itself make a device ready.

### Emergency rotation after suspected compromise

1. Immediately disable the compromised signer, preserve audit evidence, and create a replacement key with a new `kid` in a clean environment.
2. Remove the compromised JWK from JWKS and publish a revoked-`kid` update through the authenticated issuer HTTPS API. Gatekeepers sync, persist the update, reject that `kid` even if its key remains cached, and acknowledge receipt. A Status List alone cannot reliably cover credentials an attacker fabricated with the compromised key. This relies on the issuer server and TLS trust remaining intact.
3. The API reports devices that have not synced. The issuer admin follows up and ensures each unacknowledged device is taken out of gate service until it syncs the update or is formally retired. An offline device may otherwise continue accepting credentials signed by the compromised key; it cannot be disabled remotely. The current design relies on this admin response and does not set an automatic maximum-age cutoff for cached issuer-key trust.
