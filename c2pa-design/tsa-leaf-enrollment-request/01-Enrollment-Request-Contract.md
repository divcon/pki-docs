# TSA Leaf Enrollment 요청 계약

> 기본 profile은 CSR 기반 key ownership 확인을 사용한다. Attestation은 명시적으로 선택한 CPS 확장 profile에서만 요청한다. 아래 endpoint와 JSON field는 C2PA 표준 wire가 아니라 project API다.

## 1. 기본 호출 순서

| 순서 | Operation | 요청 | 서버 검증/응답 |
|---:|---|---|---|
| 0 | TSA operator/service 등록 | CA business practices가 요구하는 I/A/V 자료 | 승인 operator, `tsaServiceId`, authoritative Subject, 권한 |
| 1 | TSU 등록/slot 생성 | 승인 credential, service 식별자 | server-owned `tsuInstanceId` 등 project metadata |
| 2 | `POST /v1/enrollments` | profile, service/TSU, `INITIAL`/`REKEY` | transaction과 CSR 작성에 필요한 authoritative context |
| 3 | 단말 내부 | `K_tsu` 생성, CSR 서명 | 서버 호출 없음 |
| 4 | `POST /v1/enrollments/{transactionId}/submission` | CSR | key ownership, authorization, CSR 기본 입력·최종 인증서 profile 검증 |
| 5 | `GET /v1/enrollments/{transactionId}` | transaction 조회 | TSA Leaf와 intermediate chain 또는 실패 |

별도 activation/state protocol을 채택할 수 있지만 C2PA가 TSA Leaf 발급 전에 특정 activation API나 signed receipt를 요구하는 것은 아니다.

## 2. 공통 transport와 권한

C2PA CP가 직접 요구하는 것은 secure enrollment credential과 key-pair ownership 확인이다. TLS, endpoint, idempotency header, tenant isolation, JSON encoding 및 구체 credential scheme은 project/CPS가 정한다.

권장 project contract:

- TLS와 승인된 TSA operator credential
- service/profile별 authorization
- 변경 요청의 `Idempotency-Key`
- strict JSON parsing, size/rate limit과 stable error code
- client가 보낸 서비스/TSU/issuer 선택을 인증된 caller의 권한과 대조. CSR Subject는 구조·프로젝트 C/O/CN 입력 정책을 검사하고 서비스 식별과의 관계·불일치를 [02 §2.1](02-CSR-and-Attestation-Requirements.md#21-subject)의 CA 절차로 처리

이 API는 인증된 operator와 별도 `tsaServiceId`/`tsuInstanceId`를 이용해 대상을 식별하는 예다. Subject로 서비스를 조회하거나 계정에 연결된 등록정보를 쓰는 다른 절차도 가능하지만, 원문이 특정 wire field를 정한 것은 아니다. 어느 방식도 Subject 문자열만으로 인증·권한을 대신하지 않는다.

## 3. Enrollment 시작

### 3.1 INITIAL

```json
{
  "certificateProfile": "c2pa-on-device-tsa",
  "tsaServiceId": "server-registered-service",
  "tsuInstanceId": "server-registered-tsu",
  "operation": "INITIAL"
}
```

`INITIAL`은 해당 TSU의 최초 발급 이력이 없는 경우에만 허용한다. 이 상태 불변조건은 project lifecycle policy이며 C2PA wire requirement가 아니다.

### 3.2 REKEY

```json
{
  "certificateProfile": "c2pa-on-device-tsa",
  "tsaServiceId": "server-registered-service",
  "tsuInstanceId": "server-registered-tsu",
  "operation": "REKEY",
  "rotationOfCertificate": {
    "issuerNameHash": "project-defined encoding",
    "serialNumber": "01AB",
    "certificateDigest": "project-defined encoding"
  }
}
```

CP는 re-key를 신규 신청과 동일하게 처리하고 같은 identity validation을 하도록 요구한다. 새 key와 새 CSR, 현재 certificate binding 및 same-key renewal 금지는 이 architecture의 강화 policy다. Compound Evidence는 기본 INITIAL과 REKEY 모두 요구하지 않는다.

### 3.3 응답

기본 profile 응답 예시:

```json
{
  "transactionId": "server-issued-id",
  "canonicalTsaSubjectDn": "base64(DER Name)",
  "expiresAt": "RFC3339 timestamp"
}
```

기본 profile에서는 `challenge`, `audience`, `evidenceProfile` 및 `evidenceProfileVersion`을 TSA attestation 용도로 반환할 이유가 없다. Idempotency나 PoP protocol 자체에 challenge를 쓰는 별도 API 설계는 가능하지만, 그것을 C2PA TSA attestation 요구라고 부르지 않는다.

`canonicalTsaSubjectDn`은 서버가 확인한 TSA 서비스의 기준 DN을 전달하는 이 API의 선택 필드다. 이를 안내했다는 사실이 모든 CSR Subject의 동일값 강제나 불일치 자동 거부를 뜻하지는 않는다. 요청과 기준 DN의 관계는 02 §2.1의 CA 절차로 확인한다.

## 4. CSR 생성

1. 승인된 On-Device TSA 구현은 `K_tsu`를 TEE 안에서 생성·보관한다.
2. CSR Subject는 ASN.1 Name과 프로젝트 입력 정책인 C/O/CN 조건을 만족하도록 작성한다. 확인된 TSA service DN을 사용하는 것은 불일치를 줄이는 작성 방법이며, 모든 요청에 동일값을 강제하는 C2PA 규칙으로 두지 않는다.
3. PKCS#10 `CertificationRequestInfo`에 `K_tsu`로 서명한다. `attributes`는 문법대로 유지하되 `extensionRequest`는 생략할 수 있다. 제출된 요청 확장은 서버가 사용하지 않는다([02 §2.3](02-CSR-and-Attestation-Requirements.md#23-requested-extensions)).
4. private key는 enrollment client나 Certificate Platform으로 내보내지 않는다.

1번은 구현/runtime 의무이고 3번은 이 architecture가 선택한 key ownership 확인 방법이다. 기본 API 요청은 1번의 별도 원격 증거를 동봉하지 않는다.

## 5. Enrollment 제출

### 5.1 기본 TSA profile

```http
POST /v1/enrollments/{transactionId}/submission
Idempotency-Key: <opaque value>
Authorization: <approved credential>
```

```json
{
  "transactionId": "server-issued-id",
  "certificateProfile": "c2pa-on-device-tsa",
  "csr": "base64(DER PKCS#10)"
}
```

| Field | Cardinality | 근거 수준 |
|---|---:|---|
| path/body `transactionId` | project contract | `ARCH-DECISION` |
| `certificateProfile` | 1 | project routing; 발급 결과는 C2PA TSA profile 준수 |
| `csr` | 1 | key ownership은 C2PA 필수, PKCS#10 방식은 project 선택 |
| `attestationEvidence` | 0 | 기본 TSA profile에는 없음 |

### 5.2 선택적 CPS attestation 확장

CA가 별도 profile을 승인한 경우에만 다음처럼 확장할 수 있다.

```json
{
  "transactionId": "server-issued-id",
  "certificateProfile": "c2pa-on-device-tsa-attested-v1",
  "csr": "base64(DER PKCS#10)",
  "attestationEvidence": [
    {
      "type": "provider-profile-id",
      "mediaType": "application/eat+cwt",
      "evidence": "base64(raw signed evidence)",
      "x5chain": ["base64(DER signer certificate)"]
    }
  ]
}
```

이 경우에만 다음을 fail-closed로 검증한다.

- transaction이 해당 확장 profile을 명시적으로 선택했는가
- profile/version, media type, role과 cardinality
- signer trust path/status 및 signature
- freshness/challenge/audience
- Evidence subject key와 CSR SPKI binding
- profile이 실제로 정의한 TA/TEE claim과 Reference Value

기본 profile에 Evidence를 보내면 ambiguous downgrade/upgrade를 막기 위해 거부하는 것이 안전하다.

## 6. 서버의 기본 발급 gate

HSM/CA 서명 전 기본 gate는 다음과 같다.

1. caller credential과 TSA operator/service authorization
2. transaction ownership, operation과 idempotency
3. CA business practices가 정한 applicant identification/authentication/verification
4. 발급 대상 key ownership
5. strict CSR signature/DER/SPKI/Subject 구조·프로젝트 C/O/CN 입력 정책 검증 및 02 §2.1의 Subject 불일치 처리. CSR 확장 프로파일 검사는 생략
6. server-controlled TSA Leaf template 및 issuer 상태
7. key/serial uniqueness와 atomic issuance 기록 같은 project invariants

TEE 실행, TEE key storage, timestamp-only 및 single-active-key의 운영 적합성은 제품/서비스 승인, 구현 검토, 시험과 운영 통제로 확인한다. 기본 submission body에서 그 사실의 signed observation을 찾지 못했다는 이유만으로 C2PA 위반으로 거부하면 안 된다.

## 7. 결과

```json
{
  "transactionId": "server-issued-id",
  "certificateProfile": "c2pa-on-device-tsa",
  "certificate": "base64(DER TSA Leaf)",
  "certificateChain": ["base64(DER TSA Issuing CA)"]
}
```

client는 설치 전 Leaf signature/path, CSR과 Leaf SPKI 일치, Subject, KU/EKU/policy, validity 및 issuer chain을 확인한다. Root/trust anchor 배포는 별도 신뢰 경로다.

## 8. 보내지 않는 값

- `K_tsu` private key
- Claim, Manifest, asset, RFC 3161 `MessageImprint` 또는 runtime nonce
- client-selected authoritative Subject/TSU/serial policy
- client가 만든 `PASS`, `hardwareProtected`, `singleActive=true` 같은 자기 선언
- 기본 profile에서의 Compound Evidence/attestation chain

## 9. 상태/activation 경계

single-active-key를 강제하기 위한 local ACL/state machine과 activation protocol은 유효한 project 설계가 될 수 있다. 그러나 다음을 구분한다.

- **C2PA 의무:** 실제 TSU는 한 시점에 하나의 time-stamp signing key만 active여야 함.
- **project 구현:** staged state, receipt, counter, endpoint 및 rollback recovery.
- **비요구:** 그 state를 TSA Leaf API 호출마다 서명된 Evidence로 제출.

따라서 activation 계약이 미정이라는 사실은 해당 activation 구현의 production blocker일 수 있지만, 그 자체로 기본 TSA Leaf 인증서 발급 표준의 blocker는 아니다.

## 10. API operation과 영속성 계약

아래는 기존 Overview의 TSA 전용 API 설계를 이관한 것이다. 구현 완료나 production 승인 상태가 아니며 versioned machine-readable schema 승인이 남아 있다. Activation operation은 해당 선택 기능을 채택한 배포에만 적용한다.

| Operation | 목적 |
|---|---|
| `POST /v1/tsa-services/{tsaServiceId}/tsu-slots` | 승인된 TSA 운영자가 수량 제한 안에서 서버 식별 TSU slot과 영구 비재사용 `serialNamespace` 생성 |
| `POST /v1/enrollments` | profile별 transaction 생성; Evidence/challenge-using profile만 challenge 추가. TSA는 기존 server-issued TSU slot을 참조 |
| `POST /v1/enrollments/{transactionId}/submission` | CSR과 조건부 Evidence 제출 |
| `GET /v1/enrollments/{transactionId}` | 상태, 안정적 오류 또는 발급 결과 조회 |
| `POST /v1/enrollments/{transactionId}/activations` | TSA activation ID와 Prepare challenge/binding을 먼저 생성 |
| `POST /v1/activations/{activationId}/prepare-receipt` | signed Prepare Receipt를 검증하고 Commit Authorization 반환 |
| `POST /v1/activations/{activationId}/commit-receipt` | 장치의 durable Commit Receipt 제출 및 서버 finalization |
| `GET /v1/activations/{activationId}` | 동일 signed finalization 결과를 idempotent하게 조회 |
| `POST /v1/activations/{activationId}/reconciliation` | durable receipt/token과 append-only journal로 rollback된 projection 복구 |
| `POST /v1/certificates/{certificateId}/revocation-requests` | issuer+serial+certificate digest로 특정한 인증서의 폐기 요청 접수 |


`POST /v1/tsa-services/{tsaServiceId}/tsu-slots`는 operator 권한과 quota를 확인한 뒤 opaque `tsuInstanceId`와 service-wide unique `serialNamespace`를 발급한다. Namespace는 같은 TSU의 re-key에 유지하며 다른 TSU에 영구 재사용하지 않는다. Service/TSU/tenant와 확인된 Subject의 연결은 서버가 관리한다. 다른 tenant의 resource는 존재 여부를 노출하지 않는다.

`INITIAL`은 `rotationOfCertificate`를 금지한다. `REKEY`는 현재 인증서의 issuer DER SHA-256, serial, certificate DER SHA-256을 모두 요구하고 service/TSU/tenant/current-certificate binding을 재확인한다. 각 digest의 wire encoding은 schema 승인 때 고정한다.

동일 idempotency identity와 동일 입력의 재시도는 같은 결과를 반환하며 새 인증서를 발급하지 않는다. CSR 또는 선택적 Evidence가 바뀌면 같은 transaction의 재시도로 받지 않는다. Challenge를 사용하는 profile은 발급 결과와 challenge 소비 상태를 함께 복구한다.

성공 응답의 chain은 leaf issuer부터 모든 필요한 intermediate를 포함하고 root/trust anchor를 제외한다. 개인키·signing handle을 반환하지 않는다. Claim/Manifest/MessageImprint/arbitrary payload 서명이나 network TSA runtime endpoint는 제공하지 않는다.

선택적 Evidence의 media type은 provider별로 `application/pkix-cert`, `application/eat+cwt` 또는 등록된 COSE media type 하나로 고정한다. X.509 Evidence는 leaf를 `evidence`, 중복 없는 intermediate를 `x5chain`에 넣는다. COSE/EAT는 token을 `evidence`, signer leaf부터 intermediate 순서를 `x5chain`에 넣는다. 전송된 root는 신뢰 anchor를 결정하지 않는다. 서버 trust store와 검증된 claim만 판정에 사용한다.

Activation의 binding·receipt·복구와 hardware identity 보호는 [운영 계약 §3.3](../04-Security-and-Operations.md#33-tsa-key-activation과-ca-validity의-분리)에서 관리한다.
