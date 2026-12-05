# Credential and Presentation Format (Draft v1)

This draft defines the credential and QR presentation structure for Channel i Wallet and Digi Pravesh 2.0. It follows the assignment's SD-JWT, selective disclosure, device key-binding, 30-second QR refresh, and offline-verification requirements. OAuth paths marked as derived remain subject to validation against the actual wallet OAuth response; see [proposal.md](proposal.md).

## 1. Credential format

Each credential is an issuer-signed SD-JWT. Student, Faculty/Staff, and Residence are separate credential types. The issuer creates one credential per enrolled device because each credential is bound to that device's public key.

### 1.1 Signed JWT contents

The issuer-signed JWT contains:

| Field | Purpose |
|---|---|
| `iss` | Identifies the Channel i Wallet issuer. |
| `iat`, `exp` | Record issuance and expiration. These validity times are always visible credential metadata, not separately disclosed claims. The proposed lifetime is 30 days; the issuer renews only while the person's relevant Channel i status remains valid. |
| `cnf.jwk` | Carries the device's P-256 public key used to verify holder key-binding proofs. The private key never leaves the device. |
| `status.status_list.uri`, `status.status_list.idx` | Identify the signed Token Status List and this credential's status index. |
| `_sd_alg` | Sets the disclosure digest algorithm to `sha-256`. |
| `_sd` | Contains the issuer-signed digests for selectively disclosable claims. |

The JOSE header uses `alg: ES256` and the issuer signing key's `kid`. AWS KMS returns ECDSA signatures as DER, while JWS ES256 requires a 64-byte `R || S` signature; the issuer must use a maintained JOSE library/adapter for this encoding. This project does not add a separate `vct` credential-type identifier. The verifier interprets a presentation using the disclosed role and the claims requested by the amenity policy. A Residence credential may belong to someone whose role is Student, so role alone does not distinguish those cases; the policy also checks for requested residence claims, such as `hostel_name`.

For storage, each credential keeps its assigned status-list index, while the database stores a `CredentialRevocation` row only after that credential is revoked. The published compressed bitstring still contains a slot for every credential: `0` means unrevoked and `1` means revoked. The verifier checks the credential's index in that bitstring.

### 1.2 Selectively disclosed claims

Each claim listed below is a separate SD-JWT disclosure, so the holder can reveal only the claims requested by the amenity policy and confirmed on the consent screen. Each disclosure uses a fresh cryptographically secure random salt of at least 128 bits and a SHA-256 digest. Credential validity is represented by the always-visible `iat` and `exp` metadata above.

| Credential type | Claims |
|---|---|
| Student | `role`, `degree`, `branch`, `department`, `current_year`, `enrolment_number`, `photo_hash` |
| Faculty/Staff | `role`, `department`, `designation`, `photo_hash` |
| Residence | `hostel_name`, `room_number`, `photo_hash` |

`photo_hash` is Base64URL (without padding) of SHA-256 over the original encoded image-file bytes returned by the selected Channel i photo source. The image itself is not placed in the credential or QR. The verifier checks the cached original bytes against this hash before resizing the photo for display. The issuer and verifier must use the same source bytes; old photo versions remain available while unexpired credentials refer to their hashes.

The source paths for some claims are inferred from the OAuth example and existing model paths. They will be validated during development before issuance is implemented.

## 2. Presentation format

The wallet presents an **SD-JWT+KB**: the issuer-signed JWT, only the holder-selected disclosures, and a Key Binding JWT signed by the device's non-exportable P-256 private key.

Conceptually, the QR payload uses the RFC 9901 compact serialization:

```text
<issuer-signed-JWT>~<disclosure-1>~...~<disclosure-N>~<key-binding-JWT>
```

The Key Binding JWT contains:

| Claim | Purpose |
|---|---|
| `sd_hash` | Binds the holder signature to this exact issuer JWT and selected disclosures. |
| `nonce` | A fresh, random, per-presentation identifier required by SD-JWT+KB. It distinguishes generated proofs and lets a verifier reject the same proof if scanned again; it is not the time value. |
| `aud` | Identifies the intended verifier application. Its value comes from the shared `VERIFIER_AUDIENCE` environment/build setting and is the same for all Digi Pravesh gatekeepers; amenity-specific access is handled by the verifier's policy. |
| `iat` | Records the QR/proof generation time. The verifier uses this timestamp for the 30-second freshness check, with the stated clock-skew allowance. |

The verifier checks the Key Binding JWT signature using `cnf.jwk` from the credential, verifies `sd_hash`, checks the audience and nonce, and enforces freshness. The wallet sets `iat` to the time it generates the QR and creates a fresh random `nonce` for each proof. The QR refresh interval is read from app environment/build configuration as `QR_REFRESH_INTERVAL_SECONDS`, set to 30 seconds initially, and can be changed without changing the presentation format. The verifier keeps a local cache of recently used nonces to reject an identical presentation scanned again on that device.

For the time-based MVP, the proposed freshness rule is to accept proofs no more than 30 seconds old, with up to 30 seconds of future clock skew. This rejects a two-minute-old screenshot. It does not prevent a copied QR from being replayed on another offline verifier within the short acceptance window; challenge-response is the assignment's later brownie feature.

## 3. Verification order

Digi Pravesh 2.0 will apply the assignment's checks in this order:

1. Verify the issuer signature using the credential's `kid` and a trusted cached JWKS.
2. Verify each revealed disclosure against its signed digest.
3. Verify the holder Key Binding JWT using the public key in `cnf.jwk` and verify `sd_hash`.
4. Check audience, nonce reuse, proof freshness, and credential expiry.
5. Check the credential's status index against a valid signed, cached Token Status List.
6. Apply the amenity policy and continue to the appropriate entry or visitor flow.
