# 安装指南

## 📲 安装 APK

1. 下载最新版 APK（见 [GitHub Releases](https://github.com/Vstory/AppErrorNotify/releases)）
2. 安装 APK（允许安装未知来源应用）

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

- 直接覆盖安装新版本即可，崩溃记录与配置保留
- 升级后可在 LSPosed 中对模块「**热重载**」即时生效，一般无需重启系统
- 若界面提示「模块未完全激活」→ 重启系统后重试

## 🖥 模块信息

- 包名：`io.github.vstory.apperrors`
- 模块入口：`io.github.vstory.apperrors.hook.HookEntry`
- 当前版本：`v1.18(81)`
