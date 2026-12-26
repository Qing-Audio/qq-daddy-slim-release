# qq-daddy-slim-release

Public release host for rolling development builds of **QQ Daddy Slim** (`qq-daddy-slim`).

- Hosts per-architecture slim macOS/desktop bundles and manifests (no bundled ML models, PyTorch runtimes, or CUDA DLLs).
- Rolling builds use the `rolling` tag (with SHA-256 checksums).
- Persistent models and stem runtimes are managed separately via `qq-daddy-models`, `qq-daddy-stems`, and `qq-daddy-runtimes` (or official/CN upstream netinstall).
