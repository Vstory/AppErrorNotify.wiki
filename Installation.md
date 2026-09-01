# 安装指南

## 📲 安装 APK

1. 下载最新版 APK（见 [更新日志](Changelog) 里的 GitHub Release 链接）
2. 安装 APK（允许安装未知来源应用）

## 🎯 在 LSPosed / EDXposed 中启用

1. 打开 **LSPosed**（或 EDXposed Manager）
2. 进入 **模块** 列表 → 找到 **AppErrorNotify**
3. 打开开关**启用**模块
4. 点击模块进入 **作用域（scope）** 设置
5. ⚠️ **勾选 `system_server`**（系统框架进程，scope 值为 `android`）
   - 只有勾选 system_server，模块才能拦截系统错误对话框、发送通知
6. **重启系统**（或仅重启 `system_server`）

> ✅ 模块只在 `system_server` 进程运行，**不勾选普通应用**。

## 🔍 验证是否生效

1. 让任意应用触发崩溃（或通过 `adb` 制造崩溃）
2. 若能收到「异常跟踪」系统通知 → 模块已生效
3. 若没反应，先确认：
   - 作用域是否正确勾选 `system_server`
   - 系统是否已重启

## ⚙️ 系统要求

| 项 | 要求 |
|----|------|
| 框架 | LSPosed / EDXposed |
| libxposed API | 102（Modern API） |
| Android | minSdk 26（Android 8.0+）|
| 作用域 | system_server |

## 🖥 模块信息

- 包名：`io.github.sky.apperrors`
- 模块入口：`io.github.sky.apperrors.hook.HookEntry`
- 当前版本：`v1.14(70)`
