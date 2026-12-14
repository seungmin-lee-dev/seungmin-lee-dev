# 이승민 (Seungmin Lee)

**Cloud · Infrastructure · DevOps Engineer** · DNS Lab 산학협력 PM · Cloud/Infra Lead

15노드 x86 k3s · KubeVirt 프라이빗 클라우드 운영부터 GitOps 배포 자동화, Zero-Trust 보안, 백업·복구 검증까지 실제 운영 환경의 문제를 해결하고 실측 수치로 검증해 왔습니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-portfolio--mu--red--22.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-mu-red-22.vercel.app/)
[![Resume PDF](https://img.shields.io/badge/Resume-PDF-2563EB?style=flat-square&logo=readthedocs&logoColor=white)](https://portfolio-mu-red-22.vercel.app/resume.pdf)
[![Architecture Notes](https://img.shields.io/badge/Architecture_Notes-4_Posts-0F766E?style=flat-square&logo=markdown&logoColor=white)](https://portfolio-mu-red-22.vercel.app/notes)
[![Email](https://img.shields.io/badge/Email-skdhfel8@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:skdhfel8@gmail.com)

---

## Infrastructure & Measured Impact

> 운영 인프라 및 산학 위탁 저장소는 보안상 Private으로 관리하며, 각 항목을 누르면 포트폴리오의 아키텍처·트러블슈팅·ADR 상세로 이동합니다.

| Project | Measured Impact | Core Stack |
| --- | --- | --- |
| [**Hybrid k3s & KubeVirt Platform**](https://portfolio-mu-red-22.vercel.app/projects/k3s-gitops-platform) | **15노드 x86 k3s · KubeVirt VM 3대 · 62대 Tailnet** 통합 · 7앱/6DB 이관 · **롤백 108초 · Drift 복구 5초** 실측 | `k3s` `KubeVirt` `Argo CD` `OpenBao 3HA` `Tailscale` `NAS Snapshot` |
| [**Multi-Team CI/CD & FinOps**](https://portfolio-mu-red-22.vercel.app/projects/cicd-finops-security) | 1,128잡 실측 기반 ARC 공용 20슬롯 재설계 · **대기 46분→4분↓ (91%↓) · CFS 34%→0% · Hosted 과금 0분** | `GitHub Actions (ARC)` `KubeVirt Win VM` `Terraform` |
| [**Observability & AI Ops Harness**](https://portfolio-mu-red-22.vercel.app/projects/observability-grafana-telemetry) | 메트릭·로그 분리 보존(영구 vs 14일) · 20명 AI 텔레메트리 · [**SSA 라이브 검증 하네스**](https://portfolio-mu-red-22.vercel.app/projects/ai-verification-harness) | `Prometheus` `Grafana` `Loki` `Shell` `PowerShell` |
| [**Zero-Trust IaC & Legacy Migration**](https://portfolio-mu-red-22.vercel.app/projects/zerotrust-terraform-iac) | Public 인바운드 0 통제 · [**PC 2,000대+ 레거시 PoC DB 변경 0건**](https://portfolio-mu-red-22.vercel.app/projects/winsam-saas) · **쿼리 82배** (1,823→22ms) | `Cloudflare Tunnel/Access` `Teleport` `Ansible` `Python` `SOPS` |

---

## Architecture Notes

- [PC 2,000→5만 대 레거시 자산관리의 AWS Dual-Track 마이그레이션 아키텍처 설계](https://portfolio-mu-red-22.vercel.app/notes/winsam-aws-dual-track-migration)
- [GitHub Actions 1분 올림에서 무특권 ARC까지: 과금 최적화(13분→7분 · Hosted 0분)와 보안 경계 설계](https://portfolio-mu-red-22.vercel.app/notes/why-we-killed-dind-and-arc-finops)
- [AI 리뷰 CLEAN이 실제 클러스터에서 실패한 이유: Server-Side Apply와 검증 하네스 설계](https://portfolio-mu-red-22.vercel.app/notes/ssa-dry-run-and-ai-harness)
- [운영 DB를 한 줄도 바꾸지 않고 레거시를 웹·SaaS로 옮기는 3단계 전환 아키텍처](https://portfolio-mu-red-22.vercel.app/notes/legacy-migration-without-touching-prod-db)