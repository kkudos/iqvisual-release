# IQVisual Releases

本仓库用于公开发布 **IQVisual**（5G-NR IQ 基带信号可视化分析工具）的预编译二进制安装包、SHA-256 校验文件及客户端自动更新元数据。

Public binary distribution repository for **IQVisual** (5G-NR IQ baseband signal visualization tool for eCPRI + O-RAN fronthaul captures).

---

## 下载与使用 / Download & Quick Start

1. 前往本仓库的 **[Releases 页面](https://github.com/kkudos/iqvisual-release/releases)**，选择最新版本（例如 `v0.6.0`）。
2. 根据您的操作系统下载对应的安装包与校验文件：
   - **Windows (x64)**：`IQVisual_v<version>_win64.zip` 与 `IQVisual_v<version>_win64.zip.sha256`
   - **Linux (x86_64)**：`IQVisual_v<version>_linux_x86_64.zip` 与 `IQVisual_v<version>_linux_x86_64.zip.sha256`
3. 验证文件完整性后解压运行：
   - **Windows (PowerShell)**：
     ```powershell
     Get-FileHash .\IQVisual_v<version>_win64.zip -Algorithm SHA256
     # 核对输出哈希值与 .sha256 文件内容一致后解压，运行 IQVisual.exe
     ```
   - **Linux**：
     ```bash
     sha256sum -c IQVisual_v<version>_linux_x86_64.zip.sha256
     unzip IQVisual_v<version>_linux_x86_64.zip
     ./IQVisual_v<version>_linux_x86_64/IQVisual
     ```

---

## 应用内自动更新 / In-App Auto-Update

从 **v0.6.0** 起，打包版 IQVisual 内置自动更新功能：

- 启动时自动后台检查本仓库最新正式 Release（可在菜单 `Settings -> Check for Updates on Startup` 中开关）。
- 可随时点击 `Help -> Check for Updates...` 手动检查更新。
- 客户端会自动下载对应平台安装包、验证 `.zip.sha256` 校验和、解压至同分区暂存目录，并在退出后完成原子替换与自动重启（异常时自动回滚）。
