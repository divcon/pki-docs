# 05 — Conformance and Roadmap

> 상태: 구현 착수용 설계·검증 백로그. 구현·실환경 시험·production 승인을 완료했다는 뜻이 아니다. 첫 구현 profile과 실행 기술은 아직 선택하지 않았다.

> **2026-09-02 TSA enrollment 정정:** Base TSA Leaf enrollment은 per-request Compound Evidence를 요구하지 않는다. TEE/key/purpose/single-active는 runtime/implementation/operations acceptance로 검증하고, Custom Attestation 및 staged activation 시험은 그 optional project/CPS mechanism을 채택한 범위에만 적용한다.

## 1. 문서 목적과 검증 범위

관리 기준:

- Certificate Platform 구현 검증과 외부 runtime acceptance 검증의 분리
- Claim Signing enrollment, TSA enrollment, RFC 3161/C2PA 상호운용의 검증 범위
- Generator Product Conformance와 CA/TSA 운영·Trust List 준비의 분리
- production, pilot와 development 환경별 목표

## 2. Requirement Traceability

관리 기준:

- requirement ID, 외부 원문 source/version/locator, 요구 수준과 owner
- design section, implementation, test, evidence와 상태의 연결
- C2PA/RFC 요구와 CA CPS·프로젝트 강화 정책의 구분
- CP 1522~1564의 Claim product-name control, Subject/Applicant Representative authorization, Claim certificate-information accuracy, Subscriber Agreement/Terms of Use, 24×7 status, revocation과 Root warranty를 02/04 enforcement point 및 발급별 evidence에 연결. Claim agreement gate를 TSA에 자동 확장하지 않음
- activation server transaction·signed artifact contract는 04, device-side acceptance는 03, end-to-end test/release evidence는 05로 owner를 고정
- not-applicable rationale, waiver와 미결정 source 처리
- C2PA/RFC 필수, 01 공통 불변조건, 04 mandatory fail-closed predicate와 provider/runtime production gate는 non-waivable이며 미충족 시 blocker로 남는다는 원칙
- architecture 문서를 사실 근거가 아닌 design locator로만 사용하는 원칙
- 상세 RTM baseline은 Phase 2 구현 착수 전에 승인할 하위 산출물로 작성

## 3. Verification Strategy

관리 기준:

- Claim AL1/AL2 Leaf 발급 positive/negative/boundary/concurrency 시험
- Base TSA Leaf enrollment 시험과 runtime TEE/key/purpose/single-active acceptance 시험의 분리. Optional Custom Attestation·staged activation을 채택하면 signer/audience/key/certificate/freshness/counter/replay·rollback 시험 추가
- CSR/certificate profile regression과 CA/HSM failure 시험
- RFC 3161 및 C2PA 2.4 known-answer/interoperability 시험
- TSA key compromise 시 해당 certificate revocation과 해당 key의 과거·현재 TimeStampToken 전체 불신, incident 통지·acknowledgement 시험
- TSA non-compromise cessation에서 CRL reasonCode `unspecified(0)`/`affiliationChanged(3)`/`superseded(4)`/`cessationOfOperation(5)`와 revocationTime 경계를 시험하고, reasonCode absent/그 밖의 값이면 해당 key의 모든 TimeStampToken을 거부하는 RFC 3161 §4 negative 시험
- 24시간 online sync-attempt miss, declared-accuracy drift-stop, 공인 leap-second step/smear를 서로 분리한 trusted-time 시험
- Claim Subscriber Agreement/affiliated Terms of Use가 없거나 stale/wrong-version이고 Subject·대표자 권한 또는 certificate 정보가 부정확한 Claim 발급의 negative 시험
- Trust List schema PASS와 별개로 current/history service status의 필드 존재, exact C2PA status URI, RFC 3339 시각과 history 순서를 검증하고 missing/unknown URI/malformed time/rollback을 거부하는 negative 시험
- parser fuzzing, replay, tenant isolation, rollback, fault injection과 privacy 검증
- Evidence-required profile에서 provider `DISABLED`, stale/expired/rollback trust bundle 또는 hardware evidence 누락 시 그 profile의 요청 거부·CA/HSM 미호출 검증. Activation 계약 누락은 해당 runtime activation을, non-production artifact 유입은 production 사용을 차단
- 시험별 expected result, 발급 여부, audit와 cleanup 원칙

### 3.1 상세 시험 목록

#### 3.1.1 Claim Signing Leaf 발급 시험

- AL1/AL2 정상 발급
- AL1 기본 profile에서 Evidence 없는 정상 발급과 unexpected Evidence 거부
- AL2에서 C2PA semantic O.1~O.4와, 승인된 provider profile이 정한 프로젝트 wrapper `evidenceItems=1..N_p` 조건 적용
- 신청 제품과 CPL record/DN·status·권한·Max AL 및 attestation method 확인 실패, 또는 최종 Subject의 CPL DN 불일치
- CSR C/O/CN 누락과, CA가 선택한 제품 식별 방식별 CSR DN 차이 처리를 구분
- CSR PoP 실패와 CSR/Evidence key mismatch
- challenge replay/expiry/cross-Subscriber 사용
- O.1~O.4 일부 누락 또는 `NOT_PROVEN`
- AL2 Leaf 90일, AL OID, CPL ID, EKU 및 OCSP 프로파일 검증
- 같은 요청의 동시 재시도에서 단일 인증서만 발급
- 승인된 identity profile이 있을 때 과거·폐기·만료 및 다른 profile의 동일 public-key 재사용·encoding variant 거부; 현재는 profile 미승인으로 issuance 비활성

#### 3.1.2 Base TSA Signing Leaf 발급 시험

- secure enrollment credential과 CA business practices에 따른 현재 I/A/V 승인 확인
- CSR 서명에 의한 `K_tsu` ownership/PoP, CSR Subject 구조·C/O/CN, 인증된 operator와 `tsaServiceId`/`tsuInstanceId` 및 최종 Subject의 결속 검증
- CSR Subject로 서비스가 확인되지 않는 경우와 별도 서비스 정보로 확인되는 경우의 DN 차이 처리를 구분하고, CA 절차 및 요청정보의 정확성 검증 확인
- `INITIAL`과 `REKEY`에서 Evidence 없는 정상 발급과 unexpected Evidence 거부
- `REKEY`의 새 key·새 CSR, current-certificate binding과 같은 key 재사용 거부
- 같은 요청의 동시 재시도에서 단일 인증서만 발급
- TSA Leaf의 critical EKU, 정확히 하나의 `id-kp-timeStamping`, KU/BC/policy/AIA/CRL 검증
- signed device state가 없거나 기존 key가 아직 active라는 이유만으로 base 발급을 거부하지 않음

#### 3.1.3 Optional attested TSA profile 발급 시험

이 절은 CA가 별도로 승인한 Evidence-required CPS/provider profile에만 적용한다.

- 승인된 TA/TEE와 Evidence에 결속된 `K_tsu` 정상 발급
- 알 수 없는 Root/profile과 폐기된 AK/SAK
- TA measurement/version/signer 불일치
- profile이 요구한 debug lifecycle, TCB, rollback, exportability와 purpose/algorithm predicate 미달
- Attestation subject key와 CSR key 불일치
- `INITIAL`/`REKEY`의 fresh Evidence와 replay 거부, challenge flow를 사용하는 profile의 challenge/audience 검증, base↔attested profile 무단 전환 거부

#### 3.1.4 외부 TSA TA runtime/activation acceptance 시험

- SHA-256/384/512 정상 요청
- 잘못된 digest 길이와 미지원 algorithm
- nonce 포함/미포함, 동일성 및 replay 시험
- 지원/미지원 policy와 extension
- C2PA 요청에서 `certReq=true` 및 TSA leaf/intermediate 포함
- `certReq=false` C2PA 요청 거부 또는 명시적 profile 오류
- 고유 serial의 재부팅·crash 복구
- 잘못된 시간 형식, accuracy 및 drift 초과 시 발급 중단
- ESSCertIDv2와 TSA signer certificate binding
- 한 `tsuInstanceId`에서 두 key를 동시에 `SIGNING_ACTIVE`로 만들거나 timestamp에 사용하는 전환 거부
- 새 TSA Leaf의 사전 발급과 runtime key activation을 분리하고, 기존 key가 active라는 이유만으로 인증서 발급 자체를 막지 않음
- TSA Leaf 만료·폐기·잘못된 EKU에 대한 token 검증 실패

#### 3.1.5 외부 C2PA 2.4 상호운용 시험

- 단말에서 Claim 서명 → 로컬 Timestamp → C2PA Manifest 완성
- Validator가 Claim Signing chain과 TSA chain을 서로 독립적으로 검증
- 신규 Claim 생성의 protected integer label 33 `x5chain` 순서와 root 제외
- Validator의 deprecated string `x5chain` label 수용 및 두 label 동시 존재 시 C2PA 우선순위
- v2 payload, `CounterSignature` Sig_structure와 `sigTst2` 결합 검증
- C2PA Trust List와 TSA Trust List를 분리 적용
- 서버 signing endpoint 없이 offline On-Device TSA가 동작함을 검증
- 인증서 폐기 후 OCSP/CRL publication, Validator 결과와 외부 TSA의 bounded status-refresh 중단 정책 확인


## 4. 적합성 Workstream

관리 기준:

- Certificate Platform의 CP/CPS 준수와 PKI 운영 증거
- 외부 Generator Product의 Specification/GPSA/CPL 책임
- On-Device TSA operator의 TSA Practices와 runtime acceptance 증거
- Claim Signing Trust List와 TSA Trust List의 독립 준비
- certificate/token sample, interoperability와 audit 자료

## 5. Test Evidence와 재현성

관리 기준:

- source/profile/build/harness/provider/reference-value version
- source Git commit/path/blob object ID/SHA-256, actual validator-loaded byte digest와 dirty-worktree rejection result
- fixture와 실행환경 digest, expected/actual result
- certificate/token/log/report artifact와 승인자
- warranty decision, Agreement/Terms version·digest·scope·effective interval, legal approval과 final-gate recheck 결과. Raw contract와 개인정보는 restricted legal repository 밖으로 복제하지 않음
- deviation·waiver·known issue 추적
- private key와 불필요한 개인정보를 evidence bundle에 포함하지 않는 원칙

## 6. 구현 Roadmap

### Phase 1 — 정책과 구조 확정

- CA topology, profile, identifier, provider, trusted-time·validity 정책 확정
- RTM baseline, OpenAPI/error contract, profile-conditional Evidence/provider schema, certificate-profile version pin과 DB/lifecycle invariant 승인

### Phase 2 — Enrollment 기반

- transaction, CSR verifier, policy engine과 certificate template 구현; Claim AL2/optional TSA profile에만 challenge/Evidence verifier 추가

### Phase 3 — Lifecycle과 운영

- re-enrollment, 04 contract에 따른 Certificate Platform의 activation resource/wire/orchestration/reconciliation, OCSP/CRL, revocation, audit, incident와 recovery 구현

### Phase 4 — 외부 provider/runtime acceptance

- TEE controls와 설계·시험·운영 evidence, RFC 3161/C2PA 상호운용 및 fault evidence 승인. Optional provider Evidence/activation을 채택하면 device verification·execution·authenticated observation도 추가

### Phase 5 — Production·적합성 준비

- HSM ceremony, CPS/TSA Practices, Trust List, security review와 운영 drill 완료

각 phase의 실행 상태는 아래 표로 관리한다. 담당자는 아직 미배정이며, 아래 순서는 제안이다.

| 작업 | 시작 조건 | 구현 결과와 통과 기준 | 현재 상태 |
|---|---|---|---|
| I01 첫 발급 경로 선택 | AL1·AL2·base TSA 비교, 대상 제품/서비스 확인 | 선택 profile·제외 범위·이유 기록; max-AL2 제품의 AL1/AL2 동시 제공 조건 보존 | 선택 필요 |
| I02 적용 원문·계약 고정 | I01 | pinned source/profile hash, 요구→설계→시험 표, API/schema·오류·DB 계약 승인 | 설계 자료 있음, 승인 필요 |
| I03 CSR 검증·최종 인증서 생성 | I02 및 key-reuse identity 승인 | strict DER/PoP/SPKI/Subject 검사, CSR 요청 확장 미사용, 서버 template·최종 cert 검증; 잘못된 입력에서 signer 미호출 | 미구현 |
| I04 원장·발급·재시도 | I03 | 동시·중복 발급 방지, signer 성공 후 저장 실패 복구, 같은 결과 재조회; test CA로 end-to-end 검증 | 미구현 |
| I05 profile별 인증·Evidence | I02 | AL1 credential / AL2 승인 Android profile / base TSA I/A/V별 gate와 부정 시험. Optional TSA attestation은 채택 시에만 추가 | 미구현·운영 결정 필요 |
| I06 폐지·상태·감사·복구 | I04 | 원장과 공개 상태 대조, 기한·권한·장애 시험 및 evidence bundle | 미구현 |
| I07 HSM·외부 runtime·운영 승인 | I03~I06, Root/First 설계 및 실제 환경 | 키 통제·복구 PoC, 외부 runtime acceptance, CPS·감사·등록 증빙 | 미검증 |

I03~I06은 승인된 범위의 격리된 test CA에서 검증한다. 실제 발급 gate를 시험을 위해 자동 면제하거나 production 경로를 활성화하지 않는다. 현재 `OD-KEY-01` 등 미승인 결정 때문에 production issuance는 비활성 상태다. 상세 미결정 값의 기준 위치는 [Claim 결정 register](claim-signing-enrollment-request/03-Server-Validation-Traceability-and-Gaps.md#6-operations-decision-register), [TSA gaps](tsa-leaf-enrollment-request/03-Server-Validation-Traceability-and-Gaps.md), [운영 결정 register](04-Security-and-Operations.md#103-production-전-결정-register)다.

## 7. Provider·deployment 결정 관리

관리 기준:

- Claim AL2/optional TSA profile의 provider trust root, Evidence schema/identifier, Reference Value와 status source
- TSA TA/TEE 구조, TSU identity와 trusted-time 정책; Attestation Service/activation은 채택 여부와 범위
- certificate validity, key rotation, serial persistence와 Evidence retention
- 결정 owner, due date, 승인 상태, 영향 범위와 대안
- Optional Evidence profile에 필요한 증거가 승인되기 전 해당 provider/version을 비활성화하는 원칙. Base TSA profile까지 자동 차단하지 않음
- 현재 production `ENABLED` attestation provider는 없으며, 향후 승인된 provider registry/release artifact만 `DISABLED → ENABLED` 전환의 authoritative source가 됨

## 8. Release Gate

관리 기준:

- architecture/정책/profile/API가 versioned·approved 상태인지
- pinned source Git blob과 release manifest digest가 재현되고 dirty checkout이 release input에서 거부되며, Trust List schema `$ref` closure와 독립 semantic status gate가 모두 통과하는지
- 요구 추적과 필수 시험·보안 review가 완료됐는지
- CA/HSM/status, incident, monitoring, privacy와 DR가 운영 가능한지
- Evidence-required profile이면 대상 provider의 trust/schema/reference/fault evidence가 승인됐는지
- Evidence-required profile의 미승인 provider·trust rollback은 그 profile의 발급을, activation evidence 누락은 해당 runtime activation을, non-production artifact는 production 사용을 fail-closed하는지
- Generator/TSA external acceptance와 Trust List 준비가 충족됐는지
- Claim Subscriber Agreement/Terms of Use와 certificate warranty evidence, Trust List 대상 ceremony evidence가 충족됐는지
- TSA key-compromise handoff, leap-second readiness와 activation contract E2E acknowledgement가 통과했는지
- Certificate Platform gate, provider activation gate와 외부 runtime acceptance gate를 각각 판정하는 방식

## 9. 향후 산출물과 완료 기준

관리 기준:

- RTM, test plan/catalog, interoperability matrix와 evidence bundle 형식
- Conformance/Trust List checklist, roadmap와 decision backlog
- release checklist 및 blocker/waiver 기록
- 모든 필수 요구가 승인된 evidence로 추적되고 미결정 provider가 production에 진입하지 않는 완료 기준
