# 인수인계

- 최종 갱신: 2026-12-29
- 완료: Ubuntu Server 설치, 업데이트, 시간대 설정, 양쪽 Tailscale 설치, Tailscale 경유 SSH 접속, SSH 키 인증, 비밀번호 로그인 차단, 덮개를 닫은 운영, 다른 네트워크에서 접속, 재부팅 후 자동 연결 (KSG), 구축 가이드와 문서 구조 작성 (AI)
- 서버 상태: Ubuntu 24.04.5 LTS, 커널 6.8.0-163, `elitebook` / `ksg`, 와이파이 `wlp1s0` (내부 IP는 공유기가 배정), 루트 98G 중 11G 사용, 시간대 KST, 업데이트 대기 0개, Tailscale 연결됨
- 하드웨어: [사양과 운영 기준](architecture.md#서버-하드웨어). CPU, 메모리(30Gi), 디스크(238.5G), AMD-V 지원은 명령 출력으로 확인했다. LVM에 약 135G가 남은 것으로 계산되며 VM용으로 둔다
- 안내 기준: CPU·RAM·SSD 한계, 배터리 수명, 발열, 소비전력, 장시간 안정성을 고려한다. 확인되지 않은 사양은 확정하지 않고 확인 명령부터 안내한다
- 접속 방법: 갤럭시북 cmd에서 `ssh homeserver` (Tailscale이 켜져 있어야 함)
- SSH 설정: `/etc/ssh/sshd_config.d/00-key-only.conf`로 키만 허용. 키는 갤럭시북의 `homeserver_ed25519`
- Tailscale: `elitebook`의 키 만료를 껐다 (KSG 보고)
- 주의: 26.04로 업그레이드하지 않는다. 갤럭시북에서는 PowerShell이 아니라 cmd를 쓴다
- 해결한 문제: [설치 중 알 수 없는 오류](troubleshooting/2026-12-29-ubuntu-installer-unknown-error.md). 원인은 와이파이 정보를 읽는 중 난 예외. 재부팅 후 재시도로 설치를 마쳤다. 미확정 사항은 [아키텍처](architecture.md) 참고
- 다음 작업: 강사님 접속 설정 ([가이드 02](setup/02-instructor-access.md)). 강사님의 Tailscale 계정과 SSH 공개키가 필요하다.
- 저장소: https://github.com/dove1175/homelab-cloud-infra (공개). 2026-12-29에 KSG가 첫 푸시를 했고, 이후에도 KSG가 갤럭시북에서 직접 커밋·푸시한다
