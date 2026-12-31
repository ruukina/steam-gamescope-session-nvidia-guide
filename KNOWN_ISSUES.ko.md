# 알려진 문제

🌐 [English](KNOWN_ISSUES.md) | 한국어

## Steam 클라이언트는 gamescope 안에서 데스크톱 모드 성능 표시기를 보여주지 않는다

Steam은 gamescope 안에서 데스크톱 모드 성능 표시기를 실행하지 않습니다. gamescope 세션에서도 `-gamepadui`만
설정하면 데스크톱 모드의 Big Picture로 실행되므로 마찬가지입니다. 성능 표시기가 필요하면 `-steamos3`를 함께
써서 SteamOS 모드 성능 표시기를 사용합니다.

- **조건:** Steam을 gamescope 안에서 실행할 때
- **증상:** 데스크톱 모드 성능 표시기를 켜도 나오지 않습니다. 표시 위치와 표시 항목 설정도 효과가
  없습니다.
- **원인:** 데스크톱 모드 성능 표시기는 Steam이 게임마다 따로 실행하는 오버레이 프로그램 `gameoverlayui`가
  그립니다. Steam 클라이언트는 이 프로그램을 시작하기 직전에 gamescope 환경인지 검사하고, 맞으면 시작하지
  않습니다. 검사에는 gamescope가 설정하는 환경변수 `GAMESCOPE_WAYLAND_DISPLAY`를 사용합니다.
- **확인 방법:** 게임을 실행한 상태에서 다음 명령을 실행합니다. 일반 데스크톱에서는 프로세스가 나오고,
  gamescope 세션에서는 아무것도 나오지 않습니다.

  ```
  pgrep -a gameoverlayui
  ```

- **해결:** Steam을 `-gamepadui -steamos3`로 실행하고 SteamOS 모드 성능 표시기를 사용합니다.
  정상적으로 SteamOS 모드로 실행되었다면 `~/.local/share/Steam/logs/systemperfmanager.txt`에 다음 로그가
  남습니다.

  ```
  Using mangoapp: 1
  ```

## SteamOS 모드 성능 표시기가 나오지 않는다

- **조건:** `mangohud` 패키지가 없거나, Steam을 gamescope 세션 밖에서 SteamOS 모드로 실행할 때
- **증상:** Steam에서 성능 표시기를 켜도 화면에 나오지 않습니다.
- **원인:** SteamOS 모드 성능 표시기는 `mangohud` 패키지의 `mangoapp`이 그립니다. `mangoapp`은 Steam이
  아니라 `gamescope-session-git`이 세션을 시작할 때 실행합니다. `mangohud`는 `gamescope-session-git`의
  선택 의존성이라 직접 설치해야 합니다.
- **해결:** gamescope 세션과 `mangohud`를 설치합니다.

  ```
  yay -S gamescope-session-git gamescope-session-steam-git mangohud
  ```

  로그아웃한 뒤 로그인 화면에서 `Steam Big Picture` 세션을 선택해 Steam을 실행합니다.

## SteamOS 모드 성능 표시기가 항상 좌측 상단에만 나온다

- **조건:** gamescope 세션에서 SteamOS 모드 성능 표시기를 쓸 때
- **증상:** 표시기가 좌측 상단에 나오고, Steam에서 위치를 바꿀 수 없습니다. 같은 자리에 나오는 게임 UI나
  DLSS 표시기 등과 겹칠 수 있습니다.
- **원인:** Steam은 표시기를 그리는 `mangoapp`에 "성능 오버레이 수준"에 해당하는 `preset` 번호만 넘기고
  위치는 넘기지 않습니다.
- **해결:** `~/.config/MangoHud/presets.conf`에 `preset`별 위치를 적고 세션을 다시 시작합니다. 설정할
  내용은 [가이드](README.ko.md) 참고.

## gamescope 세션에서 "데스크톱으로 전환"이 동작하지 않는다

- **조건:** gamescope 세션에서 Steam을 데스크톱 모드로 실행할 때
- **증상:** 전원 메뉴에 "데스크톱으로 전환"이 보이지만, 선택해도 Steam과 세션이 끝나지 않습니다.
- **원인:** Steam이 이 요청을 SteamOS 모드에서만 처리하는 것으로 보입니다.
- **해결:** Steam을 `-gamepadui -steamos3`로 실행합니다.

## gamescope 세션과 데스크톱을 오갈 때마다 Steam 업데이트가 다시 설치된다

- **조건:** gamescope 세션에서는 Steam을 SteamOS 모드로, 데스크톱에서는 데스크톱 모드로 쓸 때
- **증상:** 데스크톱으로 돌아와 Steam을 켜면 업데이트 설치와 재시작을 거치느라 수십 초가 걸립니다.
- **원인:** 두 모드가 쓰는 업데이트 채널이 다릅니다. SteamOS 모드는 채널을 `steamdeck_stable`로 바꾸고,
  데스크톱 모드는 이 채널이 목록에 없다고 보고 일반 채널로 되돌립니다.
- **확인 방법:** `~/.local/share/Steam/logs/bootstrap_log.txt`에 다음 로그가 있습니다.

  ```
  Client beta changed from 'steamdeck_stable' to ''
  ```

- **해결:** 데스크톱의 Steam도 `steamdeck_stable` 채널을 사용하도록 `-steamdeck`과 함께 실행하면, 업데이트 채널이
  바뀌지 않아 문제가 발생하지 않습니다. 적용 방법은 [가이드](README.ko.md#데스크톱의-steam-클라이언트-설정) 참고.

## gamescope 세션과 데스크톱에서 게임 설정과 세이브가 따로 저장된다

- **조건:** gamescope 세션에서는 Steam을 SteamOS 모드로, 데스크톱에서는 데스크톱 모드로 쓰면서, Steam이
  설치된 저장 공간이 아닌 추가 저장 공간에 게임을 설치했을 때
- **증상:** 두 모드를 번갈아 쓰면 다음과 같은 문제가 발생합니다.
  - Proton 게임의 설정과 세이브가 모드마다 달라집니다. Steam Cloud를 사용하는 게임은 모드를 바꿔 Steam을 켤
    때 그 모드의 세이브가 업로드되어, Steam Cloud에 있던 더 최근의 세이브를 덮어쓰기도 합니다.
  - 모드를 전환하면 셰이더 캐시를 불필요하게 다시 받을 수 있습니다.
- **원인:** Proton 데이터(`compatdata`)와 셰이더 캐시(`shadercache`)를 데스크톱 모드는 게임이 설치된 저장
  공간에, SteamOS 모드는 Steam이 설치된 저장 공간에 둡니다. 셰이더 캐시를 다시 받는 것은 Steam이 캐시의
  버전을 위치별로 구분하지 않기 때문으로 보입니다.
- **확인 방법:** Steam이 설치된 저장 공간과 추가 저장 공간의 `steamapps/compatdata`에 같은 게임의 앱 ID 폴더가
  모두 있습니다.
- **해결:** 데스크톱의 Steam도 Steam이 설치된 저장 공간을 사용하도록 `-steamdeck`과 함께 실행하면, 두 모드의
  저장 위치가 같아 문제가 발생하지 않습니다. 적용 방법은 [가이드](README.ko.md#데스크톱의-steam-클라이언트-설정) 참고.
- **관련 이슈:** [steam-for-linux #12030](https://github.com/ValveSoftware/steam-for-linux/issues/12030)
  (`compatdata`를 항상 Steam이 설치된 곳에 저장하자는 요청)

## gamescope 세션에서 Steam으로 녹화 영상을 처음 재생하면 느리고 끊긴다

- **조건:** gamescope 세션에서 Steam의 재생기로 녹화 영상을 처음 재생할 때
- **증상:** 음성은 정상 속도인데 영상이 느려서 서로 어긋납니다. 중간중간 로딩이 나오며 잠시 멈췄다가 다시
  재생되지만, 영상이 끝날 때까지 증상이 반복됩니다.
- **원인:** 확인되지 않았습니다.
- **우회책:** 재생을 종료하고 같은 영상을 다시 재생합니다.

## Steam 팝업 주위에 검은 사각형이 보인다

- **조건:** NVIDIA GPU에서 gamescope 세션을 쓸 때
- **증상:** 게임 중 스크린샷 저장 알림 같은 Steam 팝업이 뜨면, 팝업보다 조금 넓은 영역이 검은 사각형으로
  표시됩니다. 원래는 투명해야 하는 창의 여백입니다.
- **원인:** NVIDIA 드라이버가 Xwayland에서 `GLX_EXT_texture_from_pixmap` 확장을 제공하지 않습니다. Steam은
  이 확장이 없으면 팝업을 투명도가 없는 창으로 그립니다.
- **확인 방법:** `~/.local/share/Steam/logs/webhelper.txt`에 다음 로그가 있습니다. 일반 데스크톱에서
  실행한 Steam에도 같은 로그가 남습니다.

  ```
  Error: ThreadInit: GLX_EXT_texture_from_pixmap extension unavailable
  Failed to create output window. Falling back to system composer, previous mode: OpenGL
  ```

- **확인한 환경:** RTX 5080, `nvidia-open` 드라이버
- **해결:** NVIDIA 드라이버나 Steam의 수정이 필요합니다.
- **우회책:** [steam-nvtfp](https://github.com/alessandrorebosio/steam-nvtfp)가 빠진 확장을 대신 제공합니다.
  소스를 받아 빌드하고 `LD_PRELOAD`로 Steam에 끼워 넣는 비공식 프로그램입니다. Steam이 업데이트되면
  동작하지 않을 수 있고, 안티치트를 사용하는 게임에서는 문제가 될 수 있으므로 사용에 주의가 필요합니다.
  적용 방법은 [가이드](README.ko.md#steam-팝업의-검은-사각형-없애기) 참고.
- **관련 이슈:** [gamescope #2171](https://github.com/ValveSoftware/gamescope/issues/2171),
  [steam-for-linux #13372](https://github.com/ValveSoftware/steam-for-linux/issues/13372)
