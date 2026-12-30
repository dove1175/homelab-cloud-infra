# 포트폴리오

## 홈서버 원격 접속 환경 구축 (2026-12-29)

HP EliteBook 855 G7에 Ubuntu Server 24.04.5를 설치하고, 공유기 포트를 열지 않고 외부에서 접속할 수 있게 만들었다. 접속에는 Tailscale과 SSH ed25519 키를 쓰고 비밀번호 로그인은 껐다.

- 서버 로그에서 `Accepted publickey`를 확인했다.
- 키 없이 접속하면 `Permission denied (publickey)`로 거부됐다.
- 덮개를 닫은 채 재부팅한 뒤 다른 네트워크에서 접속됐다.

설치 중 설치 프로그램이 와이파이 설정 단계에서 중단됐다. 오류 보고서에서 `NetlinkDumpInterrupted`를 찾았고, 와이파이 목록을 읽는 도중 목록이 바뀐 것을 설치 프로그램이 처리하지 못한 것이 원인이었다. 재부팅 후 다시 시도해 설치를 마쳤다. ([장애 기록](troubleshooting/2026-12-29-ubuntu-installer-unknown-error.md))
