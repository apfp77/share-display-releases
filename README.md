# share-display-releases

개인 맥북 또는 Windows 11 PC의 가상 확장 모니터 화면을 일회용 PIN 연결로 iMac 전체 화면에 띄워 보조 모니터로 사용할 수 있습니다.

## 배포 파일 ([Releases](https://github.com/apfp77/share-display-releases/releases))

| 파일 | 대상 | 설명 |
| --- | --- | --- |
| `imac_viewer-macos-universal.tar.gz` | macOS (Intel `x86_64` + Apple Silicon `arm64`) | 수신기(Viewer) Universal 실행 파일 (`sudo`·특수 권한 불필요) |
| `mac_sender-macos-universal.tar.gz` | macOS (Intel `x86_64` + Apple Silicon `arm64`) | macOS 송신기(Sender) Universal 실행 파일 |
| `win_sender-windows-x64.zip` | Windows 11 (`x64`) | Windows 송신기(`win_sender.exe`) |

> **공통 전제**: 송신 기기와 수신 기기(iMac)가 같은 네트워크(Wi-Fi 또는 유선 LAN)에 연결되어 있어야 하며, 동일한 포트(기본값 `9999`)를 사용합니다.

---

## 1. 수신 기기 (Viewer / macOS — iMac · MacBook)

관리자(`sudo`) 권한, 앱 설치, 키체인 인증서, 화면 기록·손쉬운 사용 권한이 전혀 필요하지 않습니다.

### 다운로드 및 바로 실행 (`~/Desktop` 저장 — Gatekeeper 경고 없음)

```bash
curl -fL https://github.com/apfp77/share-display-releases/releases/download/latest/imac_viewer-macos-universal.tar.gz | tar -xz -C ~/Desktop && chmod 700 ~/Desktop/imac_viewer && caffeinate -d ~/Desktop/imac_viewer
```

- 바탕화면(`~/Desktop`)에 압축 파일 찌꺼기 없이 `imac_viewer` 실행 파일만 저장된 뒤 바로 실행됩니다. (`curl` 다운로드이므로 `xattr` 격리 해제가 필요 없습니다.)
- 기본 포트는 `9999`이며, 변경하려면 끝에 포트 번호를 붙이세요(예: `caffeinate -d ~/Desktop/imac_viewer 8888`).
- `caffeinate -d`는 보조 모니터 사용 중 iMac 화면이 자동으로 잠기는 것을 방지합니다.

### 이미 내려받은 파일 재실행 시

```bash
caffeinate -d ~/Desktop/imac_viewer
```

> **브라우저로 직접 내려받아 Gatekeeper 경고가 뜨는 경우** (최초 1회만 실행, `sudo` 불필요):
> ```bash
> tar -xzf ~/Downloads/imac_viewer-macos-universal.tar.gz -C ~/Desktop
> xattr -dr com.apple.quarantine ~/Desktop/imac_viewer
> chmod 700 ~/Desktop/imac_viewer
> caffeinate -d ~/Desktop/imac_viewer
> ```

### 실행 시 동작 및 단축키

- 실행 즉시 전체 화면으로 열리며, 화면 중앙과 터미널에 현재 **IP(유선·Wi-Fi 복수 연결 시 모두 표시)**, **포트**, **일회용 PIN(`XXXX-XXXX`)** 이 표시됩니다.
- 미연결 대기 상태가 **3분** 지속되거나 연결이 종료·5회 연속 인증 실패하면 일회용 PIN이 자동 재발급됩니다.
- **전체 화면 전환**: 화면 더블클릭 또는 `Cmd + F` / **종료**: `Cmd + Q`

---

## 2. 송신 기기 (Sender / Windows 11)

### 사전 준비 (최초 1회)

확장 모니터로 사용하려면 Windows에 가상 모니터가 필요합니다.
- 오픈소스 **Virtual Display Driver (MikeTheTech VDD)** 또는 **Parsec VDD** 설치 (또는 물리적 HDMI/DP 더미 플러그 연결).

### 다운로드 및 실행 (`Desktop\win_sender` 저장 — PowerShell)

```powershell
curl.exe -fL https://github.com/apfp77/share-display-releases/releases/download/latest/win_sender-windows-x64.zip -o "$HOME\Desktop\win_sender-windows-x64.zip"
Expand-Archive -Path "$HOME\Desktop\win_sender-windows-x64.zip" -DestinationPath "$HOME\Desktop\win_sender" -Force
Remove-Item "$HOME\Desktop\win_sender-windows-x64.zip"
```

> 브라우저로 내려받아 Windows SmartScreen 경고가 뜨는 경우 PowerShell에서 `Unblock-File "$HOME\Desktop\win_sender\win_sender.exe"`를 1회 실행하세요.

```powershell
# 0) 가장 간편한 실행: 탐색기에서 win_sender.exe 더블클릭 (IP·포트·모니터·PIN 차례로 입력)

# 1) 감지된 모니터 목록 및 기본 자동 선택 대상 확인
& "$HOME\Desktop\win_sender\win_sender.exe" --list-displays

# 2) 기본 실행 (가상/보조 모니터 자동 선택, 기본 포트 9999)
& "$HOME\Desktop\win_sender\win_sender.exe" <iMac_IP>

# 3) 포트 및 특정 모니터 번호 지정
& "$HOME\Desktop\win_sender\win_sender.exe" <iMac_IP> 9999 --display 1
```

### 실행 시 동작

- 실행 직후 콘솔에 `iMac에 표시된 PIN 입력:` 프롬프트가 나타나며(입력 내용 비표시), iMac 화면에 표시된 일회용 PIN을 입력하면 송출이 시작됩니다(대소문자·하이픈 `-` 자동 정규화).
- Windows **설정 → 시스템 → 디스플레이**에서 가상 모니터의 배치나 해상도를 바꾸면 송출 해상도(최대 4K `3840×2160`)와 비트레이트가 자동으로 재초기화됩니다.
- **종료**: 콘솔에서 `Ctrl + C`

---

## 3. 송신 기기 (Sender / macOS — MacBook)

### 사전 권한 설정 (최초 1회)

맥북의 **시스템 설정 → 개인정보 보호 및 보안 → 화면 및 시스템 오디오 녹음**에서 사용 중인 터미널 앱(Terminal, iTerm2 등)을 허용해 주세요.

### 다운로드 및 바로 실행 (`~/Desktop` 저장 — Gatekeeper 경고 없음)

```bash
curl -fL https://github.com/apfp77/share-display-releases/releases/download/latest/mac_sender-macos-universal.tar.gz | tar -xz -C ~/Desktop && chmod 700 ~/Desktop/mac_sender && ~/Desktop/mac_sender <iMac_IP>
```

- 기본 포트는 `9999`이며, 포트를 바꾸려면 IP 뒤에 붙이세요(예: `~/Desktop/mac_sender <iMac_IP> 8888`).

### 이미 내려받은 파일 재실행 시

- 바탕화면의 **`mac_sender` 파일을 더블클릭**하면 터미널이 열리며 `iMac IP → 포트(Enter=9999) → 일회용 PIN`을 차례로 입력해 바로 연결할 수 있습니다.
- 터미널에서 직접 실행할 수도 있습니다:

```bash
~/Desktop/mac_sender <iMac_IP>
```

> **브라우저로 직접 내려받아 Gatekeeper 경고가 뜨는 경우** (최초 1회만 실행):
> ```bash
> tar -xzf ~/Downloads/mac_sender-macos-universal.tar.gz -C ~/Desktop
> xattr -dr com.apple.quarantine ~/Desktop/mac_sender
> chmod 700 ~/Desktop/mac_sender
> ~/Desktop/mac_sender <iMac_IP>
> ```

### 실행 시 동작

- 터미널에 `iMac에 표시된 PIN 입력:` 프롬프트가 나타나며(비표시 입력), iMac 화면의 일회용 PIN을 입력해 인증이 완료되면 가상 확장 모니터(`iMac Virtual Display`)가 자동 생성되고 송출이 시작됩니다.
- 맥북 **시스템 설정 → 디스플레이**에서 가상 모니터 배치와 해상도를 변경하면 송출 해상도(최대 4K HiDPI 2x)와 동적 화질(비트레이트·FPS)이 재연결 없이 자동 연동됩니다.
- **종료**: 터미널에서 `Ctrl + C` (송출 중단 및 가상 디스플레이 자동 제거)

---

## 보안 요약

- **암호화·인증**: TLS 1.2 `ECDHE-PSK` (`0xCCAC`, 전방향 안전성 + AEAD) 및 협상 파라미터 런타임 검증.
- **1회용 PIN 격리**: 연결 성립 즉시 수신기 리스너 포트를 닫아 세션 탈취를 차단하고, 연결 종료 시 즉시 새 PIN 발급.
- **비정상 단절 화면 소거**: TCP Keepalive로 송신 기기 덮개 닫힘·단절을 ~11초 내에 감지해 iMac 마지막 화면 잔상을 즉시 비움.
