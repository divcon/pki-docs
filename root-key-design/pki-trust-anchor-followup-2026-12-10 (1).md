# 멀티플랫폼 PKI 신뢰 관리 아키텍처 — 2차 검토

- 일자: 2026-12-10 (KST)
- 범위: 1차 설계 이후 오전 대화에서 추가된 논점만 정리
- 상태: 아키텍처 후보 검토. 구현 또는 보안 승인 완료 아님.

## 1. 핵심 결론

서비스별 Root CA를 단말에 고정하는 대신, 내부 Platform Root가 서비스별 ICA를 발급하고 독립된 신뢰 관리 권한이 서명한 Trust List를 통해 ICA를 직접 Trust Anchor로 사용하는 방식은 기존 Single Purpose Root의 대안이 될 수 있다. 단, 검증 관점의 목적별 격리와 발급 계층의 독립성은 동일하지 않으며 중앙 신뢰 관리 권한에 공통 침해 위험이 집중된다.

## 2. 보편성 및 선행 사례

- eIDAS Trusted List: 서명된 신뢰 목록에 등록된 서비스 인증서를 신뢰 판단의 근거로 사용하는 유사 사례. 내부 단일 Platform Root 및 단말 저장소 주입까지 동일하다고 볼 수는 없다.
- Windows CTL, Chrome Root Store, Android Conscrypt: 신뢰 목록 또는 저장소를 독립적으로 갱신하는 선행 사례. 제안 전체와 동일한 내부 서비스 PKI 구조라는 근거는 아니다.
- Google/Apple 내부 서비스 PKI의 전체 구조와 설계 선택 이유는 공개 자료로 확정할 수 없다. 공개 사례의 부족은 기술의 부재나 신규성을 증명하지 않는다.
- 참고: https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/Trusted+Lists ; https://source.android.com/docs/core/architecture/modular-system/conscrypt ; https://google.github.io/chromerootprogram/ ; https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/configure-trusted-roots-disallowed-certificates

## 3. 멀티플랫폼 도입 논리

OS 또는 브라우저 공급자는 자체 신뢰 저장소 및 업데이트 경로를 활용할 수 있다. 여러 공급자의 OS 위에서 서비스를 운영하는 제조사·서비스 사업자는 모든 플랫폼의 업데이트 경로를 동일하게 통제하기 어렵다. 따라서 서비스의 신뢰 수명주기를 OS의 수명주기에서 분리하고, 공통 프로토콜로 서비스별 ICA의 등록·교체·폐기를 관리할 동기가 있다.

- FOTA/OS 업데이트 의존성 최소화가 목표이며 완전한 제거는 아니다.
- 앱 전용 Trust Store를 우선 가정한다. OS 전역 저장소 주입 가능성, 권한 및 검증 API는 플랫폼별 확인 필요.
- 최초 관리 앵커 탑재, 복구 권한 상실, 신규 알고리즘 지원에는 앱/플랫폼 업데이트가 필요할 수 있다.
- 기존 Single Purpose Root에도 동일한 서명 목록 갱신 체계를 붙일 수 있으므로 원격 갱신의 효익이 반드시 공통 Platform Root를 요구하는 것은 아니다.

## 4. Single Purpose Root 대체 가능성

Single Purpose Key(키 용도 제한), Single Purpose Root CA(목적별 발급 계층), Fault Isolation(침해 영향 격리)은 서로 다른 개념이다. 내부 정책이 Root 자체의 분리를 요구한다면 제안 방식은 그대로 충족하지 못한다.

제안에서는 서비스 ICA가 검증 경로의 종점이 된다. 서비스 A 검증기는 A에 허용된 ICA만 신뢰하고 B의 ICA로 발급된 인증서는 거절해야 한다. ICA가 Trust Anchor가 될 때 인증서의 제약 조건이 자동으로 처리된다고 가정하지 말고 서비스 ID, 정책, 이름 제약, 키 용도 및 경로 제약을 검증 정책으로 강제한다.

| 비교 항목 | 독립 서비스 Root | 공통 Root + 서명된 ICA 목록 |
|---|---|---|
| 단말 신뢰 종점 | 서비스 Root | 서비스 ICA |
| 발급 권한 | 서비스별 독립 | 공통 발급 Root |
| 서비스 앵커 교체 | 별도 갱신 경로 필요 | 목록 갱신으로 가능 |
| 개별 앵커 침해 | 해당 서비스, 하위 재발급 | 해당 서비스, 목록 제거 및 하위 재발급 |
| 공통 침해 위험 | 공통 업데이트 경로가 있다면 존재 | 목록 승인 권한 및 발급 인프라에 존재 |
| 운영 비용 | 독립 키·계층·배포 관리 | 중앙 정책·검증·복구 플랫폼 운영 |

결론: 단말 검증 관점에서 서비스별 Root와 유사한 역할을 수행할 수 있으나 완전한 보안 동등성은 아니다. 기존 독립 Root를 유지하면서 동일한 Trust List를 적용하는 혼합 대안도 비교해야 한다.

## 5. 침해 시나리오 및 위험의 이동

- Platform Root: 오프라인 HSM에서 ICA 발급에만 사용하면 노출 면적이 줄어든다. 공개키 비공개는 필수 보안 가정이 아니다. 유출 시 전체 발급 계층이 영향을 받지만, 새 ICA가 별도 승인 없이는 단말에 신뢰되지 않도록 해야 한다. 다른 시스템이 Platform Root를 직접 신뢰한다면 그 시스템의 영향은 별도 평가한다.
- Service ICA: 해당 서비스의 위조 인증서 발급 위험. 목록 제거·신규 ICA 등록·하위 인증서 재발급 및 기존 목록 갱신이 필요하다. 오프라인 단말에는 즉시 반영되지 않는다.
- Trust List 관리 키: 임의 ICA를 신뢰하도록 만들 수 있는 공통 침해 지점(Single Point of Compromise). 단일 키가 모든 서비스를 승인할 수 있다면 Multi-Purpose Root의 공통 위험이 관리 권한으로 이동한 셈이다.
- 배포 서버 장애: Single Point of Failure와 구별한다. 서명된 목록을 캐시할 수 있지만 만료, 최대 허용 갱신 지연, fail-open/closed 정책을 정의해야 한다.
- 승인 시스템 침해: 발급 Root와 목록 서명 권한이 동일 시스템에서 자동으로 연계되면 권한 분리 효과가 약해진다.

## 6. 대응 설계 후보

- 목록 승인용 독립 키의 2-of-3 다중 서명 및 독립 HSM·관리자·승인 경로. 서명 임계치는 예시이며 위협 모델에 따라 결정한다.
- 서비스별 목록 또는 위임된 승인 역할로 blast radius 제한. 최상위 공통 권한의 위험은 남는다.
- 독립 Recovery Key와 별도 앱/플랫폼 업데이트 경로. 침해된 운영 키만으로 긴급 중단을 인증하지 않는다.
- 버전 단조 증가, 만료, 롤백 방지, 최신성 검증, 원자적 갱신, 감사 로그. 단말의 시간·상태 보호 및 오프라인 정책 포함.
- PQC 전환 시 알고리즘 다양성과 검증기 호환성 검토. 기존 검증기가 지원하지 않는 알고리즘은 목록만으로 추가할 수 없다.

## 7. 표준 참고 및 한계

- RFC 5280: https://www.rfc-editor.org/rfc/rfc5280 — 인증서 경로 검증 및 Trust Anchor 입력.
- RFC 5914: https://www.rfc-editor.org/rfc/rfc5914 — Trust Anchor Format.
- RFC 5934: https://www.rfc-editor.org/rfc/rfc5934 — TAMP, 신뢰 앵커 관리와 복구.
- RFC 6024: https://www.rfc-editor.org/rfc/rfc6024 — 신뢰 앵커 관리 요구사항.
- TUF: https://theupdateframework.github.io/specification/latest/ — 임계치 서명, 역할 분리, 키 교체, 롤백/동결 공격 대응 참고.

오전 대화에서는 RFC 5934의 직접 후속 버전이 확인되지 않았다고 논의했다. 이번 정리에서 최신 표준 상태나 제품별 구현을 별도로 재검증하지 않았으므로 최종 설계 리뷰 전 IETF Datatracker 및 각 공식 자료를 재확인한다. 오래된 표준이라는 이유만으로 부적합하다고 판단하지 않되, 구현 채택 수준과 현대 암호 알고리즘 호환성은 별도 검토한다.

## 8. 다음 단계 및 평가 기준

1. 독립 Root 고정형, 독립 Root 동적 목록형, 공통 Root + ICA 동적 목록형의 세 대안을 동일 위협 모델로 비교한다.
2. 플랫폼별 앱 전용 저장소, ICA 직접 신뢰 및 서비스별 정책 강제 가능성을 PoC로 검증한다.
3. ICA 유출, Platform Root 유출, 관리 키 하나 유출, 승인 임계치 침해, 목록 배포 장애, 롤백 및 오프라인 단말을 테스트한다.
4. 복구 완료 시간, 갱신 성공률, 최대 취약 목록 잔존 시간, 영향 서비스 수, 플랫폼 업데이트 횟수, 운영 비용을 비교한다.
5. 외부 인증 정책(C2PA 등)의 독립 Root 요구와 내부 보안 정책을 별도로 확인한다.

## 9. 과제 제안 문구

멀티플랫폼 서비스의 인증서 발급 권한과 신뢰 부여 권한을 분리하고, 목적별 Trust Anchor의 수명주기를 중앙에서 관리하여 플랫폼 업데이트 의존성과 사고 복구 비용을 줄이는 Crypto-Agility 플랫폼을 검토한다. 공통 신뢰 관리 권한에 대한 침해 격리 및 독립 복구 체계를 함께 검증한다.
