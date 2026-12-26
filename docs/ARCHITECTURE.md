# 安卓端系统架构与框架设计（ARCHITECTURE）

本文档定义 `jushuitan-assistant-android` 的模块化结构、状态管理、网络鉴权与代码可读性规范。

---

## 1. 技术选型与架构模式

- **UI 框架**：Jetpack Compose + Material 3 + Navigation Compose（单 Activity 架构）
- **架构风格**：**务实分层（UI → Domain/Model → Data）+ 单向数据流（UDF / `StateFlow`）**
  - 不为简单 CRUD 硬造多余的 Single-Method UseCase 壳子；仅在跨仓库聚合或复杂业务规则处提炼 Domain 逻辑。
- **依赖注入**：Hilt
- **网络与序列化**：OkHttp 4 + Retrofit 2 + `kotlinx.serialization`（零反射、类型安全）
- **本地安全存储**：`EncryptedSharedPreferences`（存储 JWT Access/Refresh Token）+ `DataStore`（存储服务器 Base URL 与轻量偏好）

---

## 2. 包与目录结构

按 **core（基础设施） + feature（按业务域内聚）** 组织代码，避免按技术后缀把文件拆散在全项目：

```text
app/src/main/java/com/nedhuohuo/jushuitan/
├── JushuitanApp.kt                     # @HiltAndroidApp 入口
├── MainActivity.kt                     # 单 Activity，承载 RootNavHost
├── core/
│   ├── model/                          # 独立公共业务模型（UserRole, ApiError, PagedResult）
│   ├── network/
│   │   ├── ApiService.kt               # Retrofit 接口定义（严格对齐 API_CONTRACT.md）
│   │   ├── DynamicBaseUrlInterceptor.kt# 支持登录后按配置的服务器地址路由
│   │   ├── AuthInterceptor.kt          # 自动注入 Authorization: Bearer <token>
│   │   ├── TokenAuthenticator.kt       # 401 时串行同步刷新 refresh_token，失败则发登出事件
│   │   ├── ApiErrorParser.kt           # 统一解析 {code, message, detail}
│   │   └── dto/                        # 独立网络 DTO 文件（AuthDtos, SupplyDtos, OrderDtos, AdminDtos）
│   ├── storage/
│   │   ├── SessionStore.kt             # 加密持久化 access_token / refresh_token / 当前用户角色
│   │   └── ServerConfigStore.kt        # 服务器地址配置
│   ├── di/
│   │   └── NetworkModule.kt            # Hilt 提供 OkHttp / Retrofit / Repository
│   └── ui/
│       ├── theme/                      # Material 3 色彩、字体、主题（明确定义有货绿/低库存黄/缺货红）
│       └── components/                 # 复用组件：StockStatusBadge, OrderStatusBadge, StatePlaceholder, ConfirmDialog
└── feature/
    ├── auth/
    │   ├── AuthRepository.kt
    │   ├── LoginUiState.kt             # 独立数据模型文件（不嵌套进 ViewModel）
    │   ├── LoginViewModel.kt
    │   └── LoginScreen.kt
    ├── dashboard/
    │   ├── DashboardRepository.kt
    │   ├── DashboardUiState.kt
    │   ├── DashboardViewModel.kt
    │   └── DashboardScreen.kt
    ├── supply/
    │   ├── SupplyRepository.kt
    │   ├── SupplyModels.kt
    │   ├── SupplyUiState.kt
    │   ├── SupplyViewModel.kt
    │   ├── SupplyScreen.kt
    │   └── SkuDetailScreen.kt
    ├── orders/
    │   ├── OrderRepository.kt
    │   ├── OrderModels.kt
    │   ├── OrdersUiState.kt
    │   ├── OrderDetailUiState.kt
    │   ├── OrdersViewModel.kt
    │   ├── OrderDetailViewModel.kt
    │   ├── OrdersScreen.kt
    │   └── OrderDetailScreen.kt
    └── profile/
        ├── AdminRepository.kt
        ├── ProfileUiState.kt
        ├── ProfileViewModel.kt
        ├── ProfileScreen.kt
        ├── AuditLogsScreen.kt
        ├── AdminSettingsScreen.kt
        └── UserManageScreen.kt
```

---

## 3. 关键设计细节

### 3.1 鉴权与 Token 自动刷新链路
- `AuthInterceptor` 为所有业务请求附加 `Authorization: Bearer <accessToken>`。
- 当后端返回 `401 UNAUTHORIZED` 时，`TokenAuthenticator` 使用 `Mutex`/同步锁确保并发请求只触发一次 `/api/v1/auth/refresh`：
  - 刷新成功 → 更新 `SessionStore` 并自动重放原请求；
  - 刷新失败（Refresh Token 过期或被管理员禁用）→ 清空本地会话，向全局 `SessionEventBus` 发送 `SessionExpired` 事件，RootNavHost 立即清栈跳转至 `LoginScreen`。

### 3.2 统一结果封装与写操作防误触
- Repository 对外统一返回 `AppResult<T>`（`Success(data)` / `Failure(code, message)`），严禁吞掉后端业务错误或静默返回空列表掩盖失败。
- 所有订单写操作（放行、转异常、改备注、切仓、改快递、取消）在 `OrderDetailUiState` 中由 `isSubmitting: Boolean` 统一互斥锁定，防止弱网下连点重复提交。
- 写操作成功后直接采用后端返回的最新 `OrderDetail` 更新当前页面状态，并通知列表页标记待刷新，保证详情页与列表页状态一致。

### 3.3 编码与可读性约束
- **数据类独立成文件**：所有 `UiState`、领域模型和 DTO 放在独立文件中，不嵌套在 ViewModel 内部。
- **禁止局部嵌套函数**：不在方法内部定义 Kotlin local `fun`；辅助方法提取为 `private` 类方法或直接内联。
- **命名直达业务意图**：优先使用 `loadOrders`、`refreshSkuStock`、`releaseOrder`、`markOrderException`、`updateOrderWarehouse` 等具体动词，避免泛化命名。
- **不崩溃降级**：对网络异常、非法输入、空列表均走受控 UI 态展示，严禁在业务代码中使用 `!!` 强解包导致 App 闪退。
