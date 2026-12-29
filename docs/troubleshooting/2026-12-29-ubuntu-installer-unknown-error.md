# Ubuntu Server 설치 중 "Sorry, an unknown error occurred"

- 날짜: 2026-12-29 20:48 (한국 시간, 사진을 받은 시각)
- 상태: **해결** (재시도로 설치 완료. 직접 원인은 확인했으나 설치 프로그램의 버그 자체를 고친 것은 아님)
- 환경: HP EliteBook 855 G7, Ubuntu Server 24.04.5 live-server AMD64, USB 부팅, 무선랜 Intel Wi-Fi 6 AX200(`wlp1s0`)

## 증상과 오류 메시지

```
Sorry, an unknown error occurred.
[ View full report ] [ Send to Canonical ] [ Close report ]
화면 아래: [ View full log ] [ View error report ] [ Reboot Now ]
```

## 진행 순서 (사진과 대화로 확인된 것)

1. F9 부팅 메뉴에서 USB를 골라 설치 프로그램을 실행했다.
2. 언어 English, 키보드 English (US), 설치 종류 Ubuntu Server를 골랐다.
3. 20:46: 네트워크 화면에 `wlp1s0 / wlan / not connected / disabled`가 표시됐다.
4. 20:47:51: 와이파이 설정 저장 요청이 시작됐다. 촬영한 보고서의 마지막 줄이다. (아래에 내용이 더 있을 수 있음)
5. 20:48: 오류 창이 나왔다.

보고서에서 확인한 줄:

```
20:43:42,719 finish: subiquity/Refresh/check_for_update: SUCCESS: checking for snap update failed
20:45:58,199 finish: subiquity/Network/apply_config: SUCCESS: silent=True
20:46:04,382 casper-md5check results: {'checksum_missmatch': [], ...
20:47:51,991 start: subiquity/Network/set_wlan_POST:
```

설치 프로그램은 subiquity snap 7424, 커널은 6.8.0-139이다.

## 원인 파악을 위해 시도한 방법

- 오류 화면을 촬영했다. (KSG)
- 설치 프로그램 소스와 공개 버그 기록을 조사했다. (AI)
- `View full report`를 열어 보고서 일부를 촬영했다. (KSG)
- 보고서의 시각별 기록을 소스 코드의 실행 순서와 대조했다. (AI)

- 보고서에서 실제 오류 줄을 찾아 촬영했다. (KSG)
- 오류 위치를 설치 프로그램에 포함된 `probert` 소스와 대조했다. (AI)

## 확인된 원인

설치 프로그램이 와이파이 연결 정보를 읽다가 `NetlinkDumpInterrupted` 예외를 처리하지 못하고 중단됐다.

```
20:47:51,992 finish: subiquity/Network/set_wlan_POST: SUCCESS: 200 null
20:47:52,605 arun_command called: ['netplan', 'apply']
20:48:01,176 ERROR subiquity.server.server:494 top level error
  subiquitycore/controllers/network.py:215  _data_ready
  probert/network.py:673                    data_ready
  probert/nl80211.py:154                    data_ready
  probert/nl80211.py:146                    event_handler
  probert/nl80211.py:89                     dump_scan_results
pyroute2.netlink.exceptions.NetlinkDumpInterrupted: (-1, 'dump interrupted')
```

쉽게 말하면, 커널이 와이파이 목록을 넘겨주는 도중에 목록이 바뀌어 "읽기가 중단됐으니 믿을 수 없다"고 알린 것이다. [리눅스 커널 문서](https://docs.kernel.org/userspace-api/netlink/intro.html#dump-consistency)는 이때 프로그램이 **다시 읽어야 한다**고 안내한다. 설치 프로그램에 포함된 [probert 코드](https://github.com/canonical/probert/blob/cd86d1ed29e8da70ceead08697e62b3b09643b03/probert/nl80211.py)의 해당 경로에는 재시도나 예외 처리가 없다. 2026-12-29에 받은 최신 소스도 같았다.

- 146번 줄은 와이파이 연결(ASSOCIATE) 또는 새 인터페이스 이벤트를 처리하는 경로다.
- 디스크 설정 전인 네트워크 단계에서 중단됐다. 디스크를 직접 검사하지는 않았다.

## 추측 (확인되지 않음)

- 읽는 순간에 목록이 바뀌어야 생기는 타이밍 문제라, 다시 시도하면 넘어갈 수 있다.
- 무엇이 목록을 바꿨는지(주변 공유기 검색, 연결 과정 등)는 확인되지 않았다.

### 틀렸던 추정

처음에는 `systemctl` 또는 `netplan apply` 명령의 실패를 유력하게 봤다. 백그라운드 작업에서 났다는 방향은 맞았지만, 실제 오류 줄을 보니 위치는 와이파이 정보를 읽는 코드였다. 앞서 본 snapd 500 오류도 이번 중단의 원인이 아니었다.

## 비슷한 신고

- `subiquity`와 이 예외가 함께 나온 공개 신고는 검색에서 찾지 못했다. 신고가 없다는 뜻은 아니다.
- [Launchpad 2064690](https://bugs.launchpad.net/subiquity/+bug/2064690): 와이파이를 꺼야 24.04 설치가 됐다는 신고. 로그가 없어 같은 버그인지 알 수 없다.
- [Launchpad 1962608](https://bugs.launchpad.net/neutron/+bug/1962608), [2022357](https://bugs.launchpad.net/ovn-bgp-agent/+bug/2022357): OpenStack 관련 프로젝트에서도 같은 예외가 문제 된 신고로 검색됐다(제목과 검색 결과만 확인).

## 조사로 알게 된 것

- 이 오류 화면은 설치 프로그램의 공통 오류 화면이라, 단계와 원인은 보고서의 시각별 기록으로 판단해야 한다.
- 무선 연결에 필요한 `wpasupplicant`는 이 ISO에 들어 있다.
- 24.04.5 오프라인 설치에서 커널 패키지가 없어 실패한 arm64 데스크톱 사례가 있다. 이 서버 AMD64 ISO에는 해당 커널(`linux-generic-hwe-24.04`)이 들어 있어 같은 원인일 가능성은 낮다.
- 2026년 9월에 회수된 24.04.5 이미지는 AMD64 **데스크톱**판이었다. 서버판 문제로 보도된 것은 아니다.

## 해결 방법과 선택 이유 / 검증 결과 / 배운 점

1. 재부팅한 뒤 같은 와이파이 방식으로 다시 시도했다. 설정을 바꾸지 않고 시도할 수 있고, 커널 문서도 다시 읽기를 권하기 때문이다.
2. `Reboot Now`가 `Rebooting...`에서 반응이 없어, 전원 버튼으로 끄도록 안내받고 다시 부팅했다.
3. **결과:** 21:05에 KSG가 `192`로 시작하는 IP를 받았다고 확인했다. 네트워크 단계를 통과했다.
4. **최종 검증:** 21:40에 설치된 서버로 로그인했고, `wlp1s0`가 내부 IP를 받은 것을 확인했다.
5. 예비 방법이던 USB 테더링은 쓰지 않았다.

한 번의 재시도로 통과한 것은 타이밍 문제라는 추정과 맞지만, 이를 증명하지는 않는다. 같은 오류가 다시 날 수 있다. `Reboot Now`가 멈춘 이유는 확인하지 않았다.

배운 점은 해결 후 KSG의 말로 기록한다.

## 직접 한 일 / AI가 지원한 일

- KSG: USB 부팅, 설치 화면 진행, 오류 보고서에서 오류 줄 찾아 촬영, 재부팅과 재시도, IP 확인
- AI: 화면별 안내, 공개 버그와 소스 조사, 이 문서 작성

## 참고

[Launchpad 2064690](https://bugs.launchpad.net/subiquity/+bug/2064690), [Launchpad 2141551: 24.04 HWE 오프라인 설치 실패](https://bugs.launchpad.net/subiquity/+bug/2141551)(제목만 확인, 본문 미확인), [arm64 오프라인 설치 사례](https://github.com/TablePlus/VMPal-issue-tracker/issues/52), [네트워크 적용 소스](https://github.com/canonical/subiquity/blob/ubuntu/noble/subiquitycore/controllers/network.py), [오류 처리 소스](https://github.com/canonical/subiquity/blob/ubuntu/noble/subiquity/server/server.py), [설치 화면 소스](https://github.com/canonical/subiquity/blob/main/subiquity/ui/views/installprogress.py), [ISO 패키지 목록](https://releases.ubuntu.com/24.04.5/ubuntu-24.04.5-live-server-amd64.list), [데스크톱 이미지 회수 기사](https://www.omgubuntu.co.uk/2026/09/ubuntu-pulls-24-04-5-download/amp)
