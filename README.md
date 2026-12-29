# 개인 홈서버 클라우드 인프라 구축

클라우드·금융 IT 인프라 엔지니어 취업을 목표로 HP EliteBook 855 G7에 클라우드 환경을 직접 구축하고 약 2년간 운영하는 프로젝트. 카카오엔터프라이즈 현장실습 대비도 목적이다.

- **서버:** Ryzen 7 PRO 4750U (8코어 16스레드), RAM 32GB, NVMe SSD 256GB, 24시간 운영 예정 ([상세 사양과 운영 기준](docs/architecture.md))
- **실습 범위:** OpenStack과 VM, Docker, Kubernetes, Ceph, CI/CD, 네트워크, 보안, 모니터링, 장애 대응

## 현재 상태

2026-12-29 기준 Ubuntu Server 24.04.5 LTS를 설치하고, 외부 네트워크에서 Tailscale과 SSH 키로 접속하는 환경을 구축했다. 비밀번호 로그인은 차단했다. 다음은 강사님 접속 계정이다.

## 문서

- [아키텍처와 로드맵](docs/architecture.md)
- [구축 가이드 01: Ubuntu, Tailscale, SSH](docs/setup/01-ubuntu-tailscale-ssh.md)
- [구축 가이드 02: 강사님 원격 확인](docs/setup/02-instructor-access.md) (계획)
- [작업 일지](docs/devlog/2026-12-29.md) / [설치 장애 기록](docs/troubleshooting/2026-12-29-ubuntu-installer-unknown-error.md) / [기술 결정](docs/decisions/0001-remote-access.md)
- [포트폴리오](docs/portfolio.md) / [면접 준비](docs/interview.md) / [인수인계](docs/handoff.md)

## 기록 원칙

직접 수행한 일과 AI가 지원한 일을 구분한다. 확인된 결과만 성과로 적고, 비밀번호·키·토큰은 기록하지 않는다.
