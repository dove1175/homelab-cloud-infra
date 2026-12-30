# 인수인계

- 최종 갱신: 2026-12-30 (문서만 갱신, 서버 상태는 2026-12-29 기준)
- 완료: Ubuntu Server 설치, 업데이트, 시간대 설정, 양쪽 Tailscale 설치, Tailscale 경유 SSH 접속, SSH 키 인증, 비밀번호 로그인 차단, 덮개를 닫은 운영, 다른 네트워크에서 접속, 재부팅 후 자동 연결
- 서버 상태: Ubuntu 24.04.5 LTS, 커널 6.8.0-163, `elitebook` / `ksg`, 와이파이 `wlp1s0` (내부 IP는 공유기가 배정), 루트 98G 중 11G 사용, 시간대 KST, 업데이트 대기 0개, Tailscale 연결됨
- 하드웨어: [사양과 운영 기준](architecture.md#서버-하드웨어). CPU, 메모리(30Gi), 디스크(238.5G), AMD-V 지원은 명령 출력으로 확인했다. LVM에 약 135G가 남은 것으로 계산되며 VM용으로 둔다
- 접속 방법: 갤럭시북 cmd에서 `ssh homeserver` (Tailscale이 켜져 있어야 함)
- SSH 설정: `/etc/ssh/sshd_config.d/00-key-only.conf`로 키만 허용. 키는 갤럭시북의 `homeserver_ed25519`
- Tailscale: `elitebook`의 키 만료를 껐다
- 주의: 26.04로 업그레이드하지 않는다
- 복구 방법: SSH 접속이 막히면 EliteBook 화면에서 직접 로그인해 `00-key-only.conf`를 지우고 `ssh.service`를 재시작한다
- 해결한 문제: [설치 중 알 수 없는 오류](troubleshooting/2026-12-29-ubuntu-installer-unknown-error.md). 원인은 와이파이 정보를 읽는 중 난 예외. 재부팅 후 재시도로 설치를 마쳤다. 미확정 사항은 [아키텍처](architecture.md) 참고
- 아키텍처 갱신 규칙: 구축이 한 단계 끝날 때마다 README 그림에서 해당 항목을 `plan`에서 `done`으로 옮기고 선도 실선으로 바꾼다. [아키텍처](architecture.md)의 현재 구성 그림과 변경 이력도 함께 고친다. 확인된 결과만 구축 완료로 표시한다
- 다음 작업
  1. KVM/QEMU/libvirt 가상화 실습: 확인된 조건은 AMD-V 지원, 메모리 30Gi, LVM 여유 약 135G
  2. 강사님 접속 설정: 강사님의 Tailscale 계정과 SSH 공개키를 받으면 [가이드 02](setup/02-instructor-access.md)로 진행
  3. 면접 답변 채우기: [질문 목록](interview.md)
- 미해결 문제: 없음. 설치 프로그램의 와이파이 버그 자체는 고쳐진 것이 아니므로 재설치 때 다시 날 수 있다
- 저장소: https://github.com/dove1175/homelab-cloud-infra (공개). 갤럭시북 cmd에서 커밋·푸시한다
