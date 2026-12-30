# Ubuntu Server 설치 중 "Sorry, an unknown error occurred"

- 날짜: 2026-12-29
- 상태: **해결** (재시도로 설치 완료)
- 환경: HP EliteBook 855 G7, Ubuntu Server 24.04.5 live-server AMD64, USB 부팅, 무선랜 Intel Wi-Fi 6 AX200(`wlp1s0`)

## 문제

설치 프로그램의 네트워크 화면에서 와이파이 설정을 저장한 직후 오류 창이 뜨고 설치가 중단됐다.

```
Sorry, an unknown error occurred.
```

## 원인 찾기

1. 오류 창에서 `View full report`를 열고 `/Traceback`으로 검색했다.
2. 처음 나온 오류는 snap 업데이트 확인 실패였다. 그 뒤로도 설치가 정상으로 진행됐으므로 원인에서 제외했다.
3. 다음 `Traceback`에서 설치가 중단된 시각의 오류를 찾았다.

```
20:47:51,992 finish: subiquity/Network/set_wlan_POST: SUCCESS: 200 null
20:47:52,605 arun_command called: ['netplan', 'apply']
20:48:01,176 ERROR subiquity.server.server:494 top level error
  probert/nl80211.py:146                    event_handler
  probert/nl80211.py:89                     dump_scan_results
pyroute2.netlink.exceptions.NetlinkDumpInterrupted: (-1, 'dump interrupted')
```

## 원인

설치 프로그램이 주변 와이파이 검색 결과를 읽는 도중 그 목록이 바뀌었고, 이때 발생한 `NetlinkDumpInterrupted` 예외를 처리하지 못해 중단됐다.

- 커널은 와이파이 목록을 넘겨주는 중에 목록이 바뀌면 [결과가 불완전하다고 표시한다](https://android-kvm.googlesource.com/linux/+/9720bb3ab0b80659c63ed337eab66104a4156db0%5E%21/net).
- [커널 문서](https://docs.kernel.org/userspace-api/netlink/intro.html#dump-consistency)는 이 표시를 받은 프로그램이 다시 읽어야 한다고 안내한다. 설치 프로그램의 [해당 코드](https://github.com/canonical/probert/blob/cd86d1ed29e8da70ceead08697e62b3b09643b03/probert/nl80211.py)에는 다시 읽는 처리가 없다.

## 해결

읽는 순간에 목록이 바뀌어야 생기는 문제라, 설정을 바꾸지 않고 재부팅한 뒤 같은 와이파이로 다시 시도했다. `Reboot Now`가 반응하지 않아 전원 버튼으로 끄고 다시 켰다.

## 결과

두 번째 시도에서 IP를 받아 네트워크 단계를 통과했고, 설치를 마친 뒤 서버에 로그인했다. 설치 프로그램 자체를 고친 것은 아니므로 재설치할 때 같은 오류가 다시 날 수 있다.
