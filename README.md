# jushuitan-assistant-android

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

聚水潭分销助手原生安卓客户端：面向**聚水潭 ERP 分销端**内部小团队的极简移动端工作台，支持随时查货源库存、核对待审订单、一键放行推给上游供销商、拦截异常单与追踪供销商发货超时。

- 配套后端服务仓库（含只读 MCP Server）：[nedhuohuo/jushuitan-assistant-backend](https://github.com/nedhuohuo/jushuitan-assistant-backend)

## 核心功能

- **工作台**：一眼查看待审核单数、异常单数、供销商超时未发数、缺货 SKU 数及数据同步时间。
- **查货源**：按 SKU 编码、款号、商品名、条码文本搜索；按 `available = qty - order_lock > 0` 清晰区分有货/低库存/无货，并支持单条实时校准与占用订单追踪。
- **分销审单推单**：待审单内每个 SKU 实时标注有货/缺货状态；支持一键放行推单（打放行标签联动聚水潭 ERP 自动审单）、转异常拦截、改卖家备注、切供销仓、改快递与取消订单，高危及缺货放行强制二次确认。
- **供销商超时跟单**：筛选 `WaitOuterSent` 超时未发订单，及时催促上游供销商。
- **轻量权限与管理**：按 `viewer` / `operator` / `admin` 动态控制操作入口；管理员可在手机端查看操作审计日志、管理成员、触发同步与调整阈值。

## 技术栈

- Kotlin · Jetpack Compose · Material 3 · Navigation Compose
- Coroutines & StateFlow · Retrofit · OkHttp · Kotlinx Serialization
- Hilt（依赖注入）· DataStore / EncryptedSharedPreferences
- Min SDK 26（Android 8.0+）

## 项目文档

- [安卓端产品需求文档 (PRD)](./docs/PRD.md)
- [安卓端架构与框架设计 (ARCHITECTURE)](./docs/ARCHITECTURE.md)
- [后端 REST API 契约参考 (API_CONTRACT)](./docs/API_CONTRACT.md)

## 当前状态

目前处于**需求与架构设计定稿阶段**，待后端 M1 完成后按 M2 / M3 里程碑构建完整安卓工程。

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
