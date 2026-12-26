# qq-daddy-slim-release

Public release host for **QQ Daddy Slim** (`qq-daddy-slim`).

- Hosts per-architecture slim macOS and Windows bundles/installers (no bundled ML models, PyTorch runtimes, or CUDA DLLs).
- Current release: **`v0.1.0`** (`Latest`) — every payload ships with a matching `<asset>.sha256` sidecar.
  - **macOS (arm64):** `QQ-Daddy-Slim-macOS-netinstall-arm64.zip`
  - **macOS (x86_64):** `QQ-Daddy-Slim-macOS-netinstall-x86_64.zip`
  - **Windows (x64 netinstall zip):** `QQ-Daddy-Slim-Windows-netinstall-x64.zip`
  - **Windows (x64 installer):** `QQ-Daddy-Slim-0.1.0-Windows-x64-Setup.exe`
- Rolling development builds (when published) use the `rolling` tag with SHA-256 checksums.
- Persistent models and stem runtimes are managed separately via `qq-daddy-models`, `qq-daddy-stems`, and `qq-daddy-runtimes` (or official/CN upstream netinstall).
