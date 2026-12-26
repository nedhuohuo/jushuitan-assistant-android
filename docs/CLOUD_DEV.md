# 云端开发接入指南（Antigravity Remote Agent）

本仓库已内置 Antigravity 云端配置（`.agents/environment.json`）与仓库级约束（`AGENTS.md`）。

## 云端 + 本地协同工作流（推荐）

由于云端 Linux 容器无法直连实体手机（USB ADB），建议采用以下分工：

1. **云端编码与验证（Antigravity Remote Agent）**：
   - 将 `nedhuohuo/jushuitan-assistant-android` 与 `nedhuohuo/jushuitan-assistant-backend` 挂到同一个 Antigravity 云端项目。
   - 在云端完成 M2 / M3 的 Kotlin + Jetpack Compose 编码、单元测试（`./gradlew testDebugUnitTest`）与 Debug APK 构建（`./gradlew assembleDebug`）。
   - 如云端容器缺少 Android SDK，首次进入会话时执行 `/env-setup` 配置 JDK 17 + Android Command-Line Tools。
2. **本地真机 / 模拟器验收**：
   - 在本机 `git pull` 拉取云端提交的分支/代码，用 Android Studio 或本地模拟器安装调试 UI 手感与实际接口联调。
3. **安全提醒**：
   - Release 签名用的 `.jks` / `.keystore` 和 `keystore.properties` 已加入 `.gitignore`，切勿上传到 GitHub 或写入云端启动脚本。
