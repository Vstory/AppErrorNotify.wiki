# AppErrorNotify（异常通知）

> **Android 异常跟踪 LSPosed 模块（通知版）**

拦截应用崩溃 / ANR，以 **系统通知** 方式展示异常，并记录历史、导出分享、按应用配置。基于现代 **libxposed API 102** 实现。

## 📦 快速上手

1. **启用模块**：在 LSPosed（或 EDXposed）中勾选本模块
2. **勾选作用域**：选中 **system_server**（系统框架进程）
3. **重启**：重启系统（或重启 `system_server`）使模块生效
4. **触发验证**：让任意应用崩溃 → 收到「异常跟踪」系统通知

## ✨ 核心特性

- 🛡 **崩溃 / ANR 拦截**：不再弹出原生白色错误对话框
- 🔔 **通知展示**：系统通知（高优先级），标题含应用名 + 崩溃原因
- 📋 **异常历史记录**：支持查看、导出、分享（文本 / 文件）、清空
- 🏷 **按应用配置模板**：为每个应用单独配置展示方式
- 🔍 **显示过滤**：仅前台 / 仅主进程
- 🌐 **界面语言切换**：点击主界面标题 5 次 中↔英互切
- 📱 **快速设置磁贴**：Quick Settings 快捷开关

## 📄 更多文档

- [安装指南](Installation)
- [功能说明](Features)
- [更新日志](Changelog)

## 🖥 模块信息

- 包名：`io.github.sky.apperrors`
- 模块入口：`io.github.sky.apperrors.hook.HookEntry`
- 当前版本：`v1.14(70)`
- 作用域：`system_server`
- minSdk / targetSdk：`26 / 37`

## 📜 License

**GNU AGPL-3.0** 开源协议。

- Copyright (C) 2017 Fankes Studio
- Copyright (C) 2026 Vstory（Java rework）
