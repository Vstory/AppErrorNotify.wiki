# AppErrorNotify（异常通知）

> **Android 崩溃跟踪 LSPosed 模块（通知版）**

拦截应用崩溃，以 **系统通知** 方式展示异常，并记录历史、导出分享、按应用配置。基于现代 **libxposed API 102** 实现。

## 📦 快速上手

1. **下载安装**：从 [GitHub Releases](https://github.com/Vstory/AppErrorNotify/releases) 下载**正式版**安装；想提前试未验证的新代码用 [CI Build 测试版](https://github.com/Vstory/AppErrorNotify/releases/tag/ci)
2. **启用模块**：在 LSPosed 中勾选本模块
3. **勾选作用域**：选中 **system_server**（系统框架进程）
4. **重启**：重启系统（或重启 `system_server`）使模块生效
5. **触发验证**：让任意应用崩溃 → 收到崩溃通知

## ✨ 核心特性

- 🛡 **崩溃拦截**：不再弹出原生白色错误对话框
- 🔔 **通知展示**：系统通知（高优先级），标题含应用名 + 崩溃原因
- 📋 **崩溃记录**：折叠聚合、只看此应用、查看 / 导出 / 分享 / 清空
- 🧾 **崩溃详情**：含「崩溃页面」（前台崩在哪页 / 后台）、堆栈一键复制分享
- 📊 **统计报告**：卡片式概览（崩溃次数 / 应用总数 / 涉及应用 / 崩溃率 / 最多的应用与类型）
- 🏷 **按应用配置模板**：为每个应用单独配置展示方式（通知 / Toast / 静默）
- 🔍 **显示过滤**：仅前台 / 仅主进程
- 🛡 **崩溃风暴熔断**：同一应用短时间反复崩溃时自动强制停止，限制反复崩溃
- 🌐 **界面语言切换**：点击主界面标题 5 次 中↔英互切
- 📱 **快速设置磁贴**：Quick Settings 快捷开关

## 📄 更多文档

- [安装指南](Installation)
- [功能说明](Features)
- [更新日志](Changelog)

## 🖥 模块信息

- 包名：`io.github.vstory.apperrors`
- 模块入口：`io.github.vstory.apperrors.hook.HookEntry`
- 当前版本：`v1.18(81)`
- 作用域：`system_server`
- minSdk / targetSdk：`26 / 37`
- 官方模块页：[modules.lsposed.org](https://modules.lsposed.org/module/io.github.vstory.apperrors) ｜ [Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo/io.github.vstory.apperrors)

## 📜 License

**GNU AGPL-3.0** 开源协议。

- Copyright (C) 2017 Fankes Studio
- Copyright (C) 2026 Vstory（Java rework）
