<div align="right"><a href="README.md">English</a> | <strong>简体中文</strong></div>

# win32

按命名空间切分的 Win32 Zig 绑定的托管分发快照，由 Microsoft Win32 元数据 `71.0.45-preview` 生成，面向 Zig `0.17.1`。

```zig
const win32 = @import("win32");
const pid = win32.system.threading.GetCurrentProcessId();
```

结构：`win32.zig`（根模块）、`win32/<namespace>.zig`、`win32/zig.zig`（运行期辅助）。由 [win32zig](https://github.com/mtueih/win32zig) 生成；前者只负责生成，本仓库负责分发。
