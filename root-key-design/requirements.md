# 요구사항과 확정 범위

## 현재 결정

| ID | 결정 | 적용 범위 |
|---|---|---|
| R01 | 서비스·기기 플랫폼의 ICA를 발급하는 공통 Root를 운영한다. 첫 대상은 C2PA다. | 콘텐츠 서명과 CA 서명 분리 |
| R02 | Global과 CN은 같은 Root를 사용한다. CN에 Root·First 키 보관용 HSM을 구축하지 않는다. | 중앙에서 서명하고 공개 인증서를 전달. 개인키를 CN에 복제하지 않음 |
| R03 | CA 발급은 저빈도이며 일상 발급에서 중앙 Root와 CN의 실시간 연결에 의존하지 않는다. | CSR·인증서 비동기 전달, 상태·신뢰 목록 배포 별도 |
| R04 | Root·공용 First 개인키를 Global의 HSM에 보관한다. | HSM 제품·서비스·배포 방식과 두 키의 자원 공유 여부는 미정. 하위 CA 키 보관은 인계 대상 |
| R05 | Root → 공용 First ICA 하나 → 하위 Issuing ICA → leaf 구조를 사용한다. | 우리 측 Trust List 등록 인증서를 하나로 유지하는 목표. Claim/TSA 목록별 적용은 확인 필요 |
| R06 | C2PA CP를 공통 운영 정책의 주요 참고 자료로 사용한다. | 범용 Root의 자율 채택 통제와 C2PA 참여 CA의 의무 구분 |
| R07 | Root·First의 ICA 발급은 최소 2인이 통제한다. 두 키는 같은 담당자 그룹이 사용하고 그중 한 명이 실행한다. | N/M, 실행자의 승인 포함 여부, 실제 권한 설정은 미정. 개인별 계정 사용 |
| R08 | TSA ICA를 받은 운영 조직이 TSA 구현·운영을 맡는다. | 중앙은 인증서 발급·인계·증빙 조건 정의 |
| R09 | CRL을 발행하지 않고 OCSP를 사용한다. | 발급 CA별 응답자 위임·상태 배포·장애 처리 필요 |
| R10 | 단말의 신뢰 앵커 교체와 향후 PQC 전환을 설계한다. 현재 갱신 수단은 FOTA다. | 갱신·복구 상세는 별도 설계 |
| R11 | First는 중앙에서 운영한다. 중앙 운영팀이 있다면 그 팀이 맡는다. | 실제 조직명·담당자·승인 역할 배정은 보류 |
| R12 | 공용 First 아래 하위 ICA의 부서·용도별 구분을 고려한다. | 단말은 C2PA Trust List 기반으로 신뢰. 단말별 부서 허용 정책은 요구하지 않음 |
| R13 | Root·First를 모두 신규 생성하는 절차를 설계한다. | 하위 Issuing ICA는 이번 생성·감사 범위 밖이며 시스템 관리 대상 |

## 규범 요구의 추적 위치

아래 N01~N08은 기존 문서의 추적 ID를 보존한 탐색표다. 요구의 원문·적용 범위·예외·버전은 [conformance-analysis](conformance-analysis/README.md)에서 관리하고, 이 요약을 독립적인 근거로 사용하지 않는다. 범용 Root의 자율 채택과 C2PA 참여 CA의 의무를 구분하며 V01은 미확정이다.

| 기존 ID | 주제 | 분석 기준 위치 |
|---|---|---|
| N01 | 동일 키 재발급 제한·re-key 검증 | [운영 분석](conformance-analysis/02-management-and-operations.md): O18, [해석 질문](conformance-analysis/05-design-inputs-and-open-questions.md): Q06 |
| N02 | 발급 인증서 기록·만료 후 보존 | [운영 분석](conformance-analysis/02-management-and-operations.md): O11 |
| N03 | Claim OCSP 및 하위 CA·TSU 상태 제공 | [운영 분석](conformance-analysis/02-management-and-operations.md): O23–O26 |
| N04 | CA backup·복구·off-site·archive 금지 | [운영 분석](conformance-analysis/02-management-and-operations.md): O14–O16 |
| N05 | TSA 시간·전용 키·모듈·on-device 조건 | [인계 요구](conformance-analysis/04-conformance-and-evidence.md): T01 |
| N06 | audit·공개 업무관행·기록별 보존 | [운영 분석](conformance-analysis/02-management-and-operations.md): O01, O12–O13 |
| N07 | Claim 자격·동의·제품/AL·폐지 인계 | [적합성](conformance-analysis/04-conformance-and-evidence.md): E09–E13, [운영](conformance-analysis/02-management-and-operations.md): O21–O22 |
| N08 | 생성 증거·독립 입회·등록 자료 | [생성 통제](conformance-analysis/03-ceremony-script-requirements.md): C01–C10, [등록 증거](conformance-analysis/04-conformance-and-evidence.md): E02–E04 |

<a id="hierarchy"></a>
<a id="subordinate-scope"></a>

## 계층·적용 범위의 설계 선택

- Root → First → Issuing → leaf의 `pathLen` 후보는 각각 2/1/0이다. 실제 profile·issuer/AKI·경로 검증과 Claim/TSA 목록별 수용 확인 전에는 승인값으로 쓰지 않는다. 공용 First 하나를 등록하려는 목표가 두 Trust List의 수용을 보장하지 않는다.
- 범용 Root에는 키 보호·다인 통제·생성 증거·backup·기록·사고 대응을 공통 정책으로 채택한다. C2PA 전용 OID를 모든 범용 인증서에 넣거나, 미등록 상위 Root의 CP 의무가 면제됐다고 해석하지 않는다.
- CN은 공개 인증서·상태 정보를 비동기로 받는다. OCSP mirror/replica를 사용할지는 후속 결정이며 상태 freshness·지연·오프라인 허용 범위를 검증한다. 개인키를 CN에 이전하지 않는다.

<a id="rekey"></a>
<a id="records"></a>
<a id="ocsp"></a>

## 발급 이력·상태 정책

같은 발급 CA가 이미 인증서를 발급한 키의 재발급과 다른 CA의 최초 cross-sign을 구분한다. Root 자기서명·cross-sign 해석은 Q06에서 관리한다. 신규 키 여부를 판정하는 public-key identity 알고리즘은 승인할 입력형·정규화·known-answer test와 함께 정한다. C2PA Leaf의 `OD-KEY-01` 미결정을 임의의 SPKI digest로 해소하지 않는다.

발급 원장은 issuer와 공개키의 과거 발급 이력을 추적한다. 전체 인증서 보존 종료 뒤에도 재발급 차단용 최소 이력을 서비스 수명 동안 보존하는 안은 개인정보·보존정책 승인이 필요한 제안이다. 개인키는 원장에 넣지 않는다.

CRL을 사용하지 않는 R09에 따라 발급 CA별 OCSP 위임·게시·장애 책임을 설계한다. Root→First, First→Issuing, Issuing→leaf의 issuer별 응답자와 권한을 구분하며 Root 키가 매 OCSP 응답에 서명하는 구조를 목표로 하지 않는다. 자기서명 Root 신뢰 제거는 단말 신뢰 저장소/업데이트 절차로 처리한다. 직접 위임 조건의 원문과 검증 과제는 [M07 이관 항목](conformance-analysis/05-design-inputs-and-open-questions.md#legacy-matrix-handoff)을 따른다.

C2PA 발급 기록의 만료+최소 1년 조건과 Claim OCSP 보존 의무는 분석의 O11/O23을 따른다. 범용 Root 기록과 하위 CA·TSU OCSP도 만료+1년으로 맞추는 것은 프로젝트 공통 정책안이다. 모든 로그에 같은 1년 규칙이 적용된다고 해석하지 않으며 생성 증거·보안 로그·감사 기록별 최종 기간을 별도로 승인한다.

<a id="backup"></a>
<a id="lifecycle"></a>
<a id="revocation"></a>

## 다인 통제·복구·사고 대응

생성, 키 사용, 관리자 변경과 복구는 별개의 통제 대상이다. N/M과 실행자의 승인 포함 여부는 미정이다. 개인별 승인 자격·HSM/인프라 관리 권한을 구분하고 담당자 교체 때 개인 승인 비밀을 승계하지 않는다. 승인 수 부족을 임시 단독 실행으로 우회하지 않는다. 구체 승인 대상 결합과 우회 시험은 [CA 앱 검증](ca-software-requirements.md#control-verification)에서 관리한다.

키·원장·외부 상태는 복구 뒤 서로 대조해야 한다. 이미 외부에 전달한 발급·폐지 결과를 원장 손실로 잊거나 복구된 키만으로 재실행하지 않는다. 보호된 키 backup과 개인키 archive를 구분하고 CN 공개자료 replica를 키 backup으로 세지 않는다. Backup의 실제 위치·권한·off-site 판단·복구 후 다인 통제는 실환경 검증이 남아 있다.

침해 시 신규 서명 중지, 영향 범위 조사, 발급 인증서 폐지/공개 상태, First Trust List 제거와 Root 신뢰 업데이트를 별도 조치로 추적한다. 내부 중지만으로 외부 단말의 즉시 신뢰 제거를 보장하지 않는다. 종료 뒤 상태 제공·기록 보존 책임도 인계한다.

<a id="issuance"></a>
<a id="tsa-handoff"></a>

## 하위 CA·TSA 인계와 미승인 수치

중앙은 Root/First 운영과 하위 CA 자격·프로파일·인계 증거를 관리한다. Claim 가입·제품 자격·AL·조건부 Evidence·동의·재인증은 [C2PA 발급 설계](../c2pa-design/README.md)의 책임이다. TSA 조직은 시간·TEE·전용 키·상태를 입증한다. Phone on-device, TV backend/on-device 선택은 해당 제품의 배포 결정과 증거를 필요로 하며 Root 앱이 TSA runtime을 구현하지 않는다.

기존 운영 초안의 OCSP 응답 유효기간 24시간·재생성 6시간, 응답자 인증서 30일, 예정 발급 2영업일·복구 1영업일·복구 시험 연 1회 및 중요 정책 변경 2인 검토는 **승인 전 후보값**이다. CP 의무 수치로 인용하지 않는다. 확정 때 책임·가용성·지연·복구 시험 근거를 함께 남긴다. CA backup/recovery 계획의 연간 검토라는 원문 조건과 연 1회 복구 시험 제안은 별개다.

## 남은 확인

| ID | 결정할 내용 | 관리 위치 |
|---|---|---|
| V01 | 미등록 상위 Root의 조항별 적용·증거 범위 | [Q05와 인계 과제](conformance-analysis/05-design-inputs-and-open-questions.md) |
| V02 | First→TSA Issuing 계층·issuer/AKI, 두 Trust List 수용 | [Q02](conformance-analysis/05-design-inputs-and-open-questions.md) |
| V03 | 생성·서명·관리·복구 통제와 CLI/알고리즘 검증 | [통제 PoC](ca-software-requirements.md#control-verification) |
| V04 | 단말 저장소·검증·갱신·오프라인·FOTA·복구 권한 | [신뢰 앵커 교체](trust-anchor-migration.md) |
| V05 | PQC의 HSM·프로파일·단말 검증기·업데이트 지원 | [PQC 전환](trust-anchor-migration.md#7-양자내성-전환) |

기존 ceremony 폴더는 비웠다. 실제 도구·프로파일·담당자·승인·증거를 연결한 절차는 [생성 통제 분석](conformance-analysis/03-ceremony-script-requirements.md)을 입력으로 새로 작성해야 한다. 작은 CA 앱의 서버/스크립트 형태·언어·DB·API는 미정이며 EC2·Lambda·S3·웹 승인 포털을 확정 구성으로 보지 않는다.
