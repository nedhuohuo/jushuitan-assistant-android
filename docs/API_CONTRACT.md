# 后端 REST API 契约参考（API_CONTRACT）

> 本文件与 `jushuitan-assistant-backend/docs/API_CONTRACT.md` 保持同步，作为安卓端 `ApiService` 与 DTO 定义的唯一依据。

---

## 1. 通用约定

- **Base Path**：`/api/v1`
- **Content-Type**：`application/json; charset=utf-8`
- **鉴权头**：`Authorization: Bearer <access_token>`（除 `/healthz`、`/api/v1/auth/login`、`/api/v1/auth/refresh`）
- **统一错误体**：
  ```json
  {
    "code": "ORDER_ALREADY_RELEASED",
    "message": "该订单已打上放行标签，无需重复操作",
    "detail": null
  }
  ```
- **通用分页响应**：
  ```json
  {
    "items": [],
    "page": 1,
    "page_size": 20,
    "total": 128,
    "has_more": true
  }
  ```

---

## 2. 接口清单

### 认证 (`/api/v1/auth`)
- `POST /api/v1/auth/login` — 登录，返回 `access_token`、`refresh_token`、`user`
- `POST /api/v1/auth/refresh` — 刷新 `access_token`
- `GET /api/v1/auth/me` — 当前用户信息与角色
- `POST /api/v1/auth/change-password` — 修改密码

### 工作台 (`/api/v1/dashboard`)
- `GET /api/v1/dashboard` — 返回待审数、异常数、超时未发数、缺货 SKU 数、同步时间与聚水潭 Token 剩余天数

### 货源查询 (`/api/v1/supply`)
- `GET /api/v1/supply/skus?keyword=&stock_status=all|in_stock|low_stock|out_of_stock&page=1&page_size=20`
- `GET /api/v1/supply/skus/{sku_id}` — SKU 详情 + 关联未发订单
- `POST /api/v1/supply/skus/{sku_id}/refresh` — 单条实时回源校准库存

> 货源口径：`available = qty - order_lock`，`available > 0` 为有货（`in_stock = true`），不计虚拟库存和采购在途。

### 订单查询与审单推单 (`/api/v1/orders`)
- `GET /api/v1/orders?status=WaitConfirm|Question|WaitOuterSent|Sent&keyword=&only_overdue=false&only_shortage=false&page=1&page_size=20`
- `GET /api/v1/orders/{o_id}` — 订单详情（含逐行 SKU 实时货源核验）
- `POST /api/v1/orders/{o_id}/refresh` — 实时回源刷新单笔订单
- `POST /api/v1/orders/{o_id}/release` — 审核放行推单（`operator+`，Body：`{"remark": "..."}` 可选）
- `POST /api/v1/orders/{o_id}/exception` — 转异常拦截（`operator+`，Body：`{"reason": "..."}`）
- `POST /api/v1/orders/{o_id}/remark` — 修改卖家备注（`operator+`，Body：`{"remark": "..."}`）
- `POST /api/v1/orders/{o_id}/warehouse` — 切换发货仓（`operator+`，Body：`{"wms_co_id": 10023}`）
- `POST /api/v1/orders/{o_id}/logistics` — 修改快递（`operator+`，Body：`{"lc_id": "SF"}`）
- `POST /api/v1/orders/{o_id}/cancel` — 取消订单（`operator+`，Body：`{"reason": "..."}`）

### 档案与管理 (`/api/v1/archives`, `/api/v1/admin`)
- `GET /api/v1/archives/warehouses` — 仓库/分仓列表
- `GET /api/v1/archives/logistics` — 物流公司列表
- `GET /api/v1/archives/suppliers` — 上游供销商列表
- `GET /api/v1/admin/settings` / `PUT /api/v1/admin/settings` — 读写系统配置（`admin`）
- `POST /api/v1/admin/sync` — 手动触发同步（`admin`）
- `POST /api/v1/admin/jst-token/refresh` — 手动刷新聚水潭 Token（`admin`）
- `GET /api/v1/admin/audit-logs` — 操作审计日志（`operator` 仅本人，`admin` 全员）
- `GET /api/v1/admin/users` / `POST /api/v1/admin/users` / `PATCH /api/v1/admin/users/{user_id}` — 内部成员管理（`admin`）
