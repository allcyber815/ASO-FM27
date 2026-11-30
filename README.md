# Advanced Startup Optimization (ASO) — FM27

ASO optimizes the startup process of Football Manager 27: startup videos, resource initialization, archive CRC processing, mapping, native bundle caching and visual-tree loading. This repository provides **binary releases and documentation only**. No source code, game files or signing credentials are distributed here.

**[Download the latest release](https://github.com/allcyber815/ASO-FM27/releases/latest)**

## Installation

1. Exit Football Manager 27.
2. Install a compatible BepInEx 6 IL2CPP loader for your game installation.
3. Download the release ZIP and extract it into the actual game directory.
4. Start FM normally once to generate `BepInEx/config/fm27.aso.cfg`. Read `INSTALL.txt` in the ZIP.

Windows x64 is required. The initial release was tested in the Steam version of FM27. Compatibility is determined by the actual required native, loader and interop contracts, not simply by store or build identity. Other game builds and Game Pass have not been independently tested in-game. Unsupported optimizations retain the original game behavior where their admission checks fail.

## Configuration

Fresh installations use conservative defaults, including skipping the supported startup videos. To enable the broader optimized startup path, close FM and edit the corresponding entries in the generated configuration file:

```ini
[Optimization]
BundleCrcMode = Fast
Mode = Fast
NativeBundleCache = 128MiB

[Trials]
EarlyMenuMode = PipelineControl
CriticalPathProbe = true
TreeNonblocking = false
VisualDemandProbe = true
TreeSplit = true
```

These settings were exercised together on the reference Steam installation. Keep the remaining generated settings intact. Some depend on native compatibility checks and will not activate on an unsupported build. The photosensitivity warning is retained by default; the reference timing run had an explicit opt-in to skip it, so its timing is not a promise for new installations.

## Automatic updates

ASO checks once per launch in the background after a 20-second delay, so an Internet check does not block startup. Signed downloads are staged for a later launch. The preloader verifies the ECDSA P-256 signature, exact DLL length, SHA-256, product/version identity, current loader API and interop compatibility before replacement. A failed check does not install the candidate.

In `BepInEx/config/fm27.aso.cfg`, under `[ModSettings]`:

- `UpdateMode = Automatic` (default): download eligible updates and apply them on a later launch.
- `UpdateMode = Notify`: check for updates; set `InstallNextLaunch = true` to authorize downloading/installing.
- `UpdateMode = Off`: no update requests.
- `RollbackNextLaunch = true`: request restoration of the verified compatible previous ASO version and disable automatic updates. A predecessor is available only after an update has preserved one.

Update status is recorded in `BepInEx/ASOUpdates/status.txt` and `check-status.txt`. No in-game update settings UI is included in v0.2.0.

## 한국어 안내

ASO는 FM27 실행부터 메인 메뉴 진입 및 초기화 완료까지의 과정을 최적화하는 모드입니다. 게임을 종료한 뒤 호환되는 BepInEx 6 IL2CPP를 설치하고, 릴리스 ZIP을 실제 게임 설치 폴더에 압축 해제하세요. 최초 실행 후 생성되는 `BepInEx/config/fm27.aso.cfg`에서 위 설정을 적용하면 추가 시작 최적화 기능을 사용할 수 있습니다. 광과민성 경고는 기본적으로 유지됩니다.

자동 업데이트는 시작을 지연시키지 않도록 실행 20초 후 백그라운드에서 확인하며, 다운로드한 서명된 업데이트는 이후 실행 시 검증을 거쳐 설치됩니다. 자동 설치(Automatic), 확인만(Notify), 비활성화(Off) 및 이전 버전 복원 설정을 지원합니다.

Windows x64 Steam 환경에서 검증했으며, Game Pass 및 다른 게임/로더 빌드에서의 실게임 검증은 아직 이루어지지 않았습니다.

[All releases](https://github.com/allcyber815/ASO-FM27/releases) · [Signed update manifest](https://github.com/allcyber815/ASO-FM27/releases/latest/download/update.json)

ASO is an unofficial mod and is not affiliated with Sports Interactive or SEGA.
