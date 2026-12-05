---
title: MCSManager 安装与启动
description: 在 Windows 和 Linux 上部署并启动 MCSManager，含 Windows 下使用 WinSW 注册系统服务的配置方法。
---

MCSManager 由面板（`panel` / `web`）与守护进程（`daemon`）两个组件构成，需先在本地完成安装与初始化，再配置内网穿透。

## 默认端口与初始化

两个组件默认监听如下端口：

| 组件 | 默认端口 | 作用 |
| --- | --- | --- |
| 面板（`panel`） | `23333` | Web 管理界面、用户认证与面板 API |
| 守护进程（`daemon`） | `24444` | 实例进程、容器管理、文件与终端数据 |

启动后，首次访问 `http://127.0.0.1:23333` 时，系统会引导您创建管理员账号。MCSManager 不会预置默认密码，账号数据仅保存在本地的 `data` 目录中。

:::note
`web` 启动时可能会在控制台打印 `Public access requires opening ports 23333 and the daemon's port.`。该提示属于历史遗留文本，实际是否需要对外暴露 `24444` 端口取决于您选择的数据面模式与穿透拓扑。
:::

## Windows 部署

从官方地址下载 Windows 一键包，并解压到您具备读写权限的目录（例如 `C:\mcsmanager`，不要放在 `Program Files` 等受系统保护的位置）：

```text
https://download.mcsmanager.com/mcsmanager_windows_release.zip
```

一键包内置了 `node_app.exe` 运行时，不要求系统单独安装 Node.js。

### 前台启动

双击根目录下的 `start.bat`，脚本会依次在 `daemon\` 与 `web\` 目录启动两个控制台进程，并自动打开浏览器访问面板。请保持这两个控制台窗口运行；关闭窗口会立即终止对应组件。

### 后台服务（WinSW）

如果希望 MCSManager 在后台静默运行并开机自启，可使用 WinSW 将守护进程与面板端注册为 Windows 服务。WinSW 提供 `.NET` 版（`WinSW.NET462.exe`）与 `x64` 版，两者的配置格式与命令完全相同；Windows 10/11 自带 `.NET Framework 4.8`，可直接使用 `.NET` 版。

#### 1. 准备文件

从 [WinSW Releases](https://github.com/winsw/winsw/releases) 下载对应版本，复制两份放到 MCSManager 根目录（例如 `C:\mcsmanager\`），并分别重命名为 `mcsm-daemon.exe` 与 `mcsm-web.exe`：

```text
C:\mcsmanager\
├── daemon\
├── web\
├── mcsm-daemon.exe    WinSW.NET462.exe 改名而来
├── mcsm-daemon.xml    守护进程服务配置
├── mcsm-web.exe       WinSW.NET462.exe 改名而来
└── mcsm-web.xml       面板服务配置
```

WinSW 要求配置文件与可执行文件同名，因此需在同一目录新建 `mcsm-daemon.xml` 与 `mcsm-web.xml`。

#### 2. 编写服务配置

`mcsm-daemon.xml`：

```xml
<service>
  <id>mcsm-daemon</id>
  <name>MCSManager Daemon</name>
  <description>MCSManager 节点守护进程</description>

  <executable>%BASE%\daemon\node_app.exe</executable>
  <arguments>--enable-source-maps --max-old-space-size=8192 app.js</arguments>
  <workingdirectory>%BASE%\daemon</workingdirectory>

  <startmode>Automatic</startmode>
  <onfailure action="restart" delay="10 sec"/>
  <resetfailure>1 hour</resetfailure>

  <logpath>%BASE%\logs\daemon</logpath>
  <log mode="append"/>
</service>
```

`mcsm-web.xml`：

```xml
<service>
  <id>mcsm-web</id>
  <name>MCSManager Web</name>
  <description>MCSManager Web 控制面板</description>

  <depend>mcsm-daemon</depend>
  <executable>%BASE%\web\node_app.exe</executable>
  <arguments>--enable-source-maps --max-old-space-size=8192 app.js</arguments>
  <workingdirectory>%BASE%\web</workingdirectory>

  <startmode>Automatic</startmode>
  <onfailure action="restart" delay="10 sec"/>
  <resetfailure>1 hour</resetfailure>

  <logpath>%BASE%\logs\web</logpath>
  <log mode="append"/>
</service>
```

配置说明：

- `workingdirectory` 必须分别指向 `%BASE%\daemon` 与 `%BASE%\web`，因为两者的数据目录和本地密钥发现路径（`../daemon/data/Config/global.json`）均基于各自工作目录解析。
- `<depend>mcsm-daemon</depend>` 确保系统先拉起守护进程再启动面板，使本机面板在首次启动时能自动读取并关联本地守护进程。
- 与 `start.bat` 不同，服务模式下 `mcsm-web.xml` 不应传入 `--open` 参数，以免在后台会话中尝试拉起浏览器。

#### 3. 安装与管理服务

以管理员身份打开 PowerShell，进入安装目录安装并启动服务：

```powershell
cd C:\mcsmanager
.\mcsm-daemon.exe install
.\mcsm-web.exe install
.\mcsm-daemon.exe start
.\mcsm-web.exe start
```

常用操作如下（均需管理员权限）：

| 操作 | 守护进程服务 | 面板服务 |
| --- | --- | --- |
| 安装服务 | `.\mcsm-daemon.exe install` | `.\mcsm-web.exe install` |
| 启动服务 | `.\mcsm-daemon.exe start` | `.\mcsm-web.exe start` |
| 停止服务 | `.\mcsm-daemon.exe stop` | `.\mcsm-web.exe stop` |
| 重启服务 | `.\mcsm-daemon.exe restart` | `.\mcsm-web.exe restart` |
| 查看状态 | `.\mcsm-daemon.exe status` | `.\mcsm-web.exe status` |
| 卸载服务 | `.\mcsm-daemon.exe uninstall` | `.\mcsm-web.exe uninstall` |

:::caution
注册系统服务后，请勿再同时双击 `start.bat`，否则会与已运行的服务发生 `23333` / `24444` 端口冲突。停止服务或卸载服务前，建议先在面板中正常关闭运行中的游戏实例。
:::

## Linux 部署

在支持的发行版（Ubuntu / CentOS / Debian / Arch Linux）上，可使用官方一键脚本以 `root` 权限安装，安装目录默认位于 `/opt/mcsmanager/`，并自动注册 `systemd` 服务：

```bash
sudo su -c "wget -qO- https://script.mcsmanager.com/setup_cn.sh | bash"
```

安装完成后使用 `systemctl` 管理服务：

```bash
# 启动
systemctl start mcsm-daemon.service
systemctl start mcsm-web.service

# 停止
systemctl stop mcsm-web.service
systemctl stop mcsm-daemon.service
```

如果需要以手动方式或源码部署 Linux 版本，需满足 `Node.js 22.23.4` 及以上版本，详细步骤请参阅 [MCSManager 官方中文文档](https://docs.mcsmanager.com/zh_cn/)。

## 下一步

面板初始化完成后，前往 [MCSManager 穿透概述](/tutorials/app/mcsmanager) 选择适合您版本与网络架构的穿透方案。
