# Path 与 Query 提取器

## 1. 【30字核心】

**Path 和 Query 提取器分别从 URL 路径和查询字符串中提取参数，是 Axum 处理 HTTP 请求参数的核心工具。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Path/Query 提取器的第一性原理 🎯

#### 1. 最基础的定义

**URL 参数提取 = 从请求 URL 中解析出有意义的数据**

```
URL: /users/123/posts?page=2&limit=10
         ↑           ↑
      Path参数    Query参数
      (id=123)   (page=2, limit=10)
```

仅此而已！没有更基础的了。

#### 2. 为什么需要 URL 参数提取？

**核心问题：如何让一个路由处理多种请求？**

如果没有参数，每个资源都需要单独的路由：
```rust
// ❌ 不可能为每个用户定义路由
.route("/users/1", get(get_user_1))
.route("/users/2", get(get_user_2))
.route("/users/3", get(get_user_3))
// ... 无穷无尽
```

**解决方案**：路径参数和查询参数
```rust
// ✅ 一个路由处理所有用户
.route("/users/:id", get(get_user))  // id 是动态的

// 分页、过滤等用查询参数
// /users?page=1&role=admin
```

#### 3. Path 与 Query 的三层价值

##### 价值1：资源标识 🎯

Path 参数标识具体资源（RESTful 设计的核心）：

```
GET /users/123          → 获取用户 123
GET /posts/456/comments → 获取文章 456 的评论
DELETE /orders/789      → 删除订单 789
```

##### 价值2：灵活过滤 🔍

Query 参数提供可选的过滤、分页、排序：

```
GET /users?role=admin&active=true    → 过滤
GET /posts?page=2&limit=20           → 分页
GET /products?sort=price&order=desc  → 排序
```

##### 价值3：类型安全 🔒

Axum 提取器在编译时检查类型：

```rust
// 编译时保证 id 是 u32
async fn get_user(Path(id): Path<u32>) -> String {
    format!("User {}", id)  // id 一定是有效的 u32
}

// 如果 URL 是 /users/abc，返回 400 错误
```

#### 4. 从第一性原理推导提取器设计

**推理链：**
```
1. HTTP 请求通过 URL 传递参数
   ↓
2. 参数分两类：路径中的（Path）和查询字符串中的（Query）
   ↓
3. 需要从字符串解析为 Rust 类型
   ↓
4. 解析可能失败（类型不匹配、格式错误）
   ↓
5. Axum 设计：
   - Path<T>：解析路径参数，T 需要实现 Deserialize
   - Query<T>：解析查询参数，T 需要实现 Deserialize
   - 解析失败自动返回 400 Bad Request
   ↓
6. 结果：类型安全、声明式、零样板代码的参数提取
```

#### 5. 一句话总结第一性原理

**Path 和 Query 提取器是 URL 字符串到 Rust 类型的类型安全转换器，让路由处理函数能直接使用强类型参数。**

---

## 3. 【3个核心概念】

### 核心概念1：Path<T> - 路径参数提取 📍

**一句话定义：Path<T> 从 URL 路径中提取动态参数，并自动转换为类型 T。**

#### 详细解释

路径参数定义在路由中用 `:param` 语法：
- `/users/:id` → `Path(id)` 提取 `id`
- `/users/:user_id/posts/:post_id` → `Path((user_id, post_id))` 提取元组

#### 代码示例

```rust
use axum::{extract::Path, routing::get, Router};

// 单个路径参数
async fn get_user(Path(id): Path<u32>) -> String {
    format!("User ID: {}", id)
}

// 多个路径参数 - 使用元组
async fn get_user_post(
    Path((user_id, post_id)): Path<(u32, u32)>,
) -> String {
    format!("User {} Post {}", user_id, post_id)
}

// 多个路径参数 - 使用结构体（推荐，更清晰）
use serde::Deserialize;

#[derive(Deserialize)]
struct PostPath {
    user_id: u32,
    post_id: u32,
}

async fn get_user_post_v2(Path(path): Path<PostPath>) -> String {
    format!("User {} Post {}", path.user_id, path.post_id)
}

// 路由定义
let app = Router::new()
    .route("/users/:id", get(get_user))
    .route("/users/:user_id/posts/:post_id", get(get_user_post));
```

#### 类型转换

```rust
// Path<T> 中的 T 可以是：
Path(id): Path<u32>        // 整数
Path(id): Path<i64>        // 有符号整数
Path(id): Path<String>     // 字符串（任意内容）
Path(id): Path<Uuid>       // UUID（需要 uuid crate）
Path(slug): Path<String>   // URL slug

// 自定义类型（需要实现 Deserialize）
#[derive(Deserialize)]
struct UserId(u32);

Path(id): Path<UserId>
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::Path, http::StatusCode, Json};

// RESTful API 示例
async fn get_resource(
    Path(id): Path<u32>,
) -> Result<Json<Resource>, StatusCode> {
    db.find(id)
        .await
        .map(Json)
        .ok_or(StatusCode::NOT_FOUND)
}

// 嵌套资源
async fn get_order_item(
    Path((order_id, item_id)): Path<(u32, u32)>,
) -> Json<OrderItem> {
    // /orders/123/items/456
    Json(db.get_order_item(order_id, item_id).await)
}
```

---

### 核心概念2：Query<T> - 查询参数提取 🔍

**一句话定义：Query<T> 从 URL 查询字符串（?key=value）中提取参数，并反序列化为类型 T。**

#### 详细解释

查询参数是 URL 中 `?` 后面的部分：
- `/users?page=1&limit=10` → `Query(params)` 提取 `{ page: 1, limit: 10 }`
- 支持可选参数（Option<T>）
- 支持默认值（#[serde(default)]）

#### 代码示例

```rust
use axum::{extract::Query, routing::get, Router};
use serde::Deserialize;

// 定义查询参数结构
#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,      // 可选
    limit: Option<u32>,     // 可选
}

async fn list_users(Query(params): Query<Pagination>) -> String {
    let page = params.page.unwrap_or(1);
    let limit = params.limit.unwrap_or(10);
    format!("Page: {}, Limit: {}", page, limit)
}

// 带默认值
#[derive(Deserialize)]
struct PaginationWithDefaults {
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default = "default_limit")]
    limit: u32,
}

fn default_page() -> u32 { 1 }
fn default_limit() -> u32 { 20 }

// 过滤参数
#[derive(Deserialize)]
struct UserFilter {
    role: Option<String>,
    active: Option<bool>,
    #[serde(default)]
    sort: String,
}

async fn filter_users(Query(filter): Query<UserFilter>) -> String {
    format!(
        "Role: {:?}, Active: {:?}, Sort: {}",
        filter.role, filter.active, filter.sort
    )
}

let app = Router::new()
    .route("/users", get(list_users))
    .route("/users/filter", get(filter_users));
```

#### 数组和复杂类型

```rust
// 数组参数：/search?tags=rust&tags=web&tags=api
#[derive(Deserialize)]
struct SearchParams {
    #[serde(default)]
    tags: Vec<String>,
    q: Option<String>,
}

async fn search(Query(params): Query<SearchParams>) -> String {
    format!("Tags: {:?}, Query: {:?}", params.tags, params.q)
}

// 嵌套参数（不常用）：/filter?range[min]=10&range[max]=100
#[derive(Deserialize)]
struct FilterParams {
    range: Option<Range>,
}

#[derive(Deserialize)]
struct Range {
    min: Option<i32>,
    max: Option<i32>,
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::Query, Json};

#[derive(Deserialize)]
struct ListParams {
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default = "default_limit")]
    limit: u32,
    sort_by: Option<String>,
    #[serde(default)]
    order: SortOrder,
}

#[derive(Deserialize, Default)]
#[serde(rename_all = "lowercase")]
enum SortOrder {
    #[default]
    Asc,
    Desc,
}

fn default_page() -> u32 { 1 }
fn default_limit() -> u32 { 20 }

// 分页列表 API
async fn list_products(
    Query(params): Query<ListParams>,
) -> Json<ProductListResponse> {
    let products = db.list_products(
        params.page,
        params.limit,
        params.sort_by,
        params.order,
    ).await;

    Json(ProductListResponse {
        page: params.page,
        limit: params.limit,
        total: products.total,
        items: products.items,
    })
}
```

---

### 核心概念3：组合使用 Path + Query 🔗

**一句话定义：Path 和 Query 可以在同一个 Handler 中组合使用，分别提取路径参数和查询参数。**

#### 详细解释

实际 API 经常需要同时使用两种参数：
- Path：标识资源
- Query：控制返回方式（分页、过滤等）

#### 代码示例

```rust
use axum::{extract::{Path, Query}, Json};
use serde::Deserialize;

#[derive(Deserialize)]
struct CommentParams {
    page: Option<u32>,
    limit: Option<u32>,
    sort: Option<String>,
}

// GET /posts/:post_id/comments?page=1&limit=10
async fn get_post_comments(
    Path(post_id): Path<u32>,           // 路径参数
    Query(params): Query<CommentParams>, // 查询参数
) -> Json<CommentsResponse> {
    let page = params.page.unwrap_or(1);
    let limit = params.limit.unwrap_or(10);

    let comments = db.get_comments(post_id, page, limit).await;

    Json(CommentsResponse {
        post_id,
        page,
        limit,
        comments,
    })
}

// 更复杂的例子
#[derive(Deserialize)]
struct OrderItemsQuery {
    status: Option<String>,
    #[serde(default)]
    include_deleted: bool,
}

// GET /users/:user_id/orders/:order_id/items?status=pending
async fn get_order_items(
    Path((user_id, order_id)): Path<(u32, u32)>,
    Query(query): Query<OrderItemsQuery>,
) -> Json<Vec<OrderItem>> {
    // 使用所有参数
    Json(db.get_order_items(
        user_id,
        order_id,
        query.status,
        query.include_deleted,
    ).await)
}
```

#### 参数顺序

```rust
// ✅ 正确：Path 和 Query 可以任意顺序
async fn handler_v1(
    Path(id): Path<u32>,
    Query(params): Query<Params>,
) { }

async fn handler_v2(
    Query(params): Query<Params>,
    Path(id): Path<u32>,
) { }

// ⚠️ 注意：如果还有 Json，Json 必须放最后
async fn handler_v3(
    Path(id): Path<u32>,
    Query(params): Query<Params>,
    Json(body): Json<Body>,  // 消费 body，放最后
) { }
```

#### 在 Rust Web 开发中的应用

```rust
// 完整的 RESTful API 示例
use axum::{
    extract::{Path, Query, State},
    routing::get,
    Json, Router,
};

#[derive(Deserialize)]
struct ListQuery {
    page: Option<u32>,
    limit: Option<u32>,
    search: Option<String>,
}

// GET /api/users/:user_id/posts?page=1&search=rust
async fn get_user_posts(
    State(db): State<DbPool>,
    Path(user_id): Path<u32>,
    Query(query): Query<ListQuery>,
) -> Result<Json<PostsResponse>, AppError> {
    // 验证用户存在
    let user = db.get_user(user_id).await?
        .ok_or(AppError::NotFound("User not found"))?;

    // 获取文章列表
    let posts = db.get_user_posts(
        user_id,
        query.page.unwrap_or(1),
        query.limit.unwrap_or(10),
        query.search,
    ).await?;

    Ok(Json(PostsResponse {
        user: user.into(),
        posts,
    }))
}

let app = Router::new()
    .route("/api/users/:user_id/posts", get(get_user_posts))
    .with_state(db_pool);
```

---

## 4. 【最小可用】

掌握以下内容，就能处理 Axum 中的 URL 参数：

### 4.1 基本 Path 提取 📍

```rust
use axum::{extract::Path, routing::get, Router};

// 单个参数
async fn get_user(Path(id): Path<u32>) -> String {
    format!("User {}", id)
}

// 多个参数
async fn get_comment(
    Path((post_id, comment_id)): Path<(u32, u32)>,
) -> String {
    format!("Post {} Comment {}", post_id, comment_id)
}

let app = Router::new()
    .route("/users/:id", get(get_user))
    .route("/posts/:post_id/comments/:comment_id", get(get_comment));
```

### 4.2 基本 Query 提取 🔍

```rust
use axum::extract::Query;
use serde::Deserialize;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,
    limit: Option<u32>,
}

async fn list_items(Query(params): Query<Pagination>) -> String {
    let page = params.page.unwrap_or(1);
    let limit = params.limit.unwrap_or(10);
    format!("Page {}, Limit {}", page, limit)
}

// /items?page=2&limit=20
```

### 4.3 带默认值的 Query 📋

```rust
#[derive(Deserialize)]
struct ListParams {
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default = "default_limit")]
    limit: u32,
}

fn default_page() -> u32 { 1 }
fn default_limit() -> u32 { 20 }

async fn list_with_defaults(Query(params): Query<ListParams>) -> String {
    format!("Page {}, Limit {}", params.page, params.limit)
}

// /items → Page 1, Limit 20
// /items?page=5 → Page 5, Limit 20
```

### 4.4 组合 Path + Query 🔗

```rust
#[derive(Deserialize)]
struct CommentQuery {
    page: Option<u32>,
}

async fn get_user_comments(
    Path(user_id): Path<u32>,
    Query(query): Query<CommentQuery>,
) -> String {
    format!(
        "User {} comments, Page {}",
        user_id,
        query.page.unwrap_or(1)
    )
}

// /users/123/comments?page=2
```

### 4.5 错误处理 ❌

```rust
use axum::extract::rejection::{PathRejection, QueryRejection};

// 方式1：使用 Result 自定义错误响应
async fn get_user_safe(
    path: Result<Path<u32>, PathRejection>,
) -> Result<String, (StatusCode, String)> {
    let Path(id) = path.map_err(|e| {
        (StatusCode::BAD_REQUEST, format!("Invalid ID: {}", e))
    })?;
    Ok(format!("User {}", id))
}

// 方式2：让 Axum 自动返回 400
async fn get_user_auto(Path(id): Path<u32>) -> String {
    format!("User {}", id)
}
// 如果 id 不是有效的 u32，自动返回 400 Bad Request
```

### 这些知识足以：

- ✅ 从 URL 路径提取资源 ID
- ✅ 实现分页、过滤、排序功能
- ✅ 处理参数验证错误
- ✅ 构建完整的 RESTful API

---

## 5. 【1个类比】

用前端开发的概念来理解 Path 和 Query 提取器：

### 类比1：Path = React Router useParams() 📍

**相似性**：都是从 URL 路径中提取动态参数。

```jsx
// React Router
import { useParams } from 'react-router-dom';

// 路由：/users/:id
function UserProfile() {
  const { id } = useParams();  // 提取 id
  return <div>User ID: {id}</div>;
}
```

```rust
// Axum
use axum::extract::Path;

// 路由：/users/:id
async fn user_profile(Path(id): Path<u32>) -> String {
    format!("User ID: {}", id)
}
```

**核心差异**：
- React：运行时提取，id 是字符串
- Axum：编译时类型检查，id 自动转换为 u32

---

### 类比2：Query = URLSearchParams / useSearchParams() 🔍

**相似性**：都是从 URL 查询字符串中提取参数。

```jsx
// React Router v6
import { useSearchParams } from 'react-router-dom';

function ProductList() {
  const [searchParams] = useSearchParams();
  const page = searchParams.get('page') || '1';    // 字符串
  const limit = searchParams.get('limit') || '10'; // 字符串

  return <div>Page: {page}, Limit: {limit}</div>;
}

// 原生 JavaScript
const params = new URLSearchParams(window.location.search);
const page = params.get('page');
```

```rust
// Axum
use axum::extract::Query;
use serde::Deserialize;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,   // 自动转换为 u32
    limit: Option<u32>,
}

async fn product_list(Query(params): Query<Pagination>) -> String {
    let page = params.page.unwrap_or(1);
    let limit = params.limit.unwrap_or(10);
    format!("Page: {}, Limit: {}", page, limit)
}
```

**核心差异**：
- JavaScript：手动获取、手动类型转换
- Axum：声明式结构体，自动反序列化和类型转换

---

### 类比3：Path 语法 = Express :param 语法 📝

**相似性**：路径参数的定义语法几乎相同。

```javascript
// Express
app.get('/users/:id', (req, res) => {
  const { id } = req.params;  // id 是字符串
  res.send(`User ${id}`);
});

app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
  res.send(`User ${userId} Post ${postId}`);
});
```

```rust
// Axum - 语法几乎相同
.route("/users/:id", get(get_user))
.route("/users/:user_id/posts/:post_id", get(get_user_post))

async fn get_user(Path(id): Path<u32>) -> String {
    format!("User {}", id)
}

async fn get_user_post(
    Path((user_id, post_id)): Path<(u32, u32)>,
) -> String {
    format!("User {} Post {}", user_id, post_id)
}
```

**核心差异**：
- Express：所有参数都是字符串
- Axum：类型安全，自动转换

---

### 类比4：Query 默认值 = 函数默认参数 🎯

**相似性**：都是为可选参数提供默认值。

```javascript
// JavaScript 函数默认参数
function listItems({ page = 1, limit = 10 } = {}) {
  console.log(`Page: ${page}, Limit: ${limit}`);
}

listItems();              // Page: 1, Limit: 10
listItems({ page: 5 });   // Page: 5, Limit: 10
```

```rust
// Axum + Serde 默认值
#[derive(Deserialize)]
struct ListParams {
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default = "default_limit")]
    limit: u32,
}

fn default_page() -> u32 { 1 }
fn default_limit() -> u32 { 10 }

// /items         → page=1, limit=10
// /items?page=5  → page=5, limit=10
```

---

### 类比5：Next.js 动态路由 📂

**相似性**：动态路由参数的概念。

```typescript
// Next.js 文件系统路由
// pages/users/[id].tsx
import { useRouter } from 'next/router';

export default function UserPage() {
  const router = useRouter();
  const { id } = router.query;  // string | string[]
  return <div>User: {id}</div>;
}

// pages/users/[userId]/posts/[postId].tsx
export default function PostPage() {
  const router = useRouter();
  const { userId, postId } = router.query;
  return <div>User {userId} Post {postId}</div>;
}
```

```rust
// Axum 显式路由定义
.route("/users/:id", get(user_page))
.route("/users/:user_id/posts/:post_id", get(post_page))

async fn user_page(Path(id): Path<u32>) -> String {
    format!("User: {}", id)
}

async fn post_page(
    Path((user_id, post_id)): Path<(u32, u32)>,
) -> String {
    format!("User {} Post {}", user_id, post_id)
}
```

**核心差异**：
- Next.js：文件系统路由，运行时类型
- Axum：显式路由定义，编译时类型检查

---

### 类比总结表

| Axum 概念 | 前端类比 | 核心相似点 | 关键差异 |
|----------|---------|----------|---------|
| Path<T> | useParams() | 提取路径参数 | 编译时类型检查 |
| Query<T> | useSearchParams() | 提取查询参数 | 自动反序列化 |
| :param 语法 | Express :param | 动态路径定义 | 语法相同 |
| #[serde(default)] | 函数默认参数 | 默认值 | 声明式配置 |
| Path<(A, B)> | 解构 params | 多参数提取 | 类型安全元组 |

---

## 6. 【反直觉点】

### 误区1："Path 参数名称必须和路由定义完全一致" ❌

#### 为什么错？

- 使用元组 `Path<(T1, T2)>` 时，按顺序提取，名称无关
- 使用结构体 `Path<Struct>` 时，字段名必须匹配

#### 为什么人们容易这样错？

- 来自其他框架，习惯 `req.params.id` 按名称访问
- 没有区分元组和结构体的不同行为

#### 正确理解：

```rust
// 路由：/users/:user_id/posts/:post_id

// ✅ 元组：按顺序提取，变量名任意
async fn handler_tuple(
    Path((a, b)): Path<(u32, u32)>,  // a=user_id, b=post_id
) {
    println!("a={}, b={}", a, b);  // 顺序对应
}

// ✅ 结构体：按名称匹配，必须一致
#[derive(Deserialize)]
struct PathParams {
    user_id: u32,   // 必须叫 user_id
    post_id: u32,   // 必须叫 post_id
}

async fn handler_struct(Path(params): Path<PathParams>) {
    println!("{}, {}", params.user_id, params.post_id);
}

// ❌ 结构体字段名不匹配会失败
#[derive(Deserialize)]
struct WrongParams {
    uid: u32,  // ❌ 路由中是 user_id
    pid: u32,  // ❌ 路由中是 post_id
}
```

---

### 误区2："Query 参数缺失会导致请求失败" ❌

#### 为什么错？

- `Option<T>` 类型的字段缺失 = None，不会失败
- 只有非 Option 且无默认值的字段缺失才会失败

#### 为什么人们容易这样错？

- 没有仔细理解 Serde 的行为
- 混淆"缺失"和"空值"

#### 正确理解：

```rust
#[derive(Deserialize)]
struct QueryParams {
    required: String,           // 必须提供，缺失 = 400 错误
    optional: Option<String>,   // 可选，缺失 = None
    #[serde(default)]
    with_default: bool,         // 可选，缺失 = false（默认值）
}

// /api?required=value           → OK
// /api                          → 400 错误（缺少 required）
// /api?required=value&optional= → optional = Some("")

// ✅ 推荐：查询参数都用 Option 或 default
#[derive(Deserialize)]
struct SafeQuery {
    page: Option<u32>,
    limit: Option<u32>,
    search: Option<String>,
}

async fn list(Query(q): Query<SafeQuery>) {
    let page = q.page.unwrap_or(1);
    // 永远不会因为缺少参数而 400
}
```

---

### 误区3："Path<String> 可以提取任意路径参数" ❌

#### 为什么错？

- `Path<String>` 只提取一个参数段
- 包含 `/` 的路径需要通配符 `*path`

#### 为什么人们容易这样错？

- 认为 String 可以匹配任何内容
- 不了解路径匹配的细节

#### 正确理解：

```rust
// 路由：/files/:filename
async fn get_file(Path(filename): Path<String>) -> String {
    format!("File: {}", filename)
}

// /files/report.pdf    → filename = "report.pdf" ✅
// /files/docs/report.pdf → 404 Not Found ❌ (不匹配)

// ✅ 正确：使用通配符匹配多段路径
// 路由：/files/*path
async fn get_file_v2(Path(path): Path<String>) -> String {
    format!("Path: {}", path)
}

// /files/docs/report.pdf → path = "docs/report.pdf" ✅
// /files/a/b/c.txt       → path = "a/b/c.txt" ✅
```

---

## 7. 【实战代码】

以下是完整可运行的 Path 和 Query 提取器示例：

```rust
use axum::{
    extract::{Path, Query, State},
    http::StatusCode,
    response::IntoResponse,
    routing::get,
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::net::TcpListener;
use tokio::sync::Mutex;

// ===== 1. 数据结构定义 =====

#[derive(Debug, Clone, Serialize)]
struct User {
    id: u32,
    name: String,
    role: String,
}

#[derive(Debug, Clone, Serialize)]
struct Post {
    id: u32,
    user_id: u32,
    title: String,
    content: String,
}

#[derive(Debug, Clone, Serialize)]
struct Comment {
    id: u32,
    post_id: u32,
    author: String,
    content: String,
}

// ===== 2. Query 参数结构 =====

// 分页参数
#[derive(Debug, Deserialize)]
struct Pagination {
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default = "default_limit")]
    limit: u32,
}

fn default_page() -> u32 { 1 }
fn default_limit() -> u32 { 10 }

// 用户过滤参数
#[derive(Debug, Deserialize)]
struct UserFilter {
    role: Option<String>,
    search: Option<String>,
    #[serde(default)]
    active: bool,
}

// 帖子查询参数
#[derive(Debug, Deserialize)]
struct PostQuery {
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default = "default_limit")]
    limit: u32,
    search: Option<String>,
    #[serde(default)]
    sort: SortOrder,
}

#[derive(Debug, Deserialize, Default)]
#[serde(rename_all = "lowercase")]
enum SortOrder {
    #[default]
    Desc,
    Asc,
}

// ===== 3. Path 参数结构（使用结构体） =====

#[derive(Debug, Deserialize)]
struct UserPostPath {
    user_id: u32,
    post_id: u32,
}

#[derive(Debug, Deserialize)]
struct CommentPath {
    post_id: u32,
    comment_id: u32,
}

// ===== 4. 响应结构 =====

#[derive(Serialize)]
struct ListResponse<T> {
    page: u32,
    limit: u32,
    total: usize,
    items: Vec<T>,
}

#[derive(Serialize)]
struct ApiError {
    code: String,
    message: String,
}

// ===== 5. 应用状态 =====

struct AppState {
    users: Mutex<Vec<User>>,
    posts: Mutex<Vec<Post>>,
    comments: Mutex<Vec<Comment>>,
}

impl AppState {
    fn new() -> Self {
        Self {
            users: Mutex::new(vec![
                User { id: 1, name: "Alice".into(), role: "admin".into() },
                User { id: 2, name: "Bob".into(), role: "user".into() },
                User { id: 3, name: "Charlie".into(), role: "user".into() },
            ]),
            posts: Mutex::new(vec![
                Post { id: 1, user_id: 1, title: "Rust入门".into(), content: "...".into() },
                Post { id: 2, user_id: 1, title: "Axum教程".into(), content: "...".into() },
                Post { id: 3, user_id: 2, title: "Web开发".into(), content: "...".into() },
            ]),
            comments: Mutex::new(vec![
                Comment { id: 1, post_id: 1, author: "Bob".into(), content: "很棒!".into() },
                Comment { id: 2, post_id: 1, author: "Charlie".into(), content: "学习了".into() },
                Comment { id: 3, post_id: 2, author: "Bob".into(), content: "期待更新".into() },
            ]),
        }
    }
}

type SharedState = Arc<AppState>;

// ===== 6. Handler 函数 =====

// 6.1 简单 Path 提取
async fn get_user(
    State(state): State<SharedState>,
    Path(id): Path<u32>,
) -> Result<Json<User>, (StatusCode, Json<ApiError>)> {
    println!("  [Handler] GET /users/{}", id);

    let users = state.users.lock().await;
    users
        .iter()
        .find(|u| u.id == id)
        .cloned()
        .map(Json)
        .ok_or_else(|| {
            (
                StatusCode::NOT_FOUND,
                Json(ApiError {
                    code: "NOT_FOUND".into(),
                    message: format!("User {} not found", id),
                }),
            )
        })
}

// 6.2 Query 分页
async fn list_users(
    State(state): State<SharedState>,
    Query(pagination): Query<Pagination>,
) -> Json<ListResponse<User>> {
    println!("  [Handler] GET /users?page={}&limit={}", pagination.page, pagination.limit);

    let users = state.users.lock().await;
    let total = users.len();

    let start = ((pagination.page - 1) * pagination.limit) as usize;
    let items: Vec<User> = users
        .iter()
        .skip(start)
        .take(pagination.limit as usize)
        .cloned()
        .collect();

    Json(ListResponse {
        page: pagination.page,
        limit: pagination.limit,
        total,
        items,
    })
}

// 6.3 Query 过滤
async fn filter_users(
    State(state): State<SharedState>,
    Query(filter): Query<UserFilter>,
) -> Json<Vec<User>> {
    println!("  [Handler] GET /users/filter?role={:?}&search={:?}", filter.role, filter.search);

    let users = state.users.lock().await;

    let filtered: Vec<User> = users
        .iter()
        .filter(|u| {
            let role_match = filter.role.as_ref()
                .map(|r| &u.role == r)
                .unwrap_or(true);
            let search_match = filter.search.as_ref()
                .map(|s| u.name.to_lowercase().contains(&s.to_lowercase()))
                .unwrap_or(true);
            role_match && search_match
        })
        .cloned()
        .collect();

    Json(filtered)
}

// 6.4 多个 Path 参数（元组）
async fn get_user_post(
    State(state): State<SharedState>,
    Path((user_id, post_id)): Path<(u32, u32)>,
) -> Result<Json<Post>, (StatusCode, Json<ApiError>)> {
    println!("  [Handler] GET /users/{}/posts/{}", user_id, post_id);

    let posts = state.posts.lock().await;
    posts
        .iter()
        .find(|p| p.user_id == user_id && p.id == post_id)
        .cloned()
        .map(Json)
        .ok_or_else(|| {
            (
                StatusCode::NOT_FOUND,
                Json(ApiError {
                    code: "NOT_FOUND".into(),
                    message: format!("Post {} not found for user {}", post_id, user_id),
                }),
            )
        })
}

// 6.5 多个 Path 参数（结构体）
async fn get_comment(
    State(state): State<SharedState>,
    Path(path): Path<CommentPath>,
) -> Result<Json<Comment>, (StatusCode, Json<ApiError>)> {
    println!("  [Handler] GET /posts/{}/comments/{}", path.post_id, path.comment_id);

    let comments = state.comments.lock().await;
    comments
        .iter()
        .find(|c| c.post_id == path.post_id && c.id == path.comment_id)
        .cloned()
        .map(Json)
        .ok_or_else(|| {
            (
                StatusCode::NOT_FOUND,
                Json(ApiError {
                    code: "NOT_FOUND".into(),
                    message: "Comment not found".into(),
                }),
            )
        })
}

// 6.6 Path + Query 组合
async fn get_user_posts(
    State(state): State<SharedState>,
    Path(user_id): Path<u32>,
    Query(query): Query<PostQuery>,
) -> Json<ListResponse<Post>> {
    println!(
        "  [Handler] GET /users/{}/posts?page={}&limit={}&search={:?}",
        user_id, query.page, query.limit, query.search
    );

    let posts = state.posts.lock().await;

    let filtered: Vec<Post> = posts
        .iter()
        .filter(|p| {
            let user_match = p.user_id == user_id;
            let search_match = query.search.as_ref()
                .map(|s| p.title.to_lowercase().contains(&s.to_lowercase()))
                .unwrap_or(true);
            user_match && search_match
        })
        .cloned()
        .collect();

    let total = filtered.len();
    let start = ((query.page - 1) * query.limit) as usize;
    let items: Vec<Post> = filtered
        .into_iter()
        .skip(start)
        .take(query.limit as usize)
        .collect();

    Json(ListResponse {
        page: query.page,
        limit: query.limit,
        total,
        items,
    })
}

// 6.7 通配符路径
async fn serve_file(Path(path): Path<String>) -> String {
    println!("  [Handler] GET /files/*path - {}", path);
    format!("Serving file: {}", path)
}

// ===== 7. 路由配置 =====

fn create_app(state: SharedState) -> Router {
    Router::new()
        // 用户相关
        .route("/users", get(list_users))
        .route("/users/filter", get(filter_users))
        .route("/users/:id", get(get_user))
        .route("/users/:user_id/posts", get(get_user_posts))
        .route("/users/:user_id/posts/:post_id", get(get_user_post))
        // 评论
        .route("/posts/:post_id/comments/:comment_id", get(get_comment))
        // 文件（通配符）
        .route("/files/*path", get(serve_file))
        .with_state(state)
}

// ===== 8. 主函数 =====

#[tokio::main]
async fn main() {
    println!("=== Axum Path/Query 提取器示例 ===\n");

    let state = Arc::new(AppState::new());
    let app = create_app(state);

    println!("API 端点：");
    println!("  GET /users                              - 分页列表");
    println!("  GET /users/filter?role=admin&search=ali - 过滤查询");
    println!("  GET /users/:id                          - 获取用户");
    println!("  GET /users/:user_id/posts               - 用户的帖子（分页+搜索）");
    println!("  GET /users/:user_id/posts/:post_id      - 用户的单个帖子");
    println!("  GET /posts/:post_id/comments/:comment_id - 帖子的评论");
    println!("  GET /files/*path                        - 通配符路径");
    println!();

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
    println!("服务器启动: http://127.0.0.1:3000\n");

    println!("测试命令：");
    println!("  # 分页");
    println!("  curl 'http://127.0.0.1:3000/users?page=1&limit=2'");
    println!();
    println!("  # 过滤");
    println!("  curl 'http://127.0.0.1:3000/users/filter?role=admin'");
    println!("  curl 'http://127.0.0.1:3000/users/filter?search=bob'");
    println!();
    println!("  # 单个资源");
    println!("  curl http://127.0.0.1:3000/users/1");
    println!("  curl http://127.0.0.1:3000/users/999  # 404");
    println!();
    println!("  # 嵌套资源");
    println!("  curl 'http://127.0.0.1:3000/users/1/posts?search=rust'");
    println!("  curl http://127.0.0.1:3000/users/1/posts/1");
    println!("  curl http://127.0.0.1:3000/posts/1/comments/1");
    println!();
    println!("  # 通配符");
    println!("  curl http://127.0.0.1:3000/files/docs/readme.md");

    axum::serve(listener, app).await.unwrap();
}
```

### Cargo.toml 依赖

```toml
[package]
name = "axum-path-query-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

### HTTP 请求测试

```bash
# 分页查询
curl 'http://127.0.0.1:3000/users?page=1&limit=2' | jq
# {"page":1,"limit":2,"total":3,"items":[{"id":1,"name":"Alice","role":"admin"},{"id":2,"name":"Bob","role":"user"}]}

# 过滤查询
curl 'http://127.0.0.1:3000/users/filter?role=admin' | jq
# [{"id":1,"name":"Alice","role":"admin"}]

# Path 参数
curl http://127.0.0.1:3000/users/1 | jq
# {"id":1,"name":"Alice","role":"admin"}

# Path + Query 组合
curl 'http://127.0.0.1:3000/users/1/posts?search=rust' | jq
# {"page":1,"limit":10,"total":1,"items":[{"id":1,"user_id":1,"title":"Rust入门","content":"..."}]}

# 多路径参数
curl http://127.0.0.1:3000/users/1/posts/1 | jq
# {"id":1,"user_id":1,"title":"Rust入门","content":"..."}

# 通配符路径
curl http://127.0.0.1:3000/files/docs/api/readme.md
# Serving file: docs/api/readme.md
```

---

## 8. 【面试必问】

### 问题1："Path 和 Query 提取器有什么区别？各自适用什么场景？"

**普通回答（❌ 不出彩）：**
"Path 提取路径参数，Query 提取查询参数。"

**出彩回答（✅ 推荐）：**

> **Path 和 Query 是 Axum 提取 URL 参数的两种方式，有明确的使用场景：**
>
> **1. Path<T> - 资源标识**
> - 用于标识具体资源：`/users/123`
> - RESTful 设计的核心：资源路径
> - 通常是必需的（缺失 = 404）
> - 适合：ID、slug、资源层级关系
>
> **2. Query<T> - 可选控制**
> - 用于过滤、分页、排序：`?page=1&sort=name`
> - 通常是可选的（用 Option 或 default）
> - 不改变资源本身，只改变返回方式
> - 适合：分页、搜索、过滤、排序
>
> **实际应用模式**：
> ```rust
> // GET /users/:user_id/posts?page=1&limit=10&search=rust
> async fn get_user_posts(
>     Path(user_id): Path<u32>,        // 必需：标识哪个用户
>     Query(params): Query<ListParams>, // 可选：控制返回方式
> ) { }
> ```
>
> **RESTful 最佳实践**：
> - Path：名词（资源），必需
> - Query：动词修饰（怎么返回），可选
> - 不要在 Query 中传递资源 ID

**为什么这个回答出彩？**
1. ✅ 明确区分使用场景
2. ✅ 联系 RESTful 设计原则
3. ✅ 给出代码示例
4. ✅ 提供最佳实践建议

---

### 问题2："如何处理 Path/Query 参数解析失败的情况？"

**普通回答（❌ 不出彩）：**
"Axum 会自动返回 400 错误。"

**出彩回答（✅ 推荐）：**

> **Axum 提供了多种处理参数解析失败的方式：**
>
> **1. 默认行为**：自动返回 400/404
> - Path 参数类型不匹配 → 400 Bad Request
> - 路由不匹配 → 404 Not Found
>
> **2. 使用 Result 自定义错误**：
> ```rust
> use axum::extract::rejection::PathRejection;
>
> async fn get_user(
>     path: Result<Path<u32>, PathRejection>,
> ) -> impl IntoResponse {
>     match path {
>         Ok(Path(id)) => Json(user).into_response(),
>         Err(e) => {
>             let error = json!({"error": format!("Invalid ID: {}", e)});
>             (StatusCode::BAD_REQUEST, Json(error)).into_response()
>         }
>     }
> }
> ```
>
> **3. Query 参数防御性设计**：
> ```rust
> #[derive(Deserialize)]
> struct SafeQuery {
>     page: Option<u32>,     // 缺失 = None，不会 400
>     #[serde(default)]
>     limit: u32,            // 缺失 = 0，不会 400
> }
> ```
>
> **4. 自定义验证**：
> ```rust
> async fn handler(Query(params): Query<Params>) -> Result<..., AppError> {
>     if params.limit > 100 {
>         return Err(AppError::BadRequest("Limit too large"));
>     }
>     // ...
> }
> ```
>
> **最佳实践**：Query 参数使用 Option 或 default，Path 参数保持必需。

**为什么这个回答出彩？**
1. ✅ 列举多种处理方式
2. ✅ 提供代码示例
3. ✅ 区分 Path 和 Query 的不同策略
4. ✅ 给出最佳实践

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：Path<T> 基础 📍

**一句话：** Path<T> 从 URL 路径中提取参数，如 `/users/:id` 中的 `id`。

**举例：**
```rust
// 路由：/users/:id
async fn get_user(Path(id): Path<u32>) -> String {
    format!("User {}", id)
}
```

**应用：** RESTful API 中标识具体资源。

---

### 卡片2：Query<T> 基础 🔍

**一句话：** Query<T> 从 URL 查询字符串中提取参数，如 `?page=1&limit=10`。

**举例：**
```rust
#[derive(Deserialize)]
struct Params { page: Option<u32> }

async fn list(Query(params): Query<Params>) {
    let page = params.page.unwrap_or(1);
}
```

**应用：** 分页、过滤、排序等可选参数。

---

### 卡片3：多 Path 参数 🔗

**一句话：** 多个路径参数用元组 `Path<(T1, T2)>` 或结构体提取。

**举例：**
```rust
// 元组方式
Path((user_id, post_id)): Path<(u32, u32)>

// 结构体方式（推荐）
#[derive(Deserialize)]
struct PathParams { user_id: u32, post_id: u32 }
Path(params): Path<PathParams>
```

**应用：** 嵌套资源路由如 `/users/:user_id/posts/:post_id`。

---

### 卡片4：Query 默认值 🎯

**一句话：** 用 `#[serde(default)]` 或 Option<T> 处理可选查询参数。

**举例：**
```rust
#[derive(Deserialize)]
struct Query {
    #[serde(default = "default_page")]
    page: u32,
    search: Option<String>,
}
fn default_page() -> u32 { 1 }
```

**应用：** 确保 API 在缺少参数时也能正常工作。

---

### 卡片5：Path + Query 组合 🔄

**一句话：** Path 和 Query 可以同时使用，分别提取不同类型的参数。

**举例：**
```rust
// GET /users/:id/posts?page=1
async fn get_user_posts(
    Path(user_id): Path<u32>,
    Query(params): Query<ListParams>,
) { }
```

**应用：** 典型场景：获取某用户的帖子列表（带分页）。

---

### 卡片6：通配符路径 *path 🌟

**一句话：** `*path` 匹配剩余所有路径段，提取为 String。

**举例：**
```rust
// 路由：/files/*path
async fn serve(Path(path): Path<String>) {
    // /files/a/b/c.txt → path = "a/b/c.txt"
}
```

**应用：** 静态文件服务、代理转发。

---

### 卡片7：参数类型转换 🔧

**一句话：** Path/Query 自动将字符串转换为目标类型，失败返回 400。

**举例：**
```rust
Path(id): Path<u32>    // "123" → 123
Path(id): Path<Uuid>   // "550e..." → Uuid
Query(q): Query<bool>  // "true" → true
```

**应用：** 无需手动 parse，类型安全有保证。

---

### 卡片8：参数验证 ✅

**一句话：** 使用 Result 或自定义验证逻辑处理无效参数。

**举例：**
```rust
async fn handler(
    Query(params): Query<Params>,
) -> Result<Json<Data>, AppError> {
    if params.limit > 100 {
        return Err(AppError::BadRequest("Limit too large"));
    }
    Ok(Json(data))
}
```

**应用：** 防止恶意请求，保护服务器资源。

---

### 卡片9：RESTful 设计原则 📐

**一句话：** Path 标识资源（名词），Query 控制返回（修饰词）。

**举例：**
```
✅ GET /users/123           → Path: 资源 ID
✅ GET /users?role=admin    → Query: 过滤条件
❌ GET /users?id=123        → 不推荐：ID 应在 Path 中
```

**应用：** 设计清晰、符合规范的 API。

---

### 卡片10：完整模式 🚀

**一句话：** 生产级 API = Path（资源标识）+ Query（可选控制）+ 验证 + 错误处理。

**举例：**
```rust
async fn get_user_posts(
    State(db): State<DbPool>,
    Path(user_id): Path<u32>,
    Query(params): Query<ListParams>,
) -> Result<Json<Response>, AppError> {
    // 验证用户存在
    let user = db.get_user(user_id).await?
        .ok_or(AppError::NotFound)?;
    // 获取数据
    let posts = db.list_posts(user_id, params).await?;
    Ok(Json(Response { user, posts }))
}
```

**应用：** 这是 Axum API Handler 的标准模式。

---

## 10. 【一句话总结】

**Path<T> 和 Query<T> 是 Axum 处理 URL 参数的核心提取器：Path 从路径中提取资源标识（如 `/users/:id`），Query 从查询字符串中提取可选参数（如 `?page=1`），两者结合 Serde 反序列化提供类型安全的参数处理，是构建 RESTful API 的基础工具。**

---

## 附录

### 学习检查清单 ✅

#### 基础理解
- [ ] 理解 Path 和 Query 的区别
- [ ] 知道 :param 和 *path 的区别
- [ ] 理解 Serde 反序列化的作用

#### 代码实践
- [ ] 能提取单个/多个路径参数
- [ ] 能定义带默认值的查询参数
- [ ] 能组合使用 Path + Query
- [ ] 能处理参数验证错误

#### Web 开发应用
- [ ] 能设计 RESTful 风格的 API
- [ ] 知道参数放 Path 还是 Query
- [ ] 能实现分页、过滤、排序功能

---

### 下一步学习建议 🎯

1. **共享状态 State**：学习 Handler 间共享数据
2. **错误处理模式**：构建统一的错误响应系统
3. **自定义提取器**：实现 FromRequest trait
4. **验证库集成**：使用 validator 进行参数验证

---

### 参考资源 📚

- [Axum 文档 - Path](https://docs.rs/axum/latest/axum/extract/struct.Path.html)
- [Axum 文档 - Query](https://docs.rs/axum/latest/axum/extract/struct.Query.html)
- [Serde 文档](https://serde.rs/)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 掌握 Path 和 Query 提取器，你已经能处理各种 URL 参数了！
