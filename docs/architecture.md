# 아키텍처와 로드맵

Galaxy Book에서 EliteBook까지의 접속(Tailscale, SSH 키)은 2026-12-29에 **구축했다.** KVM부터 아래는 모두 **계획**이다. 원본 그림: [손그림](images/2026-12-29-architecture-sketch.jpg)

전체 그림은 [README](../README.md#아키텍처)에 있다. 구축이 한 단계 끝날 때마다 두 문서의 그림과 아래 변경 이력을 함께 업데이트한다.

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

접속 순서는 다음과 같다.

1. 두 기기가 같은 Tailscale 사설망에 들어온다. 집 밖에서도 공유기 포트를 열지 않고 연결된다.
2. Galaxy Book이 개인키로 SSH 접속을 요청하고, 서버는 등록된 공개키로 확인한다.
3. 비밀번호 로그인은 거부한다. 이 방식을 고른 이유는 [기술 결정 0001](decisions/0001-remote-access.md)에 있다.

## 구성 변경 이력

| 날짜 | 바뀐 구성 | 상태 | 기록 |
|---|---|---|---|
| 2026-12-29 | Ubuntu Server 설치, Tailscale 연결, SSH 키 인증, 비밀번호 로그인 차단 | 구축 완료 | [작업 일지](devlog/2026-12-29.md) |

## 처음 세운 계획 (2026-12-29)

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

"서버에서 확인"은 실제 화면이나 명령 출력으로 본 값만 적는다.

| 항목 | 사양 | 서버에서 확인 |
|---|---|---|
| 모델 | HP EliteBook 855 G7 (중고 580,000원) | 대기 |
| CPU | AMD Ryzen 7 PRO 4750U, 8코어 16스레드, 1.7~4.1GHz, TDP 15W | Ryzen 7 PRO 4750U, 논리 CPU 16개, 가상화 AMD-V 지원 (`lscpu`). 클럭 범위와 TDP는 미확인 |
| RAM | DDR4 32GB (16GB × 2) | 사용 가능 30Gi, 스왑 8Gi (`free -h`). 16GB × 2 구성은 미확인 |
| 내장 SSD | NVMe 256GB, M.2 2280 PCIe Gen3 ×4 | NVMe `nvme0n1` 238.5G (`lsblk`), 제조사 SAMSUNG (설치 화면). PCIe 세대는 미확인 |
| 그래픽 / 화면 | AMD Radeon 내장 / 15.6인치 FHD | CPU 이름에 Radeon Graphics 표시. 화면은 미확인 |
| 무선랜 | | Intel Wi-Fi 6 AX200 (설치 화면) |
| 배터리 | 건강도 86%, 설계 약 56Wh, 추정 최대 약 48.2Wh | 충전 100%, 상태 Full. 건강도와 용량은 미확인 |

### 디스크 구성 (`lsblk`, 2026-12-29)

| 파티션 | 크기 | 용도 |
|---|---|---|
| `nvme0n1p1` | 1G | `/boot/efi` |
| `nvme0n1p2` | 2G | `/boot` |
| `nvme0n1p3` | 235.4G | LVM. 이 중 `ubuntu-lv` 100G가 `/` |

LVM에 약 135G가 남은 것으로 계산된다(235.4G - 100G). 정확한 값은 `sudo vgs`로 확인한다. 루트는 11G만 쓰고 있어 지금은 늘리지 않는다. 늘리기는 켜진 상태에서도 쉽지만, ext4 루트를 줄이려면 서버를 멈춰야 하기 때문이다.

Ubuntu만 켠 상태의 메모리 사용량은 833Mi다. 이후 단계마다 이 값과 비교한다.

### 운영 기준

- **메모리:** 가장 먼저 부족해질 자원으로 예상한다. 모든 VM을 상시 켜지 않고, 서비스 VM만 유지하며 실습 VM은 필요할 때 켠다. 단계마다 `free -h`로 실제 사용량을 재고 정한다.
- **디스크:** 루트 100G는 그대로 두고, LVM의 남은 공간은 VM용으로 둔다. OpenStack과 Ceph를 본격적으로 하기 전에 SSD를 교체한다.
- **발열:** 로그인 화면의 온도는 49.8~60.6도였다(부하가 거의 없을 때). 덮개를 닫고 부하를 줬을 때의 온도는 재지 않았으므로 VM을 늘리기 전에 측정한다.
- **배터리:** 정전 때 잠시 버티는 역할을 하지만, 계속 충전 상태로 두면 수명이 줄 수 있다. BIOS에 충전 상한 설정이 있는지 확인하고, 부풀어 오르면 즉시 사용을 멈춘다.
- **소비전력:** 측정한 값이 없다. 콘센트형 전력 측정기로 재면 월 전기료를 계산할 수 있다.
- **안정성:** 서버 1대라 고장 나면 전체가 멈춘다. 외장 SSD 백업을 실습 초기에 넣는다.

## 하드웨어 확장 계획

- 내장 SSD를 512GB 이상으로 교체하고, 기존 256GB는 외장 케이스로 재사용을 고려한다.
- 필요하면 외장 SSD 512GB~1TB를 추가한다.

## 미확정 사항

- Worker 수: 글에는 1개, 손그림에는 2개로 보인다.
- 손그림의 별도 network VM이 글의 인스턴스 4개에는 없다.
- 메모리: 32GB에서 OpenStack과 VM 4개를 모두 상시 실행하기는 빠듯할 것으로 예상한다. 측정한 뒤 정한다.
- Ceph: 외장 SSD 1개로 사용법은 익힐 수 있지만, 서버가 1대라 서버 장애를 견디는 분산 저장은 검증할 수 없다.
- 네트워크: Kolla Ansible 빠른 시작 문서는 네트워크 인터페이스 2개, RAM 8GB, 디스크 40GB를 최소로 요구한다. USB 랜 어댑터 등이 필요할 수 있다.

## 실습 순서 제안

| 순서 | 주제 | 증명할 역량 |
|---|---|---|
| 1 | Ubuntu, Tailscale, SSH 키 | 리눅스 설치, 접근 통제 |
| 2 | 방화벽, 백업, Ansible로 1번 재현, Git | 운영 표준화, 자동화 |
| 3 | Prometheus, Grafana, 일부러 장애 내기 | 지표 기반 운영, 장애 대응 |
| 4 | KVM, libvirt, 브리지 네트워크 | 가상화와 네트워크 |
| 5 | OpenStack All-in-One | IaaS 구축·운영 |
| 6 | Terraform으로 VM 생성, Kubernetes | IaC, 컨테이너 운영 |
| 7 | CI/CD로 웹 서비스 배포, Ceph 실습 | 배포 자동화, 스토리지 |

모니터링을 앞에 둔 이유는 이후 단계의 자원 사용량과 장애를 숫자로 남기기 위해서다.

근거로 본 [카카오엔터프라이즈 클라우드 인프라 엔지니어 공고](https://www.wanted.co.kr/wd/45751)는 2021년 7월에 마감된 것이다. OpenStack·K8s 등 클라우드 구축·운영, Bash·Python·Golang, 리눅스 환경 표준화, IaC 자동화를 요구했다. 경력 1~11년 대상이었으므로 지원 전에 최신 공고를 다시 확인한다.

참고: [Kolla Ansible Quick Start](https://docs.openstack.org/kolla-ansible/2025.1/user/quickstart)
