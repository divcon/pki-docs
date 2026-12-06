# C2PA Certificate Platform 설계 개요

이 프로젝트는 C2PA 요구사항을 분석해 Claim Signing·TSA 인증서를 발급하고 상태를 관리하는 CA 서버를 설계한다. 현재 산출물은 설계이며 구현·운영·적합성 승인 완료를 뜻하지 않는다. 상위 Root·First 설계는 [root-key-design](../root-key-design/README.md)에서 관리한다.

## 1. 구현할 범위

Certificate Platform은 신청자·제품·서비스 자격을 확인하고 CSR 및 필요한 Evidence를 검증한다. 승인된 profile로 인증서를 발급하고 발급 원장·폐지·상태 서비스·감사·복구를 관리한다. 개인키는 해당 키 소유 시스템의 보호 경계에 둔다.

콘텐츠의 Claim 서명, Manifest 생성, RFC 3161 timestamp 생성과 신뢰 시간은 외부 Generator Product 또는 TSA의 책임이다. 이 저장소에서는 CA 연동에 필요한 수용 기준을 설계한다. Certificate Platform이 arbitrary payload 서명 서비스나 network TSA를 제공하는 범위는 아니다.

## 2. 발급 경로와 주요 구분

| 경로 | 발급 판단 | 상세 계약 |
|---|---|---|
| Claim AL1 | 적격 제품·instance, secure credential, CSR·동의·현재 자격 | [Claim 요청](claim-signing-enrollment-request/README.md) |
| Claim AL2 | AL1 공통 조건에 더해 승인 provider의 O.1~O.4 Dynamic Evidence | [CSR·Evidence](claim-signing-enrollment-request/02-CSR-and-Dynamic-Evidence-Requirements.md) |
| Base TSA | 승인 operator/service, key ownership, CA business practices, 최종 TSA 인증서 profile | [TSA 요청](tsa-leaf-enrollment-request/README.md) |
| Optional attested TSA | base 조건에 별도로 채택한 CPS/provider 확장 | [TSA 확장](tsa-leaf-enrollment-request/02-CSR-and-Attestation-Requirements.md) |

Base TSA enrollment는 Compound Evidence를 요구하지 않는다. TEE 실행·키 보호·timestamp 전용·single-active-key 의무는 runtime·구현·운영 수용 기준으로 확인한다. 선택적 attestation과 staged activation을 기본 발급의 C2PA 필수 wire로 취급하지 않는다.

Claim의 현재 요청 문서는 body와 검증을 소유한다. Endpoint·response·retry·state 전체는 아직 구현 계약으로 확정되지 않았다. TSA API나 부록의 대안을 Claim에 자동 적용하지 않는다. Max-AL2 제품은 AL1/AL2 제공 조건을 함께 만족해야 하며, AL1만 구현한 상태를 해당 제품의 production 준비 완료로 표시하지 않는다.

## 3. 문서별 수정 기준 위치

| 정할 내용 | 기준 문서 |
|---|---|
| 경계·컴포넌트·공통 불변조건 | [01 Architecture](01-Architecture-Foundation.md) |
| 규범 요구 설명, CSR 요청 확장·Subject 공통 정책, 최종 certificate profile | [02 Enrollment](02-Certificate-Enrollment.md) |
| Claim body·Evidence 세부 필드·서버 gate·미결정 값 | [Claim 요청 묶음](claim-signing-enrollment-request/README.md) |
| TSA body·API·선택적 Evidence | [TSA 요청 묶음](tsa-leaf-enrollment-request/README.md) |
| 외부 장치 runtime acceptance | [03 Runtime](03-On-Device-Runtime.md) |
| CA 보안·상태·수명주기·server activation·복구·운영 gate | [04 Operations](04-Security-and-Operations.md) |
| 구현 순서·시험 목록·evidence·release 판정 | [05 Roadmap](05-Conformance-and-Roadmap.md) |

CSR 요청 확장을 최종 인증서에 복사하지 않는다. CSR schema는 참고용이며, strict DER·PoP·SPKI·Subject 입력 정책과 CA가 구성한 최종 인증서 검증은 유지한다. 세부 사항은 [CSR 공통 정책](02-Certificate-Enrollment.md#csr-extension-policy)을 따른다.

## 4. 현재 남은 결정

- 첫 구현 대상: Claim AL1·AL2·base TSA 중 선택 필요. Android Key Attestation은 AL2 provider 선택이며 운영 profile 승인은 별개다.
- Key-reuse identity, provider trust/freshness/reference values, API·저장소·운영 수치와 승인 책임의 미결정 값이 남아 있다.
- 현재 production 승인 attestation provider와 실제 발급·HSM·복구 시험 증거는 준비되지 않았다. `OD-KEY-01` 등 필수 결정이 닫히기 전 production issuance를 활성화하지 않는다.
- Root·First 키 생성과 인증서 발급 절차는 별도 설계 축이다. 기존 ceremony 폴더는 비웠으며 실행 가능한 운영 절차가 있다는 뜻으로 인용하지 않는다.

다음 작업은 [구현 백로그](05-Conformance-and-Roadmap.md#6-구현-roadmap)에서 시작한다. 부록은 설명 또는 대안 검토이고, 감사 기록은 당시의 검토 이력이다. 현재 계약은 위 기준 문서에서 수정한다.

## 5. 근거와 상태 관리

두 설계 디렉터리는 독립적인 사실 근거가 아니다. 원문은 [자료 목록](../references/sources.md)을 통해 확보하고 상세 문서가 지정한 commit·version·hash·조항으로 검증한다. 원문 조건, 프로젝트 강화 정책, 미승인 제안을 구분한다. 과거 개요의 API·activation·시험 상세는 위 상세 문서로 이관했으며, 별도 문서를 복제해 관리하지 않는다.
