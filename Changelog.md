# 更新日志

> 版本号格式：`v{主}.{次}({code})`，下载最新版请到 [GitHub Releases](https://github.com/Vstory/AppErrorNotify/releases)。

## v1.14(70) — 最新

- 🔧 **主界面按交互模式分卡规范化**：偏好设置（纯开关）/ 功能管理（纯入口行）
- 🏷 开关标题「启用应用配置模板」→「应用配置模板」
- 🐛 **修复**：调试日志页 / 日志页标题栏与状态栏重叠（Android 15+ edge-to-edge）
- 📝 **debug 日志**：[DEBUG] 标签化 + 热重载日志整合 + 开关失效根治
- 🏷 **框架日志标签**改 AppErrorNotify
- 🌐 **热重载后异常历史记录列表**显示根治

## v1.13(69)

- 版本号提升至 v1.13(69)

## v1.12(68)

- 文档目录 dev-guide 改为 dev-project
- 同步 .gitignore / build.sh

## v1.11(66)

- 包名迁移后首发（从 `io.github.sky.apperrors` 同名包正式发布）
- 版本号升级到 v1.11(66)

## v1.10(65)

- 主界面「通知『忽略』按钮行为」配置
- 支持自定义忽略按钮行为

## v1.9(64)

- 异常详情信息卡新增包名 / 版本字段
- 点击复制「标签+值」

## v1.9(62)

- 主界面激活卡对齐 LSPosed 概览页
- 状态圆环勾选
- 版本显示 versionCode

---

### 更早演变（开发记录关键节点）

- **应用改名 AppErrorNotify**（原 AppErrorsTracking）
- **彻底移除弹窗能力 → 纯通知版**
- **主界面全面对齐 LSPosed 概览页 Material3 风格**

> 完整开发细节见项目知识库「dev-guide/项目开发记录/com.fankes.apperrorstracking.md」。
