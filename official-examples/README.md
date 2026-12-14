# HEAD acoustics 官方示例导航（ASX 18.5）

本索引对应 HEAD acoustics 安装包内的 `examples/asx.examples.zip`。用于定位官方代码和数据，并与仓库现有的 ASX 18.1 示例对照。核对的目录含 305 个文件，其中 `data/` 有 46 个文件。索引覆盖 C#、MATLAB 和 Python 的项目及脚本入口。

- [按 ASX 模块查项目和脚本](examples.md)
- [按文件查配套数据和示例引用](data.md)
- [对照仓库中的 ASX 18.1 安装基线](../INSTALLATION.md)

## 从官方安装包获取原件

1. 安装所需版本的 HEAD System Integration and Extension（ASX）。官方入口为安装帮助中的 `Documentation/general/examples.html`。
2. 在 ASX 安装目录的 `examples/` 找到 `asx.examples.zip`。默认安装目录通常是 `C:\Program Files\HEAD System Integration and Extension (ASX)`。
3. 解压到有写权限的工作目录，保留 `csharp/`、`matlab/`、`python/` 和 `data/` 的相对结构。运行会生成或修改文件的示例时用副本。
4. C# 从 `csharp/asx.examples.slnx` 或单个 `.csproj` 打开，检查 `csharp/nuget.config` 中本机 ASX 的 NuGet 源。Python 和 MATLAB 先看各自的 `asx_setup`。远程控制示例还需匹配版本的 ArtemiS SUITE 和相应模块许可。

官方 C# 工程以 `net8.0` / `net8.0-windows` 为主，SQala 的两个项目同时声明 `net48` 和 `net8.0-windows`。官方 Python 启动脚本用 pythonnet 加载 CoreCLR。运行时以实际项目文件及同版本安装帮助为准。

## 和指南已有示例对照

| 模块 | 仓库已有重点 | 18.5 官方包可补充验证的场景 |
| --- | --- | --- |
| ASX01 | 文件识别、时间/2D/3D 读取和 HSVX 写入 | 分块写入、不同脉冲通道、容差检查、HSVX 限值、MATLAB Shdf |
| ASX02 | Calculator 和窗口控制 | Automation 工程变量、Pool 工程计算、报告数据交换与导出 |
| ASX03 | 最小 HelloWorld Step | Category Rating Reference Step |
| ASX04 | 定时录音 | 前端连接、触发器、内置和独立 Recorder 两种宿主 |
| ASX05 | 创建目录文档 | 分配/编辑模板、按属性搜索、表单字段管理、旧 UDI 转换 |
| ASX06 | 时域 Filter 示例 | Add-In 示例随安装帮助单列，见模块索引 |
| ASX07 | ArtemiSproc CLI 包装 | 包内有供 ASX02 Calculator 使用的 HPSX，CLI 示例另见帮助 |
| ASX08 | 独立 Recorder 定时录音 | 使用 ASX04 目录下的独立宿主示例 |
| ASX09 | 报告导出 | 修改报告、进度回调、量与单位配置 |
| ASX10 | MAC 矩阵 | 旋转 MAC 与 BrakeDisc 几何/振型组合，接口以目标版本为准 |

该目录仅维护路径、分类与对照说明。官方源码、数据和安装包由 HEAD acoustics 提供，见[官方 ASX 产品入口](https://www.head-acoustics.com/products/analysis-software/artemis-suite-extensions/)。
