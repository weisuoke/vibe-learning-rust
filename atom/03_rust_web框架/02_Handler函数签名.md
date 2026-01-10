# Handler 函数签名

## 1. 【30字核心】

**Handler 是处理 HTTP 请求的异步函数，通过提取器接收请求数据，返回实现 IntoResponse 的类型作为响应。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Handler 的第一性原理 🎯

#### 1. 最基础的定义

**Handler = 接收请求 → 处理逻辑 → 返回响应 的异步函数**

```rust
async fn handler(请求数据) -> 响应数据
```

仅此而已！没有更基础的了。

#### 2. 为什么需要 Handler？

**核心问题：路由匹配到请求后，具体的业务逻辑写在哪里？**

路由只负责"分发"，真正的工作由 Handler 完成：

```
请求到达 → 路由匹配 → Handler 执行 → 返回响应
              ↑            ↑
           路由系统      业务逻辑
```

Handler 就是 Web 应用的"工人"，每个工人负责处理特定类型的请求。

#### 3. Handler 的三层价值

##### 价值1：业务逻辑载体 💼

Handler 是编写业务代码的地方：

```rust
async fn create_order(
    Json(order): Json<CreateOrder>,
    State(db): State<DbPool>,
) -> Result<Json<Order>, AppError> {
    // 业务逻辑：验证、存储、返回
    let order = db.insert_order(order).await?;
    Ok(Json(order))
}
```

##### 价值2：类型安全的数据提取 🔒

Axum 通过提取器（Extractor）自动解析请求数据：

```rust
async fn handler(
    Path(id): Path<u32>,           // 路径参数
    Query(params): Query<Params>,  // 查询参数
    Json(body): Json<Payload>,     // 请求体
    State(state): State<AppState>, // 共享状态
) -> impl IntoResponse {
    // 所有数据都是强类型，编译时检查
}
```

##### 价值3：灵活的响应构建 📤

Handler 返回任何实现 `IntoResponse` 的类型：

```rust
// 简单字符串
async fn text() -> &'static str { "Hello" }

// JSON
async fn json() -> Json<User> { Json(user) }

// 带状态码
async fn created() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(user))
}

// 完整响应
async fn full() -> Response { Response::builder()... }
```

#### 4. 从第一性原理推导 Handler 设计

**推理链：**
```
1. Web 请求包含多种数据：路径参数、查询参数、请求体、Headers
   ↓
2. 需要一种机制从请求中提取这些数据
   ↓
3. Axum 设计：提取器（Extractor）作为函数参数
   ↓
4. 编译器检查提取器类型，确保类型安全
   ↓
5. Handler 返回值需要能转换为 HTTP 响应
   ↓
6. Axum 设计：IntoResponse trait 统一响应接口
   ↓
7. 结果：类型安全、灵活、符合 Rust 习惯的 Handler 系统
```

#### 5. 一句话总结第一性原理

**Handler 是 Axum 的请求处理单元，通过提取器获取类型安全的输入，返回灵活的响应输出，是业务逻辑的载体。**

---

## 3. 【3个核心概念】

### 核心概念1：提取器（Extractor）📥

**一句话定义：提取器是 Handler 函数的参数，自动从 HTTP 请求中提取并解析数据。**

#### 详细解释

提取器实现了 `FromRequest` 或 `FromRequestParts` trait，Axum 在调用 Handler 前自动执行提取。

**常用提取器**：

| 提取器 | 作用 | 示例 |
|-------|------|------|
| `Path<T>` | 路径参数 | `/users/:id` → `Path(id)` |
| `Query<T>` | 查询参数 | `?page=1` → `Query(params)` |
| `Json<T>` | JSON 请求体 | `{"name":"Alice"}` → `Json(user)` |
| `State<T>` | 共享状态 | 数据库连接池 |
| `Headers` | 请求头 | Authorization 等 |
| `Extension<T>` | 扩展数据 | 中间件注入的数据 |

#### 代码示例

```rust
use axum::{
    extract::{Path, Query, State, Json},
    http::HeaderMap,
};
use serde::Deserialize;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,
    limit: Option<u32>,
}

#[derive(Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

// 多个提取器组合
async fn complex_handler(
    // 路径参数：/users/:user_id/posts/:post_id
    Path((user_id, post_id)): Path<(u32, u32)>,
    // 查询参数：?page=1&limit=10
    Query(pagination): Query<Pagination>,
    // 请求头
    headers: HeaderMap,
    // 共享状态
    State(db): State<DbPool>,
    // JSON 请求体（必须放最后，因为消费 body）
    Json(payload): Json<CreateUser>,
) -> String {
    format!(
        "User: {}, Post: {}, Page: {:?}",
        user_id, post_id, pagination.page
    )
}
```

#### 提取器顺序规则

```rust
// ⚠️ 重要：消费 body 的提取器必须放最后！

// ✅ 正确顺序
async fn handler(
    Path(id): Path<u32>,      // 不消费 body
    Query(q): Query<Params>,  // 不消费 body
    State(s): State<AppState>,// 不消费 body
    Json(body): Json<Data>,   // 消费 body，放最后
) { }

// ❌ 错误顺序
async fn handler(
    Json(body): Json<Data>,   // 消费 body
    Path(id): Path<u32>,      // 编译通过但逻辑可能出错
) { }
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::{Path, Query, State, Json}, http::StatusCode};

// 实际 API 示例：获取用户的订单列表
async fn get_user_orders(
    Path(user_id): Path<u32>,
    Query(params): Query<OrderQuery>,
    State(db): State<DbPool>,
) -> Result<Json<Vec<Order>>, (StatusCode, String)> {
    let orders = db.query_orders(user_id, params)
        .await
        .map_err(|e| (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()))?;

    Ok(Json(orders))
}
```

---

### 核心概念2：IntoResponse - 响应转换 📤

**一句话定义：IntoResponse 是一个 trait，任何实现它的类型都可以作为 Handler 的返回值。**

#### 详细解释

Axum 为常见类型实现了 `IntoResponse`：

| 类型 | 响应效果 |
|-----|---------|
| `&str` / `String` | 200 OK + text/plain |
| `Json<T>` | 200 OK + application/json |
| `StatusCode` | 指定状态码 + 空 body |
| `(StatusCode, T)` | 指定状态码 + body |
| `(StatusCode, Headers, T)` | 状态码 + 自定义头 + body |
| `Result<T, E>` | T 或 E 都需实现 IntoResponse |
| `Response` | 完整控制响应 |

#### 代码示例

```rust
use axum::{
    response::{IntoResponse, Response, Json},
    http::{StatusCode, header},
};

// 1. 简单字符串
async fn text_response() -> &'static str {
    "Hello, World!"
}

// 2. JSON 响应
async fn json_response() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })
}

// 3. 带状态码的响应
async fn created_response() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(User { id: 1, name: "Alice".into() }))
}

// 4. 带自定义头的响应
async fn custom_headers() -> (StatusCode, [(header::HeaderName, &'static str); 1], String) {
    (
        StatusCode::OK,
        [(header::CONTENT_TYPE, "text/plain; charset=utf-8")],
        "Hello".to_string(),
    )
}

// 5. Result 响应
async fn result_response() -> Result<Json<User>, (StatusCode, String)> {
    // Ok 或 Err 都会转换为响应
    Ok(Json(User { id: 1, name: "Alice".into() }))
}

// 6. 完整控制响应
async fn full_response() -> Response {
    Response::builder()
        .status(StatusCode::OK)
        .header("X-Custom-Header", "value")
        .body("Custom body".into())
        .unwrap()
}
```

#### 自定义 IntoResponse

```rust
use axum::{
    response::{IntoResponse, Response},
    http::StatusCode,
    Json,
};

// 自定义错误类型
struct AppError {
    code: String,
    message: String,
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let body = Json(serde_json::json!({
            "error": {
                "code": self.code,
                "message": self.message
            }
        }));

        (StatusCode::INTERNAL_SERVER_ERROR, body).into_response()
    }
}

// 使用自定义错误
async fn handler() -> Result<Json<User>, AppError> {
    Err(AppError {
        code: "USER_NOT_FOUND".into(),
        message: "User does not exist".into(),
    })
}
```

#### 在 Rust Web 开发中的应用

```rust
// 实际项目中的响应模式
use axum::{response::IntoResponse, http::StatusCode, Json};

// API 响应包装器
#[derive(serde::Serialize)]
struct ApiResponse<T> {
    success: bool,
    data: Option<T>,
    error: Option<String>,
}

impl<T: serde::Serialize> ApiResponse<T> {
    fn success(data: T) -> Self {
        Self { success: true, data: Some(data), error: None }
    }

    fn error(msg: impl Into<String>) -> ApiResponse<()> {
        ApiResponse { success: false, data: None, error: Some(msg.into()) }
    }
}

async fn get_user(Path(id): Path<u32>) -> impl IntoResponse {
    match find_user(id).await {
        Some(user) => (StatusCode::OK, Json(ApiResponse::success(user))),
        None => (
            StatusCode::NOT_FOUND,
            Json(ApiResponse::<User>::error("User not found"))
        ),
    }
}
```

---

### 核心概念3：Handler Trait 约束 🔧

**一句话定义：Handler 必须满足特定的 trait 约束：异步函数、参数是提取器、返回值实现 IntoResponse。**

#### 详细解释

Axum 的 Handler 必须满足：

1. **异步函数**：`async fn`
2. **参数约束**：每个参数实现 `FromRequest` 或 `FromRequestParts`
3. **返回值约束**：实现 `IntoResponse`
4. **Send + 'static**：可以跨线程传递

#### 代码示例

```rust
use axum::{
    extract::{Path, State},
    response::IntoResponse,
    Json,
};

// ✅ 有效的 Handler 签名

// 无参数
async fn no_params() -> &'static str {
    "Hello"
}

// 单个提取器
async fn one_extractor(Path(id): Path<u32>) -> String {
    format!("ID: {}", id)
}

// 多个提取器
async fn multi_extractors(
    Path(id): Path<u32>,
    State(db): State<DbPool>,
) -> Json<User> {
    Json(User { id, name: "Alice".into() })
}

// 返回 impl IntoResponse
async fn impl_response() -> impl IntoResponse {
    (StatusCode::OK, "Hello")
}

// 返回 Result
async fn result_handler() -> Result<Json<User>, AppError> {
    Ok(Json(User { id: 1, name: "Alice".into() }))
}

// ❌ 无效的 Handler

// 非异步函数
// fn sync_handler() -> &'static str { "Hello" }  // 错误！

// 参数不是提取器
// async fn bad_param(x: i32) -> String { ... }  // 错误！

// 返回值不实现 IntoResponse
// async fn bad_return() -> Vec<u8> { vec![] }  // 编译错误！
```

#### Handler 函数签名模式

```rust
// 模式1：简单 Handler
async fn simple() -> impl IntoResponse { ... }

// 模式2：带提取器
async fn with_extractors(
    Path(id): Path<u32>,
    Json(body): Json<T>,
) -> impl IntoResponse { ... }

// 模式3：带状态
async fn with_state(
    State(state): State<Arc<AppState>>,
) -> impl IntoResponse { ... }

// 模式4：Result 错误处理
async fn with_result() -> Result<Json<T>, AppError> { ... }

// 模式5：闭包 Handler
let closure_handler = || async { "Hello" };
let closure_with_capture = move || async move {
    format!("Value: {}", captured_value)
};
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{
    extract::{Path, State, Json},
    response::IntoResponse,
    http::StatusCode,
};
use std::sync::Arc;

// 应用状态
struct AppState {
    db: DbPool,
    config: Config,
}

// 标准 CRUD Handler 模式
async fn list_users(
    State(state): State<Arc<AppState>>,
) -> Result<Json<Vec<User>>, AppError> {
    let users = state.db.get_all_users().await?;
    Ok(Json(users))
}

async fn get_user(
    Path(id): Path<u32>,
    State(state): State<Arc<AppState>>,
) -> Result<Json<User>, AppError> {
    let user = state.db.get_user(id).await?
        .ok_or(AppError::NotFound)?;
    Ok(Json(user))
}

async fn create_user(
    State(state): State<Arc<AppState>>,
    Json(payload): Json<CreateUser>,
) -> Result<(StatusCode, Json<User>), AppError> {
    let user = state.db.create_user(payload).await?;
    Ok((StatusCode::CREATED, Json(user)))
}

async fn update_user(
    Path(id): Path<u32>,
    State(state): State<Arc<AppState>>,
    Json(payload): Json<UpdateUser>,
) -> Result<Json<User>, AppError> {
    let user = state.db.update_user(id, payload).await?;
    Ok(Json(user))
}

async fn delete_user(
    Path(id): Path<u32>,
    State(state): State<Arc<AppState>>,
) -> Result<StatusCode, AppError> {
    state.db.delete_user(id).await?;
    Ok(StatusCode::NO_CONTENT)
}
```

---

## 4. 【最小可用】

掌握以下内容，就能编写 Axum Handler：

### 4.1 最简单的 Handler 🎯

```rust
use axum::{routing::get, Router};

// 无参数，返回字符串
async fn hello() -> &'static str {
    "Hello, Axum!"
}

let app = Router::new().route("/", get(hello));
```

### 4.2 常用提取器组合 📥

```rust
use axum::{
    extract::{Path, Query, State, Json},
    routing::{get, post},
    Router,
};
use serde::Deserialize;
use std::sync::Arc;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,
    limit: Option<u32>,
}

#[derive(Deserialize)]
struct CreateItem {
    name: String,
}

struct AppState {
    // 数据库连接等
}

// 路径参数
async fn get_item(Path(id): Path<u32>) -> String {
    format!("Item {}", id)
}

// 查询参数
async fn list_items(Query(params): Query<Pagination>) -> String {
    format!("Page: {:?}", params.page)
}

// JSON 请求体
async fn create_item(Json(payload): Json<CreateItem>) -> String {
    format!("Created: {}", payload.name)
}

// 共享状态
async fn with_state(State(state): State<Arc<AppState>>) -> String {
    "Got state".to_string()
}
```

### 4.3 常用响应模式 📤

```rust
use axum::{response::IntoResponse, http::StatusCode, Json};
use serde::Serialize;

#[derive(Serialize)]
struct User {
    id: u32,
    name: String,
}

// 字符串响应
async fn text() -> &'static str {
    "Hello"
}

// JSON 响应
async fn json() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })
}

// 带状态码
async fn created() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(User { id: 1, name: "Alice".into() }))
}

// 错误处理
async fn with_error() -> Result<Json<User>, (StatusCode, String)> {
    // 成功
    Ok(Json(User { id: 1, name: "Alice".into() }))
    // 失败
    // Err((StatusCode::NOT_FOUND, "User not found".into()))
}
```

### 4.4 完整 CRUD 示例 📝

```rust
use axum::{
    extract::{Path, State, Json},
    routing::{get, post, put, delete},
    http::StatusCode,
    Router,
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;

#[derive(Serialize, Clone)]
struct User {
    id: u32,
    name: String,
}

#[derive(Deserialize)]
struct CreateUser {
    name: String,
}

struct AppState { /* ... */ }

// List
async fn list_users() -> Json<Vec<User>> {
    Json(vec![User { id: 1, name: "Alice".into() }])
}

// Get
async fn get_user(Path(id): Path<u32>) -> Result<Json<User>, StatusCode> {
    Ok(Json(User { id, name: "User".into() }))
}

// Create
async fn create_user(
    Json(payload): Json<CreateUser>,
) -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(User { id: 1, name: payload.name }))
}

// Update
async fn update_user(
    Path(id): Path<u32>,
    Json(payload): Json<CreateUser>,
) -> Json<User> {
    Json(User { id, name: payload.name })
}

// Delete
async fn delete_user(Path(id): Path<u32>) -> StatusCode {
    StatusCode::NO_CONTENT
}

// 路由
fn app() -> Router {
    Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).put(update_user).delete(delete_user))
}
```

### 这些知识足以：

- ✅ 编写各种 Handler 函数
- ✅ 使用常用提取器获取请求数据
- ✅ 返回各种格式的响应
- ✅ 实现完整的 CRUD API

---

## 5. 【1个类比】

用前端开发的概念来理解 Axum Handler：

### 类比1：Handler = Express 路由处理函数 🎨

**相似性**：都是处理 HTTP 请求并返回响应的函数。

```javascript
// Express 路由处理函数
app.get('/users/:id', async (req, res) => {
  const { id } = req.params;           // 从 req 提取参数
  const user = await db.getUser(id);
  res.json(user);                      // 发送响应
});
```

```rust
// Axum Handler
async fn get_user(
    Path(id): Path<u32>,               // 提取器作为参数
    State(db): State<DbPool>,
) -> Json<User> {                      // 返回值就是响应
    let user = db.get_user(id).await;
    Json(user)
}
```

**核心差异**：
- Express：`req` 和 `res` 对象，手动调用 `res.json()`
- Axum：提取器作为参数，返回值自动转换为响应

---

### 类比2：提取器 = req.params / req.query / req.body 📍

**相似性**：都是从请求中获取数据。

```javascript
// Express - 从 req 对象获取
app.post('/users/:id', (req, res) => {
  const { id } = req.params;           // 路径参数
  const { page } = req.query;          // 查询参数
  const { name } = req.body;           // 请求体
});
```

```rust
// Axum - 提取器作为参数
async fn handler(
    Path(id): Path<u32>,               // 路径参数
    Query(params): Query<Pagination>,  // 查询参数
    Json(body): Json<CreateUser>,      // 请求体
) { }
```

**核心差异**：
- Express：运行时从 `req` 对象访问，无类型检查
- Axum：编译时类型检查，自动反序列化

---

### 类比3：IntoResponse = res.json() / res.send() 📤

**相似性**：都是构建 HTTP 响应。

```javascript
// Express - 手动调用响应方法
app.get('/users', (req, res) => {
  res.status(200).json({ users: [] });
  // 或
  res.status(404).send('Not found');
});
```

```rust
// Axum - 返回值自动转换
async fn handler() -> (StatusCode, Json<Response>) {
    (StatusCode::OK, Json(Response { users: vec![] }))
}

// 或
async fn not_found() -> (StatusCode, &'static str) {
    (StatusCode::NOT_FOUND, "Not found")
}
```

**核心差异**：
- Express：调用方法发送响应
- Axum：返回值自动转换为响应

---

### 类比4：State = React Context / Koa ctx.state 🔄

**相似性**：在处理函数间共享状态。

```javascript
// Koa - ctx.state
app.use(async (ctx, next) => {
  ctx.state.db = dbConnection;
  await next();
});

app.use(async (ctx) => {
  const users = await ctx.state.db.getUsers();
  ctx.body = users;
});

// React Context
const DbContext = createContext(null);

function Component() {
  const db = useContext(DbContext);
  // 使用 db
}
```

```rust
// Axum State
async fn handler(
    State(db): State<Arc<DbPool>>,     // 从 State 提取
) -> Json<Vec<User>> {
    let users = db.get_users().await;
    Json(users)
}

// 注入状态
let app = Router::new()
    .route("/users", get(handler))
    .with_state(Arc::new(db_pool));
```

**核心差异**：
- Koa/React：运行时访问，无类型保证
- Axum：编译时检查类型，类型安全

---

### 类比5：async fn = async function 🔀

**相似性**：都是异步函数，可以 await 其他异步操作。

```javascript
// JavaScript async function
async function getUser(id) {
  const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
  return user;
}
```

```rust
// Rust async fn
async fn get_user(Path(id): Path<u32>) -> Json<User> {
    let user = db.query_user(id).await;  // await 数据库查询
    Json(user)
}
```

**核心差异**：
- JavaScript：async 返回 Promise
- Rust：async 返回 Future，需要运行时（tokio）驱动

---

### 类比总结表

| Axum 概念 | 前端类比 | 核心相似点 | 关键差异 |
|----------|---------|----------|---------|
| Handler | Express 路由函数 | 处理请求返回响应 | 返回值即响应 vs 调用方法 |
| Path<T> | req.params | 路径参数 | 编译时类型检查 |
| Query<T> | req.query | 查询参数 | 自动反序列化 |
| Json<T> | req.body | 请求体 | 强类型 JSON |
| State<T> | ctx.state / Context | 共享状态 | 编译时类型安全 |
| IntoResponse | res.json() | 响应构建 | 返回值 vs 方法调用 |
| async fn | async function | 异步处理 | Future vs Promise |

---

## 6. 【反直觉点】

### 误区1："Handler 必须返回具体类型，不能返回 impl IntoResponse" ❌

#### 为什么错？

- `impl IntoResponse` 是完全有效的返回类型
- 允许在同一函数中返回不同类型的响应
- 编译器会自动推断并确保类型安全

#### 为什么人们容易这样错？

- 认为 Rust 需要明确的具体类型
- 不熟悉 `impl Trait` 语法

#### 正确理解：

```rust
use axum::{response::IntoResponse, http::StatusCode, Json};

// ✅ 正确：使用 impl IntoResponse
async fn flexible_response(condition: bool) -> impl IntoResponse {
    if condition {
        (StatusCode::OK, "Success").into_response()
    } else {
        (StatusCode::BAD_REQUEST, Json(Error::new("Failed"))).into_response()
    }
}

// ⚠️ 注意：不同分支返回不同类型时，需要调用 .into_response()
async fn mixed_response() -> impl IntoResponse {
    match some_condition() {
        Ok(data) => Json(data).into_response(),        // Json 类型
        Err(_) => StatusCode::NOT_FOUND.into_response(), // StatusCode 类型
    }
}
```

---

### 误区2："提取器的顺序无所谓" ❌

#### 为什么错？

- 消费 body 的提取器（`Json`, `Form`, `Bytes`）必须放最后
- 请求 body 只能被读取一次
- 顺序错误可能导致运行时错误

#### 为什么人们容易这样错？

- 来自 Express 等框架，习惯从 `req` 对象随时访问任何数据
- 没有意识到 HTTP body 是流式的，只能读一次

#### 正确理解：

```rust
// ✅ 正确顺序：消费 body 的提取器放最后
async fn correct_order(
    Path(id): Path<u32>,              // 不消费 body
    Query(params): Query<Params>,     // 不消费 body
    headers: HeaderMap,               // 不消费 body
    State(state): State<AppState>,    // 不消费 body
    Json(body): Json<Payload>,        // 消费 body，放最后！
) { }

// ⚠️ 记忆技巧：
// 1. 先放 Path、Query、State、Headers 等
// 2. 最后放 Json、Form、Bytes、String 等

// ❌ 错误：两个消费 body 的提取器
async fn wrong(
    Json(json): Json<Data>,           // 消费 body
    body: String,                      // 又要消费 body！运行时失败
) { }
```

---

### 误区3："Handler 的参数数量没有限制" ❌

#### 为什么错？

- Axum 对 Handler 参数数量有限制（默认最多 16 个）
- 超过限制会导致编译错误
- 这是为了保持编译时间合理

#### 为什么人们容易这样错？

- 其他语言/框架没有这个限制
- 初期不会遇到这个问题

#### 正确理解：

```rust
// ❌ 太多参数会编译失败
async fn too_many_params(
    p1: Path<u32>,
    p2: Query<Q1>,
    p3: Query<Q2>,
    // ... 超过 16 个
) { }

// ✅ 解决方案1：合并参数到结构体
#[derive(Deserialize)]
struct CombinedQuery {
    field1: String,
    field2: String,
    // ...
}

async fn combined(Query(params): Query<CombinedQuery>) { }

// ✅ 解决方案2：使用自定义提取器
struct MyExtractor {
    path: u32,
    query: Params,
    // ...
}

#[async_trait]
impl<S> FromRequest<S> for MyExtractor {
    // 实现提取逻辑
}

async fn custom(extractor: MyExtractor) { }
```

---

## 7. 【实战代码】

以下是完整可运行的 Handler 示例：

```rust
use axum::{
    extract::{Path, Query, State, Json},
    response::{IntoResponse, Response},
    routing::{get, post, put, delete},
    http::{StatusCode, header, HeaderMap},
    Router,
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;
use tokio::net::TcpListener;

// ===== 1. 数据结构定义 =====

#[derive(Debug, Clone, Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}

#[derive(Debug, Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

#[derive(Debug, Deserialize)]
struct UpdateUser {
    name: Option<String>,
    email: Option<String>,
}

#[derive(Debug, Deserialize)]
struct Pagination {
    page: Option<u32>,
    limit: Option<u32>,
}

// ===== 2. 自定义错误类型 =====

#[derive(Debug)]
struct AppError {
    code: String,
    message: String,
    status: StatusCode,
}

impl AppError {
    fn not_found(msg: impl Into<String>) -> Self {
        Self {
            code: "NOT_FOUND".into(),
            message: msg.into(),
            status: StatusCode::NOT_FOUND,
        }
    }

    fn bad_request(msg: impl Into<String>) -> Self {
        Self {
            code: "BAD_REQUEST".into(),
            message: msg.into(),
            status: StatusCode::BAD_REQUEST,
        }
    }
}

// 实现 IntoResponse，让 AppError 可以作为返回值
impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let body = serde_json::json!({
            "error": {
                "code": self.code,
                "message": self.message
            }
        });

        (self.status, Json(body)).into_response()
    }
}

// ===== 3. 应用状态 =====

struct AppState {
    users: Mutex<Vec<User>>,
}

impl AppState {
    fn new() -> Self {
        Self {
            users: Mutex::new(vec![
                User { id: 1, name: "Alice".into(), email: "alice@example.com".into() },
                User { id: 2, name: "Bob".into(), email: "bob@example.com".into() },
            ]),
        }
    }
}

// ===== 4. Handler 函数 =====

// 4.1 简单响应
async fn hello() -> &'static str {
    "Hello, Axum Handler!"
}

// 4.2 JSON 响应
async fn health_check() -> Json<serde_json::Value> {
    Json(serde_json::json!({
        "status": "healthy",
        "version": "1.0.0"
    }))
}

// 4.3 带状态码的响应
async fn created_example() -> (StatusCode, Json<User>) {
    (
        StatusCode::CREATED,
        Json(User {
            id: 999,
            name: "New User".into(),
            email: "new@example.com".into(),
        }),
    )
}

// 4.4 获取请求头
async fn echo_headers(headers: HeaderMap) -> String {
    let user_agent = headers
        .get(header::USER_AGENT)
        .and_then(|v| v.to_str().ok())
        .unwrap_or("Unknown");

    format!("Your User-Agent: {}", user_agent)
}

// 4.5 路径参数 + 状态
async fn get_user(
    Path(id): Path<u32>,
    State(state): State<Arc<AppState>>,
) -> Result<Json<User>, AppError> {
    println!("  [Handler] GET /users/{}", id);

    let users = state.users.lock().await;
    users
        .iter()
        .find(|u| u.id == id)
        .cloned()
        .map(Json)
        .ok_or_else(|| AppError::not_found(format!("User {} not found", id)))
}

// 4.6 查询参数
async fn list_users(
    Query(params): Query<Pagination>,
    State(state): State<Arc<AppState>>,
) -> Json<serde_json::Value> {
    println!("  [Handler] GET /users?page={:?}&limit={:?}", params.page, params.limit);

    let page = params.page.unwrap_or(1);
    let limit = params.limit.unwrap_or(10);

    let users = state.users.lock().await;

    Json(serde_json::json!({
        "page": page,
        "limit": limit,
        "total": users.len(),
        "users": *users
    }))
}

// 4.7 JSON 请求体
async fn create_user(
    State(state): State<Arc<AppState>>,
    Json(payload): Json<CreateUser>,  // 消费 body，放最后
) -> Result<(StatusCode, Json<User>), AppError> {
    println!("  [Handler] POST /users - {:?}", payload);

    if payload.name.is_empty() {
        return Err(AppError::bad_request("Name cannot be empty"));
    }

    let mut users = state.users.lock().await;
    let new_id = users.iter().map(|u| u.id).max().unwrap_or(0) + 1;

    let user = User {
        id: new_id,
        name: payload.name,
        email: payload.email,
    };

    users.push(user.clone());

    Ok((StatusCode::CREATED, Json(user)))
}

// 4.8 组合多个提取器
async fn update_user(
    Path(id): Path<u32>,
    State(state): State<Arc<AppState>>,
    Json(payload): Json<UpdateUser>,  // 消费 body，放最后
) -> Result<Json<User>, AppError> {
    println!("  [Handler] PUT /users/{} - {:?}", id, payload);

    let mut users = state.users.lock().await;

    let user = users
        .iter_mut()
        .find(|u| u.id == id)
        .ok_or_else(|| AppError::not_found(format!("User {} not found", id)))?;

    if let Some(name) = payload.name {
        user.name = name;
    }
    if let Some(email) = payload.email {
        user.email = email;
    }

    Ok(Json(user.clone()))
}

// 4.9 返回不同状态码
async fn delete_user(
    Path(id): Path<u32>,
    State(state): State<Arc<AppState>>,
) -> Result<StatusCode, AppError> {
    println!("  [Handler] DELETE /users/{}", id);

    let mut users = state.users.lock().await;
    let original_len = users.len();

    users.retain(|u| u.id != id);

    if users.len() == original_len {
        Err(AppError::not_found(format!("User {} not found", id)))
    } else {
        Ok(StatusCode::NO_CONTENT)
    }
}

// 4.10 impl IntoResponse - 灵活响应
async fn flexible_response(
    Path(format): Path<String>,
) -> impl IntoResponse {
    let user = User {
        id: 1,
        name: "Alice".into(),
        email: "alice@example.com".into(),
    };

    match format.as_str() {
        "json" => Json(user).into_response(),
        "text" => format!("User: {} <{}>", user.name, user.email).into_response(),
        _ => (StatusCode::BAD_REQUEST, "Unknown format").into_response(),
    }
}

// ===== 5. 创建路由 =====

fn create_app(state: Arc<AppState>) -> Router {
    Router::new()
        // 基本示例
        .route("/", get(hello))
        .route("/health", get(health_check))
        .route("/created", get(created_example))
        .route("/headers", get(echo_headers))

        // CRUD 路由
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).put(update_user).delete(delete_user))

        // 灵活响应
        .route("/format/:format", get(flexible_response))

        // 注入状态
        .with_state(state)
}

// ===== 6. 主函数 =====

#[tokio::main]
async fn main() {
    println!("=== Axum Handler 函数签名示例 ===\n");

    let state = Arc::new(AppState::new());
    let app = create_app(state);

    println!("API 端点：");
    println!("  GET    /                - 简单字符串响应");
    println!("  GET    /health          - JSON 响应");
    println!("  GET    /created         - 带状态码的响应");
    println!("  GET    /headers         - 获取请求头");
    println!("  GET    /users           - 查询参数 + 分页");
    println!("  POST   /users           - JSON 请求体");
    println!("  GET    /users/:id       - 路径参数");
    println!("  PUT    /users/:id       - 组合多个提取器");
    println!("  DELETE /users/:id       - 返回状态码");
    println!("  GET    /format/:format  - 灵活响应（json/text）");
    println!();

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
    println!("服务器启动: http://127.0.0.1:3000\n");

    println!("测试命令：");
    println!("  curl http://127.0.0.1:3000/");
    println!("  curl http://127.0.0.1:3000/health");
    println!("  curl http://127.0.0.1:3000/headers");
    println!("  curl 'http://127.0.0.1:3000/users?page=1&limit=5'");
    println!("  curl http://127.0.0.1:3000/users/1");
    println!("  curl -X POST http://127.0.0.1:3000/users -H 'Content-Type: application/json' -d '{{\"name\":\"Charlie\",\"email\":\"charlie@example.com\"}}'");
    println!("  curl http://127.0.0.1:3000/format/json");
    println!("  curl http://127.0.0.1:3000/format/text");

    axum::serve(listener, app).await.unwrap();
}
```

### Cargo.toml 依赖

```toml
[package]
name = "axum-handler-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### 运行输出示例

```
=== Axum Handler 函数签名示例 ===

API 端点：
  GET    /                - 简单字符串响应
  GET    /health          - JSON 响应
  GET    /created         - 带状态码的响应
  GET    /headers         - 获取请求头
  GET    /users           - 查询参数 + 分页
  POST   /users           - JSON 请求体
  GET    /users/:id       - 路径参数
  PUT    /users/:id       - 组合多个提取器
  DELETE /users/:id       - 返回状态码
  GET    /format/:format  - 灵活响应（json/text）

服务器启动: http://127.0.0.1:3000
```

### HTTP 请求测试

```bash
# 简单响应
curl http://127.0.0.1:3000/
# 输出: Hello, Axum Handler!

# JSON 响应
curl http://127.0.0.1:3000/health
# 输出: {"status":"healthy","version":"1.0.0"}

# 获取请求头
curl http://127.0.0.1:3000/headers
# 输出: Your User-Agent: curl/7.68.0

# 查询参数
curl 'http://127.0.0.1:3000/users?page=1&limit=5'
# 输出: {"page":1,"limit":5,"total":2,"users":[...]}

# 路径参数
curl http://127.0.0.1:3000/users/1
# 输出: {"id":1,"name":"Alice","email":"alice@example.com"}

# JSON 请求体
curl -X POST http://127.0.0.1:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Charlie","email":"charlie@example.com"}'
# 输出: {"id":3,"name":"Charlie","email":"charlie@example.com"}

# 灵活响应
curl http://127.0.0.1:3000/format/json
# 输出: {"id":1,"name":"Alice","email":"alice@example.com"}

curl http://127.0.0.1:3000/format/text
# 输出: User: Alice <alice@example.com>
```

---

## 8. 【面试必问】

### 问题1："Axum 的提取器（Extractor）是如何工作的？"

**普通回答（❌ 不出彩）：**
"提取器是从请求中提取数据的工具，比如 Path 提取路径参数，Json 提取请求体。"

**出彩回答（✅ 推荐）：**

> **Axum 提取器是实现了 `FromRequest` 或 `FromRequestParts` trait 的类型，它有三个关键特性：**
>
> 1. **零成本抽象**：
>    - 提取器是编译时确定的，没有运行时反射
>    - 类型检查在编译期完成
>    - 性能与手写代码相当
>
> 2. **组合性**：
>    - 多个提取器可以组合使用
>    - 每个参数就是一个提取器
>    - 顺序很重要：消费 body 的提取器必须放最后
>
> 3. **可扩展性**：
>    - 可以实现自定义提取器
>    - 实现 `FromRequest` 或 `FromRequestParts` trait
>    - 可以封装通用的提取逻辑（如认证）
>
> **两种 trait 的区别**：
> - `FromRequestParts`：不消费请求 body（Path、Query、Headers）
> - `FromRequest`：可能消费 body（Json、Form、Bytes）
>
> **实际应用**：
> ```rust
> // 自定义认证提取器
> struct AuthUser(User);
>
> #[async_trait]
> impl<S> FromRequestParts<S> for AuthUser {
>     async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
>         // 从 Header 提取 token，验证，返回用户
>     }
> }
>
> // 使用
> async fn protected(AuthUser(user): AuthUser) -> String {
>     format!("Hello, {}", user.name)
> }
> ```

**为什么这个回答出彩？**
1. ✅ 解释了三个关键特性
2. ✅ 区分了两种 trait
3. ✅ 给出了自定义提取器的实际例子
4. ✅ 展示了对编译时类型系统的理解

---

### 问题2："IntoResponse trait 是什么？为什么 Axum 要这样设计？"

**普通回答（❌ 不出彩）：**
"IntoResponse 让不同类型都能作为 Handler 的返回值。"

**出彩回答（✅ 推荐）：**

> **IntoResponse 是 Axum 响应系统的核心 trait，设计原则是：**
>
> 1. **统一接口**：
>    - 任何返回类型只需实现 `IntoResponse`
>    - `String`、`Json<T>`、`StatusCode` 都实现了它
>    - Handler 签名只关心返回值能"转换为响应"
>
> 2. **组合响应**：
>    - 元组自动实现 IntoResponse：`(StatusCode, Json<T>)`
>    - 可以组合状态码、headers、body
>    - 最多支持 `(StatusCode, Headers, Body)` 三元组
>
> 3. **错误处理友好**：
>    - `Result<T, E>` 实现了 IntoResponse（T 和 E 都要实现）
>    - 自定义错误类型可以优雅地转换为 HTTP 错误响应
>
> **设计优势**：
> - **编译时安全**：只有实现 IntoResponse 的类型才能作为返回值
> - **灵活性**：`impl IntoResponse` 允许返回不同类型
> - **零开销**：编译器会内联优化
>
> **对比 Express**：
> ```javascript
> // Express - 手动调用方法
> res.status(200).json(data);
>
> // Axum - 返回值自动转换
> async fn handler() -> (StatusCode, Json<Data>) {
>     (StatusCode::OK, Json(data))  // 自动转换
> }
> ```
> Axum 的方式更符合函数式编程风格，Handler 是纯函数（输入 → 输出）。

**为什么这个回答出彩？**
1. ✅ 解释了设计原则
2. ✅ 说明了组合响应的机制
3. ✅ 对比了其他框架
4. ✅ 展示了对函数式编程的理解

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：Handler 是什么？🎯

**一句话：** Handler 是处理 HTTP 请求的异步函数，接收请求数据，返回响应。

**举例：**
```rust
async fn hello() -> &'static str {
    "Hello, World!"
}
```

**应用：** 每个 API 端点都需要一个 Handler 函数来处理请求逻辑。

---

### 卡片2：Handler 签名规则 📐

**一句话：** Handler 必须是 async fn，参数是提取器，返回值实现 IntoResponse。

**举例：**
```rust
// ✅ 有效签名
async fn valid(Path(id): Path<u32>) -> Json<User> { ... }

// ❌ 无效：不是 async
fn invalid() -> String { ... }
```

**应用：** 编译器会检查签名，不符合规则的 Handler 会编译失败。

---

### 卡片3：提取器（Extractor）📥

**一句话：** 提取器是 Handler 参数，自动从 HTTP 请求中提取数据。

**举例：**
```rust
async fn handler(
    Path(id): Path<u32>,      // 路径参数
    Query(q): Query<Params>,  // 查询参数
    Json(body): Json<Data>,   // 请求体
) { }
```

**应用：** 用提取器替代手动解析 request，类型安全且简洁。

---

### 卡片4：常用提取器 🔧

**一句话：** Path、Query、Json、State、Headers 是最常用的五个提取器。

**举例：**
```rust
Path(id)    // /users/:id → id = 123
Query(p)    // ?page=1 → p.page = 1
Json(body)  // {"name":"Alice"} → body.name
State(s)    // 共享状态（数据库连接等）
headers     // HeaderMap
```

**应用：** 掌握这 5 个提取器，能处理 90% 的请求场景。

---

### 卡片5：提取器顺序 ⚠️

**一句话：** 消费 body 的提取器（Json、Form）必须放在参数列表最后。

**举例：**
```rust
// ✅ 正确顺序
async fn ok(Path(id): Path<u32>, Json(b): Json<Data>) { }

// ❌ 错误：Json 不在最后
async fn bad(Json(b): Json<Data>, Path(id): Path<u32>) { }
```

**应用：** 编译可能通过，但运行时会出错。养成好习惯：Json 永远放最后。

---

### 卡片6：IntoResponse 📤

**一句话：** 实现 IntoResponse 的类型都可以作为 Handler 返回值。

**举例：**
```rust
// 这些都可以作为返回值
&str                         // 字符串
Json<T>                      // JSON
StatusCode                   // 状态码
(StatusCode, Json<T>)        // 元组组合
Result<T, E>                 // 结果类型
impl IntoResponse            // 灵活返回
```

**应用：** 不需要手动构建 Response，直接返回数据即可。

---

### 卡片7：带状态码的响应 🏷️

**一句话：** 用元组 `(StatusCode, Body)` 返回带状态码的响应。

**举例：**
```rust
async fn created() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(user))  // 201 Created
}

async fn not_found() -> (StatusCode, &'static str) {
    (StatusCode::NOT_FOUND, "Not found")  // 404
}
```

**应用：** 创建资源返回 201，删除成功返回 204，错误返回 4xx/5xx。

---

### 卡片8：错误处理模式 ❌

**一句话：** 返回 `Result<T, E>`，T 和 E 都实现 IntoResponse。

**举例：**
```rust
async fn handler() -> Result<Json<User>, AppError> {
    let user = find_user().ok_or(AppError::NotFound)?;
    Ok(Json(user))
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        (self.status, Json(self.message)).into_response()
    }
}
```

**应用：** 自定义错误类型统一错误响应格式，配合 `?` 操作符优雅处理。

---

### 卡片9：State 共享状态 🔗

**一句话：** State<T> 提取应用共享状态，如数据库连接池。

**举例：**
```rust
async fn handler(
    State(db): State<Arc<DbPool>>,
) -> Json<Vec<User>> {
    let users = db.get_users().await;
    Json(users)
}

// 注入状态
let app = Router::new()
    .route("/users", get(handler))
    .with_state(Arc::new(db_pool));
```

**应用：** 数据库连接、配置、缓存等都通过 State 共享。

---

### 卡片10：完整 Handler 模式 🚀

**一句话：** 生产级 Handler = 提取器 + 业务逻辑 + Result 错误处理。

**举例：**
```rust
async fn create_user(
    State(db): State<Arc<DbPool>>,
    Json(payload): Json<CreateUser>,
) -> Result<(StatusCode, Json<User>), AppError> {
    // 验证
    payload.validate()?;
    // 业务逻辑
    let user = db.create_user(payload).await?;
    // 响应
    Ok((StatusCode::CREATED, Json(user)))
}
```

**应用：** 这是 Axum Handler 的标准模式，类型安全且易于测试。

---

## 10. 【一句话总结】

**Handler 是 Axum 处理 HTTP 请求的异步函数，通过提取器（Extractor）类型安全地获取请求数据，返回实现 IntoResponse 的类型作为响应，是 Web 应用业务逻辑的载体和 API 端点的核心实现。**

---

## 附录

### 学习检查清单 ✅

完成以下任务，确保掌握 Handler 函数签名：

#### 基础理解
- [ ] 能解释 Handler 的作用
- [ ] 知道 Handler 的签名规则
- [ ] 理解提取器的概念
- [ ] 理解 IntoResponse 的作用

#### 代码实践
- [ ] 能使用 Path、Query、Json 提取器
- [ ] 能返回不同类型的响应
- [ ] 能实现自定义错误类型
- [ ] 知道提取器的顺序规则

#### Web 开发应用
- [ ] 能编写完整的 CRUD Handler
- [ ] 能使用 State 共享应用状态
- [ ] 能优雅处理错误并返回合适的状态码

---

### 下一步学习建议 🎯

1. **JSON 提取与响应**：深入学习 Json<T> 的使用和 Serde 序列化
2. **自定义提取器**：实现 FromRequest/FromRequestParts trait
3. **中间件**：学习 Tower Layer 和中间件机制
4. **错误处理**：构建统一的错误处理系统

---

### 参考资源 📚

- [Axum 官方文档 - Handlers](https://docs.rs/axum/latest/axum/handler/index.html)
- [Axum 官方文档 - Extractors](https://docs.rs/axum/latest/axum/extract/index.html)
- [Axum 官方文档 - Responses](https://docs.rs/axum/latest/axum/response/index.html)
- [Axum GitHub 示例](https://github.com/tokio-rs/axum/tree/main/examples)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 掌握 Handler 函数签名，你已经能编写完整的 Axum API 了！
