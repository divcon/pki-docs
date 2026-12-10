# 멀티플랫폼 PKI 및 Trust Anchor Lifecycle Management 설계 검토

- 일자: 2026-12-09 (KST)
- 상태: 설계 후보 / 내부 검토 전
- 목표: 서비스별 ICA를 원격 갱신하고, FOTA 의존성과 칩셋별 TA 개발 부담을 최소화하며 서버 측 키 침해에 대응한다.

## 1. 논의 배경과 핵심 결론

Android, Windows PC, Tizen TV 등 여러 플랫폼에서 E2E, Digital Legacy, C2PA 등의 서비스가 서로 다른 인증 목적을 가진다. 서비스 Root를 단말마다 고정하면 루트 교체 및 PQC 전환이 FOTA나 플랫폼 업데이트에 종속된다. 공통 TA를 개발하더라도 TEE OS, 칩셋, 빌드, 서명, 배포 및 검증 환경별 부담이 존재한다. 내부 공통 프레임워크 존재 여부는 확인되지 않았다.

**최종 후보:** 발급 권한과 신뢰 승인 권한을 분리한다. Platform Root CA는 서버에서 ICA 발급에만 사용하며 단말의 신뢰 앵커로 등록하지 않는다. 단말은 별도 Trust List 관리 공개키를 초기 신뢰 앵커로 보유하고, 승인된 ICA 목록을 원격으로 갱신한다. 최상위 관리 키 사고에는 독립적인 복구 키 또는 기존 플랫폼 업데이트 경로를 사용한다.

이는 모든 신뢰 앵커를 제거하는 설계가 아니라, 변경 빈도가 높은 서비스 신뢰 앵커를 동적으로 관리하고 초기 고정 신뢰를 최소화하는 설계다.

## 2. 검토 경위 및 대안

| 대안 | 얻는 효과 | 한계 / 판단 |
|---|---|---|
| Secure Boot | 제조사가 승인한 부팅 코드 검증 | 서비스 서버 신원이나 Trust List 승인과 별개 |
| Factory Attestation / RKP | 하드웨어 기반 단말 신원 및 키 증명 | RKP는 단말 생성 키에 인증서를 원격 발급하며, 다른 TA의 신뢰 앵커 갱신 기능은 아님 |
| SAK + DPoP / mTLS | 최초 하드웨어 증명 후 요청 키 소유 증명, 단말 등록 및 접근 제어 | 응답의 삼성 출처를 보증하지 않음. SAK 인터페이스와 불변성은 내부 확인 필요; RKP Attestation Key는 불변이 아님 |
| KeyMint / Keystore | 플랫폼별 보안 키 구현 추상화, 개인키 추출 위험 감소 | 일반 앱/OS의 인증서 검증 무결성을 하드웨어가 자동으로 보장하지 않음. 표준 KeyMint는 다른 TA의 Trust Store 갱신 인터페이스가 아님 |
| 공통 관리 TA | OS 외부에서 신뢰 및 로테이션 강제 가능 | 플랫폼별 포팅·검증 부담. 기존 인터페이스가 없다면 단말 개발 필요 |
| Server Attestation | 서버 실행 환경과 측정값 증명 | 하드웨어가 정상이라는 사실만으로 삼성 소유 서버임을 증명하지 않음 |
| 외부 Trust List / 서버 검증 | 루트의 중앙 관리와 배포 | 단말이 자체 검증하려면 목록의 출처 인증이 필요. E2E 신뢰 모델과 서버 검증 위임은 별도 검토 |
| 서명된 Trust List | DNS·TLS·배포 서버와 데이터 승인 권한 분리 | 초기 신뢰 앵커와 갱신·복구 절차 필요 |
| TUF 방식 | 임계치 서명, 기존/신규 키 집합 교차 승인, 버전 기반 로테이션 | 승인 임계치 이상 침해 또는 단말 검증기 침해는 독립 복구 필요 |

## 3. 후보 아키텍처

```mermaid
flowchart TD
  P[Platform Root CA - offline HSM] --> I1[E2E ICA]
  P --> I2[Digital Legacy ICA]
  P --> I3[Other eligible ICA]
  M[Trust List Management Key] -->|sign| L[Versioned Trust List]
  I1 -->|approved anchor| L
  I2 -->|approved anchor| L
  I3 -->|approved anchor| L
  L --> D[Distribution API / CDN]
  D --> V[Client trust verifier]
  A[Provisioned management public key] --> V
  R[Independent recovery key or update trust] -->|recover| A
  V --> S[Service-specific certificate validation]
```

| 구성 요소 | 역할 및 운영 |
|---|---|
| Platform Root CA | 오프라인 HSM, ICA 발급 전용. 개인키는 반출하지 않고 공개 인증서도 단말 신뢰 앵커로 사용하지 않음 |
| Service ICA | 서비스/환경/용도별 분리. 승인된 ICA 공개키 또는 인증서를 직접 신뢰 앵커로 지정 |
| Trust List Management Key | 발급 CA와 독립된 목록 승인 권한. 단말에는 최초 검증 공개키 탑재. 필요시 별도 제한된 서명키에 위임하되 권한 검증 필수 |
| Recovery Key | 선택적 별도 복구 권한. 운영 키와 독립된 보관 및 승인 절차. 최상위 갱신에만 사용 |
| Client SDK | 서명, 버전, 유효기간, 대상 서비스와 알고리즘 정책 검증, 원자적 저장 및 갱신 |
| Distribution API | 목록 배포 및 운영 상태 관리. 데이터 진위는 전자서명으로 검증하며 HTTPS는 별도 전송 보호로 사용 |

### ICA 직접 신뢰의 의미

RFC 5280의 인증 경로 검증은 설정된 신뢰 앵커에서 종료할 수 있다. ICA를 신뢰 앵커로 설정하면 상위 Platform Root의 인증서를 단말에 등록할 필요가 없다. 단, 검증 라이브러리별 partial-chain 지원을 확인하고, 신뢰 앵커 인증서 자체의 확장 필드나 만료가 자동 적용된다고 가정하지 말아야 한다. 서비스 ID, 환경, EKU, 이름 제약, 경로 길이, 허용 알고리즘 및 유효기간을 정책으로 명시하고 실제 검증기가 강제해야 한다. Subject 문자열만으로 ICA를 식별하지 않는다.

공통 Root로 모든 ICA를 통합하는 것은 내부 설계 후보이며, 외부 인증 정책(특히 C2PA)의 목적 제한, 승인된 루트 및 인증 체계 요구사항은 별도 확인한다. 예외적인 외부 루트도 동일 관리 계층에서 별도 신뢰 도메인으로 다룰 수 있다.

## 4. 로테이션 및 복구

| 사건 | 대응 | 전제/잔여 위험 |
|---|---|---|
| 정상 ICA 교체 | 신규 ICA 사전 등록, 중첩 기간 후 구 ICA 제거 | 모든 검증기가 최신 목록을 적용해야 함 |
| ICA 개인키 유출 | 목록에서 해당 ICA 제거, 신규 키 발급, 필요시 하위 인증서 폐기 | 캐시 및 오프라인 단말에서 즉시 반영 불가 |
| Platform Root 유출 | 발급 중단, 신규 Root/ICA 구성, 승인 목록 갱신 | 목록에 없는 공격자 ICA는 거부. 기존 ICA의 키 침해 여부 별도 확인 |
| 배포 서버/DNS 침해 | 유효한 서명 없는 목록 거부, 독립 배포 경로 확보 | 서비스 거부 및 과거 정상 목록 재전송 위험은 남음 |
| 관리 키 유출 | 독립 복구 키로 최상위 신뢰 교체 또는 FOTA/앱 업데이트 | 기존 키로 서명한 중단 명령은 신뢰할 수 없음 |
| 복구 키 또는 승인 임계치 전체 침해 | 독립 업데이트 신뢰 경로 사용, 필요시 서비스 중단 및 재등록 | 모든 독립 신뢰가 무너지면 원격 암호학적 복구 불가능 |
| 알고리즘 파괴 / PQC 전환 | 사전에 지원하는 독립 알고리즘과 복구 키로 전환 | 검증기 미지원 시 코드 업데이트 필요; PQC도 영구 안전하지 않음 |

### 권장 통제

- 운영 관리 키와 복구 키는 분리된 HSM, 관리자, 승인 정책 및 백업 체계로 운영한다. HSM은 개인키 반출 방지에 기여하지만 서명 권한 탈취나 알고리즘 파괴까지 방지하지는 않는다.
- 다중 키 임계치 서명(예: 독립 키 3개 중 2개)과 이종 알고리즘을 검토한다. HSM의 다중 관리자 승인과 암호학적 다중 서명은 별개다.
- 정상 갱신은 기존 및 신규 키 집합 승인, 비상 복구는 독립 신뢰 경로를 우선한다. 운영 키가 복구 권한을 무력화할 수 없도록 정책을 설계한다.
- 목록 버전/epoch, 만료, 대상 서비스, 키 식별자, 서명 알고리즘과 원자적 갱신을 검증한다. 신뢰 가능한 시간 또는 단조 상태가 필요하다.
- 만료된 목록은 중요 서비스에서 fail-closed하되, 오프라인 사용성 및 장애 정책을 결정한다. 관리 키 침해 시 공격자가 유효기간을 다시 서명할 수 있으므로 만료만으로는 복구되지 않는다.
- 서비스 중단은 독립된 서명 권한이나 플랫폼 업데이트, 서버 측 접근 차단 등으로 구현한다. 서버 차단은 정상 서버의 서비스를 중단할 뿐 가짜 서버에 대한 단말 신뢰를 제거하지 않는다.

## 5. RFC 및 참고 자료

- [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280), §6.1.1: 인증 경로 검증 입력과 신뢰 앵커.
- [RFC 5914](https://www.rfc-editor.org/rfc/rfc5914): Trust Anchor 정보 및 제약의 표현 형식. 서명된 관리 메시지는 RFC 5934와 구분한다.
- [RFC 5934](https://www.rfc-editor.org/rfc/rfc5934), §1.2.1, §4.5, §6: TAMP, CMS 기반 관리 메시지, Apex 운영/비상 키, 갱신 및 순서 검증. 비상 공개키는 암호화해 배포하고 복구 메시지에서 복호화 키를 제공한다. 비상 키는 Apex 교체 전용이며 한 번 사용 후 교체가 권고된다. 표준의 실제 권한·복구 동작과 사내 요구사항을 대조할 것.
- [RFC 6024](https://www.rfc-editor.org/rfc/rfc6024), §3.10–3.11: 재전송 방지 및 관리 키 손실·침해에서의 복구 요구사항. Informational 문서이며 모든 키의 동시 침해까지 복구한다는 보장은 아니다.
- [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449): DPoP, 클라이언트 키 소유 증명.
- [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161): TSA; TEE 검증은 RFC 자체가 아닌 서비스 위협 모델에 따른 요구사항.
- [TUF Specification](https://theupdateframework.github.io/specification/latest/): 키 집합 및 임계치 기반 업데이트 설계 참고.
- [Android Keystore](https://developer.android.com/privacy-and-security/keystore): 하드웨어 키 추출 방지와 키 사용 제약.
- [Android Key Attestation](https://source.android.com/docs/security/features/keystore/attestation): Attestation 및 보안 속성.
- [RFC 9334](https://www.rfc-editor.org/rfc/rfc9334): Remote Attestation 아키텍처.

이번 정리에서 RFC 5914/5934/6024 원문을 재확인했다. 나머지는 관련 참고 자료이며 이 문서에서 전체 규격을 다시 검증한 것은 아니다.

## 6. 구현 범위와 보안 경계

서버팀: CA/ICA 인벤토리, 승인 정책, HSM 서명, 버전별 목록 생성·배포, 로테이션 및 긴급 복구, 감사 로그, 호환성 관측, 공통 SDK 계약.

단말팀: 초기 관리/복구 공개키 탑재, 검증기 연동, 안전한 저장과 롤백 방지, 플랫폼 업데이트 및 실패 정책. 기존 보안 기능을 재활용할 수 있으면 신규 TA 개발을 줄일 수 있다.

OS 전체 침해까지 방어하려면 OS 외부에서 저장뿐 아니라 신뢰 검증과 사용 정책을 강제해야 한다. 일반 앱의 Keystore 접근 통제만으로 이를 충족하지 않는다. OS가 정상이라는 전제에서는 멀티플랫폼 공통 SDK 방식도 유효하며, 서버 측 키 로테이션과 사고 대응이라는 목적에 집중할 수 있다.

## 7. 다음 작업 / PoC

1. 지원 플랫폼별 검증 위치, 저장소, 기존 업데이트 신뢰 경로 조사. OS 침해 방어가 실제 요구사항인지 서비스별 확인.
2. 서비스별 ICA 및 외부 정책 제약 목록 작성. 단일 Platform Root 허용 여부와 격리 기준 확인.
3. RFC 5914/5934 기반 또는 TUF 참고형 목록 포맷 및 관리 프로토콜 결정. 표준 준수 주장 전 적합성 검토.
4. 정상 로테이션, ICA/Root 유출, 관리 키 유출, 비상 키 복구, 오래된 목록/시간 조작, 오프라인, PQC 미지원 단말 테스트.
5. Android와 PC 등 두 개 플랫폼으로 PoC: Platform Root 미탑재, ICA 직접 신뢰, 서명 목록 갱신, 재전송 차단 및 독립 복구 검증.
6. 성과 지표: FOTA 없이 교체 가능한 ICA 비율, 갱신 적용률, 사고 탐지 후 폐기 적용 시간, 실패율, 오프라인 영향 및 플랫폼 통합 비용.

**과제명 후보:** 멀티플랫폼 Trust Anchor Lifecycle Management 및 Crypto-Agility 플랫폼.
