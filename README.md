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

All validated startup optimizations are enabled by default. No manual configuration is required on a fresh installation.

```ini
[Intro]
SkipStartupVideos = true
SkipPhotosensitivityWarning = false

[Optimization]
BundleCrcMode = Fast
Mode = Fast
NativeBundleCache = 128MiB

[Trials]
EarlyMenuMode = PipelineControl
TreeSplit = true
```

The photosensitivity warning remains enabled by default; skipping it is a separate opt-in. Essential split-loading controls activate automatically, and optional profiling, timing measurements, diagnostic tracing, graph dumps, hashes and statistics are not performed by the public build. Native compatibility, integrity, readiness and recovery checks remain enabled. Incompatible optimizations retain the original game route where their admission checks fail.

## Automatic updates

ASO checks once per launch in the background after a 20-second delay, so an Internet check does not block startup. Signed downloads are staged for a later launch. The preloader verifies the ECDSA P-256 signature, exact DLL length, SHA-256, product/version identity, current loader API and interop compatibility before replacement. A failed check does not install the candidate.

In `BepInEx/config/fm27.aso.cfg`, under `[ModSettings]`:

- `UpdateMode = Automatic` (default): download eligible updates and apply them on a later launch.
- `UpdateMode = Notify`: check for updates; set `InstallNextLaunch = true` to authorize downloading/installing.
- `UpdateMode = Off`: no update requests.
- `RollbackNextLaunch = true`: request restoration of the verified compatible previous ASO version and disable automatic updates. A predecessor is available only after an update has preserved one.

Update status is recorded in `BepInEx/ASOUpdates/status.txt` and `check-status.txt`. No in-game update settings UI is included in v0.2.1.

## 한국어 안내

ASO는 FM27 실행부터 메인 메뉴 진입 및 초기화 완료까지의 과정을 최적화하는 모드입니다. 게임을 종료한 뒤 호환되는 BepInEx 6 IL2CPP를 설치하고, 릴리스 ZIP을 실제 게임 설치 폴더에 압축 해제하세요. 모든 검증된 시작 최적화 기능은 기본 활성화되며, 신규 설치 시 별도 설정이 필요하지 않습니다. 비필수 프로파일링 및 진단·측정은 실행하지 않고 필수 호환성 검증과 복구 기능만 유지합니다. 광과민성 경고는 기본적으로 유지됩니다.

자동 업데이트는 시작을 지연시키지 않도록 실행 20초 후 백그라운드에서 확인하며, 다운로드한 서명된 업데이트는 이후 실행 시 검증을 거쳐 설치됩니다. 자동 설치(Automatic), 확인만(Notify), 비활성화(Off) 및 이전 버전 복원 설정을 지원합니다.

Windows x64 Steam 환경에서 검증했으며, Game Pass 및 다른 게임/로더 빌드에서의 실게임 검증은 아직 이루어지지 않았습니다.

[All releases](https://github.com/allcyber815/ASO-FM27/releases) · [Signed update manifest](https://github.com/allcyber815/ASO-FM27/releases/latest/download/update.json)

ASO is an unofficial mod and is not affiliated with Sports Interactive or SEGA.
