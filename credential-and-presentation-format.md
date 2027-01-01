# Credential and Presentation Format (Draft v1)

This draft defines the credential and QR presentation structure for Channel i Wallet and Digi Pravesh 2.0. It follows the assignment's SD-JWT, selective disclosure, device key-binding, 30-second QR refresh, and offline-verification requirements. OAuth paths marked as derived remain subject to validation against the actual wallet OAuth response; see [proposal.md](proposal.md).

## 1. Credential format

Each credential is an issuer-signed SD-JWT. Student, Faculty/Staff, and Residence are separate credential types. The issuer creates one credential per enrolled device because each credential is bound to that device's public key.

### 1.1 Signed JWT contents

The issuer-signed JWT contains:

| Field | Purpose |
|---|---|
| `iss` | Identifies the Channel i Wallet issuer. |
| `jti` | Required unique credential identifier (a UUID string). It is always-visible metadata, not a disclosed claim, and lets the issuer track a credential through renewal and revocation. |
| `iat`, `exp` | Record issuance and expiration. These validity times are always visible credential metadata, not separately disclosed claims. The proposed lifetime is 30 days; the issuer renews only while the person's relevant Channel i status remains valid. |
| `cnf.jwk` | Carries the device's P-256 public key used to verify holder key-binding proofs. The private key never leaves the device. |
| `status.status_list.uri`, `status.status_list.idx` | Identify the signed Token Status List and this credential's status index. |
| `_sd_alg` | Sets the disclosure digest algorithm to `sha-256`. |
| `_sd` | Contains the issuer-signed digests for selectively disclosable claims. |

The JOSE header is `{"alg": "ES256", "kid": <issuer key ID>, "typ": "ciw+sd-jwt"}`. The `kid` is the signing key's RFC 7638 JWK thumbprint. The `typ` value follows RFC 9901's `<application>+sd-jwt` pattern and is required: the verifier rejects an issuer-signed JWT with a missing or different `typ` as malformed. This explicit typing (RFC 8725) stops another token signed by the same issuer key, such as a Status List token, from being accepted as a credential. `dc+sd-jwt` is not used because it would bring in the SD-JWT VC rules, which require a `vct` claim. AWS KMS returns ECDSA signatures as DER, while JWS ES256 requires a 64-byte `R || S` signature; the issuer must use a maintained JOSE library/adapter for this encoding. This project does not add a separate `vct` credential-type identifier. The verifier interprets a presentation using the disclosed role and the claims requested by the amenity policy. A Residence credential may belong to someone whose role is Student, so role alone does not distinguish those cases; the policy also checks for requested residence claims, such as `hostel_name`.

For storage, each credential keeps its assigned status-list index, while the database stores a `CredentialRevocation` row only after that credential is revoked. The published compressed bitstring still contains a slot for every credential: `0` means unrevoked and `1` means revoked. The verifier checks the credential's index in that bitstring.

### 1.2 Selectively disclosed claims

Each claim listed below is a separate SD-JWT disclosure, so the holder can reveal only the claims requested by the amenity policy and confirmed on the consent screen. Each disclosure uses a fresh cryptographically secure random salt of at least 128 bits and a SHA-256 digest. Credential validity is represented by the always-visible `iat` and `exp` metadata above.

| Credential type | Claims |
|---|---|
| Student | `role`, `degree`, `branch`, `department`, `current_year`, `enrolment_number`, `photo_hash` |
| Faculty/Staff | `role`, `department`, `designation`, `photo_hash` |
| Residence | `hostel_name`, `room_number`, `photo_hash` |

`photo_hash` is Base64URL (without padding) of SHA-256 over the original encoded image-file bytes returned by the selected Channel i photo source. The image itself is not placed in the credential or QR. The verifier checks the cached original bytes against this hash before resizing the photo for display. The issuer and verifier must use the same source bytes; old photo versions remain available while unexpired credentials refer to their hashes.

Each claim value must follow these JSON rules. The issuer produces them, `credential_core` enforces them when creating disclosures, and the published test vectors follow them:

| Claim | Value rule |
|---|---|
| `role` | String containing a Channel i role name: `"Student"` in a Student credential; `"FacultyMember"` or `"NonTeachingStaff"` in a Faculty/Staff credential. Residence credentials have no `role`. |
| `current_year` | Integer from 1 to 6. |
| `photo_hash` | Unpadded Base64URL SHA-256 digest, exactly 43 characters. |
| `enrolment_number`, `room_number` | Non-empty string, so leading zeros and values such as `A-101` are preserved. |
| `degree`, `branch`, `department`, `designation`, `hostel_name` | Non-empty string. |

The issuer lists the `_sd` digests in sorted order, so their order reveals nothing about which digest belongs to which claim.

Which credentials a person receives: a Student credential needs an active Student role and a student record; each active FacultyMember or NonTeachingStaff role with its record gives its own Faculty/Staff credential, so a person holding both roles receives two; a Residence credential needs a residence record and at least one Student or Faculty/Staff credential, so it stops when the person graduates or leaves; other roles, such as Guest, receive none. A person holding both the FacultyMember and NonTeachingStaff roles therefore holds two Faculty/Staff credentials, one with each `role` and that role's own `department` and `designation`.

Where each claim comes from:

| Claim | Seeded data source | Channel i (candidate OAuth path) |
|---|---|---|
| `role` | the active `Role` | `person.roles[].role` |
| `degree` | `Student.branch.degree.name` | `student.branch.degree.name` (assumed; to confirm) |
| `branch` | `Student.branch.name` | `student.branch.name` |
| `department` (Student) | `Student.branch.department.name` | `student.department.name` |
| `current_year` | `Student.current_year` | `student.currentYear` |
| `enrolment_number` | `Student.enrolment_number` | `student.enrolmentNumber` |
| `department`, `designation` (Faculty/Staff) | `FacultyMember` or `NonTeachingStaff` record | `facultyMember.department.name`, `facultyMember.designation` |
| `hostel_name`, `room_number` | `ResidentialInformation` | `residentialInformation.residence.name`, `residentialInformation.roomNumber` |
| `photo_hash` | SHA-256 of the stored display picture | SHA-256 of the image at `person.displayPicture.url` |

If a person has no display picture, `photo_hash` is omitted.

The source paths for some claims are inferred from the OAuth example and existing model paths. They will be validated during development before issuance is implemented.

### 1.3 Status List token

The issuer publishes each Status List as a signed JWT following the IETF Token Status List draft:

| Part | Contents |
|---|---|
| Header | `{"alg": "ES256", "kid": <issuer key ID>, "typ": "statuslist+jwt"}` |
| `iss` | The issuer, identical to the credential `iss`. |
| `sub` | The Status List URI, identical to the credential's `status.status_list.uri`. |
| `iat` | Time the issuer signed this version. |
| `ttl` | `86400` (24 hours). |
| `status_list` | `{"bits": 1, "lst": <Base64URL of the zlib-compressed bitstring>}`. Bit *i* is byte `i / 8`, bit position `i % 8` counted from the least significant bit; `0` is valid and `1` is revoked. |

This profile omits the optional `exp` claim. A verifier treats a list as stale once more than 24 hours have passed since its `iat`, or more than 24 hours since the verifier downloaded it, whichever comes first. The issuer therefore re-signs the list at least every hour, even when nothing has been revoked; otherwise every verifier fails closed after 24 hours.

#### Status List capacity: one list is enough

The issuer uses a **single Status List of 2^20 = 1,048,576 slots**. Each new credential receives a uniformly random free slot and holds it from issuance until 7 days after the credential expires; the slot is then released and may be reused, with its bit reset to `0`. A revoked credential keeps its slot (bit `1`) for that whole period, so verifiers keep rejecting it until it has expired anyway.

**How many slots can be held at once (worst case).** A credential lives 30 days and is renewed 7 days before expiry, so a new one is issued about every 23 days while the previous one still holds its slot for 30 + 7 = 37 days. One credential slot of a person (such as their Student credential) therefore holds at most 2 Status List slots at a time, plus one more for each data change within that period. With deliberately generous assumptions for IIT Roorkee:

| Assumption | Value |
|---|---|
| People with credentials (well above the real campus population) | 20,000 |
| Credentials per person (the maximum: FacultyMember + NonTeachingStaff + Residence; most people have 1–2) | 3 |
| Slots held per credential during a renewal overlap | 2 |
| Extra slots from a campus-wide data change, such as every room changing at semester start | +20,000 |
| **Slots held at the worst moment** | **20,000 × 3 × 2 + 20,000 = 140,000** |
| **Fill of one 2^20 list** | **about 13%** |

Even 100,000 people under the same worst-case assumptions (100,000 × 3 × 2 + 100,000 = 700,000 slots) would fill only about 67%.

**Why a long list costs almost nothing.** The download size depends on how many bits are `1` (revoked credentials still holding a slot, typically hundreds to a few thousand), not on the list's length, because long runs of zeros compress to almost nothing. Measured with zlib, the compression the Token Status List uses:

| List size | Uncompressed | Compressed, 0 revoked | 1,000 revoked | 5,000 revoked | 20,000 revoked |
|---|---|---|---|---|---|
| 131,072 | 16 KB | 0.0 KB | 1.5 KB | 4.9 KB | 11.1 KB |
| **1,048,576** | 128 KB | 0.1 KB | 2.2 KB | 7.9 KB | 23.4 KB |
| 4,194,304 | 512 KB | 0.5 KB | 2.9 KB | 10.2 KB | 31.2 KB |

So verifiers download a few kilobytes and hold 128 KB in memory once it is decompressed. The longer list also improves privacy: random indexes spread over a million slots reveal nothing about how many credentials exist or in what order they were issued.

#### Publishing

The issuer serves the latest signed token at the list's URI (`GET /status/<id>`, media type `application/statuslist+jwt`, `Cache-Control: public, max-age=300`, with an `ETag`). It signs a new version:

- about 10 seconds after any revocation commits (revocations in a burst are published together),
- at least every hour, even when nothing changed, so `iat` stays recent,
- immediately when a new list is created, so its URI works before any credential pointing at it reaches a gate.

If signing fails (for example no active signing key), the previous version keeps being served; the issuer's health check reports the list as stale once its newest signature is two hours old, leaving about 22 hours to fix it before verifiers fail closed.

**Safety nets.** The issuer logs a warning above 50% fill, and the admin shows each list's fill level. If a list ever passed 80% fill (which these figures show should not happen), the issuer would start a second list with its own URI and verifiers would cache both. The database enforces that no two credentials hold the same slot at the same time.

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
| `aud` | Identifies the intended verifier application. Its value comes from the shared `VERIFIER_AUDIENCE` environment/build setting and is the same for all Digi Pravesh gatekeepers; amenity-specific access is handled by the verifier's policy. |
| `iat` | Records the QR/proof generation time. The verifier uses this timestamp to enforce the 30-second validity window, with the stated clock-skew allowance. |

The wallet sets `iat` when it generates the QR. The verifier checks the Key Binding JWT signature using `cnf.jwk` from the issuer-verified credential, verifies `sd_hash` and the audience, and enforces the 30-second validity window using `iat`. There is no nonce or nonce replay tracking in this flow. The wallet QR refresh interval is read from app environment/build configuration as `QR_REFRESH_INTERVAL_SECONDS`, set to 30 seconds initially. QR generation and scanning are app-level responsibilities; `credential_core` handles presentation construction and verification data.

For the time-based MVP, the proposed freshness rule is to accept proofs no more than 30 seconds old, with up to 30 seconds of future clock skew. This rejects an old screenshot after its validity window. A copied QR may be presented again during the short acceptance window; preventing that would require a separate challenge-response flow.

Whatever the holder selects, every presentation also reveals the issuer-signed metadata: the issuer, validity (`iat` and `exp`), `jti`, the Status List URI and index, and the device key in `cnf.jwk`. The verifier also sees how many claims the credential holds, because `_sd` has one digest per claim, but not the undisclosed values: each disclosure's random 128-bit salt stops anyone guessing them, even for claims with few possible values such as `current_year`. Because `jti`, the Status List index, and `cnf.jwk` are the same in every presentation of a credential (and `cnf.jwk` in every credential on the same phone), verifiers that compare records can link presentations. See the linkability row in [threat-model.md](threat-model.md).

## 3. Verification order

Digi Pravesh 2.0 applies the assignment's checks in exactly this order, and reports the first one that fails:

1. Verify the issuer signature using the credential's `kid` and a trusted cached JWKS (`typ` must be `ciw+sd-jwt`, algorithm ES256).
2. Verify each revealed disclosure against its signed digest.
3. Verify the holder Key Binding JWT using the public key in `cnf.jwk` and verify `sd_hash`.
4. Check the proof's audience and freshness (at most 30 seconds old, up to 30 seconds of future clock skew).
5. Check the credential's validity period: not issued more than 30 seconds in the future (a small allowance for gate clocks running behind), and not expired.
6. Check the credential's status index against a valid signed, cached Token Status List. The list must have been signed by the issuer no more than 24 hours ago (its `iat`) and downloaded no more than 24 hours ago; otherwise the result is stale revocation data. The verifier refuses to decompress a list beyond 2 MiB (16,777,216 slots, 16 times the issuer's list size), so a corrupted or hostile list cannot exhaust the gate phone's memory.
7. Apply the amenity policy and continue to the appropriate entry or visitor flow.

Because the order is fixed, a presentation that is both tampered with and expired is reported as tampered. When verification succeeds, `credential_core`'s `verifyPresentation` returns the verified disclosed claims (only those the holder revealed), the credential type when the claims identify it, and the credential's metadata, which the gate uses for its result screen, photo check, and amenity policy.

## 4. Test vectors

Published vectors live in [`test-vectors/`](https://github.com/Verkan39/channeli-wallet-digi-pravesh2.0/tree/main/test-vectors) in the implementation repository, so reviewers, the issuer backend, and both apps can check a verifier independently. They use public test keys only: the RFC 7515 Appendix A.3 key as issuer and a separate published key as the holder device.

- `valid/` contains a credential of each type, four presentations, the Student disclosures with their salts and digests, and a Status List in which index 1 is revoked.
- `invalid/` contains presentations for the assignment's rejection cases, with `manifest.json` giving the failure a verifier must report: tampered disclosure, replayed QR (proof two minutes old), credential copied to another phone, expired, revoked, forged signature, wrong `typ`, and stale Status List.

Measured presentation sizes, in UTF-8 bytes before QR encoding:

| Presentation | Disclosed claims | Bytes |
|---|---|---|
| Residence gate | `hostel_name`, `photo_hash` | 1,308 |
| Student, minimal | `role` | 1,415 |
| Faculty/Staff | `role`, `department`, `designation` | 1,423 |
| Student, all claims | all 7 | 1,920 |

The issuer-signed JWT always carries one digest for every claim in the credential, so even a one-claim presentation includes about 1.4 KB. Scan speed on real phones still has to be measured against the under-one-second target.

## 5. Device enrolment proof

Before credentials can be bound to a phone, the wallet enrols its device key with a self-signed proof of possession:

| Part | Contents |
|---|---|
| Header | `{"typ": "enrol+jwt", "alg": "ES256", "jwk": <device public key: kty, crv, x, y>}` |
| `aud` | The issuer identifier. |
| `nonce` | The single-use challenge from `POST /api/devices/challenge`, tied to the wallet session. |
| `iat` | Time the proof was made. |

The proof is signed by the key in its header, inside the Android Keystore or Secure Enclave. The issuer accepts it only if the header key is a public P-256 key, the signature verifies with it, `aud` is this issuer, the nonce is the session's current challenge (which every attempt uses up), and `iat` is within 5 minutes of the server's time. `credential_core`'s `EnrolmentProofBuilder` builds the proof.

On Android the wallet generates the key with the same nonce's ASCII bytes as its attestation challenge and sends the Keystore's certificate chain with the proof, so the attestation is tied to this enrolment. The test vectors include a valid proof and invalid ones (`enrolment/`), each with the rejection reason the issuer must report. Full request and error details are in the implementation repository's `backend/API.md`.
