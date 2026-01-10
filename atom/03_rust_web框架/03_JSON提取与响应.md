# JSON 提取与响应

## 1. 【30字核心】

**Json<T> 是 Axum 处理 JSON 数据的双向工具：作为提取器反序列化请求体，作为响应包装器序列化返回数据。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### JSON 提取与响应的第一性原理 🎯

#### 1. 最基础的定义

**JSON 交互 = 字符串 ↔ Rust 结构体 的双向转换**

```
请求：JSON 字符串 → 反序列化 → Rust 结构体
响应：Rust 结构体 → 序列化 → JSON 字符串
```

仅此而已！没有更基础的了。

#### 2. 为什么需要 JSON？

**核心问题：前后端、服务间如何交换结构化数据？**

- HTTP 传输的是文本/字节流
- 应用程序使用结构化数据（结构体、对象）
- 需要一种通用的数据交换格式

**JSON 的优势**：
- 人类可读
- 语言无关
- 轻量级
- 已成为 Web API 的事实标准

#### 3. JSON 处理的三层价值

##### 价值1：类型安全的数据交换 🔒

Rust + Serde 提供编译时的类型检查：

```rust
#[derive(Deserialize)]
struct CreateUser {
    name: String,      // 必须是字符串
    age: u32,          // 必须是正整数
    email: String,
}

// 如果 JSON 不符合结构，自动返回 400 错误
async fn create_user(Json(user): Json<CreateUser>) { }
```

##### 价值2：自动序列化/反序列化 ⚡

Serde derive 宏自动生成转换代码：

```rust
#[derive(Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
}

// 反序列化：{"id":1,"name":"Alice"} → User { id: 1, name: "Alice" }
// 序列化：User { id: 1, name: "Alice" } → {"id":1,"name":"Alice"}
```

##### 价值3：错误处理内置 ❌

JSON 解析失败自动返回友好的错误响应：

```rust
// 请求：{"name": "Alice", "age": "not_a_number"}
// 响应：400 Bad Request + 错误信息

// Axum 自动处理：
// - Content-Type 检查
// - JSON 语法验证
// - 类型匹配验证
```

#### 4. 从第一性原理推导 Axum JSON 设计

**推理链：**
```
1. Web API 需要接收和返回 JSON 数据
   ↓
2. JSON 是文本，Rust 使用结构体
   ↓
3. 需要序列化（Serialize）和反序列化（Deserialize）
   ↓
4. Serde 库提供高效的序列化框架
   ↓
5. Axum 封装 Json<T> 类型，集成 Serde
   ↓
6. Json<T> 既是提取器（从请求解析），也是响应包装器（序列化返回）
   ↓
7. 结果：类型安全、高性能、符合人体工程学的 JSON 处理
```

#### 5. 一句话总结第一性原理

**JSON 提取与响应是 Rust 结构体与 JSON 字符串的双向转换，Axum 通过 `Json<T>` 和 Serde 提供类型安全、零样板代码的数据交换机制。**

---

## 3. 【3个核心概念】

### 核心概念1：Serde 序列化框架 📦

**一句话定义：Serde 是 Rust 的序列化/反序列化框架，通过 derive 宏自动生成转换代码。**

#### 详细解释

Serde（**Ser**ialize + **De**serialize）是 Rust 生态中最流行的序列化库：

- **Serialize**：Rust 数据 → 其他格式（JSON、YAML、TOML 等）
- **Deserialize**：其他格式 → Rust 数据

#### 代码示例

```rust
use serde::{Serialize, Deserialize};

// 使用 derive 宏自动实现
#[derive(Serialize, Deserialize, Debug)]
struct User {
    id: u32,
    name: String,
    email: String,
    #[serde(default)]  // 如果缺失使用默认值
    active: bool,
}

// 序列化
let user = User {
    id: 1,
    name: "Alice".into(),
    email: "alice@example.com".into(),
    active: true,
};

let json_string = serde_json::to_string(&user).unwrap();
// {"id":1,"name":"Alice","email":"alice@example.com","active":true}

// 反序列化
let json = r#"{"id":1,"name":"Alice","email":"alice@example.com"}"#;
let user: User = serde_json::from_str(json).unwrap();
```

#### Serde 属性

```rust
#[derive(Serialize, Deserialize)]
struct ApiResponse {
    // 重命名字段
    #[serde(rename = "userId")]
    user_id: u32,

    // 序列化时跳过 None 值
    #[serde(skip_serializing_if = "Option::is_none")]
    bio: Option<String>,

    // 默认值
    #[serde(default)]
    active: bool,

    // 扁平化嵌套结构
    #[serde(flatten)]
    metadata: Metadata,

    // 自定义序列化
    #[serde(serialize_with = "serialize_date")]
    created_at: DateTime,
}

// 重命名所有字段为 camelCase
#[derive(Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
struct CamelCaseStruct {
    user_name: String,  // 序列化为 "userName"
    email_address: String,  // 序列化为 "emailAddress"
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::Json;
use serde::{Serialize, Deserialize};

// API 请求结构
#[derive(Deserialize)]
#[serde(rename_all = "camelCase")]
struct CreateUserRequest {
    user_name: String,
    email_address: String,
    #[serde(default)]
    is_admin: bool,
}

// API 响应结构
#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct UserResponse {
    id: u32,
    user_name: String,
    email_address: String,
    created_at: String,
}

async fn create_user(
    Json(req): Json<CreateUserRequest>,
) -> Json<UserResponse> {
    Json(UserResponse {
        id: 1,
        user_name: req.user_name,
        email_address: req.email_address,
        created_at: "2024-01-01T00:00:00Z".into(),
    })
}
```

---

### 核心概念2：Json<T> 提取器 📥

**一句话定义：Json<T> 作为提取器时，自动将请求体反序列化为类型 T。**

#### 详细解释

当 `Json<T>` 用作 Handler 参数时：

1. 检查 `Content-Type: application/json`
2. 读取请求体
3. 使用 Serde 反序列化为 T
4. 如果任何步骤失败，返回 400 Bad Request

#### 代码示例

```rust
use axum::{extract::Json, routing::post, Router};
use serde::Deserialize;

// 定义请求体结构
#[derive(Deserialize)]
struct CreatePost {
    title: String,
    content: String,
    #[serde(default)]
    published: bool,
}

// 使用 Json 提取器
async fn create_post(
    Json(payload): Json<CreatePost>,  // 自动反序列化
) -> String {
    format!("Created post: {}", payload.title)
}

let app = Router::new()
    .route("/posts", post(create_post));
```

#### 错误处理

```rust
use axum::{
    extract::{Json, rejection::JsonRejection},
    response::IntoResponse,
    http::StatusCode,
};

// 方式1：使用 Result 处理解析错误
async fn create_user_v1(
    payload: Result<Json<CreateUser>, JsonRejection>,
) -> impl IntoResponse {
    match payload {
        Ok(Json(user)) => {
            (StatusCode::CREATED, Json(user)).into_response()
        }
        Err(rejection) => {
            // 自定义错误响应
            let error = serde_json::json!({
                "error": "Invalid JSON",
                "details": rejection.to_string()
            });
            (StatusCode::BAD_REQUEST, Json(error)).into_response()
        }
    }
}

// 方式2：配置全局错误处理（推荐）
use axum::extract::rejection::JsonRejection;

async fn json_error_handler(rejection: JsonRejection) -> impl IntoResponse {
    let (status, message) = match &rejection {
        JsonRejection::JsonDataError(err) => {
            (StatusCode::BAD_REQUEST, err.to_string())
        }
        JsonRejection::JsonSyntaxError(err) => {
            (StatusCode::BAD_REQUEST, err.to_string())
        }
        JsonRejection::MissingJsonContentType(err) => {
            (StatusCode::UNSUPPORTED_MEDIA_TYPE, err.to_string())
        }
        _ => (StatusCode::BAD_REQUEST, "Unknown error".into()),
    };

    (status, Json(serde_json::json!({ "error": message })))
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::Json, http::StatusCode};
use serde::Deserialize;

// 嵌套结构
#[derive(Deserialize)]
struct CreateOrderRequest {
    customer_id: u32,
    items: Vec<OrderItem>,
    shipping_address: Address,
}

#[derive(Deserialize)]
struct OrderItem {
    product_id: u32,
    quantity: u32,
}

#[derive(Deserialize)]
struct Address {
    street: String,
    city: String,
    country: String,
}

async fn create_order(
    Json(order): Json<CreateOrderRequest>,
) -> Result<(StatusCode, Json<Order>), (StatusCode, String)> {
    // 验证
    if order.items.is_empty() {
        return Err((StatusCode::BAD_REQUEST, "Order must have items".into()));
    }

    // 处理订单...
    let created_order = process_order(order).await?;

    Ok((StatusCode::CREATED, Json(created_order)))
}
```

---

### 核心概念3：Json<T> 响应包装器 📤

**一句话定义：Json<T> 作为返回值时，自动将类型 T 序列化为 JSON 响应。**

#### 详细解释

当 `Json<T>` 用作返回值时：

1. 使用 Serde 序列化 T
2. 设置 `Content-Type: application/json`
3. 返回 200 OK（默认）

#### 代码示例

```rust
use axum::{routing::get, Json, Router};
use serde::Serialize;

// 响应结构
#[derive(Serialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}

// 返回单个对象
async fn get_user() -> Json<User> {
    Json(User {
        id: 1,
        name: "Alice".into(),
        email: "alice@example.com".into(),
    })
}

// 返回数组
async fn list_users() -> Json<Vec<User>> {
    Json(vec![
        User { id: 1, name: "Alice".into(), email: "alice@example.com".into() },
        User { id: 2, name: "Bob".into(), email: "bob@example.com".into() },
    ])
}

// 返回动态 JSON
async fn dynamic_json() -> Json<serde_json::Value> {
    Json(serde_json::json!({
        "status": "ok",
        "data": {
            "count": 42,
            "items": ["a", "b", "c"]
        }
    }))
}
```

#### 带状态码的 JSON 响应

```rust
use axum::{http::StatusCode, Json};

// 创建成功 - 201
async fn create_resource() -> (StatusCode, Json<Resource>) {
    (StatusCode::CREATED, Json(Resource { id: 1 }))
}

// 无内容 - 204（不能用 Json）
async fn delete_resource() -> StatusCode {
    StatusCode::NO_CONTENT
}

// 错误响应 - 4xx/5xx
async fn error_response() -> (StatusCode, Json<ErrorResponse>) {
    (
        StatusCode::NOT_FOUND,
        Json(ErrorResponse {
            code: "NOT_FOUND".into(),
            message: "Resource not found".into(),
        }),
    )
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{http::StatusCode, Json};
use serde::Serialize;

// 统一 API 响应格式
#[derive(Serialize)]
struct ApiResponse<T: Serialize> {
    success: bool,
    data: Option<T>,
    error: Option<ApiError>,
}

#[derive(Serialize)]
struct ApiError {
    code: String,
    message: String,
}

impl<T: Serialize> ApiResponse<T> {
    fn success(data: T) -> Json<Self> {
        Json(Self {
            success: true,
            data: Some(data),
            error: None,
        })
    }

    fn error(code: impl Into<String>, message: impl Into<String>) -> (StatusCode, Json<ApiResponse<()>>) {
        (
            StatusCode::BAD_REQUEST,
            Json(ApiResponse {
                success: false,
                data: None,
                error: Some(ApiError {
                    code: code.into(),
                    message: message.into(),
                }),
            }),
        )
    }
}

// 使用统一响应
async fn get_user(Path(id): Path<u32>) -> impl IntoResponse {
    match find_user(id).await {
        Some(user) => ApiResponse::success(user).into_response(),
        None => ApiResponse::<User>::error("NOT_FOUND", "User not found").into_response(),
    }
}
```

---

## 4. 【最小可用】

掌握以下内容，就能处理 Axum 中的 JSON 数据：

### 4.1 定义数据结构 📝

```rust
use serde::{Serialize, Deserialize};

// 请求结构 - 只需 Deserialize
#[derive(Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

// 响应结构 - 只需 Serialize
#[derive(Serialize)]
struct UserResponse {
    id: u32,
    name: String,
}

// 双向使用 - 需要两个
#[derive(Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}
```

### 4.2 接收 JSON 请求 📥

```rust
use axum::{extract::Json, routing::post, Router};

async fn create_user(
    Json(payload): Json<CreateUser>,  // 自动解析 JSON 请求体
) -> String {
    format!("Created user: {}", payload.name)
}

let app = Router::new()
    .route("/users", post(create_user));
```

### 4.3 返回 JSON 响应 📤

```rust
use axum::Json;

// 返回单个对象
async fn get_user() -> Json<User> {
    Json(User {
        id: 1,
        name: "Alice".into(),
        email: "alice@example.com".into(),
    })
}

// 返回列表
async fn list_users() -> Json<Vec<User>> {
    Json(vec![/* users */])
}
```

### 4.4 带状态码的响应 🏷️

```rust
use axum::{http::StatusCode, Json};

// 201 Created
async fn create() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(user))
}

// 404 Not Found
async fn not_found() -> (StatusCode, Json<Error>) {
    (StatusCode::NOT_FOUND, Json(Error { message: "Not found" }))
}
```

### 4.5 完整 CRUD 示例

```rust
use axum::{
    extract::{Path, Json},
    routing::{get, post, put, delete},
    http::StatusCode,
    Router,
};
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Clone)]
struct User {
    id: u32,
    name: String,
}

#[derive(Deserialize)]
struct CreateUser {
    name: String,
}

// Create
async fn create_user(Json(payload): Json<CreateUser>) -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(User { id: 1, name: payload.name }))
}

// Read
async fn get_user(Path(id): Path<u32>) -> Json<User> {
    Json(User { id, name: "Alice".into() })
}

// Update
async fn update_user(
    Path(id): Path<u32>,
    Json(payload): Json<CreateUser>,
) -> Json<User> {
    Json(User { id, name: payload.name })
}

// Delete
async fn delete_user(Path(_id): Path<u32>) -> StatusCode {
    StatusCode::NO_CONTENT
}

fn app() -> Router {
    Router::new()
        .route("/users", post(create_user))
        .route("/users/:id", get(get_user).put(update_user).delete(delete_user))
}
```

### 这些知识足以：

- ✅ 接收和验证 JSON 请求
- ✅ 返回结构化的 JSON 响应
- ✅ 处理常见的 HTTP 状态码
- ✅ 实现完整的 REST API

---

## 5. 【1个类比】

用前端开发的概念来理解 Axum JSON 处理：

### 类比1：Json<T> = JSON.parse() + JSON.stringify() 🎨

**相似性**：都是 JSON 字符串与对象之间的转换。

```javascript
// JavaScript - 手动调用
const json = '{"name":"Alice","age":25}';
const user = JSON.parse(json);        // 反序列化
const output = JSON.stringify(user);  // 序列化
```

```rust
// Axum - 自动处理
#[derive(Deserialize)]
struct User { name: String, age: u32 }

async fn handler(
    Json(user): Json<User>,  // 自动 JSON.parse()
) -> Json<User> {
    Json(user)               // 自动 JSON.stringify()
}
```

**核心差异**：
- JavaScript：运行时解析，可能失败
- Rust/Axum：编译时类型检查，解析失败自动返回 400

---

### 类比2：Serde derive = TypeScript 类型 📍

**相似性**：都是为数据结构提供类型信息。

```typescript
// TypeScript - 类型定义
interface User {
  id: number;
  name: string;
  email?: string;  // 可选
}

// 运行时不检查，只是类型提示
const user: User = JSON.parse(jsonString);
```

```rust
// Rust Serde - 编译时 + 运行时都检查
#[derive(Deserialize)]
struct User {
    id: u32,
    name: String,
    #[serde(default)]  // 可选
    email: Option<String>,
}

// 如果 JSON 不符合结构，反序列化会失败
let user: User = serde_json::from_str(json_string)?;
```

**核心差异**：
- TypeScript：类型提示，运行时不保证
- Serde：编译时类型检查 + 运行时验证

---

### 类比3：请求体提取 = Express body-parser 📦

**相似性**：都是从请求中解析 JSON 数据。

```javascript
// Express - 需要中间件
const express = require('express');
const app = express();

app.use(express.json());  // body-parser 中间件

app.post('/users', (req, res) => {
  const { name, email } = req.body;  // 从 body 获取
  // 没有类型检查！
});
```

```rust
// Axum - 内置支持，类型安全
use axum::{extract::Json, routing::post};

#[derive(Deserialize)]
struct CreateUser {
    name: String,
    email: String,
}

async fn create_user(
    Json(payload): Json<CreateUser>,  // 类型安全提取
) {
    // payload.name 是 String，编译器保证
}
```

**核心差异**：
- Express：需要中间件，无类型检查
- Axum：内置支持，编译时类型安全

---

### 类比4：响应发送 = res.json() 📤

**相似性**：都是将数据序列化为 JSON 响应。

```javascript
// Express - 手动调用
app.get('/users/:id', (req, res) => {
  const user = { id: 1, name: 'Alice' };
  res.json(user);  // 手动调用
});
```

```rust
// Axum - 返回值自动转换
async fn get_user() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })  // 自动序列化
}
```

**核心差异**：
- Express：命令式，调用方法发送
- Axum：声明式，返回值自动处理

---

### 类比5：字段重命名 = API 字段映射 🔄

**相似性**：后端字段名与 API 字段名的映射。

```javascript
// JavaScript - 手动转换
const user = {
  user_name: 'Alice',  // 后端命名
};

// 返回给前端时转换
res.json({
  userName: user.user_name,  // 前端命名 (camelCase)
});
```

```rust
// Serde - 自动转换
#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct User {
    user_name: String,  // Rust 用 snake_case
}

// 序列化结果：{"userName":"Alice"}
```

**核心差异**：
- JavaScript：手动映射，容易出错
- Serde：声明式配置，自动转换

---

### 类比总结表

| Axum/Serde 概念 | 前端类比 | 核心相似点 | 关键差异 |
|----------------|---------|----------|---------|
| Json<T> 提取 | JSON.parse() | 字符串→对象 | 编译时类型检查 |
| Json<T> 响应 | JSON.stringify() | 对象→字符串 | 自动 Content-Type |
| Serde derive | TypeScript interface | 类型定义 | 运行时也验证 |
| Json 提取器 | body-parser | 解析请求体 | 内置+类型安全 |
| Json 返回 | res.json() | 发送 JSON | 返回值式 |
| #[serde(rename)] | 手动字段映射 | 字段重命名 | 自动转换 |

---

## 6. 【反直觉点】

### 误区1："JSON 请求不需要 Content-Type 头" ❌

#### 为什么错？

- Axum 的 `Json<T>` 提取器会检查 `Content-Type`
- 必须设置 `Content-Type: application/json`
- 否则返回 415 Unsupported Media Type

#### 为什么人们容易这样错？

- 某些框架/工具会自动处理
- 在浏览器 fetch 中可能自动设置
- curl 默认不设置 Content-Type

#### 正确理解：

```bash
# ❌ 错误：没有 Content-Type
curl -X POST http://localhost:3000/users \
  -d '{"name":"Alice"}'
# 返回 415 Unsupported Media Type

# ✅ 正确：设置 Content-Type
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'
```

```rust
// 如果需要接受没有 Content-Type 的请求，使用 String 或 Bytes
use axum::body::Bytes;

async fn flexible_json(body: Bytes) -> Result<Json<User>, StatusCode> {
    let user: User = serde_json::from_slice(&body)
        .map_err(|_| StatusCode::BAD_REQUEST)?;
    Ok(Json(user))
}
```

---

### 误区2："Option<T> 字段如果缺失会报错" ❌

#### 为什么错？

- Serde 默认处理 `Option<T>`：缺失 = None
- 但 `Option<T>` 和 `#[serde(default)]` 行为不同

#### 为什么人们容易这样错？

- 混淆"缺失"和"null"
- 不清楚 Serde 的默认行为

#### 正确理解：

```rust
#[derive(Deserialize)]
struct User {
    name: String,
    // Option<T> - 接受缺失或 null
    email: Option<String>,
    // 缺失时使用类型的 Default 值
    #[serde(default)]
    active: bool,  // 缺失 = false
}

// JSON: {"name": "Alice"}
// 结果: User { name: "Alice", email: None, active: false }

// JSON: {"name": "Alice", "email": null}
// 结果: User { name: "Alice", email: None, active: false }

// JSON: {"name": "Alice", "email": "alice@example.com", "active": true}
// 结果: User { name: "Alice", email: Some("alice@example.com"), active: true }

// ❌ 错误：必需字段缺失
// JSON: {"email": "alice@example.com"}
// 错误：missing field `name`
```

---

### 误区3："序列化和反序列化用同一个结构体就好" ❌

#### 为什么错？

- 请求和响应往往有不同字段
- 例如：创建时不需要 id，响应时需要
- 例如：密码只在请求中，不在响应中

#### 为什么人们容易这样错？

- 图省事，用一个结构体处理所有场景
- 其他语言中可能用动态对象

#### 正确理解：

```rust
// ✅ 推荐：分离请求和响应结构

// 创建请求 - 不含 id
#[derive(Deserialize)]
struct CreateUser {
    name: String,
    email: String,
    password: String,  // 敏感字段，只在请求中
}

// 更新请求 - 所有字段可选
#[derive(Deserialize)]
struct UpdateUser {
    name: Option<String>,
    email: Option<String>,
    password: Option<String>,
}

// 响应 - 不含密码
#[derive(Serialize)]
struct UserResponse {
    id: u32,
    name: String,
    email: String,
    created_at: String,  // 额外字段
}

// 数据库模型 - 内部使用
struct User {
    id: u32,
    name: String,
    email: String,
    password_hash: String,
    created_at: DateTime,
}

// 转换方法
impl From<User> for UserResponse {
    fn from(user: User) -> Self {
        Self {
            id: user.id,
            name: user.name,
            email: user.email,
            created_at: user.created_at.to_string(),
        }
    }
}

async fn create_user(Json(req): Json<CreateUser>) -> Json<UserResponse> {
    let user = db.create_user(req).await;
    Json(user.into())
}
```

---

## 7. 【实战代码】

以下是完整可运行的 JSON 处理示例：

```rust
use axum::{
    extract::{Path, Json, rejection::JsonRejection},
    routing::{get, post, put, delete},
    response::{IntoResponse, Response},
    http::StatusCode,
    Router,
};
use serde::{Serialize, Deserialize};
use serde_json::json;
use tokio::net::TcpListener;
use std::sync::Arc;
use tokio::sync::Mutex;

// ===== 1. 数据结构定义 =====

// 数据库模型
#[derive(Clone)]
struct UserModel {
    id: u32,
    name: String,
    email: String,
    password_hash: String,
}

// 创建请求
#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
struct CreateUserRequest {
    user_name: String,
    email: String,
    password: String,
}

// 更新请求
#[derive(Deserialize, Debug)]
#[serde(rename_all = "camelCase")]
struct UpdateUserRequest {
    user_name: Option<String>,
    email: Option<String>,
}

// 响应结构
#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct UserResponse {
    id: u32,
    user_name: String,
    email: String,
}

// 列表响应
#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct UsersListResponse {
    total: usize,
    users: Vec<UserResponse>,
}

// 从模型转换为响应
impl From<&UserModel> for UserResponse {
    fn from(model: &UserModel) -> Self {
        Self {
            id: model.id,
            user_name: model.name.clone(),
            email: model.email.clone(),
        }
    }
}

// ===== 2. 统一错误处理 =====

#[derive(Serialize)]
struct ApiError {
    code: String,
    message: String,
}

impl ApiError {
    fn new(code: impl Into<String>, message: impl Into<String>) -> Self {
        Self {
            code: code.into(),
            message: message.into(),
        }
    }
}

// 应用错误类型
enum AppError {
    NotFound(String),
    BadRequest(String),
    InternalError(String),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, error) = match self {
            AppError::NotFound(msg) => (
                StatusCode::NOT_FOUND,
                ApiError::new("NOT_FOUND", msg),
            ),
            AppError::BadRequest(msg) => (
                StatusCode::BAD_REQUEST,
                ApiError::new("BAD_REQUEST", msg),
            ),
            AppError::InternalError(msg) => (
                StatusCode::INTERNAL_SERVER_ERROR,
                ApiError::new("INTERNAL_ERROR", msg),
            ),
        };

        (status, Json(error)).into_response()
    }
}

// ===== 3. 应用状态 =====

struct AppState {
    users: Mutex<Vec<UserModel>>,
    next_id: Mutex<u32>,
}

impl AppState {
    fn new() -> Self {
        Self {
            users: Mutex::new(vec![
                UserModel {
                    id: 1,
                    name: "Alice".into(),
                    email: "alice@example.com".into(),
                    password_hash: "hashed".into(),
                },
                UserModel {
                    id: 2,
                    name: "Bob".into(),
                    email: "bob@example.com".into(),
                    password_hash: "hashed".into(),
                },
            ]),
            next_id: Mutex::new(3),
        }
    }
}

type SharedState = Arc<AppState>;

// ===== 4. Handler 函数 =====

// 获取所有用户
async fn list_users(
    axum::extract::State(state): axum::extract::State<SharedState>,
) -> Json<UsersListResponse> {
    println!("  [Handler] GET /users");

    let users = state.users.lock().await;
    let response = UsersListResponse {
        total: users.len(),
        users: users.iter().map(UserResponse::from).collect(),
    };

    Json(response)
}

// 获取单个用户
async fn get_user(
    axum::extract::State(state): axum::extract::State<SharedState>,
    Path(id): Path<u32>,
) -> Result<Json<UserResponse>, AppError> {
    println!("  [Handler] GET /users/{}", id);

    let users = state.users.lock().await;
    users
        .iter()
        .find(|u| u.id == id)
        .map(|u| Json(UserResponse::from(u)))
        .ok_or_else(|| AppError::NotFound(format!("User {} not found", id)))
}

// 创建用户
async fn create_user(
    axum::extract::State(state): axum::extract::State<SharedState>,
    payload: Result<Json<CreateUserRequest>, JsonRejection>,
) -> Result<(StatusCode, Json<UserResponse>), AppError> {
    // 处理 JSON 解析错误
    let Json(req) = payload.map_err(|e| {
        AppError::BadRequest(format!("Invalid JSON: {}", e))
    })?;

    println!("  [Handler] POST /users - {:?}", req);

    // 验证
    if req.user_name.is_empty() {
        return Err(AppError::BadRequest("userName cannot be empty".into()));
    }
    if !req.email.contains('@') {
        return Err(AppError::BadRequest("Invalid email format".into()));
    }

    // 创建用户
    let mut users = state.users.lock().await;
    let mut next_id = state.next_id.lock().await;

    let user = UserModel {
        id: *next_id,
        name: req.user_name,
        email: req.email,
        password_hash: format!("hashed_{}", req.password),
    };

    *next_id += 1;
    let response = UserResponse::from(&user);
    users.push(user);

    Ok((StatusCode::CREATED, Json(response)))
}

// 更新用户
async fn update_user(
    axum::extract::State(state): axum::extract::State<SharedState>,
    Path(id): Path<u32>,
    Json(req): Json<UpdateUserRequest>,
) -> Result<Json<UserResponse>, AppError> {
    println!("  [Handler] PUT /users/{} - {:?}", id, req);

    let mut users = state.users.lock().await;

    let user = users
        .iter_mut()
        .find(|u| u.id == id)
        .ok_or_else(|| AppError::NotFound(format!("User {} not found", id)))?;

    // 更新字段
    if let Some(name) = req.user_name {
        user.name = name;
    }
    if let Some(email) = req.email {
        user.email = email;
    }

    Ok(Json(UserResponse::from(&*user)))
}

// 删除用户
async fn delete_user(
    axum::extract::State(state): axum::extract::State<SharedState>,
    Path(id): Path<u32>,
) -> Result<StatusCode, AppError> {
    println!("  [Handler] DELETE /users/{}", id);

    let mut users = state.users.lock().await;
    let original_len = users.len();

    users.retain(|u| u.id != id);

    if users.len() == original_len {
        Err(AppError::NotFound(format!("User {} not found", id)))
    } else {
        Ok(StatusCode::NO_CONTENT)
    }
}

// 动态 JSON 示例
async fn dynamic_json() -> Json<serde_json::Value> {
    Json(json!({
        "message": "This is dynamic JSON",
        "timestamp": chrono::Utc::now().to_rfc3339(),
        "data": {
            "numbers": [1, 2, 3],
            "nested": {
                "key": "value"
            }
        }
    }))
}

// ===== 5. 路由配置 =====

fn create_app(state: SharedState) -> Router {
    Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).put(update_user).delete(delete_user))
        .route("/dynamic", get(dynamic_json))
        .with_state(state)
}

// ===== 6. 主函数 =====

#[tokio::main]
async fn main() {
    println!("=== Axum JSON 提取与响应示例 ===\n");

    let state = Arc::new(AppState::new());
    let app = create_app(state);

    println!("API 端点：");
    println!("  GET    /users          - 获取所有用户（返回 camelCase JSON）");
    println!("  GET    /users/:id      - 获取单个用户");
    println!("  POST   /users          - 创建用户（接收 camelCase JSON）");
    println!("  PUT    /users/:id      - 更新用户");
    println!("  DELETE /users/:id      - 删除用户");
    println!("  GET    /dynamic        - 动态 JSON 示例");
    println!();

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
    println!("服务器启动: http://127.0.0.1:3000\n");

    println!("测试命令：");
    println!("  # 获取所有用户");
    println!("  curl http://127.0.0.1:3000/users | jq");
    println!();
    println!("  # 获取单个用户");
    println!("  curl http://127.0.0.1:3000/users/1 | jq");
    println!();
    println!("  # 创建用户（注意 camelCase）");
    println!("  curl -X POST http://127.0.0.1:3000/users \\");
    println!("    -H 'Content-Type: application/json' \\");
    println!("    -d '{{\"userName\":\"Charlie\",\"email\":\"charlie@example.com\",\"password\":\"secret\"}}' | jq");
    println!();
    println!("  # 更新用户");
    println!("  curl -X PUT http://127.0.0.1:3000/users/1 \\");
    println!("    -H 'Content-Type: application/json' \\");
    println!("    -d '{{\"userName\":\"Alice Updated\"}}' | jq");
    println!();
    println!("  # 动态 JSON");
    println!("  curl http://127.0.0.1:3000/dynamic | jq");

    axum::serve(listener, app).await.unwrap();
}
```

### Cargo.toml 依赖

```toml
[package]
name = "axum-json-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
chrono = { version = "0.4", features = ["serde"] }
```

### 运行输出示例

```
=== Axum JSON 提取与响应示例 ===

API 端点：
  GET    /users          - 获取所有用户（返回 camelCase JSON）
  GET    /users/:id      - 获取单个用户
  POST   /users          - 创建用户（接收 camelCase JSON）
  PUT    /users/:id      - 更新用户
  DELETE /users/:id      - 删除用户
  GET    /dynamic        - 动态 JSON 示例

服务器启动: http://127.0.0.1:3000
```

### HTTP 请求测试

```bash
# 获取所有用户
curl http://127.0.0.1:3000/users | jq
# {
#   "total": 2,
#   "users": [
#     { "id": 1, "userName": "Alice", "email": "alice@example.com" },
#     { "id": 2, "userName": "Bob", "email": "bob@example.com" }
#   ]
# }

# 创建用户
curl -X POST http://127.0.0.1:3000/users \
  -H "Content-Type: application/json" \
  -d '{"userName":"Charlie","email":"charlie@example.com","password":"secret"}' | jq
# { "id": 3, "userName": "Charlie", "email": "charlie@example.com" }

# 更新用户
curl -X PUT http://127.0.0.1:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"userName":"Alice Updated"}' | jq
# { "id": 1, "userName": "Alice Updated", "email": "alice@example.com" }

# 错误示例：无效 JSON
curl -X POST http://127.0.0.1:3000/users \
  -H "Content-Type: application/json" \
  -d '{"userName":""}' | jq
# { "code": "BAD_REQUEST", "message": "userName cannot be empty" }
```

---

## 8. 【面试必问】

### 问题1："Axum 中如何处理 JSON 请求体？解释 Json<T> 的工作原理。"

**普通回答（❌ 不出彩）：**
"用 Json<T> 提取器，它会自动把 JSON 解析成结构体。"

**出彩回答（✅ 推荐）：**

> **Axum 的 Json<T> 是一个双向工具，既是提取器也是响应包装器：**
>
> **1. 作为提取器（请求）**：
> - 检查 Content-Type 是否为 application/json
> - 读取请求体
> - 使用 Serde 反序列化为 T
> - 失败时自动返回 400 Bad Request
>
> **2. 作为响应包装器**：
> - 使用 Serde 序列化 T
> - 自动设置 Content-Type: application/json
> - 返回 200 OK（可配合元组改变状态码）
>
> **3. 类型安全机制**：
> ```rust
> #[derive(Deserialize)]
> struct CreateUser {
>     name: String,  // 必须是字符串
>     age: u32,      // 必须是正整数
> }
>
> // 编译时：检查 CreateUser 是否实现 Deserialize
> // 运行时：验证 JSON 是否符合结构
> async fn handler(Json(user): Json<CreateUser>) { }
> ```
>
> **4. 与 Serde 的关系**：
> - Json<T> 依赖 Serde 进行序列化/反序列化
> - `#[derive(Serialize, Deserialize)]` 自动生成转换代码
> - Serde 属性可以控制字段重命名、默认值等
>
> **最佳实践**：分离请求和响应结构体，使用 Serde 属性处理命名风格转换。

**为什么这个回答出彩？**
1. ✅ 解释了双向使用
2. ✅ 说明了类型安全机制
3. ✅ 提到了与 Serde 的关系
4. ✅ 给出了最佳实践

---

### 问题2："如何处理 JSON 解析失败的情况？"

**普通回答（❌ 不出彩）：**
"Axum 会自动返回 400 错误。"

**出彩回答（✅ 推荐）：**

> **Axum 提供了多种处理 JSON 解析失败的方式：**
>
> **1. 默认行为**：
> - 解析失败返回 400 Bad Request
> - 错误信息是 Axum 默认的格式
>
> **2. 使用 Result 自定义错误**：
> ```rust
> use axum::extract::rejection::JsonRejection;
>
> async fn handler(
>     payload: Result<Json<User>, JsonRejection>,
> ) -> impl IntoResponse {
>     match payload {
>         Ok(Json(user)) => Json(user).into_response(),
>         Err(rejection) => {
>             let error = json!({"error": rejection.to_string()});
>             (StatusCode::BAD_REQUEST, Json(error)).into_response()
>         }
>     }
> }
> ```
>
> **3. JsonRejection 类型**：
> - `JsonDataError`：数据类型不匹配
> - `JsonSyntaxError`：JSON 语法错误
> - `MissingJsonContentType`：缺少 Content-Type 头
>
> **4. 统一错误处理**：
> ```rust
> impl IntoResponse for AppError {
>     fn into_response(self) -> Response {
>         (self.status, Json(self.to_api_error())).into_response()
>     }
> }
>
> async fn handler(Json(user): Json<User>) -> Result<Json<User>, AppError> {
>     // 业务逻辑
> }
> ```
>
> **最佳实践**：定义统一的错误类型，实现 IntoResponse，保持 API 错误响应格式一致。

**为什么这个回答出彩？**
1. ✅ 列举了多种处理方式
2. ✅ 解释了 JsonRejection 类型
3. ✅ 提供了代码示例
4. ✅ 给出了最佳实践

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：Serde 是什么？📦

**一句话：** Serde 是 Rust 的序列化/反序列化框架，通过 derive 宏自动生成代码。

**举例：**
```rust
#[derive(Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
}
```

**应用：** 几乎所有 Rust Web 框架都使用 Serde 处理 JSON。

---

### 卡片2：Json<T> 提取器 📥

**一句话：** 作为 Handler 参数时，自动将请求体反序列化为 T。

**举例：**
```rust
async fn create(Json(user): Json<CreateUser>) {
    println!("Name: {}", user.name);
}
```

**应用：** 接收 POST/PUT 请求的 JSON 数据。

---

### 卡片3：Json<T> 响应 📤

**一句话：** 作为返回值时，自动将 T 序列化为 JSON 响应。

**举例：**
```rust
async fn get_user() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })
}
```

**应用：** 返回 API 响应数据。

---

### 卡片4：rename_all 属性 🔄

**一句话：** 自动转换所有字段的命名风格（snake_case ↔ camelCase）。

**举例：**
```rust
#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct User {
    user_name: String,  // 序列化为 "userName"
}
```

**应用：** 统一 API 字段命名风格（通常前端用 camelCase）。

---

### 卡片5：Option 和 default 🎯

**一句话：** Option<T> 接受缺失字段，#[serde(default)] 使用类型默认值。

**举例：**
```rust
#[derive(Deserialize)]
struct Params {
    email: Option<String>,  // 缺失 = None
    #[serde(default)]
    active: bool,           // 缺失 = false
}
```

**应用：** 处理可选参数和更新请求。

---

### 卡片6：带状态码的 JSON 🏷️

**一句话：** 用元组 `(StatusCode, Json<T>)` 返回指定状态码的 JSON。

**举例：**
```rust
async fn create() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(user))  // 201 Created
}
```

**应用：** 创建资源返回 201，错误返回 4xx/5xx。

---

### 卡片7：错误处理 ❌

**一句话：** 使用 Result<Json<T>, E> 配合自定义错误类型。

**举例：**
```rust
impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        (self.status, Json(self.message)).into_response()
    }
}

async fn handler() -> Result<Json<User>, AppError> { }
```

**应用：** 统一 API 错误响应格式。

---

### 卡片8：动态 JSON 📊

**一句话：** 使用 serde_json::Value 处理结构不确定的 JSON。

**举例：**
```rust
use serde_json::json;

async fn dynamic() -> Json<serde_json::Value> {
    Json(json!({
        "any": "structure",
        "numbers": [1, 2, 3]
    }))
}
```

**应用：** 返回动态数据、聚合响应等。

---

### 卡片9：请求响应分离 📋

**一句话：** 请求和响应使用不同的结构体（CreateXxx、XxxResponse）。

**举例：**
```rust
#[derive(Deserialize)]
struct CreateUser {
    name: String,
    password: String,  // 只在请求中
}

#[derive(Serialize)]
struct UserResponse {
    id: u32,
    name: String,
    // 不包含密码
}
```

**应用：** 安全性（不返回敏感字段）、灵活性（字段可不同）。

---

### 卡片10：完整模式 🚀

**一句话：** 生产级 JSON API = Serde 结构体 + 统一错误 + 字段重命名。

**举例：**
```rust
#[derive(Deserialize)]
#[serde(rename_all = "camelCase")]
struct CreateUserRequest { ... }

#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct ApiResponse<T> {
    success: bool,
    data: Option<T>,
    error: Option<ApiError>,
}
```

**应用：** 这是 Axum JSON API 的标准模式。

---

## 10. 【一句话总结】

**Json<T> 是 Axum 处理 JSON 数据的核心类型，配合 Serde 的 Serialize/Deserialize trait，提供类型安全的双向数据转换——作为提取器自动反序列化请求体，作为响应包装器自动序列化返回数据，是构建 REST API 的基础工具。**

---

## 附录

### 学习检查清单 ✅

完成以下任务，确保掌握 JSON 提取与响应：

#### 基础理解
- [ ] 理解 Serde 的作用
- [ ] 知道 Serialize 和 Deserialize 的区别
- [ ] 理解 Json<T> 的双重角色

#### 代码实践
- [ ] 能定义请求/响应结构体
- [ ] 能使用 Json<T> 提取请求数据
- [ ] 能返回带状态码的 JSON 响应
- [ ] 能使用 Serde 属性（rename_all, default 等）

#### Web 开发应用
- [ ] 能处理 JSON 解析错误
- [ ] 能实现统一的错误响应格式
- [ ] 能分离请求和响应结构体

---

### 下一步学习建议 🎯

1. **Path/Query 提取器**：学习 URL 参数和查询参数的处理
2. **表单处理**：学习 Form<T> 提取器
3. **自定义提取器**：实现 FromRequest trait
4. **验证**：集成 validator 库进行数据验证

---

### 参考资源 📚

- [Axum 官方文档 - Json](https://docs.rs/axum/latest/axum/struct.Json.html)
- [Serde 官方文档](https://serde.rs/)
- [Serde JSON](https://docs.rs/serde_json/latest/serde_json/)
- [Axum GitHub 示例](https://github.com/tokio-rs/axum/tree/main/examples)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 掌握 JSON 提取与响应，你已经能构建完整的 REST API 了！
