# 安装指南

## 📲 下载与安装

有**两条渠道**，同一个应用（包名相同），按需要选一个：

| | **正式版**（推荐） | **测试版** |
|---|---|---|
| 页面 | [GitHub Releases](https://github.com/Vstory/AppErrorNotify/releases)（如 `v1.18.81`） | [**CI Build**](https://github.com/Vstory/AppErrorNotify/releases/tag/ci)（地址永久固定） |
| 来源 | 人工确认后发布 | 开发分支每次提交自动出包，**未经验证**，可能崩 |
| 文件名 | `AppErrorNotify.<版本>.<码>.release.apk` | `AppErrorNotify_<版本>.<码>_<时间>_ci_<短号>.apk` |
| 保留 | 永久 | 滚动页，只保留**最近 6 个** |

1. 下载 APK（允许安装未知来源应用）
2. 安装 APK

## 🎯 在 LSPosed 中启用

1. 打开 **LSPosed**
2. 进入 **模块** 列表 → 找到 **AppErrorNotify**
3. 打开开关**启用**模块
4. 点击模块进入 **作用域（scope）** 设置
5. ⚠️ **勾选 `system_server`**（系统框架进程，scope 值为 `android`）
   - 只有勾选 system_server，模块才能拦截系统错误对话框、发送通知
6. **重启系统**（或仅重启 `system_server`）

> ✅ 模块只在 `system_server` 进程运行，**不勾选普通应用**。

## 🔍 验证是否生效

1. 让任意应用触发崩溃（或通过 `adb` 制造崩溃）
2. 若能收到崩溃通知 → 模块已生效
3. 若没反应，先确认：
   - 作用域是否正确勾选 `system_server`
   - 系统是否已重启

## ⚙️ 系统要求

| 项 | 要求 |
|----|------|
| 框架 | LSPosed（libxposed API 102） |
| Android | 8.0+（minSdk 26） |
| 作用域 | system_server |

## ⬆️ 升级

- **同一把签名密钥的版本之间**：直接覆盖安装即可，崩溃记录与配置保留
- 升级后可在 LSPosed 中对模块「**热重载**」即时生效，一般无需重启系统
- 若界面提示「模块未完全激活」→ 重启系统后重试

> ⚠️ **从 `v1.18(81)` 及更早升到 `v1.18(82)` 起，必须先卸载旧版再装。**
> `v1.18(82)` 起换用了新的签名密钥（证书 SHA-256：旧 `22:53:16:E7:1A:A9:1A:2D:D6:E4:F8:F3:90:1D:63:9F:B3:69:74:1C:A1:9F:2F:9B:1B:83:CC:DD:36:2C:F9:A2` → 新 `8D:1B:60:22:D3:E3:BB:83:7A:3B:A1:87:0E:0E:EA:C8:65:0F:94:70:B8:28:7E:DF:54:9D:AC:EC:9E:9E:2A:64`），而 Android 不允许换钥覆盖安装。**卸载会清掉崩溃记录与配置。**
>
> - 只跨这一次：**测试版（CI Build）与 `v1.18(82)` 起的正式版用的是同一把新钥**，两者可直接互相覆盖升级。
> - 反向（新版 → 旧版）同样装不上，需先卸载。

## 🖥 模块信息

- 包名：`io.github.vstory.apperrors`
- 模块入口：`io.github.vstory.apperrors.hook.HookEntry`
- 当前版本：`v1.18(81)`
