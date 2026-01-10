# 结构体与 impl

## 1. 【30字核心】

**结构体(struct)是 Rust 中组织相关数据的自定义类型，impl 块为结构体添加方法，是构建 Web 应用数据模型的基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### 结构体的第一性原理 🎯

#### 1. 最基础的定义

**结构体 = 将多个相关值组合成一个有意义的整体**

```rust
// 分散的数据
let name = "Alice";
let age = 25;
let email = "alice@example.com";

// 组合成结构体
struct User {
    name: String,
    age: u32,
    email: String,
}

let user = User {
    name: "Alice".to_string(),
    age: 25,
    email: "alice@example.com".to_string(),
};
```

仅此而已！没有更基础的了。

#### 2. 为什么需要结构体？

**核心问题：如何用类型系统表达"一组相关的数据"？**

没有结构体时的问题：
- **参数爆炸**：函数需要接收很多独立参数
- **语义丢失**：`fn create_user(name: &str, age: u32, email: &str)` 参数顺序容易搞混
- **无法扩展**：增加字段需要修改所有调用处
- **重复定义**：相同的数据组合在多处重复出现

```rust
// ❌ 没有结构体：参数多、易出错
fn create_user(name: &str, age: u32, email: &str) -> (String, u32, String) {
    (name.to_string(), age, email.to_string())
}

// age 和 email 的位置容易搞混！
create_user("Alice", "alice@example.com", 25);  // 编译错误，但容易犯

// ✅ 使用结构体：清晰、安全
fn create_user(user: CreateUserRequest) -> User {
    User {
        id: generate_id(),
        name: user.name,
        age: user.age,
        email: user.email,
    }
}
```

#### 3. 结构体的三层价值

##### 价值1：数据组织 📦

将相关数据组织在一起，形成有意义的单元：

```rust
// Web 请求数据
struct CreatePostRequest {
    title: String,
    content: String,
    author_id: u32,
}

// 数据库模型
struct Post {
    id: u32,
    title: String,
    content: String,
    author_id: u32,
    created_at: DateTime<Utc>,
}

// API 响应
struct PostResponse {
    id: u32,
    title: String,
    content: String,
    author: UserBrief,
}
```

##### 价值2：类型安全 🛡️

编译器确保你使用正确的类型：

```rust
struct UserId(u32);
struct PostId(u32);

// 类型不同，不能混淆
fn get_post(post_id: PostId) -> Option<Post> { ... }
fn get_user(user_id: UserId) -> Option<User> { ... }

let post_id = PostId(1);
let user_id = UserId(1);

get_post(user_id);  // ❌ 编译错误：类型不匹配
get_post(post_id);  // ✅ 正确
```

##### 价值3：行为封装 🔧

通过 impl 块，结构体可以拥有方法：

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 关联函数（构造器）
    fn new(width: u32, height: u32) -> Self {
        Self { width, height }
    }

    // 方法
    fn area(&self) -> u32 {
        self.width * self.height
    }

    // 可变方法
    fn resize(&mut self, width: u32, height: u32) {
        self.width = width;
        self.height = height;
    }
}
```

#### 4. 从第一性原理推导 Web 应用

**推理链：**
```
1. Web 应用处理各种数据（用户、文章、订单等）
   ↓
2. 每种数据都有固定的字段和格式
   ↓
3. 需要类型系统来定义和验证这些数据结构
   ↓
4. Rust 结构体：
   - 定义数据字段和类型
   - derive 宏自动实现序列化/反序列化
   - impl 块添加业务逻辑
   ↓
5. 结果：
   - 请求体：#[derive(Deserialize)] struct CreateUserRequest
   - 响应体：#[derive(Serialize)] struct UserResponse
   - 数据模型：struct User + impl User { fn validate(&self) }
   ↓
6. 编译器保证：JSON 格式正确、字段类型匹配、业务逻辑封装
```

#### 5. 一句话总结第一性原理

**结构体是 Rust 组织相关数据的方式，配合 impl 块添加方法，让数据和行为紧密结合，是构建类型安全 Web 应用的基础。**

---

## 3. 【3个核心概念】

### 核心概念1：结构体定义与实例化 📦

**一句话定义：结构体定义数据的形状，实例化创建具体的数据。**

#### 详细解释

Rust 有三种结构体：

1. **命名字段结构体**（最常用）
2. **元组结构体**（用于简单包装）
3. **单元结构体**（无字段）

```rust
// 1. 命名字段结构体
struct User {
    id: u32,
    name: String,
    email: String,
    active: bool,
}

// 2. 元组结构体
struct Point(f64, f64);
struct UserId(u32);  // 新类型模式

// 3. 单元结构体
struct Marker;  // 无字段，用于标记
```

#### 代码示例

```rust
// 定义结构体
struct User {
    id: u32,
    name: String,
    email: String,
    active: bool,
}

fn main() {
    // 方式1：完整实例化
    let user1 = User {
        id: 1,
        name: String::from("Alice"),
        email: String::from("alice@example.com"),
        active: true,
    };

    // 方式2：字段简写（变量名与字段名相同）
    let name = String::from("Bob");
    let email = String::from("bob@example.com");
    let user2 = User {
        id: 2,
        name,      // 等同于 name: name
        email,     // 等同于 email: email
        active: true,
    };

    // 方式3：结构体更新语法
    let user3 = User {
        id: 3,
        email: String::from("charlie@example.com"),
        ..user1  // 其他字段从 user1 复制（注意：String 会 move）
    };

    // 访问字段
    println!("用户: {} ({})", user2.name, user2.email);

    // 修改字段（需要 mut）
    let mut user4 = User {
        id: 4,
        name: String::from("Dave"),
        email: String::from("dave@example.com"),
        active: false,
    };
    user4.active = true;
}
```

#### 在 Rust Web 开发中的应用

```rust
use serde::{Deserialize, Serialize};

// 请求结构体
#[derive(Deserialize)]
struct CreateUserRequest {
    name: String,
    email: String,
}

// 响应结构体
#[derive(Serialize)]
struct UserResponse {
    id: u32,
    name: String,
    email: String,
    created_at: String,
}

// 数据库模型
#[derive(sqlx::FromRow)]
struct UserRow {
    id: i32,
    name: String,
    email: String,
    created_at: chrono::DateTime<chrono::Utc>,
}

// Handler 中使用
async fn create_user(
    Json(req): Json<CreateUserRequest>,  // 自动反序列化
) -> Json<UserResponse> {
    // 处理请求...
    Json(UserResponse {
        id: 1,
        name: req.name,
        email: req.email,
        created_at: "2025-01-01T00:00:00Z".to_string(),
    })  // 自动序列化
}
```

---

### 核心概念2：impl 块与方法 🔧

**一句话定义：impl 块为结构体添加方法，方法是与结构体关联的函数。**

#### 详细解释

方法的三种类型：

1. **关联函数**：没有 `self` 参数，通常用作构造器
2. **不可变方法**：`&self`，只读访问
3. **可变方法**：`&mut self`，可以修改自身

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 关联函数（没有 self）
    // 调用：Rectangle::new(10, 20)
    fn new(width: u32, height: u32) -> Self {
        Self { width, height }
    }

    // 关联函数：另一种构造器
    fn square(size: u32) -> Self {
        Self { width: size, height: size }
    }

    // 不可变方法（&self）
    // 调用：rect.area()
    fn area(&self) -> u32 {
        self.width * self.height
    }

    // 不可变方法：返回引用
    fn width(&self) -> u32 {
        self.width
    }

    // 可变方法（&mut self）
    // 调用：rect.resize(30, 40)
    fn resize(&mut self, width: u32, height: u32) {
        self.width = width;
        self.height = height;
    }

    // 消耗方法（self）- 获取所有权
    fn into_square(self) -> Self {
        let size = self.width.min(self.height);
        Self { width: size, height: size }
    }
}
```

#### self 的三种形式

| 形式 | 含义 | 使用场景 |
|------|------|---------|
| `&self` | 不可变借用 | 只读操作（getter、计算） |
| `&mut self` | 可变借用 | 修改自身（setter、更新） |
| `self` | 获取所有权 | 转换、消耗（into_xxx） |

#### 代码示例

```rust
struct User {
    id: u32,
    name: String,
    email: String,
    login_count: u32,
}

impl User {
    // 关联函数：构造器
    fn new(id: u32, name: String, email: String) -> Self {
        Self {
            id,
            name,
            email,
            login_count: 0,
        }
    }

    // 不可变方法：getter
    fn id(&self) -> u32 {
        self.id
    }

    fn name(&self) -> &str {
        &self.name
    }

    // 不可变方法：业务逻辑
    fn is_active(&self) -> bool {
        self.login_count > 0
    }

    fn display_name(&self) -> String {
        format!("{} (ID: {})", self.name, self.id)
    }

    // 可变方法：修改状态
    fn increment_login(&mut self) {
        self.login_count += 1;
    }

    fn update_email(&mut self, new_email: String) {
        self.email = new_email;
    }

    // 消耗方法：转换为其他类型
    fn into_response(self) -> UserResponse {
        UserResponse {
            id: self.id,
            name: self.name,
            email: self.email,
        }
    }
}

// 可以有多个 impl 块
impl User {
    fn validate(&self) -> Result<(), ValidationError> {
        if self.name.is_empty() {
            return Err(ValidationError::EmptyName);
        }
        if !self.email.contains('@') {
            return Err(ValidationError::InvalidEmail);
        }
        Ok(())
    }
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::Json;
use serde::{Deserialize, Serialize};

#[derive(Deserialize)]
struct CreatePostRequest {
    title: String,
    content: String,
}

#[derive(Serialize)]
struct Post {
    id: u32,
    title: String,
    content: String,
    slug: String,
}

impl Post {
    // 从请求创建 Post
    fn from_request(id: u32, req: CreatePostRequest) -> Self {
        let slug = Self::generate_slug(&req.title);
        Self {
            id,
            title: req.title,
            content: req.content,
            slug,
        }
    }

    // 私有辅助方法
    fn generate_slug(title: &str) -> String {
        title
            .to_lowercase()
            .replace(' ', "-")
            .chars()
            .filter(|c| c.is_alphanumeric() || *c == '-')
            .collect()
    }

    // 验证
    fn validate(&self) -> Result<(), String> {
        if self.title.is_empty() {
            return Err("标题不能为空".to_string());
        }
        if self.content.len() < 10 {
            return Err("内容至少10个字符".to_string());
        }
        Ok(())
    }

    // 生成摘要
    fn summary(&self, max_len: usize) -> String {
        if self.content.len() <= max_len {
            self.content.clone()
        } else {
            format!("{}...", &self.content[..max_len])
        }
    }
}

// Handler
async fn create_post(
    Json(req): Json<CreatePostRequest>,
) -> Result<Json<Post>, (StatusCode, String)> {
    let post = Post::from_request(1, req);

    post.validate()
        .map_err(|e| (StatusCode::BAD_REQUEST, e))?;

    Ok(Json(post))
}
```

---

### 核心概念3：derive 宏与常用 trait 🎨

**一句话定义：derive 宏自动为结构体实现常用 trait，减少样板代码。**

#### 详细解释

derive 宏是编译时代码生成，自动实现指定的 trait：

```rust
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: f64,
    y: f64,
}

// 等价于手动实现：
impl std::fmt::Debug for Point { ... }
impl Clone for Point { ... }
impl PartialEq for Point { ... }
```

#### 常用 derive trait

| Trait | 功能 | 使用场景 |
|-------|------|---------|
| `Debug` | 调试打印 `{:?}` | 开发调试 |
| `Clone` | 深拷贝 `.clone()` | 复制数据 |
| `Copy` | 按位复制（简单类型） | 小型值类型 |
| `PartialEq` | 相等比较 `==` | 比较、测试 |
| `Eq` | 完全相等（需要 PartialEq） | HashMap 的 key |
| `Hash` | 哈希计算 | HashMap 的 key |
| `Default` | 默认值 | 初始化 |
| `Serialize` | JSON 序列化（serde） | API 响应 |
| `Deserialize` | JSON 反序列化（serde） | API 请求 |

#### 代码示例

```rust
use serde::{Deserialize, Serialize};

// Web 开发中常用的 derive 组合
#[derive(Debug, Clone, Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}

// 用于 HashMap key 的类型
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct UserId(u32);

// 带默认值的配置
#[derive(Debug, Clone, Default)]
struct Config {
    host: String,
    port: u16,
    debug: bool,
}

impl Default for Config {
    fn default() -> Self {
        Self {
            host: "127.0.0.1".to_string(),
            port: 3000,
            debug: false,
        }
    }
}

fn main() {
    // Debug
    let user = User {
        id: 1,
        name: "Alice".to_string(),
        email: "alice@example.com".to_string(),
    };
    println!("{:?}", user);  // 使用 Debug trait
    println!("{:#?}", user); // 美化打印

    // Clone
    let user2 = user.clone();

    // PartialEq
    assert_eq!(user, user2);

    // Default
    let config = Config::default();
    println!("{:?}", config);

    // Serialize/Deserialize（需要 serde_json）
    let json = serde_json::to_string(&user).unwrap();
    println!("JSON: {}", json);

    let parsed: User = serde_json::from_str(&json).unwrap();
    println!("Parsed: {:?}", parsed);
}
```

#### serde 高级用法

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct User {
    id: u32,

    #[serde(rename = "userName")]  // JSON 字段名不同
    name: String,

    #[serde(skip_serializing_if = "Option::is_none")]  // None 时不输出
    email: Option<String>,

    #[serde(default)]  // 反序列化时使用默认值
    active: bool,

    #[serde(skip)]  // 完全跳过此字段
    password_hash: String,
}

// 响应时重命名所有字段为 camelCase
#[derive(Serialize)]
#[serde(rename_all = "camelCase")]
struct UserResponse {
    user_id: u32,       // -> "userId"
    user_name: String,  // -> "userName"
    created_at: String, // -> "createdAt"
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{Json, extract::Path};
use serde::{Deserialize, Serialize};

// 请求结构体
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
struct CreateUserRequest {
    user_name: String,  // 接收 "userName"
    email: String,
}

// 响应结构体
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
struct UserResponse {
    user_id: u32,       // 输出 "userId"
    user_name: String,  // 输出 "userName"
    email: String,
}

// 数据库模型
#[derive(Debug, Clone, sqlx::FromRow)]
struct UserRow {
    id: i32,
    name: String,
    email: String,
}

impl UserRow {
    fn into_response(self) -> UserResponse {
        UserResponse {
            user_id: self.id as u32,
            user_name: self.name,
            email: self.email,
        }
    }
}

// Handler
async fn get_user(Path(id): Path<u32>) -> Json<UserResponse> {
    // 模拟数据库查询
    let user_row = UserRow {
        id: id as i32,
        name: "Alice".to_string(),
        email: "alice@example.com".to_string(),
    };

    Json(user_row.into_response())
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 Rust Web 开发的数据建模：

### 4.1 定义请求和响应结构体 📥📤

```rust
use serde::{Deserialize, Serialize};

// 请求：需要 Deserialize
#[derive(Deserialize)]
struct CreateUserRequest {
    name: String,
    email: String,
    age: Option<u32>,  // 可选字段
}

// 响应：需要 Serialize
#[derive(Serialize)]
struct UserResponse {
    id: u32,
    name: String,
    email: String,
}

// 同时需要序列化和反序列化
#[derive(Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}
```

### 4.2 使用 impl 添加构造器和方法 🔧

```rust
#[derive(Serialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}

impl User {
    // 构造器（关联函数）
    fn new(id: u32, name: String, email: String) -> Self {
        Self { id, name, email }
    }

    // 从请求创建
    fn from_request(id: u32, req: CreateUserRequest) -> Self {
        Self {
            id,
            name: req.name,
            email: req.email,
        }
    }

    // getter 方法
    fn id(&self) -> u32 {
        self.id
    }

    // 业务方法
    fn validate(&self) -> Result<(), String> {
        if self.name.is_empty() {
            return Err("名称不能为空".to_string());
        }
        Ok(())
    }
}
```

### 4.3 在 Axum Handler 中使用 🌐

```rust
use axum::{Json, extract::Path, http::StatusCode};

// GET /users/:id
async fn get_user(
    Path(id): Path<u32>,
) -> Result<Json<UserResponse>, (StatusCode, String)> {
    // 模拟查询
    let user = find_user(id)
        .ok_or((StatusCode::NOT_FOUND, "用户不存在".to_string()))?;

    Ok(Json(UserResponse {
        id: user.id,
        name: user.name,
        email: user.email,
    }))
}

// POST /users
async fn create_user(
    Json(req): Json<CreateUserRequest>,
) -> Result<Json<User>, (StatusCode, String)> {
    let user = User::from_request(1, req);

    user.validate()
        .map_err(|e| (StatusCode::BAD_REQUEST, e))?;

    Ok(Json(user))
}
```

### 4.4 常用 derive 组合速查 📋

```rust
// Web API 请求
#[derive(Debug, Deserialize)]
struct Request { ... }

// Web API 响应
#[derive(Debug, Serialize)]
struct Response { ... }

// 数据模型（完整）
#[derive(Debug, Clone, Serialize, Deserialize)]
struct Model { ... }

// 配置（带默认值）
#[derive(Debug, Clone, Default)]
struct Config { ... }

// ID 类型（可用作 HashMap key）
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct Id(u32);

// 数据库行
#[derive(Debug, Clone, sqlx::FromRow)]
struct Row { ... }
```

### 这些知识足以：

- ✅ 定义 Web API 的请求和响应结构体
- ✅ 使用 serde 自动序列化/反序列化 JSON
- ✅ 为结构体添加构造器和业务方法
- ✅ 在 Axum handler 中正确处理数据
- ✅ 理解 95% 的结构体相关代码

---

## 5. 【1个类比】

用前端开发的概念来理解 Rust 的结构体和 impl：

### 类比1：结构体 = JavaScript 对象字面量 📦

**相似性**：都是将相关数据组织在一起。

```javascript
// JavaScript: 对象字面量
const user = {
    id: 1,
    name: "Alice",
    email: "alice@example.com"
};

// 访问属性
console.log(user.name);

// TypeScript: 接口定义形状
interface User {
    id: number;
    name: string;
    email: string;
}
```

```rust
// Rust: 结构体
struct User {
    id: u32,
    name: String,
    email: String,
}

// 实例化
let user = User {
    id: 1,
    name: "Alice".to_string(),
    email: "alice@example.com".to_string(),
};

// 访问字段
println!("{}", user.name);
```

**核心差异**：
- JavaScript：动态类型，运行时检查
- Rust：静态类型，编译时检查，字段必须完整

---

### 类比2：impl 块 = JavaScript class 方法 🔧

**相似性**：都是为数据类型添加方法。

```javascript
// JavaScript: class 方法
class User {
    constructor(id, name, email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    // 实例方法
    displayName() {
        return `${this.name} (ID: ${this.id})`;
    }

    // 静态方法
    static fromJson(json) {
        return new User(json.id, json.name, json.email);
    }
}

// 使用
const user = new User(1, "Alice", "alice@example.com");
console.log(user.displayName());

const user2 = User.fromJson({ id: 2, name: "Bob", email: "bob@example.com" });
```

```rust
// Rust: struct + impl
struct User {
    id: u32,
    name: String,
    email: String,
}

impl User {
    // 关联函数（类似静态方法）
    fn new(id: u32, name: String, email: String) -> Self {
        Self { id, name, email }
    }

    // 方法（类似实例方法）
    fn display_name(&self) -> String {
        format!("{} (ID: {})", self.name, self.id)
    }

    // 关联函数
    fn from_json(json: &str) -> Result<Self, serde_json::Error> {
        serde_json::from_str(json)
    }
}

// 使用
let user = User::new(1, "Alice".to_string(), "alice@example.com".to_string());
println!("{}", user.display_name());
```

**核心差异**：
- JavaScript：`this` 隐式传递
- Rust：`self` 显式声明（`&self`、`&mut self`、`self`）

---

### 类比3：derive(Serialize, Deserialize) = JSON.stringify/parse 🔄

**相似性**：都是将对象转换为 JSON 或从 JSON 解析。

```javascript
// JavaScript: 内置 JSON 方法
const user = { id: 1, name: "Alice", email: "alice@example.com" };

// 序列化
const json = JSON.stringify(user);
// {"id":1,"name":"Alice","email":"alice@example.com"}

// 反序列化
const parsed = JSON.parse(json);

// TypeScript: 类型断言
const typed = JSON.parse(json) as User;
```

```rust
// Rust: serde + derive 宏
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
    email: String,
}

// 序列化
let user = User { id: 1, name: "Alice".to_string(), email: "alice@example.com".to_string() };
let json = serde_json::to_string(&user).unwrap();
// {"id":1,"name":"Alice","email":"alice@example.com"}

// 反序列化（类型安全）
let parsed: User = serde_json::from_str(&json).unwrap();
```

**核心差异**：
- JavaScript：运行时可能解析失败
- Rust：编译时类型检查 + 运行时验证，返回 Result

---

### 类比4：serde 属性 = TypeScript 装饰器 🏷️

**相似性**：都是用元数据修改序列化行为。

```typescript
// TypeScript + class-transformer（示例）
import { Expose, Transform, Exclude } from 'class-transformer';

class User {
    @Expose({ name: 'user_id' })  // 重命名
    id: number;

    @Expose({ name: 'user_name' })
    name: string;

    @Exclude()  // 排除
    passwordHash: string;

    @Transform(({ value }) => value ?? 'unknown')  // 转换
    email: string;
}
```

```rust
// Rust: serde 属性
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct User {
    #[serde(rename = "user_id")]  // 重命名
    id: u32,

    #[serde(rename = "user_name")]
    name: String,

    #[serde(skip)]  // 排除
    password_hash: String,

    #[serde(default = "default_email")]  // 默认值
    email: String,
}

fn default_email() -> String {
    "unknown".to_string()
}
```

---

### 类比5：结构体更新语法 = 展开运算符 📋

**相似性**：都是基于已有对象创建新对象，部分字段覆盖。

```javascript
// JavaScript: 展开运算符
const user1 = { id: 1, name: "Alice", email: "alice@example.com", active: true };

// 创建新对象，覆盖部分字段
const user2 = {
    ...user1,
    id: 2,
    email: "bob@example.com"
};
// { id: 2, name: "Alice", email: "bob@example.com", active: true }
```

```rust
// Rust: 结构体更新语法
let user1 = User {
    id: 1,
    name: "Alice".to_string(),
    email: "alice@example.com".to_string(),
    active: true,
};

// 创建新实例，覆盖部分字段
let user2 = User {
    id: 2,
    email: "bob@example.com".to_string(),
    ..user1  // 其他字段从 user1 复制
};
// 注意：String 字段会 move，user1.name 不可用
```

**核心差异**：
- JavaScript：浅拷贝，原对象仍可用
- Rust：遵循所有权规则，非 Copy 字段会 move

---

### 类比总结表

| Rust 概念 | 前端类比 | 核心相似点 | 关键差异 |
|----------|---------|----------|---------|
| struct | interface / type | 定义数据形状 | Rust 编译时强制完整 |
| impl 块 | class 方法 | 添加方法 | Rust self 显式声明 |
| Self | this | 引用自身类型 | Rust 是类型别名 |
| 关联函数 | static 方法 | 不需要实例 | 调用方式 `Type::method()` |
| derive | 装饰器 | 自动生成代码 | Rust 编译时生成 |
| Serialize | JSON.stringify | 序列化 | Rust 类型安全 |
| Deserialize | JSON.parse | 反序列化 | Rust 返回 Result |
| `..other` | `...other` | 展开/更新 | Rust 遵循所有权 |

---

## 6. 【反直觉点】

### 误区1："结构体更新语法会复制所有字段" ❌

#### 为什么错？

- 结构体更新语法 `..other` 对非 Copy 字段会发生 **move**
- 原结构体的非 Copy 字段（如 String）会失效
- 不像 JavaScript 的 `...` 是浅拷贝

#### 为什么人们容易这样错？

- 来自 JavaScript，习惯 `...obj` 后原对象仍可用
- 语法看起来像"复制剩余字段"
- 没有意识到 Rust 的所有权规则

#### 正确理解：

```rust
#[derive(Debug)]
struct User {
    id: u32,      // Copy 类型
    name: String, // 非 Copy
    email: String, // 非 Copy
}

let user1 = User {
    id: 1,
    name: "Alice".to_string(),
    email: "alice@example.com".to_string(),
};

let user2 = User {
    id: 2,
    ..user1  // name 和 email 从 user1 move
};

// ❌ 错误：user1.name 已经 move
// println!("{}", user1.name);

// ✅ 正确：id 是 Copy，仍可用
println!("{}", user1.id);

// 解决方案1：显式 clone
let user3 = User {
    id: 3,
    ..user1.clone()  // 先 clone 整个结构体
};

// 解决方案2：单独 clone 需要的字段
let user4 = User {
    id: 4,
    name: user1.name.clone(),
    email: "new@example.com".to_string(),
};
```

---

### 误区2："impl 块只能有一个" ❌

#### 为什么错？

- 一个类型可以有多个 impl 块
- 可以在不同文件中为同一类型添加方法
- 方便组织代码和按功能分组

#### 为什么人们容易这样错？

- 来自其他语言，class 定义在一个地方
- 没有意识到 Rust impl 的灵活性
- 文档通常把所有方法放在一个 impl 块

#### 正确理解：

```rust
struct User {
    id: u32,
    name: String,
    email: String,
}

// impl 块 1：构造器
impl User {
    fn new(id: u32, name: String, email: String) -> Self {
        Self { id, name, email }
    }
}

// impl 块 2：getter 方法
impl User {
    fn id(&self) -> u32 { self.id }
    fn name(&self) -> &str { &self.name }
    fn email(&self) -> &str { &self.email }
}

// impl 块 3：业务逻辑
impl User {
    fn validate(&self) -> Result<(), String> {
        if self.name.is_empty() {
            return Err("名称不能为空".to_string());
        }
        Ok(())
    }

    fn display_name(&self) -> String {
        format!("{} (ID: {})", self.name, self.id)
    }
}

// 甚至可以在不同模块/文件中添加 impl 块
// 只要在同一个 crate 内
```

**使用场景**：
- 按功能分组（构造器、getter、业务逻辑）
- 条件编译（`#[cfg(test)] impl { ... }`）
- 不同 trait 的实现分开写

---

### 误区3："&self 方法不能返回拥有所有权的值" ❌

#### 为什么错？

- `&self` 表示方法**借用** self
- 但方法内部可以**创建**新值并返回
- 返回值的所有权归调用者

#### 为什么人们容易这样错？

- 混淆了"借用 self"和"返回值的所有权"
- 以为 `&self` 限制了返回类型
- 没有区分"读取"和"创建"

#### 正确理解：

```rust
struct User {
    name: String,
    email: String,
}

impl User {
    // ✅ 正确：&self 但返回新创建的 String
    fn display_name(&self) -> String {
        format!("{} <{}>", self.name, self.email)  // 创建新 String
    }

    // ✅ 正确：返回 clone 的值
    fn name_clone(&self) -> String {
        self.name.clone()  // 克隆并返回
    }

    // ✅ 正确：返回 Vec（新创建的）
    fn tags(&self) -> Vec<String> {
        vec!["user".to_string(), self.name.clone()]
    }

    // ✅ 正确：返回 Option（新创建的）
    fn email_domain(&self) -> Option<String> {
        self.email
            .split('@')
            .last()
            .map(|s| s.to_string())  // 创建新 String
    }

    // 对比：返回引用（需要生命周期）
    fn name_ref(&self) -> &str {
        &self.name  // 返回借用，生命周期与 &self 绑定
    }
}

fn main() {
    let user = User {
        name: "Alice".to_string(),
        email: "alice@example.com".to_string(),
    };

    // 调用 &self 方法，获得拥有所有权的返回值
    let display = user.display_name();  // String，我们拥有它
    let name = user.name_clone();       // String，我们拥有它

    // user 仍然有效
    println!("{}", user.name);
}
```

**关键区别**：
- `&self` 决定方法如何访问 self
- 返回值类型决定调用者得到什么

---

## 7. 【实战代码】

以下是完整可运行的 Rust 代码示例，展示结构体和 impl 在 Web 开发中的应用：

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    response::IntoResponse,
    routing::{get, post, put},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;
use chrono::{DateTime, Utc};

// ===== 1. 数据结构定义 =====

// 用户 ID（新类型模式，类型安全）
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
struct UserId(u32);

// 用户模型
#[derive(Debug, Clone, Serialize)]
struct User {
    id: UserId,
    name: String,
    email: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    bio: Option<String>,
    created_at: DateTime<Utc>,
    login_count: u32,
}

// 创建用户请求
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
struct CreateUserRequest {
    user_name: String,
    email: String,
    bio: Option<String>,
}

// 更新用户请求
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
struct UpdateUserRequest {
    user_name: Option<String>,
    email: Option<String>,
    bio: Option<String>,
}

// 用户响应
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
struct UserResponse {
    user_id: u32,
    user_name: String,
    email: String,
    bio: Option<String>,
    created_at: String,
    is_active: bool,
}

// ===== 2. impl 块：User 的方法 =====

impl User {
    // 关联函数：构造器
    fn new(id: UserId, name: String, email: String, bio: Option<String>) -> Self {
        Self {
            id,
            name,
            email,
            bio,
            created_at: Utc::now(),
            login_count: 0,
        }
    }

    // 关联函数：从请求创建
    fn from_request(id: UserId, req: CreateUserRequest) -> Self {
        Self::new(id, req.user_name, req.email, req.bio)
    }

    // 不可变方法：验证
    fn validate(&self) -> Result<(), ValidationError> {
        if self.name.is_empty() {
            return Err(ValidationError::EmptyField("name".to_string()));
        }
        if self.name.len() > 100 {
            return Err(ValidationError::TooLong("name".to_string(), 100));
        }
        if !self.email.contains('@') {
            return Err(ValidationError::InvalidEmail);
        }
        Ok(())
    }

    // 不可变方法：是否活跃
    fn is_active(&self) -> bool {
        self.login_count > 0
    }

    // 不可变方法：显示名称
    fn display_name(&self) -> String {
        match &self.bio {
            Some(bio) => format!("{} - {}", self.name, bio),
            None => self.name.clone(),
        }
    }

    // 可变方法：记录登录
    fn record_login(&mut self) {
        self.login_count += 1;
    }

    // 可变方法：更新信息
    fn update(&mut self, req: UpdateUserRequest) {
        if let Some(name) = req.user_name {
            self.name = name;
        }
        if let Some(email) = req.email {
            self.email = email;
        }
        if req.bio.is_some() {
            self.bio = req.bio;
        }
    }

    // 消耗方法：转换为响应
    fn into_response(self) -> UserResponse {
        UserResponse {
            user_id: self.id.0,
            user_name: self.name,
            email: self.email,
            bio: self.bio,
            created_at: self.created_at.to_rfc3339(),
            is_active: self.is_active(),
        }
    }
}

// 另一个 impl 块：便捷方法
impl User {
    fn id(&self) -> UserId {
        self.id
    }

    fn name(&self) -> &str {
        &self.name
    }

    fn email(&self) -> &str {
        &self.email
    }
}

// ===== 3. 验证错误 =====

#[derive(Debug)]
enum ValidationError {
    EmptyField(String),
    TooLong(String, usize),
    InvalidEmail,
}

impl std::fmt::Display for ValidationError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            ValidationError::EmptyField(field) => write!(f, "{} 不能为空", field),
            ValidationError::TooLong(field, max) => write!(f, "{} 长度不能超过 {}", field, max),
            ValidationError::InvalidEmail => write!(f, "邮箱格式无效"),
        }
    }
}

// ===== 4. 应用错误 =====

#[derive(Debug)]
enum AppError {
    NotFound(String),
    Validation(ValidationError),
    Internal(String),
}

impl IntoResponse for AppError {
    fn into_response(self) -> axum::response::Response {
        let (status, message) = match self {
            AppError::NotFound(msg) => (StatusCode::NOT_FOUND, msg),
            AppError::Validation(e) => (StatusCode::BAD_REQUEST, e.to_string()),
            AppError::Internal(msg) => (StatusCode::INTERNAL_SERVER_ERROR, msg),
        };
        (status, Json(serde_json::json!({ "error": message }))).into_response()
    }
}

impl From<ValidationError> for AppError {
    fn from(e: ValidationError) -> Self {
        AppError::Validation(e)
    }
}

// ===== 5. 应用状态 =====

struct AppState {
    users: Mutex<Vec<User>>,
    next_id: Mutex<u32>,
}

impl AppState {
    fn new() -> Self {
        Self {
            users: Mutex::new(Vec::new()),
            next_id: Mutex::new(1),
        }
    }

    async fn next_user_id(&self) -> UserId {
        let mut id = self.next_id.lock().await;
        let user_id = UserId(*id);
        *id += 1;
        user_id
    }
}

// ===== 6. Handler 函数 =====

async fn list_users(
    State(state): State<Arc<AppState>>,
) -> Json<Vec<UserResponse>> {
    let users = state.users.lock().await;
    let responses: Vec<UserResponse> = users
        .iter()
        .map(|u| u.clone().into_response())
        .collect();
    Json(responses)
}

async fn get_user(
    State(state): State<Arc<AppState>>,
    Path(id): Path<u32>,
) -> Result<Json<UserResponse>, AppError> {
    let users = state.users.lock().await;
    let user = users
        .iter()
        .find(|u| u.id.0 == id)
        .ok_or_else(|| AppError::NotFound(format!("用户 {} 不存在", id)))?
        .clone();

    Ok(Json(user.into_response()))
}

async fn create_user(
    State(state): State<Arc<AppState>>,
    Json(req): Json<CreateUserRequest>,
) -> Result<Json<UserResponse>, AppError> {
    let id = state.next_user_id().await;
    let user = User::from_request(id, req);

    // 验证
    user.validate()?;

    // 保存
    let mut users = state.users.lock().await;
    users.push(user.clone());

    Ok(Json(user.into_response()))
}

async fn update_user(
    State(state): State<Arc<AppState>>,
    Path(id): Path<u32>,
    Json(req): Json<UpdateUserRequest>,
) -> Result<Json<UserResponse>, AppError> {
    let mut users = state.users.lock().await;
    let user = users
        .iter_mut()
        .find(|u| u.id.0 == id)
        .ok_or_else(|| AppError::NotFound(format!("用户 {} 不存在", id)))?;

    // 更新
    user.update(req);

    // 验证
    user.validate()?;

    Ok(Json(user.clone().into_response()))
}

async fn login(
    State(state): State<Arc<AppState>>,
    Path(id): Path<u32>,
) -> Result<Json<UserResponse>, AppError> {
    let mut users = state.users.lock().await;
    let user = users
        .iter_mut()
        .find(|u| u.id.0 == id)
        .ok_or_else(|| AppError::NotFound(format!("用户 {} 不存在", id)))?;

    user.record_login();

    Ok(Json(user.clone().into_response()))
}

// ===== 7. 演示函数 =====

fn demo_struct_impl() {
    println!("=== 结构体与 impl 演示 ===\n");

    // 创建用户
    let user = User::new(
        UserId(1),
        "Alice".to_string(),
        "alice@example.com".to_string(),
        Some("Rust 开发者".to_string()),
    );

    println!("用户: {:?}", user);
    println!("显示名称: {}", user.display_name());
    println!("是否活跃: {}", user.is_active());

    // 验证
    match user.validate() {
        Ok(()) => println!("验证通过"),
        Err(e) => println!("验证失败: {}", e),
    }

    // 可变操作
    let mut user = user;
    user.record_login();
    println!("登录后是否活跃: {}", user.is_active());

    // 更新
    user.update(UpdateUserRequest {
        user_name: Some("Alice Smith".to_string()),
        email: None,
        bio: Some("高级 Rust 开发者".to_string()),
    });
    println!("更新后: {}", user.display_name());

    // 转换为响应
    let response = user.into_response();
    println!("响应: {:?}", response);

    println!();
}

// ===== 8. 主函数 =====

#[tokio::main]
async fn main() {
    // 运行演示
    demo_struct_impl();

    println!("=== 启动 Web 服务器 ===\n");

    // 创建应用状态
    let state = Arc::new(AppState::new());

    // 添加初始用户
    {
        let mut users = state.users.lock().await;
        users.push(User::new(
            UserId(0),
            "Admin".to_string(),
            "admin@example.com".to_string(),
            Some("系统管理员".to_string()),
        ));
    }

    // 构建路由
    let app = Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).put(update_user))
        .route("/users/:id/login", post(login))
        .with_state(state);

    println!("服务器监听: http://127.0.0.1:3000");
    println!();
    println!("测试命令:");
    println!("  获取所有用户:  curl http://127.0.0.1:3000/users");
    println!("  获取用户 0:    curl http://127.0.0.1:3000/users/0");
    println!("  创建用户:      curl -X POST http://127.0.0.1:3000/users \\");
    println!("                   -H 'Content-Type: application/json' \\");
    println!("                   -d '{{\"userName\": \"Bob\", \"email\": \"bob@example.com\"}}'");
    println!("  更新用户:      curl -X PUT http://127.0.0.1:3000/users/1 \\");
    println!("                   -H 'Content-Type: application/json' \\");
    println!("                   -d '{{\"userName\": \"Bob Smith\"}}'");
    println!("  登录:          curl -X POST http://127.0.0.1:3000/users/0/login");
    println!();

    // 启动服务器
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();

    axum::serve(listener, app).await.unwrap();
}
```

### 运行输出示例

```
=== 结构体与 impl 演示 ===

用户: User { id: UserId(1), name: "Alice", email: "alice@example.com", bio: Some("Rust 开发者"), created_at: 2025-01-01T00:00:00Z, login_count: 0 }
显示名称: Alice - Rust 开发者
是否活跃: false
验证通过
登录后是否活跃: true
更新后: Alice Smith - 高级 Rust 开发者
响应: UserResponse { user_id: 1, user_name: "Alice Smith", email: "alice@example.com", bio: Some("高级 Rust 开发者"), created_at: "2025-01-01T00:00:00+00:00", is_active: true }

=== 启动 Web 服务器 ===

服务器监听: http://127.0.0.1:3000
...
```

### HTTP 请求示例

```bash
# 获取所有用户
curl http://127.0.0.1:3000/users
# [{"userId":0,"userName":"Admin","email":"admin@example.com","bio":"系统管理员","createdAt":"...","isActive":false}]

# 创建用户
curl -X POST http://127.0.0.1:3000/users \
  -H "Content-Type: application/json" \
  -d '{"userName": "Bob", "email": "bob@example.com", "bio": "新用户"}'
# {"userId":1,"userName":"Bob","email":"bob@example.com","bio":"新用户","createdAt":"...","isActive":false}

# 登录（增加登录次数）
curl -X POST http://127.0.0.1:3000/users/1/login
# {"userId":1,"userName":"Bob",...,"isActive":true}

# 更新用户
curl -X PUT http://127.0.0.1:3000/users/1 \
  -H "Content-Type: application/json" \
  -d '{"userName": "Bob Smith"}'
# {"userId":1,"userName":"Bob Smith",...}
```

---

## 8. 【面试必问】

### 问题1："Rust 的 struct 和其他语言的 class 有什么区别？"

**普通回答（❌ 不出彩）：**
"Rust 的 struct 没有继承，方法通过 impl 块添加。"

**出彩回答（✅ 推荐）：**

> **Rust struct 和 class 有本质的设计差异：**
>
> 1. **数据与行为分离**：
>    - **Class**：数据和方法定义在一起
>    - **Struct**：数据定义（struct）和行为定义（impl）分离，更灵活
>
> 2. **没有继承，使用组合和 trait**：
>    - **Class**：通过继承复用代码，可能导致继承层次复杂
>    - **Struct**：通过组合（包含其他 struct）和 trait（共享行为）实现复用
>    ```rust
>    // 组合而非继承
>    struct Admin {
>        user: User,  // 组合
>        permissions: Vec<Permission>,
>    }
>
>    // trait 定义共享行为
>    trait Authenticate {
>        fn authenticate(&self) -> bool;
>    }
>    ```
>
> 3. **所有权语义**：
>    - **Class**：通常是引用类型，多个变量可以指向同一对象
>    - **Struct**：默认有所有权语义，赋值会 move 或 clone
>
> 4. **没有默认构造器**：
>    - **Class**：通常有默认构造函数
>    - **Struct**：必须显式定义构造函数（通常是 `fn new()`）
>
> **在 Web 开发中的影响**：
> - 请求/响应结构体通过 derive 自动实现序列化
> - 业务逻辑通过 impl 块添加方法
> - 不同 trait 实现（Serialize, Deserialize, Debug）可以分开写
> - 没有继承意味着更容易理解和测试

**为什么这个回答出彩？**
1. ✅ 指出核心差异（分离、组合、所有权）
2. ✅ 用代码示例说明
3. ✅ 解释设计理由
4. ✅ 联系 Web 开发实践

---

### 问题2："impl 块中 &self、&mut self、self 有什么区别？什么时候用哪个？"

**普通回答（❌ 不出彩）：**
"&self 是不可变借用，&mut self 是可变借用，self 是获取所有权。"

**出彩回答（✅ 推荐）：**

> **三种 self 形式代表方法对实例的访问方式：**
>
> | 形式 | 含义 | 调用后实例状态 | 使用场景 |
> |------|------|--------------|---------|
> | `&self` | 不可变借用 | 仍可用 | getter、计算、只读操作 |
> | `&mut self` | 可变借用 | 仍可用 | setter、修改状态 |
> | `self` | 获取所有权 | 不可用（被消耗） | 转换、销毁 |
>
> **选择原则**：
> 1. **默认用 `&self`**：大多数方法只需要读取
> 2. **需要修改时用 `&mut self`**：如更新字段、增加计数
> 3. **转换类型时用 `self`**：如 `into_response()`、`into_string()`
>
> **代码示例**：
> ```rust
> impl User {
>     // &self：只读取，实例仍可用
>     fn name(&self) -> &str { &self.name }
>
>     // &mut self：修改状态，实例仍可用
>     fn set_name(&mut self, name: String) { self.name = name; }
>
>     // self：消耗实例，转换为其他类型
>     fn into_response(self) -> UserResponse {
>         UserResponse { id: self.id, name: self.name }
>     }
> }
>
> let mut user = User::new(...);
> println!("{}", user.name());  // &self，user 仍可用
> user.set_name("Bob".into());  // &mut self，user 仍可用
> let resp = user.into_response();  // self，user 不再可用
> ```
>
> **在 Web 开发中的典型用法**：
> - Handler 返回时：`user.into_response()` 消耗 user，返回响应
> - 验证时：`user.validate()` 用 `&self`，不影响后续使用
> - 更新时：`user.update(req)` 用 `&mut self`，原地修改

**为什么这个回答出彩？**
1. ✅ 表格清晰对比
2. ✅ 给出选择原则
3. ✅ 代码示例完整
4. ✅ 联系 Web 开发场景

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：直觉理解 - 什么是结构体？📦

**一句话：** 结构体就是把相关的数据打包在一起，形成一个有意义的整体。

**举例：**
```rust
// 散装数据
let name = "Alice";
let age = 25;

// 打包成结构体
struct User {
    name: String,
    age: u32,
}
let user = User { name: "Alice".to_string(), age: 25 };
```

想象快递包裹：把多个物品打包成一个包裹，贴上"用户信息"的标签。

**应用：** Web API 的请求体、响应体都是结构体，定义了数据的"形状"。

---

### 卡片2：三种结构体类型 📋

**一句话：** Rust 有三种结构体：命名字段、元组、单元，分别用于不同场景。

**举例：**
```rust
// 1. 命名字段结构体（最常用）
struct User { id: u32, name: String }

// 2. 元组结构体（简单包装）
struct Point(f64, f64);
struct UserId(u32);  // 新类型模式

// 3. 单元结构体（无字段）
struct Marker;
```

**应用：** Web 开发主要用命名字段结构体；元组结构体用于类型包装（如 `UserId(u32)`）。

---

### 卡片3：实例化语法 🏗️

**一句话：** 创建结构体实例有三种简写方式，让代码更简洁。

**举例：**
```rust
struct User { id: u32, name: String }

// 完整写法
let user1 = User { id: 1, name: "Alice".to_string() };

// 字段简写（变量名与字段名相同）
let name = "Bob".to_string();
let user2 = User { id: 2, name };  // 等同于 name: name

// 更新语法
let user3 = User { id: 3, ..user1 };  // 其他字段从 user1 复制
```

**应用：** Handler 中常用字段简写：`Json(User { id, name, email })`

---

### 卡片4：impl 块基础 🔧

**一句话：** impl 块为结构体添加方法，方法是与类型关联的函数。

**举例：**
```rust
struct User { name: String }

impl User {
    // 关联函数（构造器）
    fn new(name: String) -> Self {
        Self { name }
    }

    // 方法
    fn greet(&self) -> String {
        format!("Hello, {}!", self.name)
    }
}

// 使用
let user = User::new("Alice".to_string());  // 关联函数
println!("{}", user.greet());  // 方法
```

**应用：** 每个数据模型都有 impl 块，包含构造器和业务方法。

---

### 卡片5：self 的三种形式 🎭

**一句话：** `&self` 只读，`&mut self` 可改，`self` 消耗，根据需求选择。

**举例：**
```rust
impl User {
    fn name(&self) -> &str { &self.name }  // 只读
    fn set_name(&mut self, n: String) { self.name = n; }  // 修改
    fn into_string(self) -> String { self.name }  // 消耗
}
```

**应用：**
- getter 用 `&self`
- setter 用 `&mut self`
- `into_response()` 用 `self`

---

### 卡片6：derive 宏魔法 ✨

**一句话：** derive 宏自动实现常用 trait，一行代码省去大量样板。

**举例：**
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
}

// 自动获得：
// - Debug: println!("{:?}", user)
// - Clone: user.clone()
// - Serialize: serde_json::to_string(&user)
// - Deserialize: serde_json::from_str(&json)
```

**应用：** Web API 必备：请求用 `Deserialize`，响应用 `Serialize`。

---

### 卡片7：serde 属性定制 🏷️

**一句话：** serde 属性让你精确控制 JSON 序列化行为。

**举例：**
```rust
#[derive(Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]  // 全部转驼峰
struct User {
    user_id: u32,  // -> "userId"

    #[serde(rename = "userName")]  // 单独重命名
    name: String,

    #[serde(skip_serializing_if = "Option::is_none")]  // None 时省略
    email: Option<String>,

    #[serde(skip)]  // 完全跳过
    password: String,
}
```

**应用：** 前后端字段命名风格统一，敏感字段过滤。

---

### 卡片8：关联函数 vs 方法 📞

**一句话：** 关联函数没有 self，通过类型名调用；方法有 self，通过实例调用。

**举例：**
```rust
impl User {
    // 关联函数：User::new(...)
    fn new(name: String) -> Self { Self { name } }

    // 方法：user.greet()
    fn greet(&self) -> String { format!("Hi, {}", self.name) }
}

// 调用
let user = User::new("Alice".to_string());  // 类型名::函数
println!("{}", user.greet());  // 实例.方法
```

**应用：** 构造器用关联函数（`User::new`），业务逻辑用方法。

---

### 卡片9：多个 impl 块 📦

**一句话：** 一个类型可以有多个 impl 块，便于组织代码。

**举例：**
```rust
struct User { ... }

// impl 块 1：构造器
impl User {
    fn new(...) -> Self { ... }
}

// impl 块 2：业务逻辑
impl User {
    fn validate(&self) -> Result<(), Error> { ... }
}

// impl 块 3：转换
impl User {
    fn into_response(self) -> UserResponse { ... }
}
```

**应用：** 按功能分组，大文件更易维护；不同 trait 实现分开写。

---

### 卡片10：Web 开发最佳实践 🚀

**一句话：** 结构体三件套：请求/响应/模型，配合 impl 方法处理业务逻辑。

**举例：**
```rust
// 请求结构体
#[derive(Deserialize)]
struct CreateUserRequest { name: String, email: String }

// 响应结构体
#[derive(Serialize)]
struct UserResponse { id: u32, name: String }

// 数据模型 + 方法
struct User { ... }
impl User {
    fn from_request(req: CreateUserRequest) -> Self { ... }
    fn validate(&self) -> Result<(), Error> { ... }
    fn into_response(self) -> UserResponse { ... }
}

// Handler
async fn create_user(Json(req): Json<CreateUserRequest>) -> Json<UserResponse> {
    let user = User::from_request(req);
    user.validate()?;
    Json(user.into_response())
}
```

**应用：** 这是 Rust Web 开发的标准模式，清晰分离关注点。

---

## 10. 【一句话总结】

**结构体是 Rust 组织相关数据的自定义类型，通过 impl 块添加方法实现数据与行为的封装，配合 derive 宏自动实现序列化等常用功能，是构建类型安全、高效 Rust Web 应用的基础设施。**

---

## 附录

### 学习检查清单 ✅

完成以下任务，确保掌握结构体与 impl：

#### 基础理解
- [ ] 能定义命名字段结构体
- [ ] 知道三种 self 形式的区别
- [ ] 理解关联函数和方法的区别

#### 代码实践
- [ ] 能为结构体添加构造器
- [ ] 能使用 derive 宏
- [ ] 能使用 serde 属性定制序列化

#### Web 开发应用
- [ ] 能定义请求/响应结构体
- [ ] 能在 impl 块中添加验证方法
- [ ] 能实现 `from_request` 和 `into_response` 模式

#### 进阶思考
- [ ] 理解结构体更新语法的所有权语义
- [ ] 知道何时用 `&self`、`&mut self`、`self`
- [ ] 能解释为什么 Rust 用组合而非继承

---

### 下一步学习建议 🎯

1. **Trait 系统**：学习如何定义和实现 trait
2. **生命周期**：理解结构体中引用字段的生命周期
3. **泛型**：学习泛型结构体和方法

---

### 参考资源 📚

- [The Rust Book - Structs](https://doc.rust-lang.org/book/ch05-00-structs.html)
- [Rust By Example - Structures](https://doc.rust-lang.org/rust-by-example/custom_types/structs.html)
- [Serde 官方文档](https://serde.rs/)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code
