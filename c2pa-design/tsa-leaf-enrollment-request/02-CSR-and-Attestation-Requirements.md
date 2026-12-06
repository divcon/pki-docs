# TSA CSR과 선택적 Attestation 요구사항

## 1. 서로 다른 요구를 분리한다

| 대상 | 필수성 | 설명 |
|---|---|---|
| key-pair ownership | `C2PA-REQUIRED` | CA가 발급 대상 key pair 소유를 확인해야 함 |
| PKCS#10 CSR | `ARCH-DECISION` | CP가 든 소유 확인 방법의 한 예. 이 architecture의 기본 방법 |
| 최종 TSA certificate profile | `C2PA-REQUIRED` | 공식 TSA Leaf 인증서 profile 준수. CSR schema는 참고용 |
| On-Device TSA TEE/키/용도/active-key 상태 | `C2PA-REQUIRED` runtime/implementation | 제품·서비스가 실제 운영에서 만족해야 함 |
| per-enrollment Compound Evidence | 기본 `NOT REQUIRED` | C2PA TSA enrollment wire로 정의되지 않음 |
| custom attestation | `OPTIONAL CPS EXTENSION` | CA가 별도 profile로 채택한 경우에만 해당 transaction에서 필수 |

CSR은 key ownership/PoP를 보여 주지만 TEE 실행, non-exportability, TA identity, trusted time 또는 single-active-key 전체를 증명하지 않는다. 그렇다고 그 사실들이 자동으로 enrollment payload가 되는 것도 아니다. 운영 요구는 설계·구현·시험·감사로 보증할 수 있다.

## 2. TSA PKCS#10 CSR

기본 TSA profile은 하나의 strict DER PKCS#10 object를 받는다.

```text
CertificationRequest ::= SEQUENCE {
  certificationRequestInfo CertificationRequestInfo,
  signatureAlgorithm       AlgorithmIdentifier,
  signature                BIT STRING
}
```

서버는 최소한 다음을 확인한다.

- trailing bytes, BER-only encoding, duplicate/unknown 구조를 허용하지 않는 strict DER
- `CertificationRequestInfo` 원본 DER에 대한 CSR signature
- 허용된 RSA/ECDSA algorithm, key size/curve 및 parameter 규칙
- CSR Subject의 ASN.1 Name 구조와 프로젝트 입력 정책인 C/O/CN 포함 조건; 서비스 식별·Subject 불일치 처리는 §2.1에서 별도 판단
- CSR 요청 확장은 사용하지 않으며 프로파일 검사를 생략([공통 정책](../02-Certificate-Enrollment.md#csr-extension-policy))
- `K_tsu` 공개키 재사용 금지 등 project lifecycle policy

CSR signature 검증은 C2PA가 요구하는 key ownership 확인을 구현하는 방법이다. CP 473은 signed CSR 외에 KMS configuration inspection도 예로 들므로, “PKCS#10 자체가 C2PA에서 유일하게 필수”라고 표기하지 않는다.

### 2.1 Subject

참고용 TSA CSR schema는 Subject의 구조와 `C`, `O`, `CN` 포함을 검사한다(`tsaLeaf.csr.schema.json:692-740`). 이 문서는 C/O/CN을 기존 프로젝트 입력 정책으로 유지하며 C2PA 공통 CSR 의무로 분류하지 않는다. 최종 TSA Leaf Subject는 해당 TSA service를 식별하는 unique name이며 C/O/CN을 포함한다(CP:1347). 최종 Subject 조건과 원본 CSR의 등록 DN 일치 조건을 동일하게 취급하지 않는다.

CP:517은 TSA 발급에 CA business practices의 identification/authentication/verification 절차를 요구한다. CPL은 Generator Product의 기준이며 TSA 서비스 DN을 대조하는 목록이 아니다. CA는 CSR Subject, 별도 신청정보의 서비스 식별자 또는 인증 계정에 연결된 등록정보로 대상을 식별하도록 절차를 정할 수 있다. 이들은 가능한 설계 예시이며 C2PA가 지정한 wire field가 아니다.

- **식별:** 어느 TSA 운영기관·서비스의 요청인지 확인한다. CSR Subject는 조회용 이름으로 사용할 수 있다.
- **인증:** 등록된 신청자가 실제로 요청하는지 secure credential로 확인한다. Subject 문자열은 인증수단이 아니다.
- **검증:** 해당 TSA를 위한 발급 권한, 발급 대상 키 소유와 인증서에 넣을 정보의 정확성을 확인한다. CSR signature/PoP는 key ownership을 확인하는 방법이며 운영기관·서비스의 신원을 대신 증명하지 않는다(CP:471-473,1542-1556).

CSR C/O/CN 누락은 프로젝트 입력 정책 실패이고 구조 부적합은 ASN.1 검사 실패다. 등록 TSA DN과 다른 문자열이 들어왔다는 사실만으로 모든 요청을 자동 거부하거나 수락하지 않는다. CA의 문서화된 절차가 거부·보완 요청·독립적으로 검증된 식별정보 사용을 정한다. CSR Subject로 식별하는데 대상이 확인되지 않으면 보완 전에는 발급하지 않는다. 별도 정보로 대상을 확인한 경우에도 요청의 정확성·권한·키와의 관계 및 Subject 불일치 처리 근거를 확인·기록한다. 확인되지 않은 서비스에 임의의 Subject를 붙여 승인하는 절차가 아니다.

원본 CSR의 서명 bytes는 변경하지 않는다. CSR 변경이 필요하면 신청자가 다시 서명한다. 최종 Subject는 확인된 TSA 서비스와 인증서 profile에 따라 구성한다. [01의 서비스 ID 기반 API](01-Enrollment-Request-Contract.md)는 이 식별 방식의 한 예이며, 원문이 CSR Subject의 일괄 무시·덮어쓰기를 명시적으로 허용했다고 해석하지 않는다.

### 2.2 SPKI

공식 profile이 허용하는 범위는 다음과 같다.

- RSA `rsaEncryption`, 2048 bits 이상
- EC `id-ecPublicKey`, P-256/P-384/P-521
- EdDSA 제외

구체 signature AlgorithmIdentifier/parameter 조합은 RFC와 최종 인증서 profile에 맞게 strict allow-list로 고정한다.

### 2.3 Requested extensions

**CSR의 모든 요청 확장을 사용하지 않는다.** `extensionRequest`와 개별 확장은 없어도 수락하며, 제출된 BC·KU·EKU·policy·AL/CPL·AIA/CDP 등의 존재·값·criticality에 대한 프로파일 검사는 생략한다. unknown critical 요청도 최종 인증서에 복사하지 않는다. 구조·PoP·SPKI·Subject 입력 정책은 §2 및 [공통 parser 정책](../02-Certificate-Enrollment.md#73-csr-parser-최소-검증-순서)대로 유지한다.

공식 `tsaLeaf.csr.schema.json`은 참고용이며 발급 필수 gate가 아니다. 근거인 사용자 전달 Conformance 회신과 TSA/Claim 유지 검증 비교는 [공통 정책](../02-Certificate-Enrollment.md#csr-extension-policy)에 기록했다. 이 정책은 최종 TSA 인증서나 optional attestation 증거 인증서의 확장 검증을 면제하지 않는다.

아래는 **CA가 생성하는 최종 인증서**의 주요 확장값이다. CSR에 제출할 필수 필드 목록이 아니다.

| 최종 확장 | CA가 생성·검증할 값 | `critical` |
|---|---|---|
| Basic Constraints (`2.5.29.19`) | `cA=FALSE`; `pathLenConstraint` 없음 | `TRUE` |
| Key Usage (`2.5.29.15`) | `digitalSignature`, `contentCommitment` | `TRUE` |
| Extended Key Usage (`2.5.29.37`) | `id-kp-timeStamping` (`1.3.6.1.5.5.7.3.8`) 정확히 하나 | `TRUE` |
| Certificate Policies (`2.5.29.32`) | `c2pa-certificate-policy` (`1.3.6.1.4.1.62558.1.1`) 포함 | `FALSE` |

`contentCommitment`와 `nonRepudiation`은 같은 Key Usage 비트다. CA가 관리하는 IANA private arc의 CPS policy OID 추가와 qualifier는 CP가 허용한 범위에서 선택한다. 최종 TSA 인증서에는 Claim Signing용 AL/CPL 확장을 넣지 않는다.

SKI, AKI, issuer, serial, validity, AIA/CDP와 최종 extension encoding도 CA가 생성한다. 최종 인증서는 [CP의 TSA leaf profile](../../conformance-public/docs/v0.2/C2PA%20Certificate%20Policy.md#tsa-time-stamp-signing-leaf-certificates)과 공식 인증서 스키마에 부합해야 하며, 발급 결과의 CSR SPKI 일치와 서명·체인을 확인한다.

## 3. TEE·timestamp-only·single-active-key

C2PA CP의 TSA 절에서 직접 확인되는 의무는 다음과 같다.

1. time-stamp private key는 그 목적에 전용이다.
2. TSU는 한 시점에 하나의 time-stamp signing key만 active다.
3. On-Device TSA application은 TEE에서 실행된다.
4. TSU signing key는 TEE에서 생성·보관된다.
5. time traceability/accuracy, drift-stop 및 On-Device 24시간 sync-attempt 요구를 만족한다.

이 문장들은 runtime/implementation/operations 요구다. 원문에는 각 Leaf enrollment request에 다음 값을 넣으라는 규정이 없다.

- TA UUID/measurement
- boot/patch/debug state
- timestamp-only ACL dump
- active-key count 또는 `old/new/staged` state
- signed time observation
- custom EAT/OID 또는 attestation `x5chain`

따라서 기본 발급 심사는 이러한 field를 요구하지 않는다. 조직은 설계 검토, TEE enforcement, operation-specific API, local state machine, conformance test, release approval, 운영 audit와 monitoring으로 위 의무를 보증한다.

## 4. 선택적 CPS Compound Attestation

CA가 위 운영 보증에 원격 attestation을 추가하려면 별도 profile로 명확히 선택한다. 예:

```text
c2pa-on-device-tsa              # base, no attestationEvidence
c2pa-on-device-tsa-attested-v1  # optional CPS extension
```

확장 profile은 최소한 다음을 machine-readable하게 고정해야 한다.

- Evidence format/media type와 signed bytes
- signer trust anchor, chain/status 및 algorithm
- required Evidence role과 정확한 cardinality
- transaction/challenge/audience freshness
- subject key 표현과 CSR SPKI binding
- TA/TEE claim의 의미와 Reference Value source/version
- parser limits, error contract, retention/privacy 및 test vector

이 profile이 선택된 transaction에서는 누락·unknown version·signature failure·key mismatch를 fail-closed로 처리한다. 반대로 base profile에 이 검증을 소급 적용하지 않는다.

### 4.1 INITIAL과 REKEY

CP의 “re-key를 신규 신청처럼 identity validate” 조항만으로 fresh attestation이 자동 도출되지는 않는다. 다만 이 문서의 예시 `c2pa-on-device-tsa-attested-v1` profile은 INITIAL과 REKEY 모두 fresh Evidence를 요구하도록 고정한다. 다른 operation/cardinality/freshness 정책이 필요하면 다른 이름/version의 profile로 정의하고, base와 attested profile 사이 전환은 server-authorized explicit migration으로만 허용한다.

### 4.2 Android Key Attestation

C2PA CP의 상세 Android/Dynamic Evidence predicate는 Generator Product의 Claim Signing AL2 경로다. TSA Leaf에 그대로 적용되는 규정이 아니다.

Android Key Attestation을 optional TSA profile에 쓰면 key origin/security level, boot state 등 일부 사실을 보조할 수 있지만 다음을 단독으로 증명하지는 않는다.

- TSA application 자체의 TEE 실행
- RFC 3161 parsing/time/serial path의 identity
- timestamp-only operation ACL 전체
- trusted-time traceability와 drift-stop
- TSU당 single-active-key 및 rollback-safe rotation

그러므로 Android evidence를 TSA에 사용하려면 custom provider contract가 그 범위와 추가 보증을 명시해야 한다. “Android chain만으로 TSA가 C2PA conformant” 또는 “Android chain이 항상 TSA enrollment에 필요”라고 결론 내리면 안 된다.

## 5. 감사와 개인정보

기본 profile의 발급 기록은 caller/service, key/CSR digest, policy/issuer version, serial/certificate digest와 decision을 연결한다. Evidence 관련 digest/verdict/provider version은 optional profile에서 Evidence가 실제 제출된 경우에만 기록한다.

private key, 불필요한 raw Evidence, 직접 장치 식별자 및 client self-asserted verdict를 일반 log/metric에 남기지 않는다.

## 6. 근거

- `C2PA Certificate Policy.md:469-473`: credential과 key ownership
- 같은 문서 `:511-529`: TSA issuance와 Claim Signing Dynamic Evidence의 분리
- 같은 문서 `:915-939`: TSA runtime/implementation 의무
- [C2PA Certificate Policy — TSA Time-Stamp Signing Leaf Certificates](../../conformance-public/docs/v0.2/C2PA%20Certificate%20Policy.md#tsa-time-stamp-signing-leaf-certificates), 1334–1385행: 최종 인증서 profile. 1362–1377행은 네 확장의 값·critical 및 추가 정책 OID·qualifier의 선택성
- 같은 문서 `:1684` 이후: Generator Product AL1/AL2 Dynamic Evidence
- [TSA leaf CSR schema](../../conformance-public/docs/v0.2/cert-profiles/tsaLeaf.csr.schema.json), 852–1078행: 참고용 schema의 `requestedExtensions` 검사 조건. 서버 필수 gate로 적용하지 않음
- [TSA leaf certificate schema](../../conformance-public/docs/v0.2/cert-profiles/tsaLeaf.cert.schema.json): 최종 인증서의 decoded-output profile. 1077–1113행은 Basic Constraints와 `pathLenConstraint` 제약
- [RFC 2985 §5.4.2](https://www.rfc-editor.org/rfc/rfc2985.html#section-5.4.2): CSR의 `extensionRequest` 속성
- [RFC 5280 §4.2.1.9](https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.9): `cA=FALSE`인 인증서의 `pathLenConstraint` 금지
- RFC 2986, RFC 5280, RFC 3161

## Optional Custom On-Device TSA Attestation Profile

이 절 전체는 CA가 명시적으로 채택한 optional CPS/provider 확장에만 적용한다. Base `c2pa-on-device-tsa` 발급의 C2PA prerequisite가 아니다. 현재 이 architecture의 optional TSA attestation profile은 challenge flow만 정의하며 non-challenge TSA profile은 없다. Non-challenge freshness 선택지는 Claim AL2 provider profile에만 적용하고, TSA에 추가하려면 별도 versioned CPS/provider profile과 감사를 거쳐야 한다.

### 증명할 사실

이 optional profile의 TSA enrollment Evidence는 최소한 다음 사실을 하나의 검증 가능한 서명 범위로 결합해야 한다.

1. `K_tsu`가 승인된 TEE에서 생성되었다.
2. `K_tsu` 개인키가 non-exportable이다.
3. `K_tsu`가 Timestamp signing 용도로 제한된다.
4. 승인된 TSA TA가 해당 TEE에서 실행 중이다.
5. TSA TA identity/measurement와 `K_tsu`가 같은 Evidence에 결합되어 있다.
6. TEE/TCB가 production, non-debug, non-rollback 상태다.
7. Evidence가 현재 CA transaction challenge에 대한 것이다.

### 권장 Evidence claims

| 영역 | Claim | 요구 | 검증 목적 |
|---|---|---:|---|
| Profile | `profileId`, `profileVersion` | 필수 | parser와 정책 선택 |
| Freshness | `challenge` | 필수 | 현재 enrollment와 결합 |
| Audience | `audience`/`verifierId` | 필수 | 다른 CA로 Evidence 전용 방지 |
| Transaction | `transactionContext` | 조건부 | 추가적인 요청 바인딩 |
| TSA | `tsaServiceId` | 필수 | 승인된 TSA operator/service와 연결 |
| TSU | `tsuInstanceId` | 필수 | 서버가 발급한 TSU slot 및 단일 signing-active key 관리 |
| Key | `attestedSubjectKeyFormat` + `attestedSubjectKey` | 필수 | provider version이 고정한 `DER_SPKI` 또는 `SHA256_DER_SPKI`로 CSR 및 최종 Leaf와 바인딩; cross-encoding identity는 별도 승인 전 사용 금지 |
| Key | `keySecurityLevel` | 필수 | TEE 또는 승인 보안 수준 |
| Key | `keyOrigin` | 필수 | TEE 내부 `GENERATED` 확인 |
| Key | `nonExportable` | 필수 | 개인키 반출 금지 |
| Key | `keyPurpose` | 필수 | Timestamp 전용 sign 목적 |
| Key | algorithm/curve/size/digest/padding | 필수 | TSA 인증서 정책 적합성 |
| TA | `taUuid`, `taMeasurement` | 필수 | 승인된 TSA TA 식별 |
| TA | signer digest, version | 직접 또는 기준값 | 공급자·버전 적격성 |
| TEE | implementation ID | 필수 | provider profile 선택 |
| TEE | TCB/security version | 필수 | 최소 보안 버전 확인 |
| TEE | lifecycle/debug 상태 | 필수 | production 및 non-debug 확인 |
| TEE | secure boot/rollback 상태 | 지원 시 필수 | 이미지 인증과 downgrade 차단 |

Evidence의 `tsaServiceId`와 `tsuInstanceId`는 enrollment 응답에서 받은 서버 원본과 일치해야 한다. Evidence에 단말의 현재 시각을 넣더라도 인증서 발급 freshness의 신뢰 근거로 사용하지 않는다. Enrollment freshness는 서버 challenge로 판정한다.

### Attestation signer 분리

권장 구조는 TSA TA와 Attestation signer를 논리적으로 분리하는 것이다.

- TSA TA: `K_tsu` 생성·사용, CSR, 신뢰 시간, RFC 3161 처리
- Attestation Service/AK: TEE가 제공하는 TA measurement와 키 속성을 읽어 Evidence 서명

동일 TA가 두 역할을 수행한다면 다음 조건이 필요하다.

- Attestation Key 사용이 승인된 TA identity에 하드웨어적으로 제한된다.
- TA가 임의로 전달한 measurement/TCB/debug 값을 그대로 서명할 수 없다.
- 측정값은 TEE core, secure monitor 또는 동등한 trusted source에서 직접 얻는다.
- Self-Assertion만으로 원격 신뢰를 구성하지 않는다.

## 최종 TSA Leaf와 서비스 DN 설계

최종 인증서의 알고리즘·유효기간 상한·확장·criticality는 [공통 profile 표와 self-check](../02-Certificate-Enrollment.md#81-세-profile-비교)에서 관리한다. TSA 90일 기본·최대는 승인 전 프로젝트 제안이며 표준 상한과 구분한다. Claim Signing 용도를 혼합하지 않는다.

C2PA profile은 TSA service의 unique name과 C/O/CN 존재를 요구하지만 이 프로젝트의 DN canonical encoding까지 정의하지는 않는다. 아래 canonical DN은 발급 인증서용 프로젝트 제안이며 CSR exact-match 규칙이 아니다. 이 프로젝트는 승인될 CPS/profile에서 RDN 순서를 `C,O,CN`, 각 RDN을 single-valued로 고정한다. `C`는 countryName의 PrintableString 제약을 지키고, `O`·`CN`의 DirectoryString은 UTF8String으로 고정한다. 값은 Unicode NFC로 정규화하고 control character와 leading/trailing space를 거부한 뒤 X.501 Name을 DER encoding한다. 그 exact DER byte를 `canonicalTsaSubjectDn`의 비교값으로 사용한다. 서로 다른 `tsaServiceId`는 같은 canonical Subject를 사용할 수 없고 DB global unique constraint로 강제한다. Subject는 TSU가 아니라 TSA service identity이므로 같은 service의 initial/re-key와 여러 TSU certificate는 같은 Subject를 사용하며 요청자 입력으로 바꾸지 않는다.

TSA CSR schema는 참고용이며 필수 gate가 아니다. `extensionRequest`가 없어도 수락하고 모든 요청 확장을 사용하지 않는다. CSR 구조·PoP·SPKI·프로젝트 Subject 입력 정책과 TSA I/A/V는 유지한다. CA는 모든 확장을 직접 생성하고 발급 인증서를 `tsaLeaf.cert.schema.json` 및 CP profile로 검증한다([상세 정책](../02-Certificate-Enrollment.md#csr-extension-policy)).

DN encoding 정리: `countryName`은 [RFC 5280 Appendix A.1](https://www.rfc-editor.org/rfc/rfc5280.html#appendix-A.1)의 `PrintableString (SIZE (2))`를 따른다. 기존 개요의 DirectoryString 선택을 C/O/CN 모두의 ASN.1 타입으로 확대하지 않는다.
