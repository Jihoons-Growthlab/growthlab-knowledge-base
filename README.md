# Growth Lab Knowledge Base

![어두운 흙 아래로 펼쳐지는 나무 뿌리](media/cover.jpg)

성장 연구소에서 프로젝트를 만들며 검증한 작업 방식을 모읍니다. 새 프로젝트를 시작할 때 해결하려는 문제로 자료를 찾고, 적용 순서를 읽은 뒤 필요한 양식을 가져갈 수 있습니다.

## 개발 · 협업

| 자산 | 이런 상황에 씁니다 | 가져갈 수 있는 것 |
| --- | --- | --- |
| [Codex·Claude 병렬 개발 하네스](assets/development/ai-harness/README.md) | 한 저장소에 여러 에이전트가 동시에 작업하거나 다른 세션에서 이어갈 때 | 공용 `AGENTS.md`, 작업 요청서, 인수인계 양식, [SIWS 적용 사례](assets/development/ai-harness/examples/siws-case.md) |

## 서버 운영

| 자산 | 이런 상황에 씁니다 | 가져갈 수 있는 것 |
| --- | --- | --- |
| [두 대의 장비로 운영 대시보드 구성하기](assets/operations/two-host-dashboard/README.md) | Mac과 Windows에 나뉜 서비스를 관찰하고 장애 원인 후보를 좁힐 때 | 장비별 역할 배치표, 장애 첫 점검 체크리스트 |

## 성능 측정

| 자산 | 이런 상황에 씁니다 | 가져갈 수 있는 것 |
| --- | --- | --- |
| [서버 분리 전후 성능 측정하기](assets/performance/server-split-benchmark/README.md) | DB나 캐시를 옮긴 뒤 느려진 비용을 단계별로 확인할 때 | 조건·기준선·결과를 비교하는 측정 기록 양식 |

## 보안 · 공개

| 자산 | 이런 상황에 씁니다 | 가져갈 수 있는 것 |
| --- | --- | --- |
| [공개 전 보안 점검](assets/security/public-release-review/README.md) | 저장소나 포트폴리오 콘텐츠를 공개할 때 | [SKILL.md](assets/security/public-release-review/SKILL.md), 공개 전 보안 체크리스트 |
| [역할별 권한 검토](assets/security/role-access-review/README.md) | 로그인·조회 전용 방문자·조직별 접근 범위를 확인할 때 | [SKILL.md](assets/security/role-access-review/SKILL.md), 역할·기능별 권한 확인표 |

## 자료를 고르는 기준

- **개발·협업**은 작업 분리, 검증, 리뷰, 인수인계처럼 변경을 끝까지 가져가는 방식입니다.
- **서버 운영**은 장비별 역할 분리, 서비스 점검, 장애 대응처럼 실행 환경을 관리하는 방식입니다.
- **성능 측정**은 기준선, 측정 조건, 결과 해석처럼 개선 효과를 검증하는 방식입니다.

- **보안·공개**는 게시할 파일과 이력을 점검하고, 역할과 세션별 접근 범위를 확인하는 방법입니다.

새 자산은 가장 자주 찾게 될 목적 아래에 추가하고, 여러 목적에 걸치는 자료는 관련 링크로 연결합니다. 폴더 규칙과 공개 전 확인 항목은 [자산 추가 가이드](CONTRIBUTING.md)에 정리했습니다.
