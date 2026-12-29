# 01. Ubuntu Server 설치, Tailscale, SSH 키 인증

- 작성: 2026-12-29, AI가 공식 문서를 바탕으로 작성한 안내서. 실제 수행 결과는 `docs/devlog/`에 따로 적는다.
- 예상 시간: 처음이면 2시간~2시간 50분 / 난이도: 5점 만점에 2점 (F단계만 3점). 공식 수치가 아닌 어림값이다.
- `<계정>`, `<서버IP>`처럼 꺾쇠로 쓴 곳은 꺾쇠까지 지우고 본인 값으로 바꾼다.

| 단계 | 내용 | 예상 시간 | 난이도 |
|---|---|---|---|
| A | ISO 검증, 부팅 USB 만들기 | 20~30분 | 1 |
| B | Ubuntu Server 설치 | 30~40분 | 2 |
| C | 업데이트, 덮개 설정 | 15~20분 | 2 |
| D | 양쪽에 Tailscale 설치 | 15~20분 | 1 |
| E | SSH 키 만들고 등록 | 20~30분 | 2 |
| F | 비밀번호 로그인 끄기 | 10~15분 | 3 |
| G | 재부팅 검증 | 10~15분 | 1 |

## 먼저 알아둘 개념

- **SSH**: 다른 컴퓨터의 터미널을 암호화된 연결로 쓰는 방법.
- **Tailscale**: 내 기기끼리만 통하는 사설망(VPN). 공유기 포트를 인터넷에 열지 않아도 밖에서 서버에 닿는다.
- **키 기반 인증**: 비밀번호 대신 키 한 쌍으로 로그인한다. 개인키는 PC에만 두고, 공개키만 서버에 등록한다. 개인키는 네트워크로 전송되지 않는다.
- 둘은 역할이 다르다. Tailscale은 서버까지 가는 **길**, SSH 키는 문을 여는 **열쇠**다.
- `tailscale up --ssh`로 켜는 "Tailscale SSH"는 별도 기능으로, Tailscale이 SSH 인증까지 맡는다. 오늘은 키 인증을 배우는 것이 목적이라 **쓰지 않는다**.

## A. 부팅 USB 만들기 (Galaxy Book)

**A-1. ISO가 손상되지 않았는지 확인** (PowerShell)

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\ubuntu-24.04.5-live-server-amd64.iso" -Algorithm SHA256
```

- 역할: 파일의 지문(해시)을 계산한다. 이유: 깨지거나 바뀐 이미지로 설치하는 일을 막는다.
- 아래 값과 같아야 한다(대소문자 차이는 무시). 출처: <https://releases.ubuntu.com/24.04/SHA256SUMS>, 2026-12-29 확인.

```
97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8
```

**A-2. Rufus로 USB 굽기**

1. Rufus를 실행하고 **장치**가 16GB USB인지 확인한다. **USB의 기존 데이터는 모두 지워진다.**
2. **선택**에서 ISO를 고르고, 나머지는 기본값으로 둔 채 **시작**을 누른다.
3. ISOHybrid 안내가 나오면 **ISO 이미지 모드로 쓰기**(권장)를 고른다.
4. 준비 완료 상태가 되면 닫는다.

## B. Ubuntu Server 설치 (EliteBook)

> **되돌릴 수 없는 단계:** 디스크 전체를 쓰면 EliteBook의 Windows와 파일이 모두 지워진다. 필요한 파일을 먼저 옮긴다.

1. 전원 어댑터를 꽂고, 가능하면 유선랜을 연결한다.
2. USB를 꽂고 켜면서 **F9**를 반복해 눌러 부팅 메뉴에서 USB를 고른다. 안 되면 **Esc**로 시작 메뉴를 연다. (HP 노트북의 일반적인 키이며 이 기기에서 확인한 것은 아니다.)
3. `Try or Install Ubuntu Server`를 고른다.

| 화면 | 선택 | 이유 |
|---|---|---|
| Language | English | 오류 메시지를 검색하기 쉽다 |
| Keyboard | 기본값 | 서버는 영문 입력이면 충분하다 |
| Type of install | Ubuntu Server (minimized 아님) | 기본 관리 도구가 포함된다 |
| Network | DHCP로 IP가 잡혔는지 확인 | 이 IP를 적어 둔다 |
| Proxy / Mirror | 기본값 | 회사망이 아니면 바꿀 필요가 없다 |
| Storage | Use an entire disk, LVM 켜기, LUKS 암호화 끄기 | LVM은 나중에 용량 조절이 쉽다. LUKS는 재부팅 때마다 서버 앞에서 암호를 넣어야 해서 24시간 원격 서버에 불편하다 |
| Storage 확인 | **USB가 아니라 256GB 내장 SSD인지 확인** | 확정하면 기존 데이터가 사라진다 |
| Profile | 서버 이름 `elitebook`, 계정과 비밀번호 | 계정에 sudo 권한이 생긴다. 비밀번호는 기록하지 않는다 |
| Ubuntu Pro | Skip | 오늘은 필요 없다 |
| SSH | **Install OpenSSH server 체크**, 키 가져오기 안 함 | E단계에서 직접 등록해 본다 |
| Snaps | 아무것도 고르지 않음 | Docker 등은 나중에 직접 설치한다 |

4. `Reboot Now`를 누르고, 안내가 나오면 USB를 뽑고 Enter를 누른다.

**확인** (EliteBook에 로그인한 뒤)

```bash
lsb_release -a          # 배포판 버전 확인
ip -br a                # 네트워크 장치와 IP를 짧게 표시. 192.168.x.x 같은 주소가 <서버IP>
systemctl status ssh.socket ssh.service --no-pager   # SSH 대기 상태 확인
df -h /                 # 루트 용량 확인
sudo vgs                # LVM에 남은 공간(VFree) 확인
```

- Ubuntu 24.04는 접속이 들어올 때 SSH를 깨우는 방식이라, `ssh.socket`이 active이면 `ssh.service`가 inactive여도 정상이다.
- `/`가 약 100GB로 보여도 정상이다. 설치기는 200GB가 넘는 디스크에서 루트를 최대 100GB로 잡는다. 남은 공간은 나중에 OpenStack 볼륨용으로 쓸 수 있으니 오늘은 그대로 둔다.

## C. 업데이트와 노트북 덮개 설정 (EliteBook)

```bash
sudo apt update          # 설치 가능한 패키지 목록을 새로 받는다
sudo apt full-upgrade -y # 보안 패치를 포함해 최신으로 올린다
```

서버 시간대를 한국으로 맞춘다. 로그 시각을 바로 읽을 수 있어 장애 분석이 쉬워진다.

```bash
sudo timedatectl set-timezone Asia/Seoul   # 시간대 변경
timedatectl                                # Time zone이 Asia/Seoul인지 확인
```

노트북은 기본적으로 덮개를 닫으면 절전에 들어가 서버가 끊긴다. 이를 끈다.

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/10-lid.conf >/dev/null <<'EOF'
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
EOF
sudo reboot
```

- `mkdir -p`: 추가 설정용 폴더를 만든다. 원본 파일을 고치지 않는 공식 권장 방식이다.
- `tee`: 관리자 권한으로 파일에 내용을 쓴다.
- 두 설정: 배터리 상태와 전원 연결 상태에서 덮개를 닫아도 아무 일도 하지 않게 한다.
- `reboot`: 새 커널과 덮개 설정을 함께 적용한다.
- 덮개를 닫으면 열이 덜 빠질 수 있으니 통풍되는 곳에 둔다.

**확인:** Galaxy Book에서 `ping <서버IP>`를 켜 두고 덮개를 1분 닫아도 응답이 이어지면 성공이다.

## D. Tailscale 설치

**D-1. EliteBook**

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list
sudo apt-get update && sudo apt-get install -y tailscale
sudo tailscale up
tailscale ip -4
```

1. 서명 키를 둘 폴더를 만든다.
2. Tailscale의 서명 키를 받는다. apt가 패키지의 출처를 검증할 때 쓴다.
3. 24.04(noble)용 저장소를 등록한다. 이후 `apt`로 함께 업데이트된다.
4. 목록을 갱신하고 설치한다.
5. 내 사설망(tailnet)에 연결한다. 화면에 나온 주소를 Galaxy Book 브라우저에서 열고 로그인한다. **이 주소는 다른 사람에게 보내지 않는다.**
6. 서버의 Tailscale IP(`100.x.y.z`)를 확인한다.

**D-2. Galaxy Book:** <https://tailscale.com/download>에서 Windows용을 설치하고 **같은 계정**으로 로그인한다.

**D-3. 서버의 키 만료 끄기:** 관리 콘솔의 [Machines](https://login.tailscale.com/admin/machines)에서 `elitebook`의 `...` 메뉴를 열고 **Disable Key Expiry**를 누른다. 기본값은 180일마다 재로그인이라, 그대로 두면 어느 날 원격 접속이 끊긴다. 대신 주기적 재인증이 사라지므로 서버에만 적용하고, Tailscale 계정에는 2단계 인증을 켠다.

**확인** (Galaxy Book PowerShell)

```powershell
tailscale status              # 두 기기가 모두 보이는지
tailscale ping elitebook      # Tailscale 경로로 닿는지
ssh <계정>@<100.x.y.z>         # 아직은 비밀번호로 로그인
```

처음 접속하면 서버 지문을 믿을지 묻는다. EliteBook 화면에서 아래를 실행해 나온 값과 같으면 `yes`를 입력한다.

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub   # 서버의 고유 지문 표시
```

## E. SSH 키 만들고 등록 (Galaxy Book)

아래 본문은 PowerShell 기준이다. **cmd를 쓰면 다음 명령으로 바꾼다.** 역할은 같고, 사용자 폴더를 `%USERPROFILE%`로 쓰고 파일을 `type`으로 읽는 점만 다르다.

```bat
ssh-keygen -t ed25519 -f "%USERPROFILE%\.ssh\homeserver_ed25519" -C "galaxybook-homeserver"
type "%USERPROFILE%\.ssh\homeserver_ed25519.pub" | ssh ksg@elitebook "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
notepad "%USERPROFILE%\.ssh\config"
```

**E-1. 키 만들기**

```powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\homeserver_ed25519" -C "galaxybook-homeserver"
```

- `-t ed25519`: Ubuntu 문서가 권장하는 키 방식. `-f`: 전용 파일 이름을 써서 기존 키를 덮어쓰지 않는다. `-C`: 어느 기기의 키인지 알아볼 메모.
- 암호(passphrase)를 넣는다. 입력해도 화면에 안 보이는 것이 정상이다. PC를 잃어버려도 개인키를 바로 쓰지 못하게 막는다.
- `homeserver_ed25519`는 **개인키라 절대 공유하지 않는다.** `homeserver_ed25519.pub`이 서버에 올릴 공개키다.

**E-2. 공개키를 서버에 등록**

Windows에는 `ssh-copy-id`가 없어 같은 일을 직접 한다.

```powershell
Get-Content "$env:USERPROFILE\.ssh\homeserver_ed25519.pub" | ssh <계정>@<100.x.y.z> "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
```

- 공개키 내용을 SSH로 보내 서버의 `authorized_keys`(허용된 열쇠 목록) 끝에 추가한다.
- `umask 077`: 새 폴더와 파일을 본인만 읽게 만든다. 권한이 느슨하면 SSH가 키를 거부할 수 있다.
- `>>`는 추가, `>`는 덮어쓰기다. 반드시 `>>`를 쓴다.

**E-3. 짧은 이름으로 접속하기**

```powershell
notepad "$env:USERPROFILE\.ssh\config"
```

아래를 넣고 저장한다. 이미 내용이 있으면 맨 아래에 추가한다. 메모장이 `config.txt`로 저장하지 않았는지 확인한다.

```
Host homeserver
    HostName <100.x.y.z>
    User <계정>
    IdentityFile ~/.ssh/homeserver_ed25519
    IdentitiesOnly yes
```

**확인**

```powershell
ssh homeserver
```

서버 비밀번호가 아니라 `Enter passphrase for key ...`를 물으면 키 인증이 되는 것이다. VS Code에서는 Remote - SSH 확장을 설치하고 `homeserver`를 고르면 같은 설정을 쓴다.

## F. 비밀번호 로그인 끄기 (서버)

> **E의 확인이 성공한 뒤에만 진행한다.** 지금 접속한 창은 닫지 말고 두고, 새 창에서 시험한다. 문제가 생기면 열린 창이나 EliteBook 화면에서 되돌린다.

```bash
sudo tee /etc/ssh/sshd_config.d/00-key-only.conf >/dev/null <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF
sudo sshd -t
sudo systemctl restart ssh.service
sudo sshd -T | grep -Ei '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin)'
```

- 설정 파일: 키만 허용하고, 비밀번호 방식과 root 직접 로그인을 막는다.
- 파일 이름이 `00-`인 이유: SSH는 **먼저 읽은 값**을 쓴다. 설치기가 `50-cloud-init.conf`에 `PasswordAuthentication yes`를 넣을 수 있어 그보다 앞서야 한다.
- `sshd -t`: 문법 검사. 아무것도 안 나오면 정상이다. 오류가 나오면 재시작하지 않는다.
- `restart`: 설정을 적용한다. 이미 열린 접속은 유지된다.
- `sshd -T`: 실제 적용된 값을 보여 준다. pubkey만 `yes`, 나머지 셋은 `no`여야 한다.

**확인** (Galaxy Book의 새 PowerShell 창)

```powershell
ssh homeserver
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password homeserver
```

첫 번째는 성공하고, 두 번째는 `Permission denied (publickey)`로 **실패해야** 성공이다.

**되돌리기:** `sudo rm /etc/ssh/sshd_config.d/00-key-only.conf && sudo systemctl restart ssh.service`

## G. 재부팅 검증

```bash
sudo reboot
```

1~2분 뒤 EliteBook을 만지지 않고 Galaxy Book에서 `ssh homeserver`로 접속한다. 이어서 Galaxy Book을 휴대폰 핫스팟에 연결하고 다시 접속해, 집 밖 네트워크에서도 되는지 본다.

```bash
systemctl is-enabled tailscaled        # 부팅 때 자동 시작하는지. enabled여야 한다
tailscale status                       # 사설망 연결 상태
journalctl -u ssh -n 20 --no-pager     # 최근 SSH 기록. "Accepted publickey"가 있으면 키로 로그인한 증거
```

## 막혔을 때

| 증상 | 먼저 볼 것 |
|---|---|
| `Connection timed out` | 양쪽 `tailscale status`, 서버 전원 |
| `Connection refused` | 서버의 `systemctl status ssh.socket ssh.service` |
| `Permission denied (publickey)` | 계정 이름, `ls -ld ~/.ssh`, `ls -l ~/.ssh/authorized_keys`, `journalctl -u ssh` |
| `Host key verification failed` | 서버를 재설치했는지 먼저 확인. 맞다면 `ssh-keygen -R <100.x.y.z>` |

고치기 전에 오류 메시지를 그대로 복사해 둔다. 이것이 장애 대응 기록의 재료가 된다.

## 포트폴리오용으로 남길 증거

- 해시 비교, `lsb_release -a`, `tailscale status`, `sshd -T` 결과
- 키 접속 성공, 비밀번호 접속 거부, 재부팅 후와 핫스팟 접속 결과
- 캡처를 올리기 전에 이메일, 공인 IP, 인증 주소를 가린다. 비밀번호와 개인키는 찍지 않는다.

## 참고 문서

- Ubuntu: [릴리스와 해시](https://releases.ubuntu.com/24.04/), [부팅 USB](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows), [설치 화면 안내](https://discourse.ubuntu.com/t/screen-by-screen-installer-guide/16690), [OpenSSH 서버](https://ubuntu.com/server/docs/how-to/security/openssh-server/), [logind.conf](https://manpages.ubuntu.com/manpages/jammy/man5/logind.conf.5.html)(22.04판)
- Tailscale: [패키지 설치](https://pkgs.tailscale.com/stable/), [키 만료](https://tailscale.com/docs/features/access-control/key-expiry)
- Microsoft: [Windows OpenSSH 키 관리](https://learn.microsoft.com/ko-kr/windows-server/administration/openssh/openssh_keymanagement)
- 근거: [루트 용량 계산 코드(subiquity)](https://github.com/canonical/subiquity/blob/main/subiquity/common/storage/sizes.py), [cloud-init의 SSH 설정 버그 보고](https://lists.snapcraft.io/archives/foundations-bugs/2024-November/527737.html)
