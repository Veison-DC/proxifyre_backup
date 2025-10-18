# ProxiFyre: Windows SOCKS5 代理工具

[English Documentation (英文文档)](README.md)

ProxiFyre 基于 Windows Packet Filter 的 [socksify](https://github.com/wiresock/ndisapi/tree/master/examples/cpp/socksify) 演示项目，并引入了强大的增强功能。它不仅无缝集成了对 UDP 的支持，还赋予用户管理多个代理实例的灵活性。ProxiFyre 简化了配置过程，从 `app-config.json` 文件动态获取设置，确保更直观和用户友好的体验。此外，考虑到适应性，ProxiFyre 可以轻松配置为 Windows 服务运行，无需手动干预即可提供持续运行。

从 **v2.1.1** 版本开始，ProxiFyre 还支持**进程排除**功能，允许您指定哪些应用程序应该*绕过*代理，而其他应用程序保持代理状态。此外，通过进程匹配的智能缓存提高了性能。

---

## 配置

应用程序使用名为 `app-config.json` 的配置文件。此 JSON 文件应包含不同应用程序的配置。每个配置对象应具有以下属性：

- **appNames**：表示此配置适用的应用程序名称的字符串数组。
- **socks5ProxyEndpoint**：指定 SOCKS5 代理端点的字符串。
- **username**：指定代理用户名的字符串（可选）。
- **password**：指定代理密码的字符串（可选）。
- **supportedProtocols**：指定支持的协议的字符串数组（例如，`"TCP"`、`"UDP"`）。
- **excludes** *（v2.1.1 新增）*：要从代理路由中排除的应用程序名称或路径的数组。

---

### 日志级别

日志级别可以具有以下值之一，这些值定义日志的详细程度：  
`Error`、`Warning`、`Info`、`Debug`、`All`

---

### appNames（应用程序名称）

- 应用程序名称可以是可执行文件的**部分**或**完整名称**。  
  - 例如：`firefox` 或 `firefox.exe` 都将匹配 Firefox 浏览器。  
  - 任何包含该子字符串的应用程序也将匹配，例如 `NewFirefox.exe`。  
- 如果模式包含**斜杠或反斜杠**，则将其视为**路径名**。  
  - 这允许针对整个文件夹（对 UWP 应用程序很有用）。  
  - 例如：`C:\\Program Files\\WindowsApps\\ROBLOXCORPORATION.ROBLOX`

---

### 排除项（v2.1.1 新增）

`excludes` 部分允许您定义应该**绕过代理**的进程。  
当您想要全局代理设置但保持某些应用程序（如浏览器、本地开发工具或游戏）不使用代理时，这很有用。

示例：

```json
{
  "logLevel": "Error",
  "proxies": [
    {
      "appNames": [""],
      "socks5ProxyEndpoint": "oracle.sshvpn.me:1080",
      "username": "username1",
      "password": "password1",
      "supportedProtocols": ["TCP", "UDP"]
    }
  ],
  "excludes": [
    "firefox",
    "C:\\Program Files\\LocalApp\\NotProxiedApp.exe"
  ]
}
```

---

### SOCKS5 代理授权

如果 SOCKS5 代理不支持授权，您可以在配置中跳过 `username` 和 `password` 字段。

---

## 配置示例

```json
{
 "logLevel": "Error",
 "proxies": [
   {
     "appNames": ["chrome", "C:\\Program Files\\WindowsApps\\ROBLOXCORPORATION.ROBLOX"],
     "socks5ProxyEndpoint": "158.101.205.51:1080",
     "username": "username1",
     "password": "password1",
     "supportedProtocols": ["TCP", "UDP"]
   },
   {
     "appNames": ["firefox", "firefox_dev"],
     "socks5ProxyEndpoint": "127.0.0.1:8080",
     "supportedProtocols": ["TCP"]
   }
 ],
 "excludes": [
   "edge",
   "localservice.exe"
 ]
}
```

---

## 快速入门指南

本指南提供了有关如何设置和运行 ProxiFyre 应用程序的分步说明。

### 安装前步骤

#### 1. 安装 Windows Packet Filter (WinpkFilter)

Windows Packet Filter 是我们项目的关键依赖项。

* 访问 [Windows Packet Filter Github 页面](https://github.com/wiresock/ndisapi/releases) 下载最新版本。
* 按照页面上的说明进行安装。

#### 2. 安装 Visual Studio 运行时库

运行使用 Visual Studio 开发的应用程序需要 Visual Studio 运行时库。

* 前往 [Visual Studio 2022 可再发行组件下载页面](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)
* 确定您的系统架构（x64、x86 或 ARM64）。
* 下载适合您平台的安装程序以确保兼容性和最佳性能。

  * 对于 x64 系统，下载 x64 安装程序。
  * 对于 x86 系统，下载 x86 安装程序。
  * 对于 ARM64 系统，下载 ARM64 安装程序。
* 找到下载的安装程序并双击开始安装。
* 按照屏幕上的说明完成安装

请确保下载正确的安装程序以避免任何安装问题。

---

### 安装步骤

1. **下载最新版本**：访问我们的 [GitHub Releases 页面](https://github.com/wiresock/proxifyre/releases) 下载 ProxiFyre 软件的最新版本。

2. **解压软件**：下载后，将 `.zip` 文件的内容解压到您首选的位置。

3. **创建 `app-config.json` 文件**：按照本文档配置部分提供的模板创建 `app-config.json` 文件。此文件对于软件正常运行至关重要。将此文件保存在主应用程序文件夹中。

---

### 运行应用程序

4. **运行应用程序**：导航到您解压软件的目录。找到主应用程序可执行文件（`ProxiFyre.exe`）并运行它。建议以管理员身份运行应用程序，以确保所有功能按预期工作。

⚠️ **防火墙注意事项**：如果 ProxiFyre 似乎无法工作，请检查 Windows 防火墙。ProxiFyre 需要接受和启动网络连接。

* 暂时禁用防火墙以确认它是否阻止了 ProxiFyre。
* 如果这解决了问题，请为 `ProxiFyre.exe` 添加**入站防火墙规则**，而不是保持防火墙禁用状态。

  * 打开 **Windows Defender 防火墙高级安全**。
  * 转到 **入站规则 → 新建规则... → 程序**。
  * 选择 `ProxiFyre.exe` 并允许连接。
  * 应用于所有配置文件（域、专用、公用）。

---

### 作为服务运行

ProxiFyre 可以作为 Windows 服务安装和运行。按照以下步骤操作：

1. 以管理员身份打开命令提示符。
2. 导航到包含 `ProxiFyre.exe` 的目录。
3. 使用以下命令安装服务：

   ```
   ProxiFyre.exe install
   ```
4. 使用以下命令启动服务：

   ```
   ProxiFyre.exe start
   ```
5. 要停止服务，请使用：

   ```
   ProxiFyre.exe stop
   ```
6. 如果您希望卸载服务，请使用：

   ```
   ProxiFyre.exe uninstall
   ```

---

### 日志记录

日志保存在应用程序文件夹下的 `/logs` 目录中。日志的详细程度取决于 `app-config.json` 文件中设置的配置。

---

## 构建前提条件

在开始构建过程之前，请确保满足以下要求：

1. **安装 vcpkg：** 您可以从官方网站 [此处](https://vcpkg.io/en/getting-started.html) 下载并安装 vcpkg。

2. **通过 vcpkg 安装 Microsoft GSL 库：** 安装 vcpkg 后，使用它下载并安装 Microsoft GSL 库。在终端中运行以下命令：

   ```
   vcpkg install ms-gsl:x86-windows ms-gsl:x64-windows ms-gsl:arm64-windows
   ```

3. **添加在线 NuGet 包源：** 在某些情况下，您可能需要添加在线 NuGet 包源。要执行此操作，请导航到 `Visual Studio -> 工具 -> 选项 -> NuGet 包管理器 -> 包源` 并添加 `https://nuget.org/api/v2`。

---

## 项目

此存储库包含三个主要项目：

### 1. ndisapi.lib

这是一个采用的 Windows Packet Filter [NDISAPI](https://github.com/wiresock/ndisapi) 静态库项目。

### 2. socksify

此项目是一个 .Net C++/CLI 类库，实现了本地 SOCKS5 路由器功能。

### 3. ProxiFyre

这是一个基于 .Net 的 Windows 控制台应用程序，它使用 socksify .Net C++/CLI 类库提供的功能。
