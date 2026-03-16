# Core-X On-Premise MLOps Infrastructure

> 🔗 **Application Source Code:** 이 매니페스트를 통해 배포되는 RAG 백엔드 소스코드는 [Core-X 앱 레포지토리](https://github.com/KTC-GIT/core-x)에서 확인하실 수 있습니다.

Core-X를 안정적으로 운영하기 위해 구축한 **온프레미스 MLOps 인프라 프로젝트**입니다.
Proxmox + K3s 기반 환경에서 GitLab CI, ArgoCD, Docker를 연계해 **GitOps 기반 배포 자동화**를 구성했고, 고리소스 AI 워크로드를 별도 장비로 분리하여 **운영 안정성**을 높였습니다.

---

## Highlights

- **GitOps 기반 배포 파이프라인 구축**
  - GitLab CI + ArgoCD 연계
  - 코드 푸시부터 이미지 빌드, 배포 반영까지 자동화
  - 배포 시간 **20분 → 3분 단축**
  - **Git revert 기반 롤백** 가능

- **고리소스 워크로드 물리 분리**
  - Elasticsearch, FireCrawler, Ollama를 별도 96GB 워크스테이션으로 분리
  - 메인 K3s 클러스터의 메모리 부하 완화
  - 실시간 AI 서빙 안정성 향상

- **온프레미스 운영 환경 최적화**
  - 초기 32GB 환경의 메모리 병목 분석
  - 64GB로 스케일업 후 클러스터 안정성 개선
  - 서비스 운영을 고려한 하이브리드 구조 설계

---

## Tech Stack

- **Infra:** Proxmox, K3s, Docker
- **CI/CD:** GitLab CI, ArgoCD
- **Hardware:** Beelink SER8 (64GB), Local Workstation (96GB)
- **Workloads:** Core-X, Elasticsearch, FireCrawler, Ollama

---

## 📂 Manifests Overview

이 저장소는 K3s 클러스터에 배포되는 선언적(Declarative) 매니페스트 파일들을 포함하고 있으며, ArgoCD를 통해 동기화됩니다.

- `deploy.yaml` : Core-X 앱 배포 (Ingress 및 TLS 설정 포함)
- `postgres.yaml` : PG Vector 데이터베이스 및 PVC
- `phoenix.yaml` : Arize Phoenix (Observability)
- `redis-core.yaml` : Redis 인메모리 캐시
- `searxng-k8s.yaml` : SearXng 외부 검색 엔진 (ConfigMap 마운트)

---

## Architecture

```text
Developer Push
   ↓
GitLab CI
   ↓
Docker Image Build & Push
   ↓
Manifest Update
   ↓
ArgoCD Sync
   ↓
K3s Deployment

High-resource workloads
(Elasticsearch / FireCrawler / Ollama)
   ↓
Separated to Local Workstation (96GB)
```

---

## Key Results

- **배포 시간 20분 → 3분 단축**
- **GitOps 기반 자동 배포 체계 구축**
- **고리소스 워크로드 분리로 클러스터 안정성 확보**
- **Core-X 운영을 위한 온프레미스 인프라 기반 마련**

---

## Period

**2025.12 ~ Present**

---

## Notes

이 저장소는 공개용으로 정리된 버전이며,
실제 운영 환경의 민감 정보는 제거 또는 비식별 처리되어 있습니다.