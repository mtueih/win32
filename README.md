<div align="right">

**English** | [简体中文](README_zh.md)

</div>

# zig-win32

Zig bindings for the Windows Win32 API.

This repository is the distribution snapshot produced by [`zig-win32-generator`](https://github.com/mtueih/zig-win32-generator). It contains the generated Zig package plus the distribution-owned README and LICENSE.

## Snapshot

- `win32metadata`: `71.0.45-preview`
- Zig: `0.17.1`

See [GENERATION_REPORT.txt](GENERATION_REPORT.txt) for input and generation details.

## Usage

```zig
const win32 = @import("win32");

const pid = win32.system.threading.GetCurrentProcessId();
```

## Package layout

```text
win32.zig                  package root
win32/                     generated namespace modules
win32/zig.zig              runtime helpers
build.zig, build.zig.zon   package manifest
GENERATION_REPORT.txt      snapshot provenance and statistics
```

## License

ISC. See [LICENSE](LICENSE).
