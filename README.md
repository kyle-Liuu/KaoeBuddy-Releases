# 科义伴 KaoeBuddy

科义通的桌面助手。这里提供 Windows 64 位内测安装包和校验文件。

## 下载安装

[科义伴介绍、演示和最新版下载](https://kyt.kaoe-robot.cn/downloads/kaoebuddy/)

[国内下载 Windows 版](https://gitee.com/L-kyle/kaoebuddy-releases/releases/download/v0.1.8/KaoeBuddy-0.1.8-win-x64.exe) · [备用下载](https://github.com/kyle-Liuu/KaoeBuddy-Releases/releases/download/v0.1.8/KaoeBuddy-0.1.8-win-x64.exe) · 0.1.8 · 94.75 MiB

进入 [Gitee 发行版](https://gitee.com/L-kyle/kaoebuddy-releases/releases) 或 [GitHub Releases](https://github.com/kyle-Liuu/KaoeBuddy-Releases/releases)，选择对应版本下以 `win-x64.exe` 结尾的文件。无需下载源码压缩包。

首次安装和从 0.1.2 或更早版升级时，请先保存工作并从托盘退出科义伴。运行安装包，升级时沿用原目录。个人设置和灵感箱保留在本机。

## 核验安装包

本批内测包暂未使用 Windows 受信任的企业代码签名。Windows 可能提示未知发布者。请核对下载来源，并将文件的 SHA-256 与同一版本的 `SHA256SUMS.txt` 比较。不一致请停止安装。

在下载目录打开 PowerShell，将文件名换成实际版本后运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\KaoeBuddy-0.1.8-win-x64.exe
```

自 0.1.3 起，Windows 内测版使用内置公钥验证更新清单。应用内的更新校验与 Windows 发布者认证相互独立。
