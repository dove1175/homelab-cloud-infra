# 개인 홈서버 클라우드 인프라 구축

클라우드·금융 IT 인프라 엔지니어 취업을 목표로 HP EliteBook 855 G7에 클라우드 환경을 직접 구축하고 약 2년간 운영하는 프로젝트. 카카오엔터프라이즈 현장실습 대비도 목적이다.

- **서버:** Ryzen 7 PRO 4750U (8코어 16스레드), RAM 32GB, NVMe SSD 256GB, 24시간 운영 예정 ([상세 사양과 운영 기준](docs/architecture.md))
- **실습 범위:** OpenStack과 VM, Docker, Kubernetes, Ceph, CI/CD, 네트워크, 보안, 모니터링, 장애 대응

## 아키텍처

초록색 실선은 **구축 완료**, 회색 점선은 **계획**이다. 구축이 한 단계 끝날 때마다 업데이트한다. (최종 갱신: 2026-12-30, 구축 상태는 2026-12-29 기준)

```mermaid
flowchart TB
    PC["관리 PC<br/>Galaxy Book, Windows 11"]
    subgraph SERVER["홈서버: HP EliteBook 855 G7 (8C/16T, RAM 32GB, SSD 256GB)"]
        SSH["OpenSSH<br/>키 인증만 허용"]
        OS["Ubuntu Server 24.04.5 LTS"]
        KVM["KVM / QEMU / libvirt"]
        OSTACK["OpenStack All-in-One"]
        K8S["Kubernetes<br/>Control Plane, Worker"]
        LLM["DeepSeek·Kimi CLI<br/>격리 환경"]
        WEB["개인 웹 서비스"]
        SSH --> OS
        OS -.-> KVM
        KVM -.-> OSTACK
        OSTACK -.-> K8S
        OSTACK -.-> LLM
        OSTACK -.-> WEB
    end
    CEPH["외장 SSD<br/>Ceph 실습"]
    PC -->|"Tailscale VPN<br/>공유기 포트 개방 없음"| SERVER
    OS -.-> CEPH
    classDef done fill:#d1f0d9,stroke:#1a7f37,stroke-width:2px,color:#0b2e13
    classDef plan fill:#f3f4f6,stroke:#6e7781,stroke-dasharray:5 5,color:#24292f
    class PC,SSH,OS done
    class KVM,OSTACK,K8S,LLM,WEB,CEPH plan
```

계획 부분은 실습하면서 바뀔 수 있다. 자세한 구성과 변경 이력은 [아키텍처 문서](docs/architecture.md)에 있다.

## 현재 상태

2026-12-29 기준 Ubuntu Server 24.04.5 LTS를 설치하고, 외부 네트워크에서 Tailscale과 SSH 키로 접속하는 환경을 구축했다. 비밀번호 로그인은 차단했다.

## 문서

- [아키텍처와 로드맵](docs/architecture.md)
- [구축 가이드 01: Ubuntu, Tailscale, SSH](docs/setup/01-ubuntu-tailscale-ssh.md)
- [구축 가이드 02: 강사님 원격 확인](docs/setup/02-instructor-access.md) (계획)
- [작업 일지](docs/devlog/2026-12-29.md) / [설치 장애 기록](docs/troubleshooting/2026-12-29-ubuntu-installer-unknown-error.md) / [기술 결정](docs/decisions/0001-remote-access.md)
- [포트폴리오](docs/portfolio.md) / [면접 준비](docs/interview.md) / [인수인계](docs/handoff.md)
