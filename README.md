# 이승민 · Cloud & Infrastructure Engineer

선문대학교 DNS Lab에서 동료들과 15노드 Kubernetes 클러스터를 운영합니다. 서비스와 개발 DB를 이관했고, 기업 고객과 설치형 제품의 웹 전환 범위를 협의했습니다.

[포트폴리오](https://seungmin-lee-dev.vercel.app/) · [이력서 PDF](https://seungmin-lee-dev.vercel.app/resume.pdf) · [English](https://seungmin-lee-dev.vercel.app/en) · [이메일](mailto:skdhfel8@gmail.com)

[![Tusah API CI의 Go 테스트 시간 중앙값. 직렬 61건은 16분 33초, 병렬 16건은 4분 47초.](./engineering.svg)](https://seungmin-lee-dev.vercel.app/projects/cicd-finops-security)

## Tusah · 테스트용 DB를 분리해 Go 패키지 6개까지 병렬 실행

110여 개 패키지가 PostgreSQL DB 하나를 공유해 테스트를 순서대로 실행해야 했습니다. 템플릿 DB를 복제하고 advisory lock으로 같은 DB가 두 작업에 배정되지 않게 했습니다.

2026년 11월 30일(UTC) 하루 동안 성공한 API CI 실행 79건 중 변경 브랜치의 시험 실행 2건을 제외하고 `go test` 단계만 비교했습니다. 직렬 실행 61건의 중앙값은 **16분 33초**, 병렬 실행 16건은 **4분 47초**로 71.1% 짧았습니다. 두 집단의 커밋과 실행 조건이 달라 병렬화만의 효과를 분리할 수는 없습니다.

- **공용 러너** — 7일간 작업 1,128건을 분석한 뒤 팀별 러너를 20슬롯으로 통합했습니다. 이후 팀이 두 노드에 걸쳐 40슬롯까지 확장했습니다.
- **WinSAM Linux 빌드** — 전용 빌드에 Rootless BuildKit을 적용했습니다. 공용 Linux 풀은 특권 Docker-in-Docker를 사용합니다.

[CI 측정 조건과 러너 구성](https://seungmin-lee-dev.vercel.app/projects/cicd-finops-security)

## WinSAM · 고객과 합의한 웹 전환 범위

PC 2,000대 이상에서 쓰이는 설치형 자산관리 제품을 웹으로 옮기는 프로젝트에서 **4인 팀의 PoC를 이끌었습니다**. 운영 DB 스키마를 바꿔야 하는 기능 두 가지를 고객과 협의해 미루고, 8주 동안 사내 PC 27대로 웹 기능을 검증했습니다.

본 전환에서는 배포 구조 설계에 참여하고 팀의 시험 결과를 확인했습니다. AWS 이전은 기존 에이전트와 신규 에이전트를 소수의 PC에서 병행해 수집 결과를 대조하는 단계별 계획을 설계했습니다.

[PoC와 본 전환의 역할 구분](https://seungmin-lee-dev.vercel.app/projects/winsam-saas) · [AWS 전환 설계](https://seungmin-lee-dev.vercel.app/notes/winsam-aws-dual-track-migration)

## k3s · 배포 장애 두 건을 해결한 과정

- **DB 전환 중 워커만 배포 실패** — 서버에서 네 가지 적용 방식을 dry-run으로 비교했습니다. 이미 전환한 API 3개는 유지하고 워커에만 `Replace=true`를 적용해 배포 전략 충돌을 해소했습니다. [배포 검증 기록](https://seungmin-lee-dev.vercel.app/notes/ssa-dry-run-and-ai-harness)
- **Windows CI 다운로드 시간 초과** — VM의 MTU를 1500에서 Pod와 같은 1280으로 낮춘 뒤 같은 117MB 파일을 6초에 받았습니다. 새 VM에도 적용되도록 초기화 스크립트를 수정했습니다. [클러스터 운영 기록](https://seungmin-lee-dev.vercel.app/projects/k3s-gitops-platform)

## 공개 자료

- [orca-bot-playbook](https://github.com/seungmin-lee-dev/orca-bot-playbook) — 여러 AI 에이전트의 역할 분담과 작업 인계 절차
- [skills](https://github.com/seungmin-lee-dev/skills) — 코드 리뷰와 QA에 사용하는 공용 AI 스킬
