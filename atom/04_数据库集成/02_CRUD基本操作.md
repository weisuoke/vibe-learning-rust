# CRUD 基本操作

## 1. 【30字核心】

**CRUD 是数据库的四种基本操作：Create（创建）、Read（读取）、Update（更新）、Delete（删除），是 Web API 的核心数据交互方式。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### CRUD 的第一性原理 🎯

#### 1. 最基础的定义

**CRUD = 数据生命周期的完整操作集**

- **C**reate（创建）：让数据**从无到有**
- **R**ead（读取）：让数据**被看见**
- **U**pdate（更新）：让数据**发生变化**
- **D**elete（删除）：让数据**从有到无**

仅此而已！任何数据系统都逃不出这四种操作。

#### 2. 为什么需要 CRUD？

**核心问题：应用程序如何与持久化数据交互？**

数据的生命周期：
```
用户注册 → 创建账户（Create）
用户登录 → 查询账户（Read）
用户改密码 → 更新账户（Update）
用户注销 → 删除账户（Delete）
```

**CRUD 是数据和应用程序之间的"通用语言"**：
- 所有编程语言都支持
- 所有数据库都支持
- 所有 Web API 都基于此

#### 3. CRUD 的三层价值

##### 价值1：标准化数据操作 📐

**统一的操作接口，降低学习和维护成本**

| 操作 | SQL 语句 | HTTP 方法 | RESTful 语义 |
|------|---------|----------|--------------|
| Create | INSERT | POST | 创建资源 |
| Read | SELECT | GET | 获取资源 |
| Update | UPDATE | PUT/PATCH | 修改资源 |
| Delete | DELETE | DELETE | 删除资源 |

```rust
// Rust SQLx：四种操作对应四种方法
sqlx::query("INSERT INTO users ...").execute(&pool).await?;  // Create
sqlx::query("SELECT * FROM users").fetch_all(&pool).await?;   // Read
sqlx::query("UPDATE users SET ...").execute(&pool).await?;    // Update
sqlx::query("DELETE FROM users ...").execute(&pool).await?;   // Delete
```

##### 价值2：防止 SQL 注入 🛡️

**参数化查询是安全的 CRUD 基础**

```rust
// ❌ 危险：字符串拼接（SQL 注入风险）
let query = format!("SELECT * FROM users WHERE name = '{}'", user_input);
// 如果 user_input = "'; DROP TABLE users; --"，数据库就没了！

// ✅ 安全：参数化查询
sqlx::query("SELECT * FROM users WHERE name = $1")
    .bind(user_input)  // 自动转义特殊字符
    .fetch_all(&pool)
    .await?;
```

##### 价值3：类型安全 🔒

**Rust + SQLx 提供编译时 SQL 检查**

```rust
// 使用 query! 宏：编译时检查 SQL 语法和类型
let user = sqlx::query!(
    "SELECT id, name, email FROM users WHERE id = $1",
    user_id
)
.fetch_one(&pool)
.await?;

// 如果 users 表没有 email 列，编译就会报错！
println!("User: {}, {}", user.id, user.name);
```

#### 4. 从第一性原理推导 Web API

**推理链：**
```
1. Web 应用需要存储和管理数据（用户、商品、订单...）
   ↓
2. 数据需要持久化到数据库
   ↓
3. 用户通过 HTTP 请求操作数据
   ↓
4. HTTP 方法映射到数据操作：
   - POST   → Create（创建）
   - GET    → Read（读取）
   - PUT    → Update（更新）
   - DELETE → Delete（删除）
   ↓
5. 后端用 SQL 语句执行这些操作：
   - INSERT → 插入数据
   - SELECT → 查询数据
   - UPDATE → 修改数据
   - DELETE → 删除数据
   ↓
6. Rust + SQLx + Axum：
   - 类型安全的 SQL 执行
   - 参数化防注入
   - 异步高性能
```

#### 5. 一句话总结第一性原理

**CRUD 是数据生命周期的完整表达，通过 SQLx 的参数化查询实现安全、类型安全的数据库操作。**

---

## 3. 【3个核心概念】

### 核心概念1：`sqlx::query` 与 `sqlx::query_as` 📝

**一句话定义：`query` 返回原始行数据，`query_as` 自动映射到 Rust 结构体。**

#### 详细解释

| 方法 | 返回类型 | 适用场景 |
|------|---------|---------|
| `query` | `PgRow` | 动态查询、简单查询 |
| `query_as` | `T: FromRow` | 需要映射到结构体 |
| `query!` | 匿名结构体 | 编译时检查 SQL |
| `query_as!` | 指定结构体 | 编译时检查 + 映射 |

#### 代码示例

```rust
use sqlx::{FromRow, PgPool};
use serde::{Deserialize, Serialize};

// 定义结构体，派生 FromRow 用于自动映射
#[derive(Debug, Serialize, Deserialize, FromRow)]
struct User {
    id: i32,
    name: String,
    email: String,
}

// 方式1：query - 返回原始行
async fn query_raw(pool: &PgPool) -> Result<(), sqlx::Error> {
    let row = sqlx::query("SELECT id, name FROM users WHERE id = $1")
        .bind(1)
        .fetch_one(pool)
        .await?;

    // 手动提取字段
    let id: i32 = row.get("id");
    let name: String = row.get("name");
    println!("User: {} - {}", id, name);
    Ok(())
}

// 方式2：query_as - 自动映射到结构体
async fn query_mapped(pool: &PgPool) -> Result<User, sqlx::Error> {
    let user = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE id = $1"
    )
    .bind(1)
    .fetch_one(pool)
    .await?;

    println!("User: {:?}", user);
    Ok(user)
}

// 方式3：query! 宏 - 编译时检查（需要 DATABASE_URL 环境变量）
async fn query_checked(pool: &PgPool) -> Result<(), sqlx::Error> {
    let user = sqlx::query!(
        "SELECT id, name, email FROM users WHERE id = $1",
        1i32
    )
    .fetch_one(pool)
    .await?;

    // 编译器自动推断类型
    println!("User: {} - {} - {}", user.id, user.name, user.email);
    Ok(())
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::{Path, State}, Json};

// GET /users/:id - 获取单个用户
async fn get_user(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
) -> Result<Json<User>, StatusCode> {
    sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE id = $1"
    )
    .bind(id)
    .fetch_optional(&pool)  // 可能不存在
    .await
    .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?
    .map(Json)
    .ok_or(StatusCode::NOT_FOUND)
}
```

---

### 核心概念2：参数绑定（防 SQL 注入）🛡️

**一句话定义：使用 `.bind()` 传递参数，SQLx 自动处理转义和类型转换，完全防止 SQL 注入。**

#### 详细解释

**为什么参数绑定能防止 SQL 注入？**
- 参数和 SQL 语句分开发送给数据库
- 数据库知道参数是"数据"而不是"指令"
- 即使参数包含 SQL 关键字，也只会被当作字符串处理

#### 代码示例

```rust
// ===== SQL 注入演示 =====

// ❌ 危险：字符串拼接
async fn unsafe_query(pool: &PgPool, user_input: &str) {
    // 如果 user_input = "'; DROP TABLE users; --"
    let query = format!(
        "SELECT * FROM users WHERE name = '{}'",
        user_input
    );
    // 实际执行的 SQL：
    // SELECT * FROM users WHERE name = ''; DROP TABLE users; --'
    // 数据库表被删除了！
}

// ✅ 安全：参数绑定
async fn safe_query(pool: &PgPool, user_input: &str) -> Result<Vec<User>, sqlx::Error> {
    let users = sqlx::query_as::<_, User>(
        "SELECT * FROM users WHERE name = $1"
    )
    .bind(user_input)  // 自动转义
    .fetch_all(pool)
    .await?;

    // 实际执行：参数 "'; DROP TABLE users; --" 被当作普通字符串
    // 查询用户名等于这个奇怪字符串的用户（结果为空，但数据安全）
    Ok(users)
}

// ===== 多参数绑定 =====

async fn multi_bind(pool: &PgPool) -> Result<(), sqlx::Error> {
    // 按顺序绑定参数（$1, $2, $3...）
    sqlx::query(
        "INSERT INTO users (name, email, age) VALUES ($1, $2, $3)"
    )
    .bind("Alice")      // $1
    .bind("alice@example.com")  // $2
    .bind(25i32)        // $3
    .execute(pool)
    .await?;

    Ok(())
}

// ===== 可选参数 =====

async fn optional_bind(pool: &PgPool, email: Option<&str>) -> Result<Vec<User>, sqlx::Error> {
    // Option<T> 自动转换为 SQL NULL
    let users = sqlx::query_as::<_, User>(
        "SELECT * FROM users WHERE email = $1 OR $1 IS NULL"
    )
    .bind(email)  // None -> NULL
    .fetch_all(pool)
    .await?;

    Ok(users)
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::{Query, State}, Json};
use serde::Deserialize;

#[derive(Deserialize)]
struct SearchParams {
    name: Option<String>,
    email: Option<String>,
}

// GET /users/search?name=alice&email=alice@example.com
async fn search_users(
    State(pool): State<PgPool>,
    Query(params): Query<SearchParams>,
) -> Json<Vec<User>> {
    // 安全地处理用户输入
    let users = sqlx::query_as::<_, User>(
        r#"
        SELECT id, name, email FROM users
        WHERE ($1::text IS NULL OR name ILIKE '%' || $1 || '%')
          AND ($2::text IS NULL OR email ILIKE '%' || $2 || '%')
        "#
    )
    .bind(&params.name)   // 用户输入被安全转义
    .bind(&params.email)
    .fetch_all(&pool)
    .await
    .unwrap_or_default();

    Json(users)
}
```

---

### 核心概念3：fetch 方法族（获取结果）📊

**一句话定义：SQLx 提供多种 fetch 方法，根据预期结果数量选择合适的方法。**

#### 详细解释

| 方法 | 返回类型 | 适用场景 |
|------|---------|---------|
| `fetch_one` | `T` | 确定有且仅有一行结果 |
| `fetch_optional` | `Option<T>` | 可能有0或1行结果 |
| `fetch_all` | `Vec<T>` | 获取所有结果 |
| `fetch` | `Stream<T>` | 流式获取大量结果 |
| `execute` | `PgQueryResult` | 不需要返回数据（INSERT/UPDATE/DELETE） |

#### 代码示例

```rust
// ===== fetch_one：确定有且仅有一行 =====
async fn get_user_count(pool: &PgPool) -> Result<i64, sqlx::Error> {
    let (count,): (i64,) = sqlx::query_as("SELECT COUNT(*) FROM users")
        .fetch_one(pool)
        .await?;
    Ok(count)
}

// ===== fetch_optional：可能没有结果 =====
async fn find_user_by_email(pool: &PgPool, email: &str) -> Result<Option<User>, sqlx::Error> {
    let user = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE email = $1"
    )
    .bind(email)
    .fetch_optional(pool)  // 返回 Option<User>
    .await?;

    Ok(user)
}

// ===== fetch_all：获取所有结果 =====
async fn get_all_users(pool: &PgPool) -> Result<Vec<User>, sqlx::Error> {
    let users = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users ORDER BY id"
    )
    .fetch_all(pool)
    .await?;

    Ok(users)
}

// ===== fetch：流式获取（大数据集） =====
use futures::TryStreamExt;

async fn process_all_users(pool: &PgPool) -> Result<(), sqlx::Error> {
    let mut stream = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users"
    )
    .fetch(pool);  // 返回 Stream

    // 逐行处理，不会一次性加载到内存
    while let Some(user) = stream.try_next().await? {
        println!("Processing: {:?}", user);
    }

    Ok(())
}

// ===== execute：不需要返回数据 =====
async fn delete_user(pool: &PgPool, id: i32) -> Result<u64, sqlx::Error> {
    let result = sqlx::query("DELETE FROM users WHERE id = $1")
        .bind(id)
        .execute(pool)
        .await?;

    Ok(result.rows_affected())  // 返回影响的行数
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    Json,
};

// GET /users/:id - 获取用户（可能不存在）
async fn get_user(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
) -> Result<Json<User>, StatusCode> {
    sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE id = $1"
    )
    .bind(id)
    .fetch_optional(&pool)
    .await
    .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?
    .map(Json)
    .ok_or(StatusCode::NOT_FOUND)  // None -> 404
}

// GET /users - 获取所有用户
async fn list_users(
    State(pool): State<PgPool>,
) -> Json<Vec<User>> {
    let users = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users"
    )
    .fetch_all(&pool)
    .await
    .unwrap_or_default();

    Json(users)
}

// DELETE /users/:id - 删除用户
async fn delete_user(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
) -> StatusCode {
    let result = sqlx::query("DELETE FROM users WHERE id = $1")
        .bind(id)
        .execute(&pool)
        .await;

    match result {
        Ok(r) if r.rows_affected() > 0 => StatusCode::NO_CONTENT,
        Ok(_) => StatusCode::NOT_FOUND,
        Err(_) => StatusCode::INTERNAL_SERVER_ERROR,
    }
}
```

---

## 4. 【最小可用】

掌握以下内容，就能在 Rust Web 开发中实现完整的 CRUD 功能：

### 4.1 Create - 插入数据 ➕

```rust
use sqlx::PgPool;

// 插入单条数据
async fn create_user(pool: &PgPool, name: &str, email: &str) -> Result<i32, sqlx::Error> {
    // RETURNING id 返回新插入的 ID
    let (id,): (i32,) = sqlx::query_as(
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id"
    )
    .bind(name)
    .bind(email)
    .fetch_one(pool)
    .await?;

    Ok(id)
}

// 批量插入
async fn create_users_batch(pool: &PgPool, users: &[(String, String)]) -> Result<(), sqlx::Error> {
    for (name, email) in users {
        sqlx::query("INSERT INTO users (name, email) VALUES ($1, $2)")
            .bind(name)
            .bind(email)
            .execute(pool)
            .await?;
    }
    Ok(())
}
```

### 4.2 Read - 查询数据 📖

```rust
use sqlx::{FromRow, PgPool};

#[derive(FromRow)]
struct User {
    id: i32,
    name: String,
    email: String,
}

// 查询单条
async fn get_user(pool: &PgPool, id: i32) -> Result<Option<User>, sqlx::Error> {
    sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE id = $1"
    )
    .bind(id)
    .fetch_optional(pool)
    .await
}

// 查询多条
async fn list_users(pool: &PgPool) -> Result<Vec<User>, sqlx::Error> {
    sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users ORDER BY id"
    )
    .fetch_all(pool)
    .await
}

// 条件查询
async fn search_users(pool: &PgPool, keyword: &str) -> Result<Vec<User>, sqlx::Error> {
    sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE name ILIKE $1"
    )
    .bind(format!("%{}%", keyword))
    .fetch_all(pool)
    .await
}
```

### 4.3 Update - 更新数据 ✏️

```rust
// 更新单条
async fn update_user(
    pool: &PgPool,
    id: i32,
    name: &str,
    email: &str,
) -> Result<bool, sqlx::Error> {
    let result = sqlx::query(
        "UPDATE users SET name = $1, email = $2 WHERE id = $3"
    )
    .bind(name)
    .bind(email)
    .bind(id)
    .execute(pool)
    .await?;

    Ok(result.rows_affected() > 0)  // 是否更新成功
}

// 部分更新（只更新非空字段）
async fn patch_user(
    pool: &PgPool,
    id: i32,
    name: Option<&str>,
    email: Option<&str>,
) -> Result<bool, sqlx::Error> {
    let result = sqlx::query(
        r#"
        UPDATE users
        SET name = COALESCE($1, name),
            email = COALESCE($2, email)
        WHERE id = $3
        "#
    )
    .bind(name)
    .bind(email)
    .bind(id)
    .execute(pool)
    .await?;

    Ok(result.rows_affected() > 0)
}
```

### 4.4 Delete - 删除数据 🗑️

```rust
// 删除单条
async fn delete_user(pool: &PgPool, id: i32) -> Result<bool, sqlx::Error> {
    let result = sqlx::query("DELETE FROM users WHERE id = $1")
        .bind(id)
        .execute(pool)
        .await?;

    Ok(result.rows_affected() > 0)
}

// 批量删除
async fn delete_users(pool: &PgPool, ids: &[i32]) -> Result<u64, sqlx::Error> {
    let result = sqlx::query("DELETE FROM users WHERE id = ANY($1)")
        .bind(ids)
        .execute(pool)
        .await?;

    Ok(result.rows_affected())
}

// 软删除（推荐）
async fn soft_delete_user(pool: &PgPool, id: i32) -> Result<bool, sqlx::Error> {
    let result = sqlx::query(
        "UPDATE users SET deleted_at = NOW() WHERE id = $1 AND deleted_at IS NULL"
    )
    .bind(id)
    .execute(pool)
    .await?;

    Ok(result.rows_affected() > 0)
}
```

### 这些知识足以：

- ✅ 实现完整的用户管理 API
- ✅ 安全地处理用户输入（防 SQL 注入）
- ✅ 正确处理查询结果（存在/不存在/多条）
- ✅ 返回合适的 HTTP 状态码
- ✅ 为后续学习事务处理打基础

---

## 5. 【1个类比】

用前端开发的概念来理解 CRUD 操作：

### 类比1：CRUD = fetch API 的 HTTP 方法 🌐

**相似性**：前端 fetch 的 HTTP 方法对应后端的 CRUD 操作。

```javascript
// 前端：使用 fetch API
// Create
await fetch('/api/users', {
  method: 'POST',
  body: JSON.stringify({ name: 'Alice', email: 'alice@example.com' })
});

// Read
await fetch('/api/users/1');

// Update
await fetch('/api/users/1', {
  method: 'PUT',
  body: JSON.stringify({ name: 'Alice Smith' })
});

// Delete
await fetch('/api/users/1', { method: 'DELETE' });
```

```rust
// 后端：使用 SQLx
// Create
sqlx::query("INSERT INTO users (name, email) VALUES ($1, $2)")
    .bind("Alice").bind("alice@example.com")
    .execute(&pool).await?;

// Read
sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = $1")
    .bind(1)
    .fetch_one(&pool).await?;

// Update
sqlx::query("UPDATE users SET name = $1 WHERE id = $2")
    .bind("Alice Smith").bind(1)
    .execute(&pool).await?;

// Delete
sqlx::query("DELETE FROM users WHERE id = $1")
    .bind(1)
    .execute(&pool).await?;
```

---

### 类比2：参数绑定 = 模板字符串的安全版本 🔒

**相似性**：JavaScript 模板字符串可能有 XSS 风险，SQL 参数绑定解决了 SQL 注入风险。

```javascript
// 前端：模板字符串（有 XSS 风险）
const userInput = '<script>alert("xss")</script>';

// ❌ 危险：直接插入 HTML
element.innerHTML = `<div>Hello, ${userInput}</div>`;

// ✅ 安全：使用 textContent
element.textContent = `Hello, ${userInput}`;

// 或使用框架的自动转义
// React: <div>Hello, {userInput}</div>  // 自动转义
```

```rust
// 后端：SQL 参数绑定
let user_input = "'; DROP TABLE users; --";

// ❌ 危险：字符串拼接
let sql = format!("SELECT * FROM users WHERE name = '{}'", user_input);

// ✅ 安全：参数绑定（SQLx 自动转义）
sqlx::query("SELECT * FROM users WHERE name = $1")
    .bind(user_input)  // 自动转义特殊字符
    .fetch_all(&pool)
    .await?;
```

---

### 类比3：query_as = TypeScript 类型断言 📐

**相似性**：TypeScript 需要类型断言来告诉编译器数据的形状，SQLx 的 `query_as` 指定返回类型。

```typescript
// 前端：TypeScript 类型断言
interface User {
  id: number;
  name: string;
  email: string;
}

// 从 API 获取数据，断言类型
const response = await fetch('/api/users');
const users = await response.json() as User[];  // 类型断言

// 现在 TypeScript 知道 users 的类型
users.forEach(user => {
  console.log(user.name);  // 类型安全
});
```

```rust
// 后端：SQLx query_as
#[derive(sqlx::FromRow)]
struct User {
    id: i32,
    name: String,
    email: String,
}

// 指定返回类型为 User
let users = sqlx::query_as::<_, User>(
    "SELECT id, name, email FROM users"
)
.fetch_all(&pool)
.await?;

// 现在 Rust 知道 users 的类型
for user in users {
    println!("{}", user.name);  // 类型安全
}
```

---

### 类比4：fetch_optional = Optional Chaining 🔗

**相似性**：JavaScript 的可选链处理可能不存在的值，SQLx 的 `fetch_optional` 处理可能不存在的行。

```javascript
// 前端：Optional Chaining
const user = await fetchUser(userId);

// ❌ 危险：直接访问可能不存在的属性
console.log(user.name);  // 如果 user 是 null/undefined 会报错

// ✅ 安全：Optional Chaining
console.log(user?.name);  // 如果 user 不存在返回 undefined

// 或者使用条件判断
if (user) {
  console.log(user.name);
} else {
  console.log('User not found');
}
```

```rust
// 后端：fetch_optional
let user = sqlx::query_as::<_, User>(
    "SELECT * FROM users WHERE id = $1"
)
.bind(user_id)
.fetch_optional(&pool)  // 返回 Option<User>
.await?;

// ✅ 安全：使用 Option 处理
match user {
    Some(u) => println!("Found: {}", u.name),
    None => println!("User not found"),
}

// 或者使用 if let
if let Some(user) = user {
    println!("Found: {}", user.name);
}

// 或者使用 ? 操作符配合 ok_or
let user = user.ok_or(StatusCode::NOT_FOUND)?;
```

---

### 类比5：rows_affected = 响应状态码 📊

**相似性**：前端根据响应状态码判断操作结果，后端根据 `rows_affected` 判断操作结果。

```javascript
// 前端：根据状态码判断操作结果
const response = await fetch('/api/users/1', { method: 'DELETE' });

if (response.status === 204) {
  console.log('删除成功');
} else if (response.status === 404) {
  console.log('用户不存在');
} else {
  console.log('删除失败');
}
```

```rust
// 后端：根据 rows_affected 判断操作结果
let result = sqlx::query("DELETE FROM users WHERE id = $1")
    .bind(user_id)
    .execute(&pool)
    .await?;

if result.rows_affected() > 0 {
    // 删除成功，返回 204 No Content
    Ok(StatusCode::NO_CONTENT)
} else {
    // 用户不存在，返回 404 Not Found
    Err(StatusCode::NOT_FOUND)
}
```

---

### 类比总结表

| 前端概念 | Rust CRUD 概念 | 核心相似点 |
|---------|---------------|------------|
| fetch POST/GET/PUT/DELETE | INSERT/SELECT/UPDATE/DELETE | HTTP 方法映射数据操作 |
| textContent 安全赋值 | `.bind()` 参数绑定 | 自动转义防注入 |
| TypeScript 类型断言 | `query_as` 类型映射 | 指定返回数据的类型 |
| Optional Chaining `?.` | `fetch_optional` | 安全处理可能不存在的值 |
| response.status | rows_affected | 判断操作是否成功 |
| JSON.parse 解析 | FromRow 派生 | 将原始数据转换为结构化类型 |

---

## 6. 【反直觉点】

### 误区1："字符串拼接 SQL 更灵活" ❌

#### 为什么错？

- 字符串拼接会导致 **SQL 注入漏洞**，这是 Web 安全最严重的问题之一
- 参数绑定同样灵活，而且更安全
- OWASP Top 10 安全风险中，注入攻击常年位居前列

#### 为什么人们容易这样错？

- 在其他语言（如 PHP、老版 Java）中习惯了字符串拼接
- 觉得参数绑定"麻烦"
- 没有意识到注入攻击的严重性

#### 正确理解：

```rust
// ❌ 错误：字符串拼接（SQL 注入漏洞）
async fn search_users_unsafe(pool: &PgPool, name: &str) -> Vec<User> {
    let sql = format!("SELECT * FROM users WHERE name = '{}'", name);
    // 如果 name = "'; DELETE FROM users; --"
    // 实际执行：SELECT * FROM users WHERE name = ''; DELETE FROM users; --'
    // 所有用户数据都被删除了！
    todo!()
}

// ✅ 正确：参数绑定（完全安全）
async fn search_users_safe(pool: &PgPool, name: &str) -> Result<Vec<User>, sqlx::Error> {
    sqlx::query_as::<_, User>(
        "SELECT * FROM users WHERE name = $1"
    )
    .bind(name)  // 即使 name 包含恶意代码，也只会被当作字符串
    .fetch_all(pool)
    .await
}

// ✅ 正确：动态 SQL 也可以安全实现
async fn search_users_dynamic(
    pool: &PgPool,
    name: Option<&str>,
    email: Option<&str>,
) -> Result<Vec<User>, sqlx::Error> {
    sqlx::query_as::<_, User>(
        r#"
        SELECT * FROM users
        WHERE ($1::text IS NULL OR name ILIKE '%' || $1 || '%')
          AND ($2::text IS NULL OR email ILIKE '%' || $2 || '%')
        "#
    )
    .bind(name)
    .bind(email)
    .fetch_all(pool)
    .await
}
```

---

### 误区2："fetch_one 和 fetch_optional 差不多" ❌

#### 为什么错？

- `fetch_one`：期望恰好有一行结果，否则**返回错误**
- `fetch_optional`：期望 0 或 1 行结果，返回 `Option`

选错方法会导致：
- 用 `fetch_one` 查询可能不存在的数据 → 程序 panic
- 用 `fetch_optional` 查询确定存在的数据 → 多余的 `Option` 处理

#### 为什么人们容易这样错？

- 没有仔细阅读文档
- 觉得"应该有数据"就用 `fetch_one`
- 没有考虑数据不存在的情况

#### 正确理解：

```rust
// ===== fetch_one：确定有且仅有一行 =====

// ✅ 正确用法：聚合查询（一定有结果）
async fn get_count(pool: &PgPool) -> Result<i64, sqlx::Error> {
    let (count,): (i64,) = sqlx::query_as("SELECT COUNT(*) FROM users")
        .fetch_one(pool)  // COUNT 总是返回一行
        .await?;
    Ok(count)
}

// ❌ 错误用法：查询可能不存在的记录
async fn get_user_wrong(pool: &PgPool, id: i32) -> Result<User, sqlx::Error> {
    sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = $1")
        .bind(id)
        .fetch_one(pool)  // 如果用户不存在会 panic！
        .await
}

// ===== fetch_optional：可能有0或1行 =====

// ✅ 正确用法：查询可能不存在的记录
async fn get_user_correct(pool: &PgPool, id: i32) -> Result<Option<User>, sqlx::Error> {
    sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = $1")
        .bind(id)
        .fetch_optional(pool)  // 返回 Option<User>
        .await
}

// 在 Axum handler 中的正确处理
async fn get_user_handler(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
) -> Result<Json<User>, StatusCode> {
    sqlx::query_as::<_, User>("SELECT * FROM users WHERE id = $1")
        .bind(id)
        .fetch_optional(&pool)
        .await
        .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?
        .map(Json)
        .ok_or(StatusCode::NOT_FOUND)  // None -> 404
}
```

---

### 误区3："UPDATE/DELETE 不需要检查 rows_affected" ❌

#### 为什么错？

- `rows_affected = 0` 意味着操作没有影响任何行
- 对于 UPDATE/DELETE，这通常意味着目标记录不存在
- 忽略这个检查会导致"静默失败"（用户以为操作成功了）

#### 为什么人们容易这样错？

- 假设数据一定存在
- 没有考虑并发场景（数据可能被其他请求删除）
- API 设计不够严谨

#### 正确理解：

```rust
// ❌ 错误：忽略 rows_affected
async fn update_user_wrong(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
    Json(data): Json<UpdateUser>,
) -> StatusCode {
    sqlx::query("UPDATE users SET name = $1 WHERE id = $2")
        .bind(&data.name)
        .bind(id)
        .execute(&pool)
        .await
        .unwrap();

    StatusCode::OK  // 即使用户不存在也返回 200，这是错误的！
}

// ✅ 正确：检查 rows_affected
async fn update_user_correct(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
    Json(data): Json<UpdateUser>,
) -> StatusCode {
    let result = sqlx::query("UPDATE users SET name = $1 WHERE id = $2")
        .bind(&data.name)
        .bind(id)
        .execute(&pool)
        .await;

    match result {
        Ok(r) if r.rows_affected() > 0 => StatusCode::OK,
        Ok(_) => StatusCode::NOT_FOUND,  // 用户不存在
        Err(_) => StatusCode::INTERNAL_SERVER_ERROR,
    }
}

// ✅ 更好：使用 RETURNING 确认更新成功
async fn update_user_best(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
    Json(data): Json<UpdateUser>,
) -> Result<Json<User>, StatusCode> {
    sqlx::query_as::<_, User>(
        "UPDATE users SET name = $1 WHERE id = $2 RETURNING id, name, email"
    )
    .bind(&data.name)
    .bind(id)
    .fetch_optional(&pool)
    .await
    .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?
    .map(Json)
    .ok_or(StatusCode::NOT_FOUND)
}
```

---

## 7. 【实战代码】

以下是完整可运行的 CRUD API 示例：

```rust
//! 完整的 CRUD API 示例
//!
//! Cargo.toml 依赖：
//! ```toml
//! [dependencies]
//! axum = "0.7"
//! tokio = { version = "1", features = ["full"] }
//! sqlx = { version = "0.7", features = ["runtime-tokio", "postgres"] }
//! serde = { version = "1", features = ["derive"] }
//! serde_json = "1"
//! ```

use axum::{
    extract::{Path, Query, State},
    http::StatusCode,
    routing::{get, post},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use sqlx::{postgres::PgPool, FromRow};

// ===== 1. 数据模型 =====

#[derive(Debug, Serialize, Deserialize, FromRow)]
struct User {
    id: i32,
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
struct ListParams {
    limit: Option<i64>,
    offset: Option<i64>,
}

// ===== 2. 数据库初始化 =====

async fn init_db(pool: &PgPool) -> Result<(), sqlx::Error> {
    // 创建用户表
    sqlx::query(
        r#"
        CREATE TABLE IF NOT EXISTS users (
            id SERIAL PRIMARY KEY,
            name VARCHAR(100) NOT NULL,
            email VARCHAR(100) NOT NULL UNIQUE,
            created_at TIMESTAMP DEFAULT NOW()
        )
        "#
    )
    .execute(pool)
    .await?;

    println!("数据库表初始化完成");
    Ok(())
}

// ===== 3. CRUD Handlers =====

// CREATE - POST /users
async fn create_user(
    State(pool): State<PgPool>,
    Json(payload): Json<CreateUser>,
) -> Result<(StatusCode, Json<User>), StatusCode> {
    println!("[POST /users] 创建用户: {:?}", payload);

    let user = sqlx::query_as::<_, User>(
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id, name, email"
    )
    .bind(&payload.name)
    .bind(&payload.email)
    .fetch_one(&pool)
    .await
    .map_err(|e| {
        eprintln!("创建用户失败: {:?}", e);
        StatusCode::INTERNAL_SERVER_ERROR
    })?;

    println!("  创建成功: {:?}", user);
    Ok((StatusCode::CREATED, Json(user)))
}

// READ - GET /users
async fn list_users(
    State(pool): State<PgPool>,
    Query(params): Query<ListParams>,
) -> Result<Json<Vec<User>>, StatusCode> {
    let limit = params.limit.unwrap_or(10);
    let offset = params.offset.unwrap_or(0);

    println!("[GET /users] 获取用户列表 limit={}, offset={}", limit, offset);

    let users = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users ORDER BY id LIMIT $1 OFFSET $2"
    )
    .bind(limit)
    .bind(offset)
    .fetch_all(&pool)
    .await
    .map_err(|e| {
        eprintln!("查询用户失败: {:?}", e);
        StatusCode::INTERNAL_SERVER_ERROR
    })?;

    println!("  返回 {} 个用户", users.len());
    Ok(Json(users))
}

// READ - GET /users/:id
async fn get_user(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
) -> Result<Json<User>, StatusCode> {
    println!("[GET /users/{}] 获取单个用户", id);

    let user = sqlx::query_as::<_, User>(
        "SELECT id, name, email FROM users WHERE id = $1"
    )
    .bind(id)
    .fetch_optional(&pool)
    .await
    .map_err(|e| {
        eprintln!("查询用户失败: {:?}", e);
        StatusCode::INTERNAL_SERVER_ERROR
    })?
    .ok_or_else(|| {
        println!("  用户不存在");
        StatusCode::NOT_FOUND
    })?;

    println!("  找到用户: {:?}", user);
    Ok(Json(user))
}

// UPDATE - PUT /users/:id
async fn update_user(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
    Json(payload): Json<UpdateUser>,
) -> Result<Json<User>, StatusCode> {
    println!("[PUT /users/{}] 更新用户: {:?}", id, payload);

    // 使用 COALESCE 实现部分更新
    let user = sqlx::query_as::<_, User>(
        r#"
        UPDATE users
        SET name = COALESCE($1, name),
            email = COALESCE($2, email)
        WHERE id = $3
        RETURNING id, name, email
        "#
    )
    .bind(&payload.name)
    .bind(&payload.email)
    .bind(id)
    .fetch_optional(&pool)
    .await
    .map_err(|e| {
        eprintln!("更新用户失败: {:?}", e);
        StatusCode::INTERNAL_SERVER_ERROR
    })?
    .ok_or_else(|| {
        println!("  用户不存在");
        StatusCode::NOT_FOUND
    })?;

    println!("  更新成功: {:?}", user);
    Ok(Json(user))
}

// DELETE - DELETE /users/:id
async fn delete_user(
    State(pool): State<PgPool>,
    Path(id): Path<i32>,
) -> StatusCode {
    println!("[DELETE /users/{}] 删除用户", id);

    let result = sqlx::query("DELETE FROM users WHERE id = $1")
        .bind(id)
        .execute(&pool)
        .await;

    match result {
        Ok(r) if r.rows_affected() > 0 => {
            println!("  删除成功");
            StatusCode::NO_CONTENT
        }
        Ok(_) => {
            println!("  用户不存在");
            StatusCode::NOT_FOUND
        }
        Err(e) => {
            eprintln!("  删除失败: {:?}", e);
            StatusCode::INTERNAL_SERVER_ERROR
        }
    }
}

// ===== 4. 主函数 =====

#[tokio::main]
async fn main() {
    println!("========================================");
    println!("     CRUD API 示例 - Axum + SQLx");
    println!("========================================\n");

    // 连接数据库
    let database_url = std::env::var("DATABASE_URL")
        .unwrap_or_else(|_| "postgres://postgres:postgres@localhost/mydb".to_string());

    println!("连接数据库: {}", database_url);
    let pool = PgPool::connect(&database_url)
        .await
        .expect("无法连接数据库");

    // 初始化数据库
    init_db(&pool).await.expect("数据库初始化失败");

    // 构建路由
    let app = Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).put(update_user).delete(delete_user))
        .with_state(pool);

    // 启动服务器
    println!("\n服务器启动: http://127.0.0.1:3000");
    println!("\n测试 API:");
    println!("  # 创建用户");
    println!("  curl -X POST http://127.0.0.1:3000/users \\");
    println!("    -H 'Content-Type: application/json' \\");
    println!("    -d '{{\"name\":\"Alice\",\"email\":\"alice@example.com\"}}'");
    println!();
    println!("  # 获取所有用户");
    println!("  curl http://127.0.0.1:3000/users");
    println!();
    println!("  # 获取单个用户");
    println!("  curl http://127.0.0.1:3000/users/1");
    println!();
    println!("  # 更新用户");
    println!("  curl -X PUT http://127.0.0.1:3000/users/1 \\");
    println!("    -H 'Content-Type: application/json' \\");
    println!("    -d '{{\"name\":\"Alice Smith\"}}'");
    println!();
    println!("  # 删除用户");
    println!("  curl -X DELETE http://127.0.0.1:3000/users/1");
    println!();

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();

    axum::serve(listener, app).await.unwrap();
}
```

### 运行输出示例

```
========================================
     CRUD API 示例 - Axum + SQLx
========================================

连接数据库: postgres://postgres:postgres@localhost/mydb
数据库表初始化完成

服务器启动: http://127.0.0.1:3000

[POST /users] 创建用户: CreateUser { name: "Alice", email: "alice@example.com" }
  创建成功: User { id: 1, name: "Alice", email: "alice@example.com" }

[GET /users] 获取用户列表 limit=10, offset=0
  返回 1 个用户

[GET /users/1] 获取单个用户
  找到用户: User { id: 1, name: "Alice", email: "alice@example.com" }

[PUT /users/1] 更新用户: UpdateUser { name: Some("Alice Smith"), email: None }
  更新成功: User { id: 1, name: "Alice Smith", email: "alice@example.com" }

[DELETE /users/1] 删除用户
  删除成功
```

---

## 8. 【面试必问】

### 问题1："如何防止 SQL 注入？"

**普通回答（❌ 不出彩）：**
"使用参数化查询，不要拼接字符串。"

**出彩回答（✅ 推荐）：**

> **SQL 注入防护有多个层面：**
>
> 1. **参数化查询（核心）**：
>    ```rust
>    // 参数和 SQL 分开发送给数据库
>    sqlx::query("SELECT * FROM users WHERE name = $1")
>        .bind(user_input)  // 数据库知道这是"数据"不是"指令"
>    ```
>
> 2. **编译时检查（Rust 特有）**：
>    ```rust
>    // query! 宏在编译时检查 SQL 语法
>    sqlx::query!("SELECT id, name FROM users WHERE id = $1", user_id)
>    ```
>    如果表或列不存在，编译就会失败
>
> 3. **类型系统保护**：
>    - Rust 的类型系统确保 `bind` 的参数类型正确
>    - 不会出现将字符串绑定到整数字段的错误
>
> 4. **最小权限原则**：
>    - 数据库用户只授予必要的权限
>    - Web 应用用户不应该有 DROP TABLE 权限
>
> **在 Rust + SQLx 中**，参数绑定是强制的（没有不安全的字符串拼接 API），所以只要使用 SQLx，就默认是安全的。

---

### 问题2："fetch_one、fetch_optional、fetch_all 什么时候用？"

**普通回答（❌ 不出彩）：**
"fetch_one 获取一条，fetch_all 获取多条。"

**出彩回答（✅ 推荐）：**

> **选择 fetch 方法的关键是"预期结果数量"：**
>
> | 方法 | 预期结果 | 结果不符时 | 典型场景 |
> |------|---------|-----------|---------|
> | `fetch_one` | 恰好 1 行 | 返回 Error | COUNT(*)、SUM() 等聚合 |
> | `fetch_optional` | 0 或 1 行 | 返回 None | 按 ID 查询、登录验证 |
> | `fetch_all` | 0 到多行 | 返回空 Vec | 列表查询、搜索 |
> | `fetch` | 大量数据 | Stream 逐行 | 导出数据、批处理 |
>
> **常见错误**：用 `fetch_one` 查询可能不存在的记录
> ```rust
> // ❌ 危险
> sqlx::query("SELECT * FROM users WHERE id = $1")
>     .fetch_one(&pool)  // 用户不存在时 panic
>
> // ✅ 安全
> sqlx::query("SELECT * FROM users WHERE id = $1")
>     .fetch_optional(&pool)  // 返回 Option
> ```
>
> **在 Web API 中**：
> - GET /users/:id → `fetch_optional`（用户可能不存在，返回 404）
> - GET /users → `fetch_all`（返回列表）
> - 统计接口 → `fetch_one`（COUNT 一定有结果）

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：CRUD 是什么？🎯

**一句话：** CRUD 是数据库四种基本操作的缩写：Create、Read、Update、Delete。

**对应关系：**
| CRUD | SQL | HTTP |
|------|-----|------|
| Create | INSERT | POST |
| Read | SELECT | GET |
| Update | UPDATE | PUT/PATCH |
| Delete | DELETE | DELETE |

**应用：** 几乎所有 Web API 都是 CRUD 操作的组合。

---

### 卡片2：Insert 插入数据 ➕

**一句话：** 使用 `INSERT` 语句创建新记录，配合 `RETURNING` 获取新 ID。

**举例：**
```rust
let (id,): (i32,) = sqlx::query_as(
    "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id"
)
.bind("Alice")
.bind("alice@example.com")
.fetch_one(&pool)
.await?;
```

**应用：** POST /users 创建用户后返回新用户 ID。

---

### 卡片3：Select 查询数据 📖

**一句话：** 使用 `SELECT` 语句读取数据，配合 `query_as` 自动映射到结构体。

**举例：**
```rust
let users = sqlx::query_as::<_, User>(
    "SELECT id, name, email FROM users WHERE name LIKE $1"
)
.bind("%ali%")
.fetch_all(&pool)
.await?;
```

**应用：** GET /users 和 GET /users/:id 分别用 fetch_all 和 fetch_optional。

---

### 卡片4：Update 更新数据 ✏️

**一句话：** 使用 `UPDATE` 语句修改记录，用 `RETURNING` 返回更新后的数据。

**举例：**
```rust
let user = sqlx::query_as::<_, User>(
    "UPDATE users SET name = $1 WHERE id = $2 RETURNING id, name, email"
)
.bind("Alice Smith")
.bind(1)
.fetch_optional(&pool)
.await?;
```

**应用：** PUT /users/:id 更新用户信息。

---

### 卡片5：Delete 删除数据 🗑️

**一句话：** 使用 `DELETE` 语句删除记录，检查 `rows_affected` 确认是否成功。

**举例：**
```rust
let result = sqlx::query("DELETE FROM users WHERE id = $1")
    .bind(1)
    .execute(&pool)
    .await?;

if result.rows_affected() > 0 {
    println!("删除成功");
}
```

**应用：** DELETE /users/:id，根据 rows_affected 返回 204 或 404。

---

### 卡片6：参数绑定防注入 🛡️

**一句话：** 使用 `.bind()` 传递参数，永远不要字符串拼接 SQL。

**举例：**
```rust
// ❌ 危险
let sql = format!("SELECT * FROM users WHERE name = '{}'", user_input);

// ✅ 安全
sqlx::query("SELECT * FROM users WHERE name = $1")
    .bind(user_input)
    .fetch_all(&pool)
    .await?;
```

**应用：** 所有用户输入都必须通过 bind 传递。

---

### 卡片7：query 与 query_as 区别 📐

**一句话：** `query` 返回原始行，`query_as` 自动映射到结构体。

**举例：**
```rust
// query：手动提取字段
let row = sqlx::query("SELECT id, name FROM users").fetch_one(&pool).await?;
let id: i32 = row.get("id");

// query_as：自动映射
let user = sqlx::query_as::<_, User>("SELECT * FROM users")
    .fetch_one(&pool)
    .await?;
```

**应用：** 大多数情况用 `query_as`，更简洁类型安全。

---

### 卡片8：fetch 方法选择 📊

**一句话：** 根据预期结果数量选择 fetch 方法。

**选择指南：**
- 确定有 1 行：`fetch_one`
- 可能 0 或 1 行：`fetch_optional`
- 可能多行：`fetch_all`
- 大量数据：`fetch`（Stream）

**应用：** GET 单个资源用 fetch_optional，GET 列表用 fetch_all。

---

### 卡片9：execute 与 rows_affected 🔢

**一句话：** `execute` 用于不返回数据的操作，`rows_affected` 告诉你影响了多少行。

**举例：**
```rust
let result = sqlx::query("DELETE FROM users WHERE age < $1")
    .bind(18)
    .execute(&pool)
    .await?;

println!("删除了 {} 条记录", result.rows_affected());
```

**应用：** UPDATE/DELETE 后检查 rows_affected 判断操作是否成功。

---

### 卡片10：CRUD 最佳实践总结 🚀

**一句话：** 安全第一，类型安全，正确处理不存在的情况。

**最佳实践：**
1. 始终使用参数绑定
2. 使用 `query_as` 映射结构体
3. 正确选择 fetch 方法
4. 检查 `rows_affected`
5. 使用 `RETURNING` 获取更新后数据

**应用：** 遵循这些实践，写出安全、健壮的 CRUD API。

---

## 10. 【一句话总结】

**CRUD 是数据库的四种基本操作（Create/Read/Update/Delete），在 Rust 中使用 SQLx 的参数绑定确保安全，配合 query_as 实现类型安全的结构体映射，是构建 RESTful Web API 的核心数据交互方式。**

---

## 附录

### 学习检查清单 ✅

#### 基础理解
- [ ] 知道 CRUD 四个字母分别代表什么
- [ ] 理解 SQL 语句和 HTTP 方法的对应关系
- [ ] 理解为什么需要参数绑定

#### 代码实践
- [ ] 能写出 INSERT 语句并获取新 ID
- [ ] 能写出带条件的 SELECT 查询
- [ ] 能正确选择 fetch_one/fetch_optional/fetch_all
- [ ] 能检查 UPDATE/DELETE 的 rows_affected

#### Web API
- [ ] 能实现完整的用户 CRUD API
- [ ] 能正确返回 HTTP 状态码（201/404/204 等）
- [ ] 能处理用户不存在的情况

---

### 下一步学习建议 🎯

1. **查询结果映射**：学习复杂查询结果如何映射到 Rust 结构体
2. **事务处理**：学习如何使用事务保证数据一致性
3. **错误处理**：学习如何优雅地处理数据库错误

---

### 快速参考卡 📋

```rust
// CREATE
sqlx::query("INSERT INTO t (a, b) VALUES ($1, $2) RETURNING id")
    .bind(a).bind(b).fetch_one(&pool).await?;

// READ (单条)
sqlx::query_as::<_, T>("SELECT * FROM t WHERE id = $1")
    .bind(id).fetch_optional(&pool).await?;

// READ (多条)
sqlx::query_as::<_, T>("SELECT * FROM t")
    .fetch_all(&pool).await?;

// UPDATE
sqlx::query("UPDATE t SET a = $1 WHERE id = $2 RETURNING *")
    .bind(a).bind(id).fetch_optional(&pool).await?;

// DELETE
sqlx::query("DELETE FROM t WHERE id = $1")
    .bind(id).execute(&pool).await?.rows_affected();
```

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 恭喜你完成了 CRUD 基本操作的学习！继续加油！
