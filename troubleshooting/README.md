# 调试/排障工作区

> 归属：调试排障工程师。环境搭建指南、真机调试步骤、疑难案例库。
> 提示词见 `.codebuddy/agents/调试排障.md`。

## 文档索引

### 环境与工具

- [Android 真机调试（macOS）](android_debug.md) —— Tauri 2.x 移动端环境搭建、JDK/NDK/SDK 配置、USB 调试、日志抓取（Intel macOS 视角）
- [Android 真机调试（Windows）](android-debug-windows.md) —— Windows 开发机视角：符号链接权限、gradle 重编丢 dev 上下文、手动 dev/debug 打包流程

### 案例库

- [案例库](cases/) —— 疑难杂症排查记录（现象 → 定位 → 根因 → 修复），按问题类型持续积累

## 使用说明

- **案例沉淀**：每次排查完一个疑难问题，在 `cases/` 下新建一篇，按模板填写现象、定位过程、根因、修复方案；
- **环境文档**：平台级调试环境搭建步骤放在本层（如 `android_debug.md`），数量超过 3 篇时考虑建 `setup/` 子目录；
- **目标**：让下一次同类问题有据可循，而不是每次都从零排查。
