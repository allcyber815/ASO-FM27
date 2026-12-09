# Advanced Startup Optimization (ASO) — FM27

ASO optimizes the startup process of Football Manager 27: startup videos, resource initialization, archive CRC processing, mapping, local graphics-index caching, native bundle caching and visual-tree loading. This repository provides **binary releases and documentation only**. No source code, game files or signing credentials are distributed here.

**[Download the latest release](https://github.com/allcyber815/ASO-FM27/releases/latest)**

## What's new in v0.3.9

- Normal application exit during initialization no longer consumes an owned startup recovery attempt. Genuine failures retain recovery protection.
- Empty graphics folders skip persistent graphics-index caching.
- Nonessential stylesheet bindings can complete later, while native menu-first loading and save readiness checks are preserved.

[Full release notes](https://github.com/allcyber815/ASO-FM27/releases/tag/v0.3.9)

## Startup performance

![FM27 startup performance — ASO v0.3.9 Steam measurement and historical intro-skip comparison](assets/ASO-FM27-startup-comparison-EN.png)

In the latest public **ASO v0.3.9** Steam test (8 December 2026), the recent-save action readiness proxy was **4.87 seconds** and all startup initialization completed at **6.36 seconds**. These are single-run diagnostic-observer timings, not elapsed time from pressing Play; actual click acceptance was not separately tested. In a separate PC Game Pass run, the readiness proxy was 9.57 seconds. Additional platform initialization can take longer.

For historical context, the 30 November Steam comparison measured **10.49 seconds** with ASO v0.2.3, **20.34 seconds** with one tested intro-skip mod, and **63.67 seconds** without a startup mod. The historical runs used a different timing start and endpoint, so no direct percentage improvement against the latest result is claimed.

Historical test environment: Steam PC, AMD Ryzen 5 5600, 32 GB RAM, approximately 25 GB of custom graphics (face packs, logos and 2D kits), with BepInEx and other mods unchanged. One measured launch per configuration (n=1); OS cache was not cleared. Timing ends when the main menu is active and visible and the recent-save tile is enabled. Results vary with system and installation.

### Known trade-off: temporarily incomplete menu visuals

ASO opens the main menu earlier by prioritizing essential UI assets and deferring the remaining UI loading. As a result, the menu may initially look incomplete: the 3D manager character may be absent, and UI elements may temporarily have incorrect sizes, scaling or colors. As deferred loading finishes, the manager character appears and the menu returns to its normal layout and appearance.

**The historical comparison in the graphic measures the visible/active menu and enabled recent-save tile, not a separately verified accepted input, fully rendered menu or completion of all startup loading.** The temporary visual inconsistency is a trade-off of the optimization. If you prefer to see the final appearance before interacting with the menu, wait for the deferred loading to finish.

### PC Game Pass startup timing

PC Game Pass has additional platform-specific initialization and saved-game preparation steps, so it can take longer than Steam to reach the usable main menu even with ASO. ASO retains the game's normal platform and saved-game readiness checks.

## Installation

1. Exit Football Manager 27.
2. Install a compatible BepInEx 6 IL2CPP loader for your game installation.
3. Download the release ZIP and extract it into the actual game directory.
4. Start FM normally once to generate `BepInEx/config/fm27.aso.cfg`. Read `INSTALL.txt` in the ZIP.

Windows x64 is required. ASO supports Steam and PC Game Pass. The final signed 0.3.9 build completed startup on both installations with fresh default settings; the previous signed 0.3.8 build also verified graphics-index cache reuse on both. For PC Game Pass, install into the actual game folder (normally XboxGames/Football Manager 27/Content), launch normally through Xbox and generate the local interop cache. Do not copy Steam-generated interop files. Unsupported optimizations retain the original game behavior where their admission checks fail.

Starting with 0.3.6, ASO caches the local graphics index after a successful native load and validates the graphics file tree and mapping contents before reuse. Starting with 0.3.8, this uses one complete scan instead of two; valid caches with multiple identifiers per source file can also be reused. Avoid editing graphics packs during startup. The first launch or a relevant graphics change may require rebuilding the cache. The cache does not modify saves or graphics files. If the installation cache path is unsuitable, ASO can use a verified user-local cache. Set [Optimization] Mode = Off to disable mapping acceleration and index reuse.

## Configuration

All validated startup optimizations are enabled by default. No manual configuration is required on a fresh installation.

```ini
[Intro]
SkipStartupVideos = true
SkipPhotosensitivityWarning = true

[Optimization]
BundleCrcMode = Skip
Mode = Fast
NativeBundleCache = 128MiB

[Trials]
EarlyMenuMode = PipelineControl
TreeSplit = true
MenuScenePriority = true
EarlyMenuReveal = false
```

Starting with v0.2.2, the startup photosensitivity warning is skipped by default on new installations. Set `SkipPhotosensitivityWarning = false` under `[Intro]` to restore the game's safety warning. Existing saved preferences are preserved. Photosensitive players should keep the original warning enabled. Essential split-loading controls activate automatically, and optional profiling, detailed timing measurements, diagnostic tracing and graph dumps are not performed by the public build. Native compatibility, integrity, readiness and recovery checks remain enabled. EarlyMenuReveal is an optional visual preview, disabled by default; it does not make menu input available earlier. MenuScenePriority retains normal native readiness and has a bounded fallback. Incompatible optimizations retain the original game route where their admission checks fail.

## Automatic updates

ASO checks once per launch in the background after a 20-second delay, so an Internet check does not block startup. Signed downloads are staged for a later launch. The preloader verifies the ECDSA P-256 signature, exact DLL length, SHA-256, product/version identity, current loader API and interop compatibility before replacement. A failed check does not install the candidate.

In `BepInEx/config/fm27.aso.cfg`, under `[ModSettings]`:

- `UpdateMode = Automatic` (default): download eligible updates and apply them on a later launch.
- `UpdateMode = Notify`: check for updates; set `InstallNextLaunch = true` to authorize downloading/installing.
- `UpdateMode = Off`: no update requests.

Starting with ASO 0.2.3 / Updater 1.1.0, updates no longer create the `ASOUpdates` directory, retain previous-version DLLs, or support automatic rollback. Update status is written to the normal BepInEx log. Signed pending updates are staged beside ASO.dll and removed after successful installation. When upgrading from an older updater, verified old updater-owned files are cleaned on the following launch; unknown files and unresolved old transactions are retained. Windows may temporarily retain a mapped updater image and transaction record during self-replacement; these are removed after the new updater loads. For manual installation, extract both DLLs from the ZIP. No in-game update settings UI is included.

## 한국어 안내

### v0.3.9 주요 변경 사항

- 초기화 도중 정상 종료해도 시작 복구 재시도 기회를 소모하지 않도록 수정했습니다. 실제 초기화 실패에 대한 복구 기능은 유지합니다.
- 빈 그래픽 폴더의 불필요한 영구 인덱스 캐싱을 생략합니다.
- 비필수 스타일시트 바인딩을 후순위로 처리하고, 원래 메인 메뉴 우선 로딩 및 저장 게임 준비 상태 확인 절차를 유지합니다.

### 시작 속도 비교

![FM27 시작 속도 — ASO v0.3.9 스팀 실측 및 이전 인트로 스킵 모드 비교](assets/ASO-FM27-startup-comparison-KO.png)

최신 공개 버전인 **ASO v0.3.9**의 2026년 12월 8일 스팀 실측에서는 최근 저장 불러오기 입력 준비 지표가 **4.87초**, 전체 초기화 완료가 **6.36초**였습니다. 진단 관측기 기준 1회 측정이며, 실행 버튼을 누른 시점부터의 경과 시간이나 실제 클릭 수락을 검증한 수치는 아닙니다. PC Game Pass판은 별도 실측에서 입력 준비 지표 9.57초로, 추가 플랫폼 초기화 과정 때문에 더 오래 걸릴 수 있습니다.

참고로 11월 30일 스팀 비교 실측은 ASO v0.2.3 **10.49초**, 인트로 스킵 모드 1종 **20.34초**, 시작 최적화 모드 미설치 **63.67초**였습니다. 최신 수치와 과거 비교는 측정 시작점 및 종료 기준이 달라 직접 단축률을 산출하지 않았습니다.

과거 측정 환경: Steam PC, AMD Ryzen 5 5600, RAM 32GB, 약 25GB의 페이스팩·로고·2D 유니폼 그래픽팩 설치 상태. BepInEx 및 기타 모드는 동일하게 유지했습니다. 조건별 1회 실측(n=1), OS 캐시 미초기화, 메인 메뉴 표시 및 최근 저장 불러오기 버튼 활성화 기준이며, 실제 소요 시간은 시스템과 설치 환경에 따라 달라질 수 있습니다.

### 알려진 단점: 메인 메뉴의 일시적인 표시 불완전

ASO는 필수 UI 자산을 우선 로딩하고 나머지 UI 로딩을 뒤로 미뤄 메인 메뉴에 더 빨리 진입할 수 있도록 합니다. 이 때문에 메인 메뉴가 처음 나타났을 때 3D 감독 캐릭터가 표시되지 않거나 UI 요소의 크기, 배율 및 색상이 일시적으로 정상과 다르게 표시될 수 있습니다. 미뤄진 로딩이 완료되면 감독 캐릭터가 나타나고 UI의 크기와 색상, 배치가 정상 상태로 돌아옵니다.

**그래픽의 과거 비교 항목은 메인 메뉴의 표시·활성화 및 최근 저장 타일 활성화 기준이며, 실제 입력 수락이나 전체 로딩 완료를 별도로 검증한 수치는 아닙니다.** 이러한 일시적인 시각적 불일치는 시작 속도를 높이는 과정에서 발생하는 단점입니다. 완성된 화면에서 메뉴를 사용하고 싶다면 나머지 로딩이 완료될 때까지 기다리면 됩니다.

### PC Game Pass 시작 시간 안내

PC Game Pass판은 플랫폼 자체의 추가 초기화 및 저장 게임 준비 과정이 있어 ASO를 사용하더라도 Steam판보다 실제 메인 메뉴를 이용하기까지 시간이 더 걸릴 수 있습니다. ASO는 게임의 원래 플랫폼 및 저장 게임 준비 상태 확인 절차를 유지합니다.

ASO는 FM27 실행부터 메인 메뉴 진입 및 초기화 완료까지의 과정을 최적화하는 모드입니다. 게임을 종료한 뒤 호환되는 BepInEx 6 IL2CPP를 설치하고, 릴리스 ZIP을 실제 게임 설치 폴더에 압축 해제하세요. 모든 검증된 시작 최적화 기능은 기본 활성화되며, 신규 설치 시 별도 설정이 필요하지 않습니다. 비필수 프로파일링 및 진단·측정은 실행하지 않고 필수 호환성 검증과 복구 기능만 유지합니다. v0.2.2부터 신규 설치 시 광과민성 경고를 기본 스킵합니다. 경고를 다시 표시하려면 `[Intro]`의 `SkipPhotosensitivityWarning = false`로 변경하세요. 기존 사용자의 설정은 유지됩니다. 광과민성이 있는 사용자는 원래 경고를 유지하는 것을 권장합니다.

자동 업데이트는 시작을 지연시키지 않도록 실행 20초 후 백그라운드에서 확인하며, 다운로드한 서명된 업데이트는 이후 실행 시 검증을 거쳐 설치됩니다. 자동 설치(Automatic), 확인만(Notify), 비활성화(Off)를 지원합니다. v0.2.3부터 ASOUpdates 폴더 및 이전 버전 백업을 생성하지 않으며 롤백 기능을 제거했습니다. 업데이트 상태는 일반 BepInEx 로그에 기록됩니다. 구형 업데이터에서 자동 업데이트한 경우 새 업데이터가 실행되는 다음 게임 시작 시 확인된 기존 업데이터 파일과 임시 교체 파일을 정리합니다. 알 수 없는 파일이나 미해결 트랜잭션은 보존합니다. 수동 설치 시 ZIP에 포함된 두 DLL을 모두 설치하세요.

Windows x64의 Steam 및 PC Game Pass를 지원합니다. 정식 0.3.9 빌드에서 양쪽 플랫폼의 신규 기본 설정으로 정상 시작을 확인했습니다. 이전 정식 0.3.8 빌드에서는 양쪽 플랫폼의 그래픽 인덱스 캐시 복원도 확인했습니다. PC Game Pass는 일반적으로 XboxGames/Football Manager 27/Content에 설치하고 Xbox에서 정상 실행하세요. Steam의 생성된 interop 파일을 복사하지 마세요. 호환성 검사에 실패한 최적화는 기존 게임 동작을 유지합니다. MenuScenePriority는 기본 활성화되며 EarlyMenuReveal은 기본 비활성화됩니다.

0.3.6부터 로컬 그래픽 인덱스를 캐시하고 그래픽 파일 트리와 매핑 내용을 검사한 뒤 재사용합니다. 0.3.8부터 전체 검사를 한 번만 수행하며, 하나의 파일이 여러 식별자에 연결되는 경우에도 정상적인 캐시를 재사용합니다. 게임 시작 중에는 그래픽팩을 수정하지 않는 것을 권장합니다. 첫 실행이나 관련 그래픽 파일 변경 시 캐시를 재생성할 수 있습니다. 세이브나 그래픽 파일은 수정하지 않습니다. 설치 경로에 캐시를 둘 수 없으면 검증된 사용자 로컬 캐시를 사용합니다. [Optimization] Mode = Off로 매핑 가속과 인덱스 재사용을 비활성화할 수 있습니다.

[All releases](https://github.com/allcyber815/ASO-FM27/releases) · [Signed update manifest](https://github.com/allcyber815/ASO-FM27/releases/latest/download/update.json)

ASO is an unofficial mod and is not affiliated with Sports Interactive or SEGA.
