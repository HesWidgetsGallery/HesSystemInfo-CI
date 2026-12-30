# HesSystemInfo-CI

Cross-platform GitHub Actions CI workflows for the private [`HesWidgetsGallery/HesSystemInfo`](https://github.com/HesWidgetsGallery/HesSystemInfo) repository.

## Build Matrix

| Platform | Runner | Compiler | Presets |
| --- | --- | --- | --- |
| Windows | `windows-latest` | MSVC (`x64`) | `windows-core-static`, `windows-static`, `windows-shared` |
| Linux | `ubuntu-24.04` | GCC 14 + Ninja | `linux-core-static`, `linux-static`, `linux-shared` |
| macOS | `macos-26` | AppleClang + Ninja | `macos-core-static`, `macos-static`, `macos-shared` |

Each job performs:
1. Checkout of `HesWidgetsGallery/HesSystemInfo` at the requested `ref` (`persist-credentials: false`).
2. `cmake --preset` configure and `cmake --build --preset` compilation.
3. Smoke execution (`hes_systeminfo_core_example` and `hes_systeminfo_cli --components=Os,Cpu,Memory --no-sensitive --summary`).
4. `cmake --install` + leak check ensuring no `ThirdParty` / `Reference` paths appear in installed CMake package configs.
5. Standalone `PackageConsumer` (`find_package(HesSystemInfo CONFIG REQUIRED ...)`) build and execution.

Linux builds intentionally omit `libdrm-dev` to verify that `ThirdParty/Linux/drm` is self-contained, and additionally verify all 6 `ThirdParty/` SHA-256 CMake modules.

## Setup

1. Create a **Fine-Grained Personal Access Token (PAT)** scoped **only** to `HesWidgetsGallery/HesSystemInfo` with minimal permission:
   - **Repository permissions → Contents**: `Read-only`
   - Leave all other permissions set to `No access`.
2. Add the token to this repository's secrets (**Settings → Secrets and variables → Actions → New repository secret**):
   - Name: `HES_SYSTEMINFO_TOKEN`
   - Value: `<your read-only Fine-Grained PAT>`

## Triggering a Build

### Manual (`workflow_dispatch`)

Via GitHub Web UI (**Actions → HesSystemInfo CI → Run workflow**) or `gh` CLI:

```bash
gh workflow run ci.yml \
  --repo HesWidgetsGallery/HesSystemInfo-CI \
  -f ref=refactor/third-party-dependencies \
  -f platforms=all
```

### From Private Repo (`repository_dispatch`)

```bash
gh api repos/HesWidgetsGallery/HesSystemInfo-CI/dispatches \
  -f event_type=build-hes-systeminfo \
  -f client_payload[ref]=main
```

## Security Notes

Because this repository is **public**:
- **Workflow logs are publicly visible** to anyone on the internet. Never print private source contents, secrets, or sensitive host fields (`--no-sensitive` is enforced in CLI smoke runs).
- **No `pull_request` / `pull_request_target` triggers** are configured, preventing untrusted PRs from modifying workflows to access `HES_SYSTEMINFO_TOKEN`.
- **No build artifacts are uploaded** so private binaries or vendored proprietary SDK headers are never published.
- Always use a **read-only Fine-Grained PAT** limited solely to `HesWidgetsGallery/HesSystemInfo`, and rotate it periodically.
