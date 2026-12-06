# Build Libraries (Python Builder)

This repo provides a cross-platform Python builder that mirrors the behavior of the existing Bash stack script. It clones/updates repos, builds static libraries (or system/dynamic where needed), and installs into per-config prefixes on macOS/Linux or a shared prefix on Windows.

Autotools builds using libtool's archive-extraction locks (notably libsodium on
macOS) use directory locks instead of hard links, so they also work on SMB/network
shares without hard-link support. Parallel builds remain enabled. Locks are
released on completion, failure, and handled interruption; an existing/stale lock
or persistent filesystem error fails after two minutes instead of waiting forever.
This does not make every dependency compatible with shares lacking symbolic links.

## Prerequisites

Tools the builder expects to find (or be explicitly pointed at via config/env):
- `git`
- `cmake`
- `ninja` (for Ninja-based generators)
- `pkg-config` (we recommend `pkgconf`)
- `ccache` (optional, recommended on macOS/Linux)
- `doxygen`
- Perl 5 (OpenSSL configuration)
- OpenMP runtime when enabling OpenMP (for example: `libraw_enable_openmp="ON"`). MSVC uses the Visual Studio `vcomp` runtime; clang/clang-cl uses LLVM `libomp`.
- `nasm`/`yasm` on x86_64
- Python 3.11+ (uses `tomllib`)

We recommend using `uv` (Astral) to create the virtual environment and run commands in a reproducible way, but any Python 3.11+ venv works. The builder itself is stdlib-only (no mandatory pip dependencies).

Windows notes:
- Doxygen and LLVM can be installed from official/prebuilt installers (common layout: `C:\\Program Files\\doxygen\\...`, `C:\\LLVM\\...`).
- `pkg-config` can be obtained via vcpkg (the builder does not use vcpkg itself, but it is useful for tools and for a few Windows-only imports like `libiconv`). You can point `PKG_CONFIG_EXECUTABLE` at the vcpkg-installed `pkgconf.exe`, or `vcpkg export pkgconf --zip` and unpack it anywhere on disk.

`ccache` install (optional, macOS/Linux):
- Ubuntu/Debian: `sudo apt-get install ccache`
- Fedora/RHEL: `sudo dnf install ccache`
- Arch: `sudo pacman -S ccache`
- macOS (Homebrew): `brew install ccache`
- Verify: `ccache --version`

Linux GTK3 headers (needed for `nativefiledialog-extended` when `NFD_PORTAL=OFF`):
- Ubuntu/Debian: `sudo apt-get install pkg-config libgtk-3-dev`
- Verify: `pkg-config --modversion gtk+-3.0`

## Installation (Step-by-Step)

1. Install the prerequisites above (via Homebrew/apt/choco/winget/etc.).
2. Clone this repo and enter it.
3. Create a Python environment (recommended: `uv`):
   ```bash
   uv venv
   ```
4. Optional: if you want `sphinx-build` available (docs tooling), install it into the venv:
   ```bash
   uv pip install sphinx
   ```
5. (Optional, recommended) Create `build.user.toml` for local overrides (gitignored), or keep named user
   config files and select one with `--user-config`. Example for Windows tool paths:
   ```toml
   [windows.env]
   PKG_CONFIG_EXECUTABLE = "E:/vcpkg/installed/x64-windows/tools/pkgconf/pkgconf.exe"
   DOXYGEN_EXECUTABLE = "C:/Program Files/doxygen/bin/doxygen.exe"
   NASM_EXECUTABLE = "C:/Program Files/NASM/nasm.exe"
   PERL_EXECUTABLE = "C:/Strawberry/perl/bin/perl.exe"
   # Needed for clang-cl OpenMP; MSVC cl uses Visual Studio's vcomp runtime.
   OpenMP_ROOT = "C:/LLVM" # provides <OpenMP_ROOT>/lib/libomp.lib
   ```
   Example for ccache on Linux/macOS:
   ```toml
   [global]
   use_ccache = true

   [global.env]
   CCACHE_DIR = "/tmp/ccache"        # pick a fast local filesystem
   CCACHE_TEMPDIR = "/tmp/ccache-tmp"
   CCACHE_MAXSIZE = "20G"
   ```
6. Run a preflight check:
   ```bash
   uv run build.py --preflight
   ```
7. Build:
   ```bash
   uv run build.py --build-types Debug,Release
   ```
   Parallel build types on macOS/Linux (splits `--jobs` across configs):
   ```bash
   uv run build.py --build-types Debug,Release --parallel-build-types
   ```

## Quick Start

```bash
# Create venv and run the builder
uv venv
uv run build.py --list-repos
uv run build.py --print-prefixes
```

### Preflight (no args)
```bash
# No arguments runs a tool/repo preflight and exits
uv run build.py
```

### Run a small build
```bash
uv run build.py --build-types Debug,Release --only zlib-ng,libpng
```

## Configuration

The builder reads `build.toml` from the repo root.

Key options:
- `src_root`: where repos are cloned (default in this repo: `./developer`).
- `build_root`: where per-repo build dirs and stamps live (default: `./developer/_build`).
- `prefix_layout`:
  - `by-build-type`: per-config prefixes (macOS/Linux: `Release/Debug/ASAN` subdirs under `install_prefix`; Windows: Debug+Release share `install_prefix`, ASAN uses `asan_prefix` or a derived path).
  - `suffix`: legacy Unix layout using `debug_suffix`/`asan_suffix`.
- `install_prefix`: canonical install prefix root (cross-platform).
- `asan_prefix`: optional explicit ASAN prefix (cross-platform).
- `profile`: optional license/linkage profile. `nongpl-static` rejects managed GPL/LGPL artifacts and forces static linkage. `lgpl-dynamic` rejects GPL artifacts, permits reviewed LGPL components only as shared libraries, and forces dynamic linkage plus the dynamic MSVC runtime.
- `profile_prefix_base`: root for isolated profile prefixes (default: `./developer/prefixes`).
- `prefix_base`: legacy fallback prefix root used when `install_prefix` is not set.
- `write_prefix_contract`: write and maintain a managed prefix contract bundle under `<prefix>/.oiio-builder/` (default: `true`).
- `build_types`: list of configs to build (`Debug`, `Release`, `ASAN`).
- `preferred_repo_order`: optional list of repo names that influences build order when multiple repos are ready (deps still win).
- `use_libcxx`: default on macOS/Linux; set `false` to use libstdc++.
- `use_ccache`: enable `ccache` compiler launcher on macOS/Linux (default: `true`). Disable with `--no-ccache` or `use_ccache=false`. Configure cache paths via `[global.env]` (`CCACHE_DIR`, `CCACHE_TEMPDIR`, `CCACHE_MAXSIZE`, …).
- `build_*` toggles: enable/disable stacks (GL, EXR, image IO, etc.).
- `build_cpython`: build CPython from source (`https://github.com/python/cpython.git`), enabled by default on all platforms.
- `sqlite` is built ahead of `cpython` when CPython is requested.
- `cpython_ref`: optional CPython git ref override (example: `3.13`, `v3.12.11`, commit SHA).
- `cpython_ref_type`: `branch` (default), `tag`, or `commit` for `cpython_ref`.
- `build_qt6`: build a minimal **static Qt6** stack into the prefix (for consumers like OpenImageIO `iv` and GPUpad).
- `build_dng_sdk`: build Adobe DNG SDK + XMP (via `DNG-CMake`) into the prefix (optional; disabled by default).
- `build_imgui`, `build_imgui_test_engine`: fetch optional Dear ImGui docking/test-engine sources (source-only repos; disabled by default).
- `build_sdl3`: build/install optional SDL3 from the upstream `release-3.4.x` branch (disabled by default); see [SDL3](#sdl3-optional).
  Consumers use `find_package(SDL3 CONFIG REQUIRED)` and link `SDL3::SDL3`.
- `build_libvpx`, `build_opus`, `build_libyuv`: build optional media dependencies for downstream RustDesk/RustAdmin/FFmpeg experiments (disabled by default).
- `build_nlohmann_json`: build/install the optional header-only nlohmann/json CMake package for local consumers (disabled by default).
  Consumers use `find_package(nlohmann_json CONFIG REQUIRED)` and link `nlohmann_json::nlohmann_json`.
- `build_toml11`: build/install optional header-only toml11 CMake package for local consumers (disabled by default).
- `build_fastgltf`: build/install the optional fastgltf C++20 glTF library; also enables the standalone simdjson and simdutf recipes (disabled by default).
- `build_libfuzzer`: build/install optional LLVM 20.1.8 libFuzzer with the configured C++ runtime; see [libFuzzer](#libfuzzer-optional). Disabled by default.
- `build_oidn`: build/install optional Intel Open Image Denoise 2.5.1; see [OIDN](#open-image-denoise-optional). Disabled in `build.toml`; enable it in a compatible machine-local user config.
- `build_simdjson`, `build_simdutf`: build/install these optional packages independently of fastgltf (disabled by default).
- `build_geogram`, `build_geometry_central`: build/install optional geometry libraries (disabled by default).
- `build_opensubdiv` enables OpenSubdiv libraries, viewers, and tutorials. Defaults to false.
- `build_libsodium`: build/install optional libsodium from its moving `stable` branch (disabled by default).
  Consumers use `find_package(sodium CONFIG REQUIRED)` and link `sodium::sodium`.
- `windows.generator`: choose one of `msvc`, `ninja-msvc`, `msvc-clang-cl`, `ninja-clang-cl`.
- `windows.vs_generator`: optional CMake generator name override for `windows.generator=msvc`/`msvc-clang-cl` (e.g. `Visual Studio 18 2026` with CMake 4.2+).
- `windows.generator = "ninja-clang-cl"` prefers Visual Studio's bundled `clang-cl.exe`; use absolute `[global].cc` / `[global].cxx` paths to force a standalone LLVM install.
- `windows.build_ffmpeg`: defaults to `false`; when `true`, Windows builds use prebuilt FFmpeg by default, or native FFmpeg source build when run from MSYS2 (see below).
- `windows.use_ffmpeg_from_prefix`: defaults to `true`; on standard Windows builds, OpenImageIO auto-uses FFmpeg already installed in the active prefix even when `windows.build_ffmpeg = false`.
- `windows.msvc_runtime`: `static` (default, `/MT`/`/MTd`) or `dynamic` (`/MD`/`/MDd`).
- `windows.python_wrappers`: `auto` (default), `on`, `off` for OpenColorIO/OpenEXR/OpenMeta Python bindings.
  `auto` enables wrappers only when `windows.msvc_runtime=dynamic`.
- Windows Debug CPython remains a dynamic build (`python_d.exe` using `python3XY_d.dll`), and its extension modules remain dynamically loaded. OpenMeta installs `_openmeta_d...pyd` directly into the prefix for Debug builds, but defers wheel generation to Release because `uv` cannot create an isolated wheel environment from the Debug interpreter.
- `windows.cpython_fetch_externals`: `true` (default) uses `-e` (CPython fetch/builds externals); `false` passes `-E`.
- `sqlite` is source-built on every platform. Windows uses upstream `Makefile.msc` with `nmake`; macOS/Linux use upstream `Makefile.linux-generic` with GNU Make.
- On Windows, optional `libvpx` is imported from a vcpkg export zip (`external/vcpkg-export-libvpx.zip`) instead of source/autotools build.
- On Linux/macOS, `libvpx` is built from its source checkout with `configure` and `make`.
- `windows.clangcl_extra_flags`: clang-cl x86_64 baseline extra flags (default if unset: `-msse4.1`).
- `windows.clangcl_extra_flags_append`: extra clang-cl x86_64 flags appended to the baseline (default: empty).
- `windows.env`: tool overrides for Windows (e.g. `PKG_CONFIG_EXECUTABLE`, `DOXYGEN_EXECUTABLE`).

Prefix precedence (all platforms):
- `global.install_prefix` / `global.asan_prefix`
- `global.prefix_base` (fallback when `install_prefix` is unset)

### Repo Defaults and Local Overrides

Repo graphs and global policy live in `build.toml`, but per-repo behavior lives under `builder/recipes/`.
Default CMake cache settings are tracked in `builder/recipes/defaults/<repo>.toml`; Python recipe modules
hold repo-specific hooks such as enable policy, dynamic CMake args, source patches, build-system selection,
environment adjustment, pre-build shims, post-install fixes, and stamp payload additions.

Local overrides are read from `build.user.toml` (gitignored) and merged on top of `build.toml`
(CLI flags still win). You can override `[global]`, `[windows]`, and per-repo CMake cache settings.
Files matching `build*.user.toml`, including `build_mac.user.toml` and `build_win.user.toml`,
are machine-local, gitignored, and must not be committed. Keep shared defaults in `build.toml`.
Use `--user-config path/to/user.toml` to select a different override file; an explicit user config replaces
the default `build.user.toml`. Use `--no-user-config` to load only `build.toml`. Relative paths inside the
selected user config keep the same semantics as `build.user.toml`: they resolve against the directory that
contains the selected `build.toml`.

```toml
[global]
install_prefix = "./developer/install" # example

[windows]
generator = "msvc"
vs_generator = "Visual Studio 18 2026"

[[repo_overrides]]
name = "libpng"

[repo_overrides.cmake.cache]
PNG_TESTS = true
```

## Prefix Rules

- macOS/Linux (`prefix_layout="by-build-type"`):
  - `install_prefix=/mnt/f/dev` → Release: `/mnt/f/dev/Release`, Debug: `/mnt/f/dev/Debug`, ASAN: `/mnt/f/dev/ASAN`
- macOS/Linux (`prefix_layout="suffix"`):
  - `install_prefix=/mnt/f/UBS` → Release: `/mnt/f/UBS`, Debug: `/mnt/f/UBSd`, ASAN: `/mnt/f/UBSasn`
- Windows:
  - Debug and Release share one prefix (debug builds first).
  - ASAN can use a separate prefix via `asan_prefix` (e.g., `./developer/asan`).
- License-aware profiles always use a separate root. For example, `--profile nongpl-static` writes `developer/prefixes/nongpl-static/Release` and `Debug` on macOS/Linux; Windows uses `developer/prefixes/nongpl-static` for Debug and Release.

## Install Markers (Prefix Retargeting)

The builder writes per-repo install markers under:

`<prefix>/.oiio-builder/install-stamps/<repo>/<build_type>.json`

If a repo is up-to-date but its marker is missing or mismatched (for example: you changed `install_prefix` or deleted/moved a
prefix directory), the builder automatically re-runs the repo install step instead of skipping it.
Use `--reinstall` / `--reinstall-all` to force reinstall even when markers are present.

## Prefix Contract Bundle

Each active install prefix can carry a managed contract bundle under:

`<prefix>/.oiio-builder/`

Files:
- `prefix-contract.json`: authoritative ABI/policy contract used by preflight.
- `prefix-init-cache.cmake`: safe shared cache defaults for `cmake -C`.
- `prefix-contract.cmake`: helper variables/functions for projects that want to opt into the contract from CMake.
- `prefix-presets.json`: hidden configure preset fragments that can be included from a source tree.
- `license-policy.json`: resolved repository license choices, exclusions, and warnings when a license-aware profile is active.

The contract is intended to protect a prefix from accidental reuse with incompatible settings such as:
- `libc++` vs `libstdc++`
- default static vs shared builds
- PIC on/off
- Windows CRT mode (`/MT` vs `/MD`)
- ASAN vs non-ASAN prefixes

Preflight reports contract state per computed prefix. A populated prefix without
a matching contract is treated as an error. Build and prepare operations also
refuse to overwrite a populated prefix when its existing ABI or license contract
does not match the requested configuration.

## Source Checkout Discovery

The prefix also exposes the actual local source directories through
`find_package(OIIOBuilderSources CONFIG REQUIRED)`. This is useful for projects
that compile ImGui/test-engine sources themselves or need a header-only
library's checkout. The package records host-local paths such as
`W:/Git_Repos/imgui`; it does not copy sources, compile libraries, add targets,
or select backends and compile definitions.

Normal builds and `--prepare-only` refresh the registry after repository sync.
To register existing sources without Git operations, builds, source-prep hooks,
or ABI-contract changes:

```bat
uv run build.py --user-config build_win.user.toml --register-sources
```

`--build-types` and `--profile` select the active prefixes as usual. The registry
scans every configured source directory, including existing optional checkouts,
independently of build toggles and `--only` selection. Missing directories are
omitted; directories that disappear later cause a clear lookup error. Refresh
after changing source roots or moving checkouts. `--dry-run` prints the metadata
writes without creating files. `--update-only` remains a Git-only operation.

Configure a consumer with the prefix, for example
`cmake -S . -B build -DCMAKE_PREFIX_PATH=E:/DVS`, then map source locations to
the variables that consumer expects:

```cmake
find_package(OIIOBuilderSources CONFIG REQUIRED
             COMPONENTS imgui imgui_test_engine toml11)
oiio_builder_source_dir(imgui IMGUI_DIR)
oiio_builder_source_dir(imgui_test_engine IMGUI_TEST_ENGINE_DIR)
oiio_builder_source_dir(toml11 TOML11_SOURCE_DIR)
# Compile chosen sources or add_subdirectory() using these paths as needed.
```

Repository names are the exact, case-sensitive names from `build.toml`.
`OIIOBuilderSources_AVAILABLE_REPOSITORIES` lists the currently available names;
`OIIOBuilderSources_SOURCE_DIR_<name>` holds each registered repo root. Required
components validate the named directories; `OPTIONAL_COMPONENTS` may be absent.
Checks cover directory existence; consumers still check required headers and
source-version compatibility.
This package is separate from upstream installed packages such as
`find_package(toml11 CONFIG REQUIRED)`.

For projects using FetchContent, set the matching content-name override before
their `FetchContent_MakeAvailable()` call, for example:

```cmake
oiio_builder_source_dir(imgui FETCHCONTENT_SOURCE_DIR_IMGUI)
```

`CMAKE_PREFIX_PATH` alone does not set arbitrary project variables. Consumers
must load this package and map the paths explicitly, or use a project-specific
initial-cache file that does so. The generated package is at
`<prefix>/share/cmake/OIIOBuilderSources/OIIOBuilderSourcesConfig.cmake`; the
matching manifest is `<prefix>/.oiio-builder/source-paths.json`. These files
describe source locations, independently of the prefix's ABI contract.

## Common Commands

```bash
# Preflight checks (tools + repos)
uv run build.py --preflight

# List repos to build
uv run build.py --list-repos

# Clone/fetch/checkout repos only (no build)
uv run build.py --update-only

# Destructively reset and refresh every existing configured source checkout.
# Only config-selection options may accompany it; requires typing FORCE-UPDATE.
uv run build.py --force-update
uv run build.py --force-update --user-config build_ub_ngpl.user.toml

# Clone/fetch/checkout repos and run source-prep hooks only
uv run build.py --prepare-only
uv run build.py --prepare-only --only Qt6
uv run build.py --prepare-only --only OpenImageIO --apply-prefix-contract

# Print computed install prefixes
uv run build.py --print-prefixes

# Build the separately stamped GPL/LGPL-free static prefix
uv run build.py --profile nongpl-static --build-types Debug,Release
uv run build.py --profile lgpl-dynamic --build-types Debug,Release

# Force rebuild
uv run build.py --force          # with --only: forces only selected repos
uv run build.py --force-all      # forces all repos in this run

# Force reinstall (install step only when up-to-date)
uv run build.py --reinstall         # with --only: reinstalls only selected repos
uv run build.py --reinstall-all     # reinstalls all repos in this run

# Build only specific repos
uv run build.py --only libjpeg-turbo,libpng,openjpeg

# Windows: build OIIO without FFmpeg
uv run build.py --build-types Debug --only OpenImageIO --no-ffmpeg

# Skip certain repos
uv run build.py --skip libwebp,libheif
```

`--prepare-only` is useful when a repo needs source hydration without starting a build. Current examples:
- Qt6 missing submodules after a branch/ref change or partial checkout (`init-repository` is run automatically).
- Repo-specific source prep hooks such as `glslang` external source staging when optimizer support is enabled.
- It also backfills the managed prefix contract bundle for the active prefixes.
- With `--apply-prefix-contract`, the builder also writes managed `CMakeUserPresets.json` shims into CMake source trees when no unmanaged file is present already.

## Platform Examples

### macOS (Apple Clang + libc++)
```bash
# Example: set base prefix and OpenMP (Homebrew)
export OpenMP_ROOT=/opt/homebrew/opt/libomp
uv run build.py --build-types Debug,Release
```

### Linux (clang + libc++, or libstdc++)
```bash
# libc++ (default)
uv run build.py --build-types Debug,Release

# libstdc++ (set in build.toml: use_libcxx = false)
uv run build.py --build-types Debug,Release
```

### Windows (Visual Studio + clang-cl or MSVC)
```bat
:: Ninja + MSVC (set windows.generator = "ninja-msvc")
:: Run from a Visual Studio Developer Prompt/PowerShell so cl.exe is on PATH.
uv run build.py --build-types Debug,Release

:: Ninja + clang-cl
:: (set windows.generator = "ninja-clang-cl")
uv run build.py --config build.toml --build-types Debug,Release
uv run build.py --user-config build.windows.toml --build-types Debug,Release
uv run build.py --no-user-config --preflight

:: Visual Studio solution + clang-cl
:: (set windows.generator = \"msvc-clang-cl\" in build.toml)
uv run build.py --build-types Debug,Release
```

### Windows: MSYS2 bootstrap
If you want FFmpeg source builds or any Windows autotools repo, install MSYS2 from the official distribution:

- https://www.msys2.org/

Start an MSYS2 shell on Windows (UCRT64 is fine) and install the minimum POSIX tools this builder expects:

```bash
pacman -S --needed base-devel unzip git
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
```

If your MSYS profile still does not expose `cmp` or `make`, install them explicitly too:

```bash
pacman -S --needed diffutils make
```

`base-devel`/`diffutils`/`make` are required for FFmpeg/autotools source builds because they provide core MSYS tools such as `cmp` and `make`.
MSVC CMake builds still need a native Windows `cmake.exe` and `ninja.exe` from CMake, Visual Studio, or another Windows-native install; do not let `C:/msys64/usr/bin/ninja.exe` be the Ninja used by `windows.generator = "ninja-msvc"`.

Enable Windows FFmpeg source builds in your local `build.user.toml`:

```toml
[windows]
build_ffmpeg = true
```

Then verify the shell is usable for this repo:

```bash
uv run build.py --preflight
```

For FFmpeg source builds, preflight should report:

```text
FFmpeg (Windows mode):
  source build: enabled (MSYS2 environment detected)
  shell: ok (...)
  make: ok (...)
```

### Windows: FFmpeg
By default, `windows.build_ffmpeg = false`, but `windows.use_ffmpeg_from_prefix = true`.
That means standard Windows builds skip the FFmpeg repo step and let OpenImageIO use an MSVC-built static FFmpeg already installed in the active prefix.

When `windows.build_ffmpeg = true`, the builder picks one of two modes:
1. **MSYS2 source-build mode** (auto): if `MSYSTEM`/MSYS2 is detected, FFmpeg is built from source via `bash + make` with `--toolchain=msvc`.
2. **Prebuilt mode** (fallback): if MSYS2 is not detected, install/copy an **MSVC-built static** FFmpeg into the same prefix used by this script (headers under `<prefix>/include`, libs under `<prefix>/lib`).

Notes:
- With `windows.build_ffmpeg = false`, only the prefix probe is used; the FFmpeg repo is not built.
- For `windows.generator = "ninja-msvc"`, the builder explicitly configures `cl` / `cl`.
- For `windows.generator = "ninja-clang-cl"` / `msvc-clang-cl`, FFmpeg is configured with `clang-cl`; Ninja clang-cl prefers the Visual Studio bundled LLVM toolset before PATH.
- Source-build mode requires `bash` and `make` in `PATH` (from MSYS2).

### Windows: libiconv (for libxml2)
On Windows, `libiconv` is imported from a **vcpkg export zip** (no source build).

- Default path: `external/vcpkg-export-libiconv.zip`
- Override: set `LIBICONV_VCPKG_EXPORT_ZIP` in `[windows.env]` (or process env)
- Prefer exporting a `*-static` triplet (e.g. `x64-windows-static`) to avoid DLL collisions in the shared prefix.

Example:
```bat
vcpkg export libiconv:x64-windows-static --zip --output=vcpkg-export-libiconv
```

### OpenEXR and installed OpenJPH

OpenEXR always uses an installed OpenJPH CONFIG package, located through the
configured install prefix and standard CMake package search paths. Discovery
does not request a fixed OpenJPH minor version: it accepts the installed
version when it meets OpenEXR's upstream
numeric minimum. Missing, too-old, or malformed packages fail configuration;
the recipe does not fall back to pkg-config or embed a vendored OpenJPH copy.
`OPENEXR_FORCE_INTERNAL_OPENJPH=ON` is unsupported and fails explicitly.

The exported OpenEXR CMake package records the OpenJPH version actually used for
the build. This preserves OpenJPH's own binary compatibility checks for CMake
consumers; pkg-config metadata records that version as a minimum requirement.
After upgrading OpenJPH, rebuild OpenEXR and its consumers rather
than mixing libraries from different minor-version builds. Accepting a newer
version for discovery does not guarantee API compatibility: incompatible API
changes still fail during compilation. This is a permanent dependency policy,
not a per-release workaround. Unrecognized upstream discovery layouts stop
source patching rather than silently re-enabling the bundled fallback.

### OpenMeta DNG SDK adapter

OpenMeta defaults to `OPENMETA_WITH_DNG_SDK_ADAPTER=OFF`, independently of
`build_dng_sdk`. Building the SDK for another library does not enable OpenMeta's
adapter. OpenMeta then compiles with `OPENMETA_HAS_DNG_SDK=0` and exports no DNG
SDK link dependency. `OPENMETA_HAS_DNG_SDK` is an internal compile definition;
configure the adapter through `OPENMETA_WITH_DNG_SDK_ADAPTER` instead.

To opt in for a specific prefix, enable `build_dng_sdk` and add this to its
selected user config:

```toml
[[repo_overrides]]
name = "OpenMeta"
[repo_overrides.cmake.cache]
OPENMETA_WITH_DNG_SDK_ADAPTER = true
```

Rebuild OpenMeta in each existing prefix to apply the new default and regenerate
its installed CMake package. Rebuild static consumers that previously linked the
SDK adapter as well; changing the recipe does not alter installed binaries.

### libFuzzer (optional)

Set `[global].build_libfuzzer = true` in the selected user config. The three local
macOS, Windows, and WSL user configs enable it; the shared default stays off.
The recipe downloads only the official `compiler-rt-20.1.8.src.tar.xz` archive,
checks its pinned SHA256, and builds unmodified `lib/fuzzer` sources through a
builder-owned CMake wrapper. No LLVM checkout or GoogleTest dependency is needed.
The installed license is `Apache-2.0 WITH LLVM-exception`.

```bash
uv run build.py --user-config build_ub_ngpl.user.toml --only libfuzzer --build-types Debug,Release
# Windows, from the configured native build environment:
uv run build.py --user-config build_win.user.toml --only libfuzzer --build-types Debug,Release
# macOS:
uv run build.py --user-config build_mac.user.toml --only libfuzzer --build-types Debug,Release
```

Linux respects `use_libcxx`; macOS uses the configured Apple toolchain; Windows
uses the configured MSVC-compatible toolchain and CRT. Runtime archives are always
static. Consumers need Clang coverage instrumentation; MSVC can build the runtime
archive but does not provide that instrumentation. Prefer Clang 20 consumers for
this pinned runtime. `LibFuzzer_CXX_STDLIB` records the package ABI; libc++ packages
export the required `-stdlib=libc++` flags and reject non-Clang C++ consumers.

```cmake
find_package(LibFuzzer 20 CONFIG REQUIRED)
add_executable(fuzz_parser fuzz_parser.cpp)
target_link_libraries(fuzz_parser PRIVATE LibFuzzer::Fuzzer)
# Clang driver syntax on Linux/macOS; instrument the code under test too.
target_compile_options(fuzz_parser PRIVATE -fsanitize=fuzzer-no-link,address,undefined)
target_link_options(fuzz_parser PRIVATE -fsanitize=address,undefined)
```

Do not add `-fsanitize=fuzzer` at link time: that selects Clang's bundled runtime
instead of this package and can reintroduce a different C++ ABI. The package
provides `LibFuzzer::FuzzerNoMain` for callers that supply `main` and invoke
`LLVMFuzzerRunDriver`. Linux also exports `LibFuzzer::Interceptors` separately;
normal ASan fuzzers do not need it. Headers install under `include/fuzzer` and the
license under `share/licenses/libfuzzer`.

For offline builds, set `LIBFUZZER_SOURCE_ARCHIVE` in the environment or
`[global.env]` to the downloaded archive; the same SHA256 check applies. Extracted
sources live in the configured `libfuzzer` directory with an identity marker.
Existing unmanaged directories are preserved and rejected. `--update` reuses the
pinned source; changing its version requires updating the recipe and checksum.
Source and wrapper edits invalidate build stamps. No system Clang runtime is
replaced, and no production target acquires a dependency on this testing runtime.

### Open Image Denoise (optional)

The `oidn` recipe uses upstream tag `v2.5.1`. Enable it with
`build_oidn = true` under `[global]` in the selected user config. The default
devices are CUDA on Linux/Windows, Metal on Apple Silicon macOS, and CPU on Intel
macOS. SYCL and HIP are disabled; both RT and RTLightmap weights are included.
The apps are enabled by default: `oidnDenoise`, `oidnBenchmark`, and `oidnTest`
(with `.exe` on Windows). CPU builds (including Intel Macs) require an externally
installed ISPC 1.30+ and TBB. Devices and filters can be changed through the usual
repo overrides.

CUDA builds require CUDA Toolkit 12.8+ and CMake 3.18+ (3.23.2+ with the Visual
Studio generator). Metal requires CMake 3.21+ and Xcode 15+. Python 3 and Git LFS
are needed for source preparation. The recipe checks Git LFS before fetching
missing weights and reports a clear error if unavailable. It initializes only
missing required submodules (`weights`, `external/cutlass` for CUDA, and
`external/composable_kernel` for HIP),
preserves populated checkouts, and stops with a recovery command if weights
are still LFS pointers.
For Linux builds from a network source tree, put `build_root` on a local disk.
For CUDA OIDN with Clang 20 on x86_64, use a separate stack configuration
with `use_libcxx=false` and its own build root and install prefix.
[NVIDIA documents libc++ support starting with CUDA 13.4 and Clang/libc++ 22+](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#host-compiler-support-policy).
That newer toolchain path is not validated here; this recipe's existing static
CUDA guard still rejects the libc++ path.

For an AMD GPU on Linux, set `OIDN_DEVICE_CUDA=false` and
`OIDN_DEVICE_HIP=true` in the OIDN repo override. Set `ROCM_PATH` and
`OIDN_DEVICE_HIP_COMPILER` for ROCm installations outside the SDK defaults.
`OIDN_HIP_GPU_TARGETS` accepts a comma-separated list of GPU architectures.
The recipe forwards the core's C++ standard library selection to the HIP
module. With static linkage selected, HIP uses OIDN's hybrid build with a
static API archive and shared core and device libraries.

For POSIX ASAN builds, the recipe defaults `ASAN_OPTIONS` to `detect_leaks=0`
for configure/build/install subprocesses so ASAN Python can be queried and
generate model sources. Other options and explicit `detect_leaks` settings are
preserved, and installed runtime defaults are unchanged. This resolves Python
discovery failures caused by shutdown leak reports; it does not resolve the
CUDA/compiler compatibility restriction above.

The recipe maps `static_default` to `OIDN_STATIC_LIB`. During source preparation,
`builder/recipes/oidn.py` applies the static CUDA changes directly to an
upstream `v2.5.1` checkout. Repeated builds also accept an already patched
checkout. That path builds the CUDA backend in the
main CMake project, registers it directly, and exports static libraries and
their dependencies. It uses `OIDN_DEVICE_CUDA_API=RuntimeStatic`, avoiding the
Driver backend's private CUDA runtime replacement in applications that already
use CUDA. The installed package still requires the CUDA Toolkit for linking and
the system NVIDIA driver at runtime. Retain the upstream and CUDA notices when
redistributing. SYCL/HIP cannot be combined with this static CUDA path.

The original shared CUDA path remains available when `static_default=false`.
`OIDN_BUILDER_STATIC_CUDA=OFF` restores upstream hybrid behavior even when
`OIDN_STATIC_LIB=ON`; use a separate prefix for that combination. All these
options can be set through normal `[[repo_overrides]]` entries. Source layout
changes that do not match the 2.5.1 patch stop preparation before any patch files
are written. `--dry-run` does not apply source patches or fetch submodules.

```bash
uv run build.py --user-config oidn-libstdcxx.user.toml --only oidn --build-types Release --no-update
uv run build.py --user-config build_win.user.toml --only oidn --build-types Debug,Release --no-update
```

The Linux command assumes a dedicated user config with `build_oidn=true`,
`use_libcxx=false`, and separate local build/install paths.

Consumers use `find_package(OpenImageDenoise 2.5 CONFIG REQUIRED)` and link
`OpenImageDenoise`. The exported target carries the static core, CUDA backend,
and CUDA runtime dependencies; consumers do not need to enable the CUDA language
just to call the OIDN API.

### fastgltf, simdjson, and simdutf

All three libraries have separate recipes, source checkouts, build stamps, and
installed CMake packages. They are disabled in `build.toml`; enable them in the
selected user config:

```toml
[global]
build_fastgltf = true
build_simdjson = true
build_simdutf = true
```

Enabling fastgltf also enables its two dependency recipes even when their own
toggles are false. `--only fastgltf` builds simdjson and simdutf first, then
fastgltf against their packages in the same install prefix. Both of fastgltf's
dependency download fallbacks are disabled. Tests, examples, benchmarks, tools,
documentation, and C++ modules are disabled for these library builds; simdutf
retains its full library feature set, including UTF conversion and base64.
All three follow the prefix's static/shared, PIC, and MSVC runtime settings;
Windows Debug libraries use the configured debug postfix.

```bash
uv run build.py --build-types Debug,Release --only fastgltf --update
# Windows, using the explicit local override:
uv run build.py --user-config build_win.user.toml --build-types Debug,Release --only fastgltf --update
```

Consumers can use `find_package(fastgltf CONFIG REQUIRED)` and link
`fastgltf::fastgltf`; its installed config finds `simdjson::simdjson` and
`simdutf::simdutf`. Both dependencies are also available to independent consumers.

### OpenSubdiv

Set `build_opensubdiv = true` under `[global]` to include OpenSubdiv. To build it on its own with its dependencies, run:

```sh
uv run build.py --user-config build_mac.user.toml --only OpenSubdiv --build-types Debug,Release
```

The recipe pins the revision used for the macOS `nongpl-static` 3.7.0 install.
With `no_update = true`, the builder uses the current revision of an existing
checkout. Pass `--update` to select the pin on a clean checkout.
It builds the CPU library, available GPU backends, and upstream viewers and tutorials.
The macOS reference build includes OpenMP, Metal, OpenGL, OpenCL, Ptex viewers,
and the static framework. CUDA, TBB, and CLEW default to off.
HTML documentation is opt-in (`NO_DOC = false` in the OpenSubdiv CMake cache
overrides). The reference docs were generated with Doxygen 1.17.0.
Set `OpenMP_ROOT` to your libomp installation if CMake needs help locating it
when building or consuming the package.

```cmake
find_package(OpenSubdiv CONFIG REQUIRED)
target_link_libraries(app PRIVATE OpenSubdiv::osdGPU_static OpenSubdiv::osdCPU_static)
```

### Geogram and Geometry Central

Enable the optional library recipes in your local user config:

```toml
[global]
build_geogram = true
build_geometry_central = true
```

Geogram builds its core and graphics libraries, but not programs/examples/tests.
The defaults retain the inspected checkouts' Lua, legacy numerics, HLBFGS,
TetGen, and Triangle features, with TBB's thread-manager option disabled.
GLFW comes from the separate builder recipe. On Linux, with `GEOGRAM_WITH_TBB=OFF`, the
recipe also disables TBB-backed parallel STL and removes upstream's unconditional
Linux TBB link, so neither Geogram nor its consumers require TBB. Geogram's native
thread manager and `GEO::parallel_for()` remain enabled. Explicitly
enabling `GEOGRAM_WITH_TBB` requires an external TBB CONFIG package.
Graphics also needs the platform OpenGL/X11 development
packages. Both license profiles disable TetGen and Triangle; the unprofiled
defaults retain their license restrictions and require a separate review.

Geometry Central uses the separate Eigen recipe and cannot fall back to an
Eigen download. SuiteSparse is disabled, matching both existing local caches.
The recipe installs its public dependency headers and a relocatable CMake
package. Missing Git submodules are initialized on the first build; populated
submodules and existing source/build trees are not reset by that initialization.

Both follow the active prefix's static/shared, PIC, MSVC runtime and Debug
postfix settings. Geogram's legacy platform selector is mapped to those settings.
Consume the installed targets with:

```cmake
find_package(Geogram CONFIG REQUIRED)
target_link_libraries(app PRIVATE Geogram::geogram Geogram::geogram_gfx)
find_package(geometry-central CONFIG REQUIRED)
target_link_libraries(app PRIVATE geometry-central::geometry-central)
```

```bat
uv run build.py --user-config build_win.user.toml --only geogram,geometry-central --build-types Debug,Release --no-update
```

Sources use the selected config's `src_root` (`geogram/` and `geometry-central/`);
the existing `E:/GH` clones are not hard-coded into tracked configuration.

### SQLite

SQLite is built from its canonical source checkout in every linkage and license profile. The recipe enables JSON, FTS5 with the built-in `unicode61` tokenizer, RTree, Geopoly, and zlib-backed ZIP/SQLAR support. ICU and external Tcl are not required.

- Windows uses upstream `Makefile.msc` with `nmake` in a separate build directory. Run from a Visual Studio Native Tools prompt/PowerShell, or let the builder discover and load the VS 2022 environment.
- macOS/Linux use upstream `Makefile.linux-generic` in a separate build tree with explicit FTS5, RTree, Geopoly, and linkage options. This avoids relying on a generated configure wrapper from a moving SQLite checkout.
- Static prefixes install the SQLite static library and `sqlite3_zipfile` static extension library. Register `sqlite3_zipfile_init` in the consuming application before using the SQL `zipfile` virtual table.
- Dynamic prefixes install the SQLite shared library plus a loadable `zipfile` module. Release modules can be loaded by filename; Debug Windows modules use a `d` postfix and should specify the `sqlite3_zipfile_init` entry point explicitly.
- The recipe installs `SQLite3Config.cmake`, providing `SQLite::SQLite3`, compatibility target `SQLite3::SQLite3`, and `SQLite::Zipfile`, plus `sqlite3.pc`.

Focused builds:

```bat
uv run build.py --only sqlite --build-types Debug,Release
uv run build.py --profile nongpl-static --only sqlite --build-types Debug,Release
uv run build.py --profile lgpl-dynamic --only sqlite --build-types Debug,Release
```

### Qt6 (static, optional)

Enable Qt6 builds by setting `build_qt6 = true` (recommended: in `build.user.toml`):
```toml
[global]
build_qt6 = true
```

Default Qt module set (static):
- `qtbase`, `qttools`. This covers OpenImageIO `iv` and the Qt Designer app while avoiding the QML/Quick/Multimedia stack.

If you only want the smallest OpenImageIO-only Qt build, override it locally:
```toml
[global]
build_qt6 = true
qt6_modules = ["qtbase"]
```

If you want the larger gpupad-oriented Qt stack, override it locally:
```toml
[global]
build_qt6 = true
qt6_modules = ["qtbase", "qttools", "qtdeclarative", "qtshadertools", "qtmultimedia"]
```

To request a broader Qt stack, set `qt6_modules` explicitly in `build.user.toml`:
```toml
[global]
build_qt6 = true
qt6_modules = [
  "qtbase",
  "qttools",
  "qtdeclarative",
  "qtshadertools",
  "qtmultimedia",
  "qtimageformats",
  "qtsvg",
  "qtwayland", # Linux only
]
```

Notes:
- `qttools` is part of the default set. The builder disables Qt's Clang-backed tooling features (`clangcpp`/`qdoc`) to avoid distro-specific `lupdate` link failures against system LLVM/Clang packages while still building Designer.
- On Linux with `use_libcxx = true`, the builder also disables Qt ICU support. Distro ICU static archives are commonly built against `libstdc++`, which breaks static Qt consumers linked with `libc++`.
- `qtwayland` is Linux-only and is not included unless explicitly listed.
- System FreeType and system HarfBuzz are used for the default Qt build.

Build only Qt6:
```bash
uv run build.py --build-types Debug,Release --only Qt6
```

Skip Qt6 (build everything else):
```bash
uv run build.py --build-types Debug,Release --skip Qt6
```

OpenSSL is built from the upstream `openssl-4.0` branch without optional zlib
or ICU dependencies. Build it independently with:

```bash
uv run build.py --build-types Debug,Release --only openssl
```

Windows requirements:
- Use the native Windows builder from a Visual Studio 2022 Native Tools environment.
- Install Strawberry Perl and NASM, then put both on `PATH` or set
  `PERL_EXECUTABLE` and `NASM_EXECUTABLE` under `[windows.env]`.
- `nmake.exe`, `cl.exe`, `lib.exe`, `link.exe`, `rc.exe`, and `mt.exe` come
  from the Visual Studio C++ workload and Windows SDK.
- Debug and Release share the managed Windows prefix. Debug OpenSSL keeps its
  configuration and provider modules under `<prefix>/Debug` and exposes
  `libcryptod.lib`/`libssld.lib` compatibility names in `<prefix>/lib`.

WSL/Linux requirements are `build-essential`, Perl, Make, and NASM on x86-64.
A WSL run produces Linux libraries; it cannot produce the MSVC DLL/import-lib
package. OpenSSL recommends an ext4 source/build tree rather than `/mnt/*` for
speed and to avoid NTFS/WSL permission or line-ending failures.
The POSIX recipe uses regular copies for the build-tree `util/opensslwrap.sh`
and `apps/openssl.cnf` helpers, so those targets also work on CIFS shares without
symlink support.

### libsodium (optional)

Set `build_libsodium = true` under `[global]` to build the upstream moving
`stable` branch. libsodium has no additional third-party dependencies and its
ISC license is permitted by both implemented license profiles.

```bash
uv run build.py --build-types Debug,Release --only libsodium
```

Linux and macOS use the tracked upstream Autotools release files. Native
Windows uses the upstream Visual Studio 2022 solution and therefore requires
`msbuild.exe` and `cl.exe`. The builder overrides the upstream project's CRT
selection so DLL and static-library builds both follow `windows.msvc_runtime`.
This also permits a DLL in a static-runtime prefix. As with any `/MT` DLL, keep
CRT-owned allocations and state within the module that created them. The
upstream VS2022 solution has no ASAN configuration, so exclude libsodium from
native Windows ASAN runs.

The installed CMake package is relocatable:

```cmake
find_package(sodium CONFIG REQUIRED)
target_link_libraries(my_target PRIVATE sodium::sodium)
```

Linux notes
- The default Qt build uses XCB (`-qpa xcb`).
- If you include `qtwayland` in `qt6_modules`, the builder switches to `-qpa xcb;wayland` and requires the relevant Wayland development packages plus `wayland-scanner` in `PATH`.

### SDL3 (optional)

Set `build_sdl3 = true` under `[global]` to build SDL3 from the upstream `release-3.4.x` branch. It
has no dependencies on other repos in this stack. Only the linkage of the prefix is built (static
prefixes get `libSDL3.a` / `SDL3-static.lib`; `lgpl-dynamic` gets the shared library), and the
`SDL3_test` library, tests, and examples are disabled. The license is installed under
`share/licenses/SDL3` (Windows: `licenses/SDL3`).

```bash
uv run build.py --build-types Debug,Release --only SDL3
```

```cmake
find_package(SDL3 3.2 CONFIG REQUIRED)
target_link_libraries(my_target PRIVATE SDL3::SDL3)
```

- Linux: SDL3 loads X11/Wayland, audio, and input libraries at runtime, but needs their development
  headers at build time. Without them SDL3 only warns and builds a library that cannot open windows,
  so preflight checks for the X11 (`x11`, `xext`) and Wayland (`wayland-client`, `wayland-egl`,
  `wayland-cursor`, `egl`, `xkbcommon`, `wayland-scanner`) packages, and the build fails when neither
  video driver was enabled. On Debian/Ubuntu: `sudo apt-get install libx11-dev libxext-dev libxcursor-dev
  libxi-dev libxfixes-dev libxrandr-dev libxss-dev libxtst-dev libwayland-dev libxkbcommon-dev libegl-dev
  wayland-protocols libpulse-dev libudev-dev libdbus-1-dev`. Setting `SDL_VIDEO=OFF` (or both `SDL_X11`
  and `SDL_WAYLAND` to `OFF`) in `[[repo_overrides]]` skips the check.
- Windows: the CMake package is installed under `<prefix>/lib/cmake/SDL3` instead of upstream's MSVC
  default `<prefix>/cmake`.

### Adobe DNG SDK + XMP (optional)

This enables LibRaw's optional Adobe DNG SDK integration (`USE_DNGSDK`) by building the SDK via `DNG-CMake` and linking it into `libraw`.
The recipe recognizes native C-sample and DNG SDK support in newer LibRaw-cmake checkouts and retains source-patch fallbacks for older checkouts.

Enable it (recommended: in `build.user.toml`):
```toml
[global]
build_dng_sdk = true
```

Provide the Adobe DNG SDK sources (the builder does not vendor them):
- Default search: the newest `external/*dng*sdk*` archive (`.zip`, `.tar.gz`, or `.tgz`), for example
  `external/dng_sdk_1_7_1_2724_20260908.zip`. The numbers in the name (version, build, date) are compared
  numerically, so `dng_sdk_1_7_1_2724_20260908.zip` wins over `dng_sdk_1_7_1_0.zip`. Preflight lists the
  archives it ignores.
- Override: set `DNGSDK_ARCHIVE` to an archive path or extracted directory

The SDK sources are staged into the DNG-CMake checkout (`dng_sdk/` and `xmp/`). The archive's SHA-256 is
recorded there and in the `dng-sdk` build stamp, so switching to a different archive restages the sources
and rebuilds `dng-sdk` and its dependents. Renaming the same archive does neither. An extracted directory
is identified by its path only; use `--force --only dng-sdk` after editing its contents.

Build a minimal set:
```bash
uv run build.py --build-types Debug,Release --only dng-sdk,libraw,OpenImageIO
```

### Tool overrides (Windows)
```toml
[windows.env]
PKG_CONFIG_EXECUTABLE = "C:\\msys64\\usr\\bin\\pkg-config.exe"
DOXYGEN_EXECUTABLE = "C:\\Program Files\\doxygen\\bin\\doxygen.exe"
NASM_EXECUTABLE = "C:\\Program Files\\NASM\\nasm.exe"
PERL_EXECUTABLE = "C:\\Strawberry\\perl\\bin\\perl.exe"
```

## Troubleshooting

- **Rebuild not triggered after local edits**: stamps track dependency fingerprints and applied per-repo option layers, but not uncommitted working tree changes. Use `--force --only <repo>` for targeted rebuilds or `--force-all` for a clean run.
- **A source checkout blocks `--update`**: normal updates intentionally preserve tracked changes and local commits. Run `uv run build.py --force-update`, optionally with `--config`, `--user-config`, or `--no-user-config`, review its warning, and type `FORCE-UPDATE` to restore every existing configured checkout. Config selection chooses the source tree; force-update refreshes all existing configured checkouts rather than applying build/profile selections. It discards tracked changes/local commits and ordinary untracked files, but leaves ignored files and does not clone missing sources. A path that Git cannot remove is reported as an incomplete checkout while the remaining refreshes continue.
- **uv cache permission issues**: set `UV_CACHE_DIR` to a writable directory (e.g. `UV_CACHE_DIR=/tmp/uv-cache`).
- **nativefiledialog-extended (Linux) missing/broken GTK or Wayland deps**: the builder configures `nativefiledialog-extended` with the GTK3 backend (`NFD_PORTAL=OFF`) and upstream Wayland support (`NFD_WAYLAND=ON`). On Ubuntu/Debian install with `sudo apt-get install pkg-config libgtk-3-dev libwayland-dev wayland-protocols`, then verify `pkg-config --modversion gtk+-3.0 wayland-client wayland-protocols`. To use the portal backend instead, override `NFD_PORTAL=ON`; to avoid Wayland protocol generation, override `NFD_WAYLAND=OFF`.
- **Linux link error `ld.lld: error: unable to find library -lvdpau`**: install `libvdpau-dev` (`sudo apt-get install libvdpau-dev`). This library is used by FFmpeg VDPAU hardware-acceleration support and may be pulled transitively when statically linking OpenImageIO with FFmpeg enabled.
- **Linux link error `ld.lld: error: unable to find library -lsystemd`**: install `libsystemd-dev` (`sudo apt-get install libsystemd-dev`). This library is pulled in by static Qt6 DBus linkage when linking the OpenImageIO `iv` app.
- **OpenImageIO/Qt6 link errors mentioning `std::condition_variable`, `std::__once_*`, or `std::__throw_system_error` from `libicuuc.a` / `libicui18n.a`**: rebuild Qt6 after this builder change so Qt is configured with `FEATURE_icu=OFF` for Linux `libc++` builds.
- **Qt6 static link errors mentioning `Brotli*` symbols**: rebuild `brotli` (or re-run `Qt6`) so the prefix has an `unofficial-brotli` CMake package shim.
- **OpenImageIO link errors mentioning `g_unicode_*` / `g_bytes_*` from `libharfbuzz.a`**: rebuild `harfbuzz` (and `freetype`) so HarfBuzz is built without GLib integration for static linking.
- **Missing optional repos**: `yaml-cpp`, `pystring`, `expat`, `pugixml`, `libxml2` are skipped if not present. On Windows, `libiconv` is expected via `external/vcpkg-export-libiconv.zip`.
- **OpenMP not found (macOS/Linux)**: set `OpenMP_ROOT` in `build.toml` or environment.
- **NASM not detected on Windows**: set `windows.env.NASM_EXECUTABLE = "C:/Program Files/NASM/nasm.exe"` in `build.user.toml`. The builder also probes the default NASM installer path automatically.
- **OpenSSL cannot find Perl or `nmake` on Windows**: install Strawberry Perl, set `windows.env.PERL_EXECUTABLE` if it is not on `PATH`, and run the builder from a Visual Studio Native Tools prompt. WSL Perl is valid only for a Linux/WSL OpenSSL build.
- **zstd fails creating aliases on a CIFS build directory**: the recipe builds `zstdcat`, `unzstd`, `zstdmt`, and their manpage aliases as regular copies. Executable aliases install with executable permissions. This retains the CLI tools on filesystems that reject symlinks.
- **libpng fails creating `libpng.a` on a CIFS build directory**: the recipe copies the static archive alias, `libpng.pc`, and `libpng-config` instead of symlinking them. Installed config scripts retain executable permissions; shared-library links retain upstream behavior.
- **glslang fails creating `glslangValidator` on a CIFS build directory**: the recipe creates this compatibility command as an executable copy of `glslang` during build and installation, removing old aliases first. This also applies when SPIR-V optimization is disabled.
- **glslang Linux static ASAN fails linking `libSPIRV-Tools-shared.so` with undefined `__asan_*` symbols**: the recipe excludes the redundant shared SPIRV-Tools target and its install metadata for this configuration. Static libraries, the optimizer, and shader tools remain enabled; other configurations keep their upstream behavior.
- **LLD fails writing an output with `Resource temporarily unavailable`**: a temporary filesystem failure can interrupt links on a CIFS share even after compilation succeeds. For this specific diagnostic, the CMake backend retries the existing build once and saves the first log as `build.first-attempt.<unique-id>.log` beside `build.log`. Mixed compiler/linker errors, configure/install failures, and a failed second attempt stop the build normally.
- **Linux LibRaw repeatedly prints `Re-checking globbed directories` and `Re-running CMake`**: the recipe disables build-time CMake regeneration, avoiding a loop when the glob-check stamp stays newer than `build.ninja` on CIFS. The builder still configures LibRaw before every rebuild, so source discovery happens during that explicit configure. Reconfigure manually before building outside the builder after changing CMake inputs or adding/removing sources.
- **CPython install fails because `Modules/_ssl...so` is missing**: inspect CPython's build log for an earlier `_ssl failed to import` line. When the active prefix contains OpenSSL 4, the POSIX CPython recipe defines the removed legacy TLS method guards before configure/build so `_ssl` does not reference symbols such as `TLSv1_method`.
- **CPython `sharedmods` fails on a CIFS build directory**: the POSIX recipe copies extension modules from `Modules/` into the build interpreter's `build/lib.*` import directory. This staging step does not require symlinks and retains the shared interpreter configuration.
- **Windows Ninja build unexpectedly tries `clang-cl`**: with `windows.generator = "ninja-msvc"` the builder now pins `cl` explicitly. If preflight still reports `cc: missing (cl)`, launch the build from a Visual Studio Developer Prompt/PowerShell.
- **Windows CMake try-compile fails with `/bin/sh: ... cl.EXE: command not found`**: CMake picked MSYS2 POSIX Ninja (`C:/msys64/usr/bin/ninja.exe`). Put a native Ninja from CMake or Visual Studio earlier in `PATH`, set `windows.env.CMAKE_MAKE_PROGRAM = "C:/Program Files/CMake/bin/ninja.exe"`, or switch to `windows.generator = "msvc"`.
- **Windows CMake try-compile fails with `rc` or `CMAKE_MT-NOTFOUND`**: install the Windows 10/11 SDK via the Visual Studio C++ workload. The builder now probes `rc.exe` and `mt.exe` and reports them in preflight.
- **SQLite reports missing `nmake.exe`, `link.exe`, or (for static builds) `lib.exe`**: use a Visual Studio Native Tools prompt/PowerShell or install the Visual Studio C++ workload. SQLite's Windows recipe uses the upstream MSVC-compatible `Makefile.msc`, independently of the CMake generator selected for other repositories.
- **SQLite's POSIX generator reports an invalid Tcl command containing the amalgamation header**: the source checkout was converted to CRLF. The POSIX recipe normalizes the makefiles and generator scripts it executes before building. Set `core.autocrlf=false` for the builder's WSL/macOS/Linux source store to avoid repeated line-ending churn on future updates.
- **libpng POSIX build fails with `options.awk: bad line ... com`**: the libpng generator inputs were converted to CRLF. The POSIX recipe normalizes libpng's CMake/awk generator inputs before configure/build. Set `core.autocrlf=false` for WSL/macOS/Linux source checkouts to avoid repeated line-ending churn.
- **ASAN failures on Windows**: prefer clang-cl and ensure the MSVC AddressSanitizer component is installed.
- **xz ASAN configure fails with a Landlock sandboxing error on Linux**: the xz recipe passes `-DXZ_SANDBOX=no` for Linux ASAN builds because Landlock is incompatible with sanitizers. XZ performs this check even when its command-line tools are disabled. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only xz --force --no-update`.
- **CPython ASAN link fails with undefined `__asan_*` symbols**: POSIX ASAN builds use CPython's `--with-address-sanitizer` configure option so bootstrap tools and the interpreter link the sanitizer runtime. For build/install subprocesses, the recipe defaults `ASAN_OPTIONS` to `detect_leaks=0`, matching CPython's sanitizer CI; it preserves other options and explicit `detect_leaks` settings. This does not change the installed interpreter's runtime defaults. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only cpython --force --no-update`.
- **pybind11 Ninja build reports `build.ninja` still dirty after 100 tries**: the Linux recipe disables automatic CMake regeneration to avoid glob-check loops on shared filesystems. The builder still configures before every rebuild; manual build-tree changes require an explicit configure. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only pybind11 --force --no-update`.
- **libvpx ASAN configure reports `Toolchain is unable to link executables` with undefined `__asan_*` symbols in `config.log`**: non-CMake POSIX ASAN builds pass `-fsanitize=address` to both compilation and linking. Affected ASAN stamps include the linker flags. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only libvpx --force --no-update`.
- **OpenEXR ASAN configure cannot run the prefix Python interpreter**: when the interpreter runs but exits with LeakSanitizer reports, the OpenEXR recipe defaults `ASAN_OPTIONS` to `detect_leaks=0` for its POSIX ASAN configure/build/install subprocesses, matching the CPython build policy. It preserves other options and explicit `detect_leaks` settings; installed runtime defaults remain unchanged. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only openexr --force --no-update`.
- **OpenMeta ASAN configure reports missing Python interpreter/development files despite an installed prefix Python**: when Python exits with LeakSanitizer reports, the OpenMeta recipe defaults `ASAN_OPTIONS` to `detect_leaks=0` for its POSIX ASAN configure/build/install subprocesses, including wheel generation. It preserves other options and explicit `detect_leaks` settings, keeps the selected C++ standard library, and leaves installed runtime defaults unchanged. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only OpenMeta --force --no-update`.
- **OpenColorIO configure rejects `CMAKE_BUILD_TYPE=ASAN`**: the POSIX ASAN recipe adds `ASAN` to OCIO's accepted configuration list, preserving the build/export name and sanitizer flags. Its build subprocesses also use the scoped Python leak-check policy described above. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only OpenColorIO --force --no-update`.
- **OpenImageIO ASAN configure reports `Python3 is required` despite an installed prefix Python**: its POSIX ASAN recipe uses the same scoped Python leak-check policy and sets upstream `SANITIZE=address` so sanitizer-specific hardening and debug information are enabled. Python bindings and static libraries remain enabled. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only OpenImageIO --force --no-update`.
- **libjxl Linux ASAN configure cannot find Threads and reports undefined `_DYNAMIC`, or compilation uses too much memory**: `JPEGXL_STATIC=ON` makes executables fully static, which ASAN does not support. The recipe uses `JPEGXL_STATIC=OFF` with `BUILD_SHARED_LIBS=OFF` for Linux ASAN, retaining static library archives while tools use the system runtime. It disables fuzz targets and tcmalloc and uses one Ninja pool of two jobs for compilation and linking; tools, optimization, and SIMD targets remain enabled as configured. A lower global `--jobs` limit still applies. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only libjxl --force --no-update`.
- **libjxl Linux Clang ASAN tools fail to link with discarded OpenEXR exception typeinfo sections**: the recipe enables RTTI for the two OpenEXR adapter sources so their exception types match the instrumented OpenEXR libraries. ASAN stays enabled, and other libjxl sources retain their existing RTTI settings.
- **libultrahdr Linux ASAN fails linking `ultrahdr_app` with undefined `_DYNAMIC`**: upstream adds `-static` to the executable even when ASAN flags come from the builder. The recipe disables fully static executable linking for Linux ASAN while retaining static codec libraries, the prefix JPEG dependency, the app, and installation. Retry with `uv run build.py --user-config build_ub_ngpl.user.toml --build-types ASAN --only libultrahdr --force --no-update`.
- **PyOpenColorIO / PyOpenEXR link errors on Windows**: set `windows.msvc_runtime = "dynamic"` and `windows.python_wrappers = "on"` for wrapper builds.
- **Preflight only**: run `uv run build.py` (no args) to see tool/repo readiness without building.

## Notes

- The builder uses stamps under the effective host build root (for example,
  `./developer/_build/linux/.stamps` or `./developer/_build/windows/.stamps`) to skip rebuilds when
  no repo/toolchain/flag changes are detected.
- Build trees are host-specific under the configured `build_root`. For example, a base `developer/_build`
  becomes `developer/_build/linux` under WSL/Linux and `developer/_build/windows` under native Windows.
  This avoids CMake cache, log, and stamp collisions when the same checkout is used from both hosts.
- Uncommitted working tree changes are not detected yet (use `--force` if needed).
- Optional repos (e.g., `yaml-cpp`, `pystring`, `pugixml`, `expat`) are skipped if missing.
