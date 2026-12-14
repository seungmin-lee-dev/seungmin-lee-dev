# 이승민 (Seungmin Lee)

**Cloud · Infrastructure · DevOps Engineer**  
DNS Lab 산학협력 PM · Cloud/Infra Lead

안정적인 인프라를 설계하고, 운영을 자동화합니다.  
15노드 x86 k3s · KubeVirt 프라이빗 클라우드 운영부터 GitOps 배포 자동화, Zero-Trust 보안, 백업·장애 복구까지 실제 운영 환경의 문제를 해결하고 실측 수치로 검증해 왔습니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-portfolio--mu--red--22.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-mu-red-22.vercel.app/)
[![Resume PDF](https://img.shields.io/badge/Resume-PDF-2563EB?style=flat-square&logo=readthedocs&logoColor=white)](https://portfolio-mu-red-22.vercel.app/resume.pdf)
[![Architecture Notes](https://img.shields.io/badge/Architecture_Notes-4_Posts-0F766E?style=flat-square&logo=markdown&logoColor=white)](https://portfolio-mu-red-22.vercel.app/notes)
[![Email](https://img.shields.io/badge/Email-skdhfel8@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:skdhfel8@gmail.com)

---

## Measured Operational Impact

| 영역 | 개선 및 실측 결과 |
| --- | --- |
| **Private Cloud & Virtualization** | **15노드 x86 k3s · KubeVirt VM 3대 · 62대 Tailscale Tailnet** 통합 운영 (OpenBao 3HA · GPU 풀 포함) |
| **Backup & Recovery Verification** | Docker 7앱·6DB 단계적 이관, **서비스 롤백 108초 실측 · Drift 자동 복구 5초** · NAS 스냅샷 및 런북 검증 |
| **CI/CD & Automation** | 1,128잡 실측 기반 ARC 공용 20슬롯 재설계 — **대기 46분 → 4분↓ (91%↓) · CFS 스로틀 34% → 0% · Hosted 과금 0분** |
| **Zero-Downtime Migration & Perf** | PC 2,000대+ 레거시 PoC **운영 DB 변경 0건** · CRM 쿼리 **1,823 → 22ms (82배)** · 엑셀 추출 **517 → 11초 (47배)** |

---

## Core Infrastructure & Architecture (Private)

> 운영 인프라 및 산학 위탁 프로젝트 저장소는 보안상 Private으로 관리합니다.  
> 각 프로젝트의 문제 원인 분석, 아키텍처, 의사결정 기록(ADR)은 포트폴리오에서 상세히 확인할 수 있습니다.

- **[Hybrid k3s & KubeVirt Platform](https://portfolio-mu-red-22.vercel.app/projects/k3s-gitops-platform)**  
  분산되어 있던 Windows Docker 호스트와 학교 서버를 15노드 k3s GitOps 클러스터(KubeVirt VM 3대 · OpenBao 3HA)로 통합. `replicas:0` 선반영·큐 드레인·`Delete=false` 보호 전략으로 무사고 이관 및 롤백 108초 실측 검증.
- **[Multi-Team CI/CD & FinOps Automation](https://portfolio-mu-red-22.vercel.app/projects/cicd-finops-security)**  
  GitHub Actions 1분 올림 과금 분석(13분 → 7분, 46% 절감) 후 dind 없는 무특권 ARC + KubeVirt Windows VM 러너로 전환해 GitHub-hosted 과금 0분 및 무인 배포 멈춤 0초 달성.
- **[Observability & AI Ops Verification](https://portfolio-mu-red-22.vercel.app/projects/observability-grafana-telemetry)**  
  Prometheus · Grafana · Loki 기반 메트릭·로그 분리 보존(영구 vs 14일) 및 Discord 알림 구성. [AI 검증 하네스](https://portfolio-mu-red-22.vercel.app/projects/ai-verification-harness)와 `kubectl apply --server-side --dry-run=server`로 라이브 클러스터 상태 충돌을 사전 차단.
- **[Zero-Trust IaC & Legacy Modernization](https://portfolio-mu-red-22.vercel.app/projects/zerotrust-terraform-iac)**  
  Cloudflare Tunnel/Access + Teleport GitHub SSO 기반 인바운드 0 접근 통제와 Self-Hosted Terraform 운영. [PC 2,000대+ 레거시 자산관리 무변경 PoC](https://portfolio-mu-red-22.vercel.app/projects/winsam-saas) 및 Multi-Tenant SaaS 전환 설계.

---

## Public Repositories

| Repository | Description | Stack |
| --- | --- | --- |
| [**orca-bot-playbook**](https://github.com/seungmin-lee-dev/orca-bot-playbook) | 멀티 AI 에이전트 팀 운영 플레이북 · 역할(SOUL) 템플릿 · AppArmor/컨테이너 운영 런북 | PowerShell · Docs |
| [**skills**](https://github.com/seungmin-lee-dev/skills) | 코드 리뷰·QA·반복 개발/운영 절차를 표준화한 공용 AI 스킬 플러그인 모음 | Markdown · Shell |
| [**git-bash-alias**](https://github.com/seungmin-lee-dev/git-bash-alias) | Git · Bash 반복 명령을 단축하고 작업 흐름을 표준화하는 Shell 별칭 모음 | Shell |
| [**Crawling**](https://github.com/seungmin-lee-dev/Crawling) | PubMed 논문 검색 및 PMC PDF 일괄 수집을 자동화하는 Python CLI 도구 | Python |

---

## Tooling & Operational Scope

| Domain | Tools | Direct Operational Scope |
| --- | --- | --- |
| **Private Cloud & Linux** | `k3s`, `KubeVirt`, `Linux`, `Tailscale` | 15노드 x86 클러스터 · KubeVirt VM 3대 · 62대 Tailnet 구축·장애 대응 |
| **Backup, Security & DR** | `Argo CD`, `OpenBao (3HA)`, `NAS Snapshot`, `SOPS / age` | 단계적 이관 · 롤백 108초 · Drift 5초 복구 검증 · `dnsenv` 시크릿 실행 CLI |
| **Observability** | `Prometheus`, `Grafana`, `Loki`, `Discord Webhook` | 메트릭·로그 분리 보존, 20명 AI 사용량 텔레메트리, CFS 스로틀 원인 분석 |
| **IaC & Automation** | `Terraform`, `Ansible`, `GitHub Actions (ARC)`, `Shell`, `PowerShell`, `Python` | 무특권 CI/CD, Self-Hosted Terraform, 온보딩·점검·검증 파이프라인 자동화 |
| **Zero-Trust & Network** | `Cloudflare Tunnel/Access`, `Teleport`, `ingress-nginx` | Public 인바운드 0 · 내부 Tailnet / 외부 Zero-Trust 접근 통제 이원화 |

---

## Architecture Notes

문제 발견부터 실측 근거, 트레이드오프, 검증 결과까지 정리한 기술 기록입니다.

- [PC 2,000→5만 대 레거시 자산관리의 AWS Dual-Track 마이그레이션 아키텍처 설계](https://portfolio-mu-red-22.vercel.app/notes/winsam-aws-dual-track-migration)
- [GitHub Actions 1분 올림에서 무특권 ARC까지: 과금 최적화(13분→7분 · Hosted 0분)와 보안 경계 설계](https://portfolio-mu-red-22.vercel.app/notes/why-we-killed-dind-and-arc-finops)
- [AI 리뷰 CLEAN이 실제 클러스터에서 실패한 이유: Server-Side Apply와 검증 하네스 설계](https://portfolio-mu-red-22.vercel.app/notes/ssa-dry-run-and-ai-harness)
- [운영 DB를 한 줄도 바꾸지 않고 레거시를 웹·SaaS로 옮기는 3단계 전환 아키텍처](https://portfolio-mu-red-22.vercel.app/notes/legacy-migration-without-touching-prod-db)