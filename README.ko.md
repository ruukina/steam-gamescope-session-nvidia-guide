# Linux NVIDIA GPU 환경에서 Steam을 gamescope 세션으로 사용하기

🌐 [English](README.md) | 한국어

- 이 문서는 NVIDIA GPU를 사용하는 Linux에서 Steam을 gamescope 단독 세션의 SteamOS 모드로 사용하는
  방법을 안내합니다.
- 설치 명령은 Arch Linux 기준으로 합니다.
- 이 저장소의 모든 작업은 Anthropic의 AI 모델인 Claude가 수행했습니다.

## gamescope 세션을 활용하는 이유

HDR, Steam 스크린샷, Steam 게임 영상 녹화가 모두 정상적으로 동작하게 하려면, gamescope를 단독 세션으로
실행하고 그 안에서 Steam을 실행해야 합니다. GNOME과 KDE에서는 어떤 형태로 실행해도 모두가 동작하는 조건이
없습니다.

| 환경 | 게임 실행 방법 | HDR | 스크린샷 | 녹화 | 안 되는 이유 |
|---|---|---|---|---|---|
| GNOME, KDE | 그냥 실행 (XWayland) | X | O | O | XWayland의 HDR 출력 미지원 |
| GNOME, KDE | Wayland로 실행 | O | O | X | Steam의 Wayland 게임 녹화 미지원 |
| GNOME | gamescope로 실행 | X | O | O | gamescope의 HDR에 필요한 기능이 GNOME에 없음 |
| KDE | gamescope로 실행 | O | X | O | 스크린샷 색 깨짐 |
| **gamescope 세션** | **그냥 실행** | **O** | **O** | **O** | |

- gamescope로 실행하면 GNOME과 KDE 모두 스크린샷이 손상됩니다. 손상을 막으려면
  `DISABLE_GAMESCOPE_WSI=1`을 설정하면 되지만, 그러면 HDR이 되던 KDE에서도 HDR이 안 됩니다. 표에서
  GNOME은 이 변수를 설정한 결과이고, KDE는 설정하지 않은 결과입니다.
- KDE에서 Wayland로 실행하는 방법은 시험하지 않았고, GNOME의 결과로 추정했습니다.

## 준비

1. `/etc/pacman.conf`에서 다음 두 줄의 주석을 풀어 `multilib` 저장소를 켭니다.

   ```
   [multilib]
   Include = /etc/pacman.d/mirrorlist
   ```

   ```
   sudo pacman -Syu
   ```

2. 필요한 패키지를 설치합니다.

   ```
   sudo pacman -S base-devel git steam nvidia-open nvidia-utils lib32-nvidia-utils libva-nvidia-driver mangohud
   ```

   | 패키지 | 용도 |
   |---|---|
   | `base-devel`, `git` | AUR 패키지와 수정판 gamescope 빌드 |
   | `steam` | Steam 클라이언트 |
   | `nvidia-open`, `nvidia-utils`, `lib32-nvidia-utils` | NVIDIA 드라이버와 64비트, 32비트 게임용 라이브러리 |
   | `libva-nvidia-driver` | NVIDIA 영상 디코딩 가속 (없으면 Steam 영상 재생이 느려질 수 있음) |
   | `mangohud` | SteamOS 모드의 성능 표시기 |

3. NVIDIA 환경을 위해 수정된 gamescope인 `gamescope-nvidia` 패키지를 빌드해 설치합니다.

   ```
   git clone https://github.com/ruukina/gamescope-nvidia-pkgbuild.git
   cd gamescope-nvidia-pkgbuild
   makepkg -si
   cd ..
   ```

   - 공식 `gamescope`를 대체하므로, pacman이 `gamescope`를 제거할지 물으면 `y`를 입력합니다.
   - 공식 저장소에서 제공하지 않는 패키지이므로, 새 버전이 나오면 직접 다시 빌드해야 합니다.

   `gamescope-nvidia`에서 수정된 내용은 다음과 같습니다. ([자세한 내용](https://github.com/ruukina/gamescope/blob/HEAD/.github/README.ko.md))

   - NVIDIA에서 4K 화면이 깨지는 문제 수정
   - 4K 녹화 중 게임이 느려지는 문제 수정
   - 녹화 프레임 상한 설정 추가

4. gamescope 세션 패키지를 AUR에서 설치합니다. `yay`와 같은 AUR 도구가 필요합니다.

   ```
   yay -S gamescope-session-git gamescope-session-steam-git
   ```

## gamescope 세션 실행환경 설정

gamescope 세션의 실행 옵션은 `~/.config/gamescope-session-plus/sessions.d/steam` 파일로 정합니다. 다음은
Steam을 SteamOS 모드로 실행하고 4K 모니터를 사용하는 예이며, 해상도 등은 환경에 맞게 바꿉니다.

```
export CLIENTCMD="steam -gamepadui -steamos3"
SCREEN_WIDTH=3840
SCREEN_HEIGHT=2160
ADAPTIVE_SYNC=1
gamescope_drm_gbm_scanout=1
gamescope_pipewire_max_fps=60
```

`CLIENTCMD`는 Steam을 실행하는 명령입니다. `gamescope-session-steam-git`에서 제공하는 기본값은
`steam -gamepadui -steamos3 -steampal -steamdeck`이지만, 실제로 의미가 있는 것은 `-gamepadui`와
`-steamos3`뿐입니다.

| 옵션 | 역할 |
|---|---|
| `-gamepadui` | Big Picture 화면으로 시작 |
| `-steamos3` | SteamOS 모드로 동작 |
| `-steamdeck` | Steam Deck용 동작 (`-steamos3`가 있으면 차이 없음) |
| `-steampal` | 현재 Steam 클라이언트에서 쓰이지 않음 |

SteamOS 모드를 그대로 사용하는 이유는 [알려진 문제](KNOWN_ISSUES.ko.md) 참고.

나머지 변수의 역할은 다음과 같습니다.

| 변수 | 역할 |
|---|---|
| `SCREEN_WIDTH`, `SCREEN_HEIGHT` | 화면 해상도 (없으면 모니터의 기본 해상도) |
| `ADAPTIVE_SYNC` | VRR 사용 (쓰지 않으려면 줄을 삭제) |
| `gamescope_drm_gbm_scanout` | NVIDIA GPU의 화면 깨짐 방지 (4K에서는 필수) |
| `gamescope_pipewire_max_fps` | 녹화 프레임 상한 (Steam의 녹화 FPS에 맞춤) |

그 밖의 변수는 [gamescope-session](https://github.com/OpenGamingCollective/gamescope-session#user-configuration) 참고. 데스크톱 세션도 함께 사용한다면, 그 문서가 안내하는
`~/.config/environment.d/`는 데스크톱 세션에도 영향을 주므로 이 파일에 적는 것이 좋습니다.

## 실행

로그인 화면에서 `Steam Big Picture` 세션을 선택합니다.

## 추가 설정 (선택사항)

### 성능 표시기 (MangoHud) 우측 상단 정렬 설정

SteamOS 모드 성능 표시기는 항상 좌측 상단에 나옵니다. 우측 상단에 나오게 하려면
`~/.config/MangoHud/presets.conf` 파일을 다음 내용으로 작성합니다.

```
[preset 1]
inherit
position=top-right

[preset 2]
inherit
offset_x=2700

[preset 3]
inherit
position=top-right

[preset 4]
inherit
position=top-right
```

- `preset 2`는 화면 상단 전체를 차지하는 구성이므로 우측 정렬이 적용되지 않습니다. `offset_x`로 오른쪽으로
  옮깁니다.
  - 세션의 가로 해상도에서 1140을 뺀 값이 알맞습니다. 4K이면 3840 - 1140 = 2700입니다.
- `inherit`는 그 `preset`의 원래 표시 항목을 그대로 쓴다는 뜻입니다.
- Steam에서 위치를 바꿀 수 없는 원인은 [알려진 문제](KNOWN_ISSUES.ko.md) 참고.

### Steam 팝업의 검은 사각형 없애기

NVIDIA GPU에서는 스크린샷 알림 같은 Steam 팝업 주위에 검은 사각형이 보입니다.

다음과 같이 수행하여, 비공식 프로그램인 [steam-nvtfp](https://github.com/alessandrorebosio/steam-nvtfp)를 Steam에 끼워 넣습니다.

1. 소스를 받아 빌드합니다.

   ```
   sudo pacman -S --needed vulkan-headers vulkan-icd-loader libglvnd mesa libxcb libx11 libxdamage libxfixes libxext
   git clone -b v0.2.0 https://github.com/alessandrorebosio/steam-nvtfp.git
   cd steam-nvtfp
   make
   cd ..
   ```

2. `~/.config/gamescope-session-plus/sessions.d/steam`의 `CLIENTCMD`를 다음과 같이 바꿉니다.

   ```
   export CLIENTCMD="env LD_PRELOAD=/path/to/steam-nvtfp/build/steamwebhelper-nv-tfp-vk.so steam -gamepadui -steamos3 -cef-force-gpu -cef-disable-xcomposite-workaround"
   ```

주의사항과 자세한 내용은 [알려진 문제](KNOWN_ISSUES.ko.md#steam-팝업-주위에-검은-사각형이-보인다) 참고.

### 데스크톱의 Steam 클라이언트 설정

SteamOS 모드와 데스크톱 모드를 번갈아 쓰면 업데이트 채널이 바뀌고 셰이더 캐시와 세이브의 저장 위치가 달라져,
불필요한 다운로드가 발생하고 세이브가 나뉠 수 있습니다.

다음과 같이 수행하여, 데스크톱의 Steam을 `-steamdeck` 옵션과 함께 실행합니다.

`~/.local/bin/steam` 파일을 다음 내용으로 작성합니다.

```
#!/bin/sh
exec /usr/bin/steam -steamdeck "$@"
```

실행 권한을 주고, 앱 목록의 Steam 아이콘이 이 파일을 실행하게 합니다.

```
chmod +x ~/.local/bin/steam
mkdir -p ~/.local/share/applications
sed "s#^Exec=/usr/bin/steam#Exec=$HOME/.local/bin/steam#" /usr/share/applications/steam.desktop \
  > ~/.local/share/applications/steam.desktop
```

바탕화면 아이콘과 게임 바로가기는 `Exec`의 `steam`을 이 파일의 전체 경로로 바꿉니다.

자세한 내용은 알려진 문제의 [업데이트](KNOWN_ISSUES.ko.md#gamescope-세션과-데스크톱을-오갈-때마다-steam-업데이트가-다시-설치된다)와 [저장 위치](KNOWN_ISSUES.ko.md#gamescope-세션과-데스크톱에서-게임-설정과-세이브가-따로-저장된다) 항목 참고.

### 로그인 화면(GDM)에서 세션을 먼저 고르는 확장 설치

GNOME Display Manager (GDM) 로그인 화면에서 세션을 먼저 고르게 하는 확장을 사용하면, 일반 데스크톱 세션과
게임을 위한 gamescope 세션을 쉽게 전환할 수 있습니다.

```
git clone https://github.com/ruukina/gdm-session-picker-extension.git
sudo gdm-session-picker-extension/install.sh
```

확장에 대한 자세한 정보는 [gdm-session-picker-extension](https://github.com/ruukina/gdm-session-picker-extension/blob/HEAD/README.ko.md) 참고.
