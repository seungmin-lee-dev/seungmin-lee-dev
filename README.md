# 이승민 · Cloud & Infrastructure Engineer

선문대학교 DNS Lab에서 기업 고객과 서비스 전환 방식을 설계하고, 팀과 함께 15노드 Kubernetes 클러스터를 운영합니다. 직접 서비스 7개와 개발 DB 6개를 이관했고, 여러 팀이 쓰는 CI의 최대 대기 시간을 **46분에서 4분 이하로** 줄였습니다.

[포트폴리오](https://seungmin-lee-dev.vercel.app/) · [이력서 PDF](https://seungmin-lee-dev.vercel.app/resume.pdf) · [English](https://seungmin-lee-dev.vercel.app/en) · [이메일](mailto:skdhfel8@gmail.com)

## 설계와 운영 사례

### Solutions Architecture · 마인드온 WinSAM

PC 2,000대 이상에서 쓰는 설치형 자산관리 제품을 웹으로 옮길 때, 기존 고객의 업무를 중단하지 않는 것이 첫 번째 조건이었습니다. 4인 팀을 이끌고 운영 DB 스키마 변경과 서비스 중단 없이 첫 웹 PoC를 마쳤습니다. 이후 세 가지 배포 모델을 비교하고, 기존 시스템과 AWS 환경을 병행 검증하는 전환 계획을 설계했습니다.

[웹 PoC와 배포 모델 3종](https://seungmin-lee-dev.vercel.app/projects/winsam-saas) · [운영 DB를 유지한 이유](https://seungmin-lee-dev.vercel.app/notes/legacy-migration-without-touching-prod-db) · [AWS 단계별 전환 설계](https://seungmin-lee-dev.vercel.app/notes/winsam-aws-dual-track-migration)

### DevOps · 공용 CI 플랫폼

여러 팀의 빌드가 한꺼번에 몰리면 작업이 시작되기까지 최대 46분이 걸렸습니다. 7일간 CI 작업 1,128건의 리소스 사용량을 분석해 러너 자원 배분을 조정했습니다. 전환 직후 최대 대기는 4분 이하로, CPU 스로틀링 비율은 34%에서 0%로 줄었습니다. 별도로 Docker-in-Docker를 쓰던 작업을 무특권 Kubernetes 러너로 옮겼습니다.

[측정 기준과 전환 결과](https://seungmin-lee-dev.vercel.app/projects/cicd-finops-security) · [무특권 러너를 선택한 이유](https://seungmin-lee-dev.vercel.app/notes/why-we-killed-dind-and-arc-finops)

### Cloud Infrastructure · DNS Lab

15노드 k3s 클러스터에서 서비스 이관과 장애 대응을 맡았습니다. 인프라 팀과 함께 다섯 플랫폼의 접근 권한을 Terraform으로 관리하고 PR로 변경하는 절차를 설계했습니다.

| 운영 중 발견한 문제 | 직접 확인하고 바꾼 내용 |
| --- | --- |
| [DB 전환 후 API 3개는 정상인데 워커만 이전 DB에 남았습니다.](https://seungmin-lee-dev.vercel.app/notes/ssa-dry-run-and-ai-harness) | 서버에서 네 가지 배포 방식을 dry-run으로 비교해 기존 배포 전략과의 충돌을 확인했습니다. 워커에만 `Replace=true`를 적용했습니다. |
| [Windows CI에서 대용량 다운로드가 멈췄습니다.](https://seungmin-lee-dev.vercel.app/projects/k3s-gitops-platform) | VM과 Pod의 MTU를 맞춘 뒤 같은 117MB 파일을 6초에 받았습니다. 새 VM에도 적용되도록 초기화 스크립트를 수정했습니다. |

[클러스터 구성과 이관 범위](https://seungmin-lee-dev.vercel.app/projects/k3s-gitops-platform) · [Terraform 권한 관리 설계](https://seungmin-lee-dev.vercel.app/projects/zerotrust-terraform-iac)

## 공개 자료

기업 프로젝트와 연구실 운영 저장소는 고객 정보와 내부 인프라 구성을 보호하기 위해 비공개로 관리합니다. [포트폴리오](https://seungmin-lee-dev.vercel.app/)에 기업 프로젝트 6건을 포함한 13건의 담당 범위와 결과를 정리했습니다.

- [orca-bot-playbook](https://github.com/seungmin-lee-dev/orca-bot-playbook) — 여러 AI 에이전트의 역할 분담과 작업 인계 절차
- [skills](https://github.com/seungmin-lee-dev/skills) — 코드 리뷰와 QA에 사용하는 공용 AI 스킬
