# AGENTS.md — jushuitan-assistant-android

在修改或新增任何代码前，请先阅读：
- `docs/PRD.md` — 安卓端页面范围、角色可见性与交互边界
- `docs/ARCHITECTURE.md` — 包结构、UDF 状态管理、鉴权刷新与编码约束
- `docs/API_CONTRACT.md` — 后端 REST API 唯一契约

## 强约束规则

1. **严格守住极简范围**：
   - 不做商品/库存编辑、不做摄像头扫码、不做系统 Push 推送。
   - 货源口径严格遵循后端返回（`available = qty - order_lock`，`available > 0` 为有货）。
2. **代码可读性与架构规范**：
   - 所有 `UiState`、领域模型和 DTO 必须放在独立数据模型文件中，**禁止嵌套在 ViewModel 内部**。
   - **禁止**在方法内部定义 Kotlin 局部嵌套函数（local `fun`）；提取为 `private` 方法或直接内联。
   - 禁止使用 `!!` 强解包导致崩溃；网络/业务异常统一映射为受控 UI 状态。
   - 方法命名直达业务意图（如 `loadOrders`、`refreshSkuStock`、`releaseOrder`、`markOrderException`）。
3. **写操作安全**：
   - 审核放行、转异常、取消订单等写操作必须做提交互斥防连点，并按 `docs/PRD.md` 提供二次确认弹窗（含缺货订单放行时的醒目红色警示）。
   - 严禁把签名 keystore、密码或线上服务器凭证提交到仓库。

## 常用验证命令（M2 初始化 Gradle 后生效）

```bash
./gradlew testDebugUnitTest
./gradlew assembleDebug
```
