<div align="right">

[English](README.md) | **简体中文**

</div>

# zig-win32

Windows Win32 API 的 Zig 绑定。

本仓库是由 [`zig-win32-generator`](https://github.com/mtueih/zig-win32-generator) 生成的托管分发快照，包含生成的 Zig package，以及由分发仓库自行维护的 README 和 LICENSE。

## 快照信息

- `win32metadata`：`71.0.45-preview`
- Zig：`0.17.1`

输入和生成详情见 [GENERATION_REPORT.txt](GENERATION_REPORT.txt)。

## 使用

```zig
const win32 = @import("win32");

const pid = win32.system.threading.GetCurrentProcessId();
```

## Package 结构

```text
win32.zig                  package 根入口
win32/                     生成的命名空间模块
win32/zig.zig              运行期辅助
build.zig, build.zig.zon   package 清单
GENERATION_REPORT.txt      快照来源与统计信息
```

## 许可证

ISC，见 [LICENSE](LICENSE)。
