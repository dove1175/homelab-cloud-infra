# Ubuntu Server, Tailscale, SSH 키 설정

## 1. Ubuntu Server 설치

부팅 USB를 꽂고 켜면서 F9를 눌러 USB로 부팅했다. 설치 화면에서 바꾸거나 확인한 항목은 다음과 같다.

- 언어 English, 키보드 English (US), Ubuntu Server 기본 설치
- 네트워크: 와이파이(`wlp1s0`)
- 디스크: 256GB 내장 SSD 전체, LVM 사용, LUKS 암호화 안 함. 재부팅할 때마다 서버 앞에서 암호를 입력해야 해서 껐다.
- 서버 이름 `elitebook`, 계정 `ksg`
- Install OpenSSH server 선택

설치 후 버전, IP, 디스크를 확인했다.

```bash
lsb_release -a
ip -br a
df -h /
```

## 2. 업데이트와 덮개 설정

```bash
sudo apt update && sudo apt upgrade -y
sudo timedatectl set-timezone Asia/Seoul
```

노트북 덮개를 닫아도 서버가 꺼지지 않게 설정했다.

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/10-lid.conf <<'EOF'
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
EOF
sudo reboot
```

## 3. Tailscale 설치

서버에는 Tailscale 저장소를 등록해 설치했다.

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list
sudo apt-get update && sudo apt-get install -y tailscale
sudo tailscale up
```

갤럭시북에는 Windows용을 설치하고 같은 계정으로 로그인했다. 서버가 주기적으로 로그아웃되지 않게 관리 화면에서 `elitebook`의 키 만료를 껐다.

갤럭시북 cmd에서 Tailscale 이름으로 접속했다.

```bat
ssh ksg@elitebook
```

## 4. SSH 키 등록

갤럭시북 cmd에서 키를 만들고 공개키를 서버에 등록했다.

```bat
ssh-keygen -t ed25519 -f "%USERPROFILE%\.ssh\homeserver_ed25519" -C "galaxybook-homeserver"
type "%USERPROFILE%\.ssh\homeserver_ed25519.pub" | ssh ksg@elitebook "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
ssh -i "%USERPROFILE%\.ssh\homeserver_ed25519" ksg@elitebook
```

`umask 077`은 `authorized_keys`를 본인만 읽을 수 있게 만든다. 권한이 느슨하면 SSH가 키를 거부할 수 있다.

키로 로그인됐는지 서버 로그에서 확인했다.

```bash
sudo journalctl -u ssh -n 10 --no-pager | grep Accepted
```

## 5. 비밀번호 로그인 차단

```bash
sudo tee /etc/ssh/sshd_config.d/00-key-only.conf <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF
sudo sshd -t && sudo systemctl restart ssh.service
```

SSH는 같은 설정이 여러 개면 먼저 읽은 값을 쓴다. 다른 설정 파일보다 먼저 읽히도록 파일 이름을 `00-`으로 시작했다.

새 cmd 창에서 키 접속은 되고, 키 없이 접속하면 거부되는 것을 확인했다.

```bat
ssh -i "%USERPROFILE%\.ssh\homeserver_ed25519" ksg@elitebook
ssh -o PubkeyAuthentication=no ksg@elitebook
```

## 6. 접속 명령 줄이기

`%USERPROFILE%\.ssh\config`에 아래 내용을 추가해 `ssh homeserver`로 접속하게 했다.

```
Host homeserver
    HostName elitebook
    User ksg
    IdentityFile ~/.ssh/homeserver_ed25519
    IdentitiesOnly yes
```

## 참고

- [Ubuntu OpenSSH 서버](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
- [Tailscale 패키지 설치](https://pkgs.tailscale.com/stable/), [키 만료](https://tailscale.com/docs/features/access-control/key-expiry)
