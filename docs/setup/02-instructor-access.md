# 02. 강사님이 원격으로 과제를 확인하는 방법

- 작성: 2026-12-29, AI가 작성한 안내서. **아직 수행하지 않았다.**
- 먼저 끝낼 것: [가이드 01](01-ubuntu-tailscale-ssh.md)의 F단계(키 접속 성공, 비밀번호 로그인 끄기)
- 예상 시간: 15~20분 (강사님의 가입 시간 제외) / 난이도: 5점 만점에 2점 (어림값)

## 구조

강사님 PC → Tailscale 공유로 EliteBook 1대만 → SSH 키 → 관리자 권한 없는 `instructor` 계정

| 방법 | 판단 |
|---|---|
| **Tailscale 기기 공유 + 전용 계정** | 선택. 서버 1대만 보이고 언제든 끊을 수 있다 |
| 내 Tailscale이나 서버 계정을 빌려주기 | 하지 않음. 모든 권한이 넘어가고 누가 했는지 구분할 수 없다 |
| 공유기 포트 개방 | 하지 않음. 인터넷 전체에 노출된다 |

## 1. 강사님께 받을 것

강사님이 Tailscale을 설치해 본인 계정으로 로그인하고, SSH **공개키**(`.pub` 파일의 한 줄)를 보내 준다. 개인키는 받지 않는다.

## 2. 강사님 계정 만들기 (서버)

```bash
sudo adduser --disabled-password --gecos "" instructor
sudo install -d -m 700 -o instructor -g instructor /home/instructor/.ssh
echo 'restrict,pty <강사님 공개키 한 줄>' | sudo tee /home/instructor/.ssh/authorized_keys >/dev/null
sudo chown instructor:instructor /home/instructor/.ssh/authorized_keys
sudo chmod 600 /home/instructor/.ssh/authorized_keys
id instructor
```

- `adduser`: 비밀번호 없는 계정을 만든다. 키로만 들어올 수 있다.
- `install -d`: 본인만 볼 수 있는 `.ssh` 폴더를 만든다.
- `tee`: 공개키를 등록한다. `restrict,pty`는 터미널만 허용하고 포트 전달 등은 막는다.
- `chown`, `chmod`: 소유자와 권한을 맞춘다. 틀리면 SSH가 키를 거부할 수 있다.
- `id`: `sudo`, `adm`, `docker`, `libvirt`, `lxd` 그룹이 **없어야** 한다.

## 3. 서버 공유하기

1. [Machines](https://login.tailscale.com/admin/machines)에서 `elitebook`의 `...` → **Share**를 누른다.
2. 이메일로 초대하거나 1회용 링크를 만들어 강사님께만 보낸다. 링크는 비밀번호처럼 다룬다. 쓰지 않은 링크는 30일 뒤 만료된다.
3. 강사님이 수락하고 전체 이름으로 접속한다: `ssh instructor@elitebook.<tailnet 이름>.ts.net`

공유받은 사람은 이 서버 외의 내 기기를 볼 수 없다. 다만 접근 정책이 기본값이면 이 서버의 **모든 포트**에 닿을 수 있으므로, 웹 서비스 등을 올리기 전에 `autogroup:shared`를 22번 포트로 제한한다.

## 4. 강사님이 볼 수 있는 것

```bash
lsb_release -a
systemctl status ssh.socket --no-pager
tailscale status
ls /etc/ssh/sshd_config.d/
```

관리자 권한이 필요한 결과(`sudo sshd -T`, 전체 로그)는 KSG가 출력을 저장해 보여 준다. 과제에 권한이 더 필요하면 그 명령만 따로 허용한다.

## 5. 검증과 회수

- 검증: 강사님 접속 성공, `sudo -v` 실패를 확인한다. 접속 기록은 `journalctl -u ssh | grep instructor`로 본다.
- 잠시 막기: `sudo chage -E 0 instructor` (계정 만료). 다시 열기: `sudo chage -E -1 instructor`
- 네트워크 공유 끊기: Machines → `elitebook` → Share → `...` → **Revoke invite**
- 이미 열린 접속은 `sudo pkill -KILL -u instructor`로 끊는다.

## 참고 문서

[Tailscale 기기 공유](https://tailscale.com/docs/features/sharing), [Ubuntu OpenSSH 서버](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
