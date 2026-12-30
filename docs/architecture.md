# 아키텍처와 로드맵

2026-12-29에 Galaxy Book에서 EliteBook까지 접속하는 환경을 구축했다. KVM부터는 계획이다. 전체 그림은 [README](../README.md#아키텍처)에 있다.

## 현재 구성 (구축 완료, 2026-12-29 기준)

```mermaid
flowchart LR
    subgraph CLIENT["Galaxy Book (Windows 11)"]
        KEY["SSH 클라이언트<br/>ed25519 개인키"]
        TS1["Tailscale"]
        KEY --> TS1
    end
    subgraph SERVER["EliteBook (Ubuntu Server 24.04.5 LTS)"]
        TS2["Tailscale"]
        SSHD["OpenSSH 서버<br/>키 인증만 허용<br/>비밀번호 로그인 차단"]
        ROOT["LVM 루트 볼륨 100G<br/>NVMe SSD 256GB"]
        TS2 --> SSHD
        SSHD --> ROOT
    end
    TS1 -->|"암호화된 VPN<br/>공유기 포트 개방 없음"| TS2
    classDef done fill:#d1f0d9,stroke:#1a7f37,stroke-width:2px,color:#0b2e13
    class KEY,TS1,TS2,SSHD,ROOT done
```

두 기기를 같은 Tailscale 사설망에 연결하고, 그 위에서 SSH 키로 접속한다. 이 방식을 고른 이유는 [기술 결정 0001](decisions/0001-remote-access.md)에 있다.

## 구성 변경 이력

| 날짜 | 바뀐 구성 | 상태 | 기록 |
|---|---|---|---|
| 2026-12-29 | Ubuntu Server 설치, Tailscale 연결, SSH 키 인증, 비밀번호 로그인 차단 | 구축 완료 | [작업 일지](devlog/2026-12-29.md) |

## 처음 세운 계획 (2026-12-29)

[손그림](images/2026-12-29-architecture-sketch.jpg)

```
Galaxy Book (Windows 11, SSH / VS Code)
        | Tailscale VPN + SSH 키 인증
EliteBook 855 G7 (Ubuntu Server 24.04.5, 8C/16T, RAM 32GB, SSD 256GB)
        | KVM / QEMU / libvirt
OpenStack All-in-One
        |-- Kubernetes Control Plane
        |-- Kubernetes Worker
        |-- DeepSeek·Kimi CLI 격리 환경
        `-- 개인 웹 서비스
외장 SSD: Ceph 실습
```

## 서버 하드웨어

- HP EliteBook 855 G7 (중고)
- CPU: AMD Ryzen 7 PRO 4750U, 8코어 16스레드. AMD-V 지원 확인 (`lscpu`)
- RAM: DDR4 32GB. OS에서 30Gi로 표시되고, Ubuntu만 켰을 때 833Mi를 썼다 (`free -h`)
- SSD: NVMe 256GB. OS에서 238.5G로 표시된다 (`lsblk`)
- 무선랜: Intel Wi-Fi 6 AX200

디스크는 `/boot/efi` 1G, `/boot` 2G, LVM 235.4G로 나뉘어 있다. LVM 중 100G를 루트로 쓰고, 남은 공간은 VM용으로 남겨 뒀다.

RAM이 32GB라 실습용 VM은 필요할 때만 켤 계획이다.

## 하드웨어 확장 계획

- 내장 SSD를 512GB 이상으로 교체하고, 기존 256GB는 외장 케이스로 재사용을 고려한다.
- 필요하면 외장 SSD 512GB~1TB를 추가한다.

## 실습 순서

실습을 진행하면서 수정한다.

| 순서 | 주제 | 다루는 내용 |
|---|---|---|
| 1 | Ubuntu, Tailscale, SSH 키 | 리눅스 설치, 접근 통제 |
| 2 | 방화벽, 백업, Ansible로 1번 재현, Git | 운영 표준화, 자동화 |
| 3 | Prometheus, Grafana, 장애 재현 | 지표 기반 운영, 장애 대응 |
| 4 | KVM, libvirt, 브리지 네트워크 | 가상화와 네트워크 |
| 5 | OpenStack All-in-One | IaaS 구축·운영 |
| 6 | Terraform으로 VM 생성, Kubernetes | IaC, 컨테이너 운영 |
| 7 | CI/CD로 웹 서비스 배포, Ceph 실습 | 배포 자동화, 스토리지 |
