# Advanced Startup Optimization (ASO) — FM27

ASO optimizes the startup process of Football Manager 27: startup videos, resource initialization, archive CRC processing, mapping, local graphics-index caching, native bundle caching and visual-tree loading. This repository provides **binary releases and documentation only**. No source code, game files or signing credentials are distributed here.

**[Download the latest release](https://github.com/allcyber815/ASO-FM27/releases/latest)**

## What's new in v0.4.0

- Restored FM27 27.2 startup optimization compatibility on Steam and PC Game Pass, with one signed binary for both platforms.
- Updated graphics-index, mapping, native bundle cache, intro, CRC, early menu and split UI contracts while preserving the original startup stages and fallback behavior.
- Retained one complete graphics scan per launch; existing settings are preserved and legacy startup settings migrate to the [Startup] section.

[Full release notes](https://github.com/allcyber815/ASO-FM27/releases/tag/v0.4.0)

## Startup performance

![FM27 window-to-menu speed comparison — no startup mod, intro-skip mod and ASO v0.3.9 (Steam)](assets/ASO-FM27-startup-comparison-EN.png)

In a matched Steam benchmark on 9 December 2026, the wait from the visible FM27 game window to the first menu input-readiness point was **9.11 seconds** with ASO v0.3.9, **20.39 seconds** with one tested intro-skip mod and **64.97 seconds** without a startup mod. In these individual runs, ASO reduced that wait by **86.0%** versus no startup mod and **55.3%** versus the intro-skip mod.

PC Game Pass can take longer than Steam due to additional platform initialization.

The same diagnostic observers were used in all three conditions. Timing starts at the first detected visible FM27 game window (not the Steam launch request or BepInEx console) and ends when the recent-save action first meets native menu input-readiness checks. Actual click acceptance was not separately verified. ASO briefly lost readiness for about 0.085 s later in this run. One run per configuration; OS cache not cleared; same other gameplay mods and graphics; auto-updates temporarily disabled. Steam PC: AMD Ryzen 5 5600, 32 GB RAM, approximately 25 GB of installed custom graphics (face packs, logos and 2D kits). Results vary.

**Additional loader timing (not added to the chart):**

| Measured interval | No startup mod | Intro-skip mod | ASO v0.3.9 |
| --- | ---: | ---: | ---: |
| FM process creation → visible game window | 2.04 s | 1.86 s | 2.52 s |
| BepInEx chainloader initialized → startup complete | 3.53 s | 3.85 s | 4.51 s |
| Steam launch request → first menu input readiness | 67.86 s | 23.04 s | 12.17 s |

The chainloader continues after the game window appears, so the loader and chart intervals overlap. These single-run results include variation in the shared startup path and do not establish fixed per-mod overhead.

### Known trade-off: temporarily incomplete menu visuals

ASO opens the main menu earlier by prioritizing essential UI assets and deferring the remaining UI loading. As a result, the menu may initially look incomplete: the 3D manager character may be absent, and UI elements may temporarily have incorrect sizes, scaling or colors. As deferred loading finishes, the manager character appears and the menu returns to its normal layout and appearance.

**The benchmark does not separately verify actual accepted input or a fully rendered menu.** The temporary visual inconsistency is a trade-off of the optimization. If you prefer to see the final appearance before interacting with the menu, wait for the deferred loading to finish.

### PC Game Pass startup timing

PC Game Pass has additional platform-specific initialization and saved-game preparation steps, so it can take longer than Steam to reach the usable main menu even with ASO. ASO retains the game's normal platform and saved-game readiness checks.

## Installation

1. Exit Football Manager 27.
2. Install a compatible BepInEx 6 IL2CPP loader for your game installation.
3. Download the release ZIP and extract it into the actual game directory.
4. Start FM normally once to generate `BepInEx/config/fm27.aso.cfg`. Read `INSTALL.txt` in the ZIP.

Windows x64 is required. ASO supports Steam and PC Game Pass. For FM27 27.2, the signed 0.4.0 binary passed 622 scoped checks on each platform and completed actual PC Game Pass startup; Steam startup was verified with the preceding RC3 candidate. Exact 0.4.0 Steam live retest, PC Game Pass warm-cache reuse and some optional paths remain unverified. Earlier versions verified graphics-index reuse on both platforms. For PC Game Pass, install into the actual game folder (normally XboxGames/Football Manager 27/Content), launch normally through Xbox and generate the local interop cache. Do not copy Steam-generated interop files. Unsupported optimizations retain the original game behavior where their admission checks fail.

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

[Startup]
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

### v0.4.0 주요 변경 사항

- FM27 27.2 업데이트에 대응하여 Steam 및 PC Game Pass의 시작 최적화 기능을 복원했습니다. 두 플랫폼에서 동일한 서명 DLL을 사용합니다.
- 그래픽 인덱스, 매핑, 네이티브 번들 캐시, 인트로, CRC, 메뉴 우선 초기화 및 UI 분할 로딩의 호환성을 갱신하고 기존 초기화와 복구 경로를 유지합니다.
- 그래픽 전체 검사는 실행당 한 번만 수행합니다. 기존 설정값을 보존하고 기존 시작 설정은 [Startup]으로 이전합니다.

### 시작 속도 비교

![FM27 게임 창 표시 후 시작 속도 비교 — 시작 최적화 모드 없음, 인트로 스킵 모드, ASO v0.3.9 (스팀)](assets/ASO-FM27-startup-comparison-KO.png)

2026년 12월 9일 동일한 기준으로 진행한 스팀 실측에서 실제 FM27 게임 창이 표시된 뒤 메인 메뉴 최초 입력 준비까지 ASO v0.3.9는 **9.11초**, 인트로 스킵 모드 1종은 **20.39초**, 시작 최적화 모드 미설치 상태는 **64.97초**가 걸렸습니다. 이번 실측에서 미설치 대비 **86.0%**, 인트로 스킵 모드 대비 **55.3%**의 대기 시간 단축을 기록했습니다.

PC Game Pass판은 추가 플랫폼 초기화 과정 때문에 스팀판보다 더 오래 걸릴 수 있습니다.

세 조건 모두 동일한 관측기를 사용해 실제 FM27 게임 창이 처음 표시된 시점(스팀 실행 요청이나 BepInEx 콘솔 창 제외)부터 최근 저장 불러오기 버튼이 표시·활성화되고 입력 차단 없이 선택 가능한 최초 시점까지 측정했습니다. 실제 클릭 수락은 별도 검증하지 않았습니다. 이번 ASO 실행에서는 이후 약 0.085초 동안 입력 준비 상태가 일시적으로 해제됐다가 복구됐습니다. 각 조건 1회 실측, OS 캐시 미초기화, 기타 게임 모드 및 그래픽 동일, 자동 업데이트 일시 중지. 측정 환경: Steam PC, AMD Ryzen 5 5600, RAM 32GB, 약 25GB의 커스텀 그래픽팩 설치(페이스팩, 로고, 2D 킷). 환경에 따라 결과가 달라질 수 있습니다.

**로더 구간 추가 실측(그래프에 별도로 합산하지 않음):**

| 측정 구간 | 시작 최적화 모드 없음 | 인트로 스킵 모드 | ASO v0.3.9 |
| --- | ---: | ---: | ---: |
| FM 프로세스 생성 → 실제 게임 창 표시 | 2.04초 | 1.86초 | 2.52초 |
| BepInEx 체인로더 초기화 → 플러그인 로딩 완료 | 3.53초 | 3.85초 | 4.51초 |
| 스팀 실행 요청 → 메뉴 최초 입력 준비 | 67.86초 | 23.04초 | 12.17초 |

BepInEx 체인로더 로딩은 게임 창 표시 후에도 진행되므로 그래프 측정 구간과 일부 겹칩니다. 조건별 1회 실측이므로 각 모드의 고정적인 추가 비용을 의미하지는 않습니다.

### 알려진 단점: 메인 메뉴의 일시적인 표시 불완전

ASO는 필수 UI 자산을 우선 로딩하고 나머지 UI 로딩을 뒤로 미뤄 메인 메뉴에 더 빨리 진입할 수 있도록 합니다. 이 때문에 메인 메뉴가 처음 나타났을 때 3D 감독 캐릭터가 표시되지 않거나 UI 요소의 크기, 배율 및 색상이 일시적으로 정상과 다르게 표시될 수 있습니다. 미뤄진 로딩이 완료되면 감독 캐릭터가 나타나고 UI의 크기와 색상, 배치가 정상 상태로 돌아옵니다.

**벤치마크는 실제 입력 수락이나 화면의 완전한 표시를 별도로 검증한 수치는 아닙니다.** 이러한 일시적인 시각적 불일치는 시작 속도를 높이는 과정에서 발생하는 단점입니다. 완성된 화면에서 메뉴를 사용하고 싶다면 나머지 로딩이 완료될 때까지 기다리면 됩니다.

### PC Game Pass 시작 시간 안내

PC Game Pass판은 플랫폼 자체의 추가 초기화 및 저장 게임 준비 과정이 있어 ASO를 사용하더라도 Steam판보다 실제 메인 메뉴를 이용하기까지 시간이 더 걸릴 수 있습니다. ASO는 게임의 원래 플랫폼 및 저장 게임 준비 상태 확인 절차를 유지합니다.

ASO는 FM27 실행부터 메인 메뉴 진입 및 초기화 완료까지의 과정을 최적화하는 모드입니다. 게임을 종료한 뒤 호환되는 BepInEx 6 IL2CPP를 설치하고, 릴리스 ZIP을 실제 게임 설치 폴더에 압축 해제하세요. 모든 검증된 시작 최적화 기능은 기본 활성화되며, 신규 설치 시 별도 설정이 필요하지 않습니다. 비필수 프로파일링 및 진단·측정은 실행하지 않고 필수 호환성 검증과 복구 기능만 유지합니다. v0.2.2부터 신규 설치 시 광과민성 경고를 기본 스킵합니다. 경고를 다시 표시하려면 `[Intro]`의 `SkipPhotosensitivityWarning = false`로 변경하세요. 기존 사용자의 설정은 유지됩니다. 광과민성이 있는 사용자는 원래 경고를 유지하는 것을 권장합니다.

자동 업데이트는 시작을 지연시키지 않도록 실행 20초 후 백그라운드에서 확인하며, 다운로드한 서명된 업데이트는 이후 실행 시 검증을 거쳐 설치됩니다. 자동 설치(Automatic), 확인만(Notify), 비활성화(Off)를 지원합니다. v0.2.3부터 ASOUpdates 폴더 및 이전 버전 백업을 생성하지 않으며 롤백 기능을 제거했습니다. 업데이트 상태는 일반 BepInEx 로그에 기록됩니다. 구형 업데이터에서 자동 업데이트한 경우 새 업데이터가 실행되는 다음 게임 시작 시 확인된 기존 업데이터 파일과 임시 교체 파일을 정리합니다. 알 수 없는 파일이나 미해결 트랜잭션은 보존합니다. 수동 설치 시 ZIP에 포함된 두 DLL을 모두 설치하세요.

Windows x64의 Steam 및 PC Game Pass를 지원합니다. FM27 27.2에서 정식 0.4.0 바이너리는 양쪽 플랫폼 각각 622개 자동 검사를 통과했고 게임패스의 실제 시작을 완료했습니다. Steam은 직전 RC3 후보의 실제 시작을 확인했습니다. 동일 0.4.0 Steam 재실행, 게임패스 캐시 재사용 및 일부 선택 기능은 별도 실실행 검증 대상입니다. 이전 버전에서는 양쪽 플랫폼의 인덱스 캐시 재사용을 확인했습니다. PC Game Pass는 일반적으로 XboxGames/Football Manager 27/Content에 설치하고 Xbox에서 정상 실행하세요. Steam의 생성된 interop 파일을 복사하지 마세요. 호환성 검사에 실패한 최적화는 기존 게임 동작을 유지합니다. MenuScenePriority는 기본 활성화되며 EarlyMenuReveal은 기본 비활성화됩니다.

0.3.6부터 로컬 그래픽 인덱스를 캐시하고 그래픽 파일 트리와 매핑 내용을 검사한 뒤 재사용합니다. 0.3.8부터 전체 검사를 한 번만 수행하며, 하나의 파일이 여러 식별자에 연결되는 경우에도 정상적인 캐시를 재사용합니다. 게임 시작 중에는 그래픽팩을 수정하지 않는 것을 권장합니다. 첫 실행이나 관련 그래픽 파일 변경 시 캐시를 재생성할 수 있습니다. 세이브나 그래픽 파일은 수정하지 않습니다. 설치 경로에 캐시를 둘 수 없으면 검증된 사용자 로컬 캐시를 사용합니다. [Optimization] Mode = Off로 매핑 가속과 인덱스 재사용을 비활성화할 수 있습니다.

[All releases](https://github.com/allcyber815/ASO-FM27/releases) · [Signed update manifest](https://github.com/allcyber815/ASO-FM27/releases/latest/download/update.json)

ASO is an unofficial mod and is not affiliated with Sports Interactive or SEGA.
