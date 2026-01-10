# 模式匹配 match

## 1. 【30字核心】

**模式匹配是 Rust 的强大控制流机制，通过 match 表达式对值进行结构解构和条件分支，编译器保证覆盖所有可能情况。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### 模式匹配的第一性原理 🎯

#### 1. 最基础的定义

**模式匹配 = 检查值是否符合某种"形状"，并提取其中的数据**

```rust
match value {
    pattern1 => result1,
    pattern2 => result2,
    // ...
}
```

仅此而已！模式匹配就是：
1. 检查值是否匹配某个模式
2. 如果匹配，执行对应代码并可能提取数据

#### 2. 为什么需要模式匹配？

**核心问题：如何优雅地处理多种可能的情况？**

传统语言的方案：
- **if-else 链**：冗长，容易遗漏情况
- **switch-case**：只能匹配简单值，不能解构

```javascript
// JavaScript: switch 只能匹配简单值
switch (status) {
    case 200: return "OK";
    case 404: return "Not Found";
    default: return "Unknown";
}

// 无法做到：
// switch (response) {
//     case { status: 200, data }: return data;  // ❌ 不支持
// }
```

**Rust 的创新**：match 可以匹配复杂结构，解构数据，并由编译器保证穷尽。

#### 3. 模式匹配的三层价值

##### 价值1：穷尽检查 🛡️

编译器强制你处理所有可能的情况：

```rust
enum HttpStatus {
    Ok,
    NotFound,
    ServerError,
}

fn handle_status(status: HttpStatus) -> &'static str {
    match status {
        HttpStatus::Ok => "成功",
        HttpStatus::NotFound => "未找到",
        // ❌ 编译错误：non-exhaustive patterns: `ServerError` not covered
    }
}
```

##### 价值2：结构解构 📦

可以在匹配的同时提取数据：

```rust
enum Message {
    Text(String),
    Image { url: String, width: u32 },
    Quit,
}

fn handle_message(msg: Message) {
    match msg {
        Message::Text(content) => println!("文本: {}", content),
        Message::Image { url, width } => println!("图片: {} ({}px)", url, width),
        Message::Quit => println!("退出"),
    }
}
```

##### 价值3：表达力强 ⚡

模式匹配可以表达复杂的条件逻辑：

```rust
fn describe_point(point: (i32, i32)) -> &'static str {
    match point {
        (0, 0) => "原点",
        (0, _) => "在 Y 轴上",
        (_, 0) => "在 X 轴上",
        (x, y) if x == y => "在对角线上",
        (x, y) if x > 0 && y > 0 => "第一象限",
        _ => "其他位置",
    }
}
```

#### 4. 从第一性原理推导 Web 应用

**推理链：**
```
1. Web 应用需要处理各种类型的请求和响应
   ↓
2. 请求可能成功、失败、需要认证等多种状态
   ↓
3. 使用 if-else 处理容易遗漏情况
   ↓
4. Rust 的 match 强制覆盖所有情况
   ↓
5. 每种情况可以直接解构出需要的数据
   ↓
6. 结果：Axum handler 对 Result<T, E> 的处理清晰且完整
   - 不会遗漏错误情况
   - 不需要大量 if-else 嵌套
   - 代码意图清晰可读
```

#### 5. 一句话总结第一性原理

**模式匹配是 Rust 用"形状检查 + 数据解构"替代传统条件判断的方式，让 Web 服务的状态处理既完整又优雅。**

---

## 3. 【3个核心概念】

### 核心概念1：match 表达式 - 穷尽的分支选择 🔀

**一句话定义：match 表达式将值与一系列模式比较，执行匹配的分支，编译器保证覆盖所有可能。**

#### 详细解释

match 的基本语法：
```rust
match value {
    pattern1 => expression1,
    pattern2 => expression2,
    pattern3 => {
        // 多行代码块
        expression3
    },
}
```

**关键特性**：
1. **穷尽性**：必须覆盖所有可能的值
2. **从上到下匹配**：第一个匹配的分支执行
3. **是表达式**：match 返回值，所有分支返回类型必须一致

#### 代码示例

```rust
// 基本 match
fn describe_number(n: i32) -> &'static str {
    match n {
        0 => "零",
        1 => "一",
        2..=9 => "个位数",
        10..=99 => "两位数",
        _ => "大数",  // _ 是通配符，匹配其他所有情况
    }
}

// match 作为表达式（返回值）
fn http_status_message(code: u16) -> &'static str {
    match code {
        200 => "OK",
        201 => "Created",
        400 => "Bad Request",
        401 => "Unauthorized",
        404 => "Not Found",
        500 => "Internal Server Error",
        _ => "Unknown Status",
    }
}

// 多行分支
fn process_command(cmd: &str) -> String {
    match cmd {
        "start" => {
            println!("启动中...");
            "服务已启动".to_string()
        }
        "stop" => {
            println!("停止中...");
            "服务已停止".to_string()
        }
        _ => format!("未知命令: {}", cmd),
    }
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{http::StatusCode, response::IntoResponse, Json};

// 处理 API 响应
async fn get_user(id: u32) -> impl IntoResponse {
    let result = find_user_by_id(id).await;

    match result {
        Ok(Some(user)) => (StatusCode::OK, Json(user)).into_response(),
        Ok(None) => (StatusCode::NOT_FOUND, "用户不存在").into_response(),
        Err(e) => {
            eprintln!("数据库错误: {}", e);
            (StatusCode::INTERNAL_SERVER_ERROR, "服务器错误").into_response()
        }
    }
}

// 路由错误处理
fn handle_error(error: AppError) -> (StatusCode, String) {
    match error {
        AppError::NotFound(msg) => (StatusCode::NOT_FOUND, msg),
        AppError::Unauthorized => (StatusCode::UNAUTHORIZED, "请先登录".to_string()),
        AppError::ValidationError(errors) => {
            (StatusCode::BAD_REQUEST, errors.join(", "))
        }
        AppError::Internal(e) => {
            eprintln!("内部错误: {:?}", e);
            (StatusCode::INTERNAL_SERVER_ERROR, "服务器内部错误".to_string())
        }
    }
}
```

---

### 核心概念2：模式语法 - 解构的艺术 📐

**一句话定义：模式是一种语法结构，用于匹配值的"形状"并同时提取数据。**

#### 详细解释

Rust 支持多种模式类型：

| 模式类型 | 示例 | 说明 |
|---------|------|------|
| 字面值 | `42`, `"hello"` | 精确匹配 |
| 变量 | `x`, `name` | 匹配任何值并绑定 |
| 通配符 | `_` | 匹配任何值但不绑定 |
| 范围 | `1..=10` | 匹配范围内的值 |
| 元组 | `(x, y)` | 解构元组 |
| 结构体 | `Point { x, y }` | 解构结构体 |
| 枚举 | `Some(v)`, `Err(e)` | 解构枚举变体 |
| 引用 | `&x`, `ref x` | 解构引用 |
| 或模式 | `1 \| 2 \| 3` | 多个模式取或 |

#### 代码示例

```rust
// 元组解构
fn describe_point(point: (i32, i32)) {
    match point {
        (0, 0) => println!("原点"),
        (x, 0) => println!("在 X 轴上，x = {}", x),
        (0, y) => println!("在 Y 轴上，y = {}", y),
        (x, y) => println!("点 ({}, {})", x, y),
    }
}

// 结构体解构
struct User {
    name: String,
    age: u32,
    role: Role,
}

enum Role {
    Admin,
    User,
    Guest,
}

fn greet_user(user: User) {
    match user {
        User { name, role: Role::Admin, .. } => {
            println!("欢迎管理员 {}！", name);
        }
        User { name, age, role: Role::User } if age >= 18 => {
            println!("欢迎成年用户 {}！", name);
        }
        User { name, .. } => {
            println!("你好，{}！", name);
        }
    }
}

// 枚举解构
enum ApiResponse<T> {
    Success(T),
    Error { code: u32, message: String },
    Loading,
}

fn handle_response<T: std::fmt::Debug>(response: ApiResponse<T>) {
    match response {
        ApiResponse::Success(data) => println!("成功: {:?}", data),
        ApiResponse::Error { code, message } => {
            println!("错误 {}: {}", code, message);
        }
        ApiResponse::Loading => println!("加载中..."),
    }
}

// 或模式 (|)
fn is_vowel(c: char) -> bool {
    match c {
        'a' | 'e' | 'i' | 'o' | 'u' => true,
        'A' | 'E' | 'I' | 'O' | 'U' => true,
        _ => false,
    }
}

// 范围模式
fn grade_score(score: u32) -> char {
    match score {
        90..=100 => 'A',
        80..=89 => 'B',
        70..=79 => 'C',
        60..=69 => 'D',
        0..=59 => 'F',
        _ => '?',  // 超出范围
    }
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::extract::{Path, Query};
use serde::Deserialize;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u32>,
    limit: Option<u32>,
}

// 解构查询参数
async fn list_items(Query(pagination): Query<Pagination>) -> String {
    match pagination {
        Pagination { page: Some(p), limit: Some(l) } => {
            format!("第 {} 页，每页 {} 条", p, l)
        }
        Pagination { page: Some(p), limit: None } => {
            format!("第 {} 页，默认条数", p)
        }
        Pagination { page: None, limit: Some(l) } => {
            format!("第一页，每页 {} 条", l)
        }
        Pagination { page: None, limit: None } => {
            "第一页，默认条数".to_string()
        }
    }
}

// 解构路径参数
async fn handle_resource(
    Path((resource_type, id)): Path<(String, u32)>,
) -> String {
    match resource_type.as_str() {
        "users" => format!("获取用户 {}", id),
        "posts" => format!("获取文章 {}", id),
        "comments" => format!("获取评论 {}", id),
        _ => format!("未知资源类型: {}", resource_type),
    }
}
```

---

### 核心概念3：if let 和 while let - 简化的模式匹配 ✨

**一句话定义：if let 和 while let 是只关心一种模式时的简化写法，用于替代只有两个分支的 match。**

#### 详细解释

当你只关心某一种模式时，match 显得冗长：

```rust
// 繁琐的 match
match some_option {
    Some(value) => do_something(value),
    None => {},  // 什么都不做
}

// 简洁的 if let
if let Some(value) = some_option {
    do_something(value);
}
```

**if let vs match 的选择**：
- 需要处理所有情况 → 用 match
- 只关心一种模式 → 用 if let
- 循环中匹配 → 用 while let

#### 代码示例

```rust
// if let 基础用法
fn print_config(config: Option<String>) {
    // 只关心 Some 的情况
    if let Some(value) = config {
        println!("配置: {}", value);
    }
    // None 时什么都不做
}

// if let 带 else
fn get_username(user: Option<User>) -> String {
    if let Some(u) = user {
        u.name
    } else {
        "Anonymous".to_string()
    }
}

// if let 链式
fn process_input(input: &str) {
    if let Some(number) = input.parse::<i32>().ok() {
        if number > 0 {
            println!("正数: {}", number);
        }
    }
    // 或者用 if let 配合条件
    if let Ok(n) = input.parse::<i32>() {
        if n > 0 {
            println!("正数: {}", n);
        }
    }
}

// while let - 循环中的模式匹配
fn drain_queue(mut queue: Vec<String>) {
    while let Some(item) = queue.pop() {
        println!("处理: {}", item);
    }
    // queue 为空时自动退出循环
}

// while let 处理迭代器
fn process_chunks(data: &[u8]) {
    let mut iter = data.chunks(4);
    while let Some(chunk) = iter.next() {
        println!("块: {:?}", chunk);
    }
}

// let else - Rust 1.65+ 的新语法
fn parse_config(input: &str) -> Result<Config, &'static str> {
    let Some(first_line) = input.lines().next() else {
        return Err("配置为空");
    };

    let Some((key, value)) = first_line.split_once('=') else {
        return Err("格式错误");
    };

    Ok(Config {
        key: key.to_string(),
        value: value.to_string(),
    })
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{
    extract::{Query, State},
    http::StatusCode,
};
use std::sync::Arc;

// if let 处理可选参数
async fn search_users(
    Query(params): Query<SearchParams>,
    State(db): State<Arc<Database>>,
) -> Result<Json<Vec<User>>, StatusCode> {
    let mut query = db.users();

    // 可选的关键词过滤
    if let Some(keyword) = params.keyword {
        query = query.filter_name(&keyword);
    }

    // 可选的角色过滤
    if let Some(role) = params.role {
        query = query.filter_role(role);
    }

    let users = query.execute().await
        .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?;

    Ok(Json(users))
}

// while let 处理批量数据
async fn process_batch_requests(
    mut rx: tokio::sync::mpsc::Receiver<Request>,
) {
    while let Some(request) = rx.recv().await {
        // 处理每个请求
        if let Err(e) = handle_request(request).await {
            eprintln!("处理请求失败: {}", e);
        }
    }
    println!("通道关闭，停止处理");
}

// let else 快速返回错误
async fn get_user_profile(
    Path(user_id): Path<u32>,
    State(db): State<Arc<Database>>,
) -> Result<Json<UserProfile>, StatusCode> {
    let Some(user) = db.find_user(user_id).await else {
        return Err(StatusCode::NOT_FOUND);
    };

    let Some(profile) = db.find_profile(user.id).await else {
        return Err(StatusCode::NOT_FOUND);
    };

    Ok(Json(UserProfile {
        user,
        profile,
    }))
}
```

---

## 4. 【最小可用】

掌握以下内容，就能在 Rust Web 开发中正确使用模式匹配：

### 4.1 基本 match 结构 🎯

```rust
// 基本语法
let result = match value {
    pattern1 => expression1,
    pattern2 => expression2,
    _ => default_expression,  // 通配符，匹配其他所有
};

// 实际例子：处理 HTTP 状态码
fn status_message(code: u16) -> &'static str {
    match code {
        200 => "OK",
        201 => "Created",
        400 => "Bad Request",
        404 => "Not Found",
        500 => "Internal Server Error",
        _ => "Unknown",
    }
}
```

### 4.2 处理 Option 和 Result 📦

```rust
// 处理 Option
fn get_username(user: Option<User>) -> String {
    match user {
        Some(u) => u.name,
        None => "Anonymous".to_string(),
    }
}

// 处理 Result
fn read_file(path: &str) -> String {
    match std::fs::read_to_string(path) {
        Ok(content) => content,
        Err(e) => {
            eprintln!("读取文件失败: {}", e);
            String::new()
        }
    }
}
```

### 4.3 if let 简化写法 ✨

```rust
// 只关心 Some 的情况
if let Some(user) = get_user(1) {
    println!("用户: {}", user.name);
}

// if let 带 else
let name = if let Some(u) = user {
    u.name
} else {
    "Unknown".to_string()
};

// let else（提前返回）
let Some(user) = get_user(id) else {
    return Err(StatusCode::NOT_FOUND);
};
```

### 4.4 常用模式语法 📐

```rust
// 解构元组
let (x, y) = (10, 20);

// 解构结构体
let Point { x, y } = point;

// 或模式
match c {
    'a' | 'e' | 'i' | 'o' | 'u' => "元音",
    _ => "辅音",
}

// 范围
match score {
    90..=100 => "A",
    80..=89 => "B",
    _ => "其他",
}

// 守卫条件
match value {
    n if n > 0 => "正数",
    n if n < 0 => "负数",
    _ => "零",
}
```

### 4.5 在 Axum Handler 中使用 🌐

```rust
use axum::{http::StatusCode, Json};

// 典型的 API 响应处理
async fn create_user(
    Json(req): Json<CreateUserRequest>,
) -> Result<Json<User>, (StatusCode, String)> {
    match validate_and_create_user(req).await {
        Ok(user) => Ok(Json(user)),
        Err(CreateError::Validation(msg)) => {
            Err((StatusCode::BAD_REQUEST, msg))
        }
        Err(CreateError::Duplicate) => {
            Err((StatusCode::CONFLICT, "用户已存在".to_string()))
        }
        Err(CreateError::Internal(e)) => {
            eprintln!("内部错误: {}", e);
            Err((StatusCode::INTERNAL_SERVER_ERROR, "服务器错误".to_string()))
        }
    }
}
```

### 这些知识足以：

- ✅ 正确处理 Option 和 Result 类型
- ✅ 编写清晰的条件分支逻辑
- ✅ 在 Axum handler 中处理各种响应状态
- ✅ 解构复杂的请求数据
- ✅ 避免遗漏错误处理情况

---

## 5. 【1个类比】

用前端开发的概念来理解 Rust 模式匹配：

### 类比1：match = switch 的超级加强版 🔀

**相似性**：都是多分支选择，但 match 功能更强大。

```javascript
// JavaScript: switch 只能匹配简单值
function getStatusMessage(code) {
    switch (code) {
        case 200: return "OK";
        case 404: return "Not Found";
        default: return "Unknown";
    }
}

// JavaScript: 无法解构
// switch (user) {
//     case { role: "admin" }: return "管理员";  // ❌ 不支持
// }
```

```rust
// Rust: match 可以解构复杂数据
fn get_greeting(user: User) -> String {
    match user {
        User { role: Role::Admin, name, .. } => format!("欢迎管理员 {}", name),
        User { age, .. } if age < 18 => "未成年用户".to_string(),
        User { name, .. } => format!("你好，{}", name),
    }
}
```

**核心差异**：
- JavaScript switch：只能匹配简单值（数字、字符串）
- Rust match：可以解构任何类型，还能带条件守卫

---

### 类比2：模式解构 = JavaScript 解构赋值 📦

**相似性**：都是从复杂数据结构中提取值的语法。

```javascript
// JavaScript: 解构赋值
const user = { name: "Alice", age: 25, address: { city: "Beijing" } };

// 对象解构
const { name, age } = user;

// 嵌套解构
const { address: { city } } = user;

// 数组解构
const [first, second, ...rest] = [1, 2, 3, 4, 5];

// 默认值
const { role = "user" } = user;
```

```rust
// Rust: 模式解构
struct User {
    name: String,
    age: u32,
    address: Address,
}

let user = User { /* ... */ };

// 结构体解构
let User { name, age, .. } = user;

// 嵌套解构
let User { address: Address { city, .. }, .. } = user;

// 元组解构
let (first, second, rest @ ..) = (1, 2, 3, 4, 5);

// match 中的解构
match user {
    User { name, age: 0..=17, .. } => println!("未成年: {}", name),
    User { name, .. } => println!("成年: {}", name),
}
```

**核心差异**：
- JavaScript：解构主要用于赋值
- Rust：解构可以在 match 中带条件判断

---

### 类比3：if let = JavaScript 可选链 + 解构 🔗

**相似性**：都是简洁地处理"可能不存在"的值。

```javascript
// JavaScript: 可选链 + 解构
const user = getUser();

// 检查并使用
if (user?.name) {
    console.log(`Hello, ${user.name}`);
}

// 可选链赋值
const name = user?.profile?.displayName ?? "Anonymous";
```

```rust
// Rust: if let 解构
let user = get_user();

// 检查并使用
if let Some(u) = user {
    println!("Hello, {}", u.name);
}

// if let 链式
if let Some(u) = user {
    if let Some(profile) = u.profile {
        println!("Display: {}", profile.display_name);
    }
}

// 或者用 and_then
let name = user
    .and_then(|u| u.profile)
    .map(|p| p.display_name)
    .unwrap_or_else(|| "Anonymous".to_string());
```

---

### 类比4：穷尽检查 = TypeScript 的 never 类型检查 ✅

**相似性**：都在编译时确保处理了所有情况。

```typescript
// TypeScript: 穷尽检查
type Status = "pending" | "approved" | "rejected";

function handleStatus(status: Status): string {
    switch (status) {
        case "pending": return "等待中";
        case "approved": return "已通过";
        case "rejected": return "已拒绝";
        default:
            // exhaustiveCheck 确保所有情况都被处理
            const exhaustiveCheck: never = status;
            return exhaustiveCheck;
    }
}

// 如果添加新状态 "cancelled" 但忘记处理，TypeScript 会报错
```

```rust
// Rust: match 自动穷尽检查
enum Status {
    Pending,
    Approved,
    Rejected,
}

fn handle_status(status: Status) -> &'static str {
    match status {
        Status::Pending => "等待中",
        Status::Approved => "已通过",
        Status::Rejected => "已拒绝",
        // 不需要额外的 never 检查，编译器自动确保穷尽
    }
}

// 如果添加新变体 Cancelled 但忘记处理，编译器直接报错
```

**核心差异**：
- TypeScript：需要手动添加 never 检查
- Rust：编译器自动检查穷尽性

---

### 类比5：模式守卫 = if 条件组合 🛡️

**相似性**：都是在匹配的基础上添加额外条件。

```javascript
// JavaScript: 复杂的 if-else
function categorize(user) {
    if (user.role === "admin") {
        return "管理员";
    } else if (user.role === "user" && user.age >= 18) {
        return "成年用户";
    } else if (user.role === "user" && user.age < 18) {
        return "未成年用户";
    } else {
        return "访客";
    }
}
```

```rust
// Rust: match + 守卫
fn categorize(user: &User) -> &'static str {
    match user {
        User { role: Role::Admin, .. } => "管理员",
        User { role: Role::User, age, .. } if *age >= 18 => "成年用户",
        User { role: Role::User, .. } => "未成年用户",
        _ => "访客",
    }
}
```

**核心差异**：
- JavaScript：if-else 链，容易遗漏情况
- Rust：match 保证穷尽，逻辑更清晰

---

### 类比总结表

| Rust 模式匹配 | 前端类比 | 核心相似点 | 关键差异 |
|--------------|---------|----------|---------|
| `match` | `switch` | 多分支选择 | Rust 可解构、保证穷尽 |
| 模式解构 | ES6 解构赋值 | 从结构中提取数据 | Rust 可在 match 中带条件 |
| `if let` | 可选链 `?.` | 简洁处理可能不存在的值 | Rust 语法更显式 |
| 穷尽检查 | TypeScript never | 确保处理所有情况 | Rust 自动检查，TS 需手动 |
| 守卫 `if` | if-else 条件 | 额外的匹配条件 | Rust 结合解构，更简洁 |
| `_` 通配符 | `default` 分支 | 匹配其他所有情况 | 功能等价 |

---

## 6. 【反直觉点】

### 误区1："match 只是 switch 的另一种写法" ❌

#### 为什么错？

- match 不只是匹配值，还能**解构数据**
- match 保证**穷尽性**，漏掉情况会编译失败
- match 可以有**守卫条件**
- match 是**表达式**，可以返回值

#### 为什么人们容易这样错？

- 其他语言的 switch 只能匹配简单值
- 习惯把 match 当作 switch 的语法糖
- 没有理解模式匹配的强大功能

#### 正确理解：

```rust
// ❌ 把 match 当 switch 用（没发挥 match 的能力）
match status_code {
    200 => "OK",
    404 => "Not Found",
    _ => "Unknown",
}

// ✅ 发挥 match 的解构能力
enum Response {
    Success { data: String, cache: bool },
    Error { code: u32, message: String },
    Loading,
}

match response {
    Response::Success { data, cache: true } => {
        println!("从缓存获取: {}", data);
    }
    Response::Success { data, .. } => {
        println!("数据: {}", data);
    }
    Response::Error { code, message } if code >= 500 => {
        eprintln!("服务器错误 {}: {}", code, message);
    }
    Response::Error { code, message } => {
        println!("客户端错误 {}: {}", code, message);
    }
    Response::Loading => {
        println!("加载中...");
    }
}
```

---

### 误区2："_ 通配符可以放在任何位置" ❌

#### 为什么错？

- match 从上到下匹配，`_` 会匹配所有剩余情况
- 如果 `_` 放在前面，后面的分支永远不会执行
- 这会导致"不可达代码"警告或错误

#### 为什么人们容易这样错？

- 认为 match 会选择"最佳匹配"
- 没理解 match 是按顺序从上到下匹配的
- 从其他语言带来的思维习惯

#### 正确理解：

```rust
// ❌ 错误：_ 放在前面，后面的永远不执行
fn bad_match(n: i32) -> &'static str {
    match n {
        _ => "其他",      // 这个匹配所有！
        0 => "零",        // ⚠️ 警告：unreachable pattern
        1 => "一",        // ⚠️ 警告：unreachable pattern
    }
}

// ✅ 正确：_ 放在最后
fn good_match(n: i32) -> &'static str {
    match n {
        0 => "零",
        1 => "一",
        _ => "其他",      // 最后匹配剩余情况
    }
}

// ✅ 正确：更具体的模式放前面
fn better_match(n: i32) -> &'static str {
    match n {
        0 => "零",
        1..=9 => "个位数",
        10..=99 => "两位数",
        _ => "大数",
    }
}
```

---

### 误区3："if let 可以完全替代 match" ❌

#### 为什么错？

- if let 只能匹配一种模式，不能保证穷尽性
- 当需要处理多种情况时，if let 会变得冗长
- match 的穷尽检查是重要的安全保障

#### 为什么人们容易这样错？

- if let 看起来更简洁
- 认为多个 if let 等价于 match
- 没有意识到穷尽检查的价值

#### 正确理解：

```rust
// ❌ 错误：多个 if let 不如 match
fn bad_handling(result: Result<User, Error>) {
    if let Ok(user) = &result {
        println!("用户: {}", user.name);
    }
    if let Err(e) = &result {
        println!("错误: {}", e);
    }
    // 问题：
    // 1. 需要 & 避免 move
    // 2. 如果 Result 增加新的变体（假设），编译器不会警告
    // 3. 逻辑不清晰
}

// ✅ 正确：使用 match 保证穷尽
fn good_handling(result: Result<User, Error>) {
    match result {
        Ok(user) => println!("用户: {}", user.name),
        Err(e) => println!("错误: {}", e),
    }
}

// ✅ if let 适用场景：只关心一种情况
fn if_let_appropriate(user: Option<User>) {
    // 只在有用户时执行某些操作
    if let Some(u) = user {
        send_welcome_email(&u);
    }
    // 没有用户时不需要做任何事
}
```

**何时用 if let？**
- 只关心一种模式
- None/Err 的情况不需要处理
- 代码逻辑确实只需要处理一种情况

**何时用 match？**
- 需要处理所有情况
- 穷尽检查很重要
- 有多个分支逻辑

---

## 7. 【实战代码】

以下是完整可运行的 Rust 代码示例，展示模式匹配在不同场景中的应用：

```rust
use axum::{
    extract::{Path, Query, State},
    http::StatusCode,
    response::IntoResponse,
    routing::{get, post},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use tokio::sync::Mutex;

// ===== 1. 基础模式匹配演示 =====

fn pattern_basics() {
    println!("=== 模式匹配基础 ===\n");

    // 基本 match
    let number = 13;
    let description = match number {
        1 => "一",
        2 | 3 | 5 | 7 | 11 | 13 => "质数",
        4..=10 => "4到10之间",
        _ => "其他",
    };
    println!("数字 {} 是: {}", number, description);

    // 解构元组
    let point = (3, -4);
    match point {
        (0, 0) => println!("原点"),
        (x, 0) => println!("在 X 轴上, x = {}", x),
        (0, y) => println!("在 Y 轴上, y = {}", y),
        (x, y) => println!("点 ({}, {})", x, y),
    }

    // 守卫条件
    let pair = (2, -2);
    match pair {
        (x, y) if x == y => println!("相等"),
        (x, y) if x + y == 0 => println!("相反数"),
        (x, _) if x % 2 == 0 => println!("x 是偶数"),
        _ => println!("其他情况"),
    }

    println!();
}

// ===== 2. 枚举模式匹配演示 =====

#[derive(Debug, Clone)]
enum Command {
    Start,
    Stop,
    Restart { delay: u32 },
    Status,
    Config { key: String, value: Option<String> },
}

fn handle_command(cmd: Command) -> String {
    match cmd {
        Command::Start => "服务启动中...".to_string(),
        Command::Stop => "服务停止中...".to_string(),
        Command::Restart { delay: 0 } => "立即重启...".to_string(),
        Command::Restart { delay } => format!("{}秒后重启...", delay),
        Command::Status => "服务运行中".to_string(),
        Command::Config { key, value: Some(v) } => {
            format!("设置 {} = {}", key, v)
        }
        Command::Config { key, value: None } => {
            format!("获取配置: {}", key)
        }
    }
}

fn enum_matching() {
    println!("=== 枚举模式匹配 ===\n");

    let commands = vec![
        Command::Start,
        Command::Restart { delay: 5 },
        Command::Config {
            key: "port".to_string(),
            value: Some("8080".to_string()),
        },
        Command::Config {
            key: "host".to_string(),
            value: None,
        },
    ];

    for cmd in commands {
        println!("{:?} -> {}", cmd, handle_command(cmd));
    }

    println!();
}

// ===== 3. if let 和 while let 演示 =====

fn if_let_examples() {
    println!("=== if let 和 while let ===\n");

    // if let 基础
    let favorite = Some("Rust");
    if let Some(lang) = favorite {
        println!("最喜欢的语言: {}", lang);
    }

    // if let 带 else
    let number: Option<i32> = None;
    if let Some(n) = number {
        println!("数字: {}", n);
    } else {
        println!("没有数字");
    }

    // while let
    let mut stack = vec![1, 2, 3, 4, 5];
    print!("栈元素（从顶部弹出）: ");
    while let Some(top) = stack.pop() {
        print!("{} ", top);
    }
    println!();

    // let else
    fn parse_port(s: &str) -> Option<u16> {
        let Ok(port) = s.parse::<u16>() else {
            return None;
        };

        if port == 0 {
            return None;
        }

        Some(port)
    }

    println!("解析 '8080': {:?}", parse_port("8080"));
    println!("解析 'abc': {:?}", parse_port("abc"));

    println!();
}

// ===== 4. Rust Web 开发应用示例 (Axum) =====

// 用户相关结构
#[derive(Debug, Clone, Serialize, Deserialize)]
struct User {
    id: u32,
    name: String,
    role: UserRole,
}

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
#[serde(rename_all = "lowercase")]
enum UserRole {
    Admin,
    Moderator,
    User,
    Guest,
}

// API 错误类型
#[derive(Debug)]
enum ApiError {
    NotFound(String),
    Unauthorized,
    ValidationError(Vec<String>),
    Internal(String),
}

// 将 ApiError 转换为 HTTP 响应
impl IntoResponse for ApiError {
    fn into_response(self) -> axum::response::Response {
        let (status, message) = match self {
            ApiError::NotFound(msg) => (StatusCode::NOT_FOUND, msg),
            ApiError::Unauthorized => {
                (StatusCode::UNAUTHORIZED, "请先登录".to_string())
            }
            ApiError::ValidationError(errors) => {
                (StatusCode::BAD_REQUEST, errors.join("; "))
            }
            ApiError::Internal(msg) => {
                eprintln!("内部错误: {}", msg);
                (StatusCode::INTERNAL_SERVER_ERROR, "服务器错误".to_string())
            }
        };

        (status, message).into_response()
    }
}

// 应用状态
struct AppState {
    users: Mutex<Vec<User>>,
}

// 查询参数
#[derive(Debug, Deserialize)]
struct UserQuery {
    role: Option<UserRole>,
    name: Option<String>,
}

// 获取用户列表（演示 Option 参数的模式匹配）
async fn list_users(
    State(state): State<Arc<AppState>>,
    Query(query): Query<UserQuery>,
) -> Json<Vec<User>> {
    println!("  [list_users] 查询参数: {:?}", query);

    let users = state.users.lock().await;

    let filtered: Vec<User> = users
        .iter()
        .filter(|u| {
            // 使用 match 处理可选过滤条件
            let role_match = match &query.role {
                Some(role) => &u.role == role,
                None => true,
            };

            let name_match = match &query.name {
                Some(name) => u.name.to_lowercase().contains(&name.to_lowercase()),
                None => true,
            };

            role_match && name_match
        })
        .cloned()
        .collect();

    Json(filtered)
}

// 获取单个用户（演示 Result 和 Option 的模式匹配）
async fn get_user(
    State(state): State<Arc<AppState>>,
    Path(user_id): Path<u32>,
) -> Result<Json<User>, ApiError> {
    println!("  [get_user] 查找用户 ID: {}", user_id);

    let users = state.users.lock().await;

    match users.iter().find(|u| u.id == user_id) {
        Some(user) => Ok(Json(user.clone())),
        None => Err(ApiError::NotFound(format!("用户 {} 不存在", user_id))),
    }
}

// 获取用户权限描述（演示复杂模式匹配）
async fn get_user_permissions(
    State(state): State<Arc<AppState>>,
    Path(user_id): Path<u32>,
) -> Result<Json<serde_json::Value>, ApiError> {
    let users = state.users.lock().await;

    let user = users
        .iter()
        .find(|u| u.id == user_id)
        .ok_or_else(|| ApiError::NotFound("用户不存在".to_string()))?;

    // 使用模式匹配处理不同角色的权限
    let permissions = match &user.role {
        UserRole::Admin => serde_json::json!({
            "role": "admin",
            "permissions": ["read", "write", "delete", "admin"],
            "description": "完全访问权限"
        }),
        UserRole::Moderator => serde_json::json!({
            "role": "moderator",
            "permissions": ["read", "write", "moderate"],
            "description": "可以管理内容"
        }),
        UserRole::User => serde_json::json!({
            "role": "user",
            "permissions": ["read", "write"],
            "description": "标准用户权限"
        }),
        UserRole::Guest => serde_json::json!({
            "role": "guest",
            "permissions": ["read"],
            "description": "只读访问"
        }),
    };

    Ok(Json(permissions))
}

// 创建用户请求
#[derive(Debug, Deserialize)]
struct CreateUserRequest {
    name: String,
    role: Option<UserRole>,
}

// 创建用户（演示请求验证的模式匹配）
async fn create_user(
    State(state): State<Arc<AppState>>,
    Json(req): Json<CreateUserRequest>,
) -> Result<Json<User>, ApiError> {
    println!("  [create_user] 创建用户: {:?}", req);

    // 验证请求
    let mut errors = Vec::new();

    match req.name.trim() {
        "" => errors.push("名字不能为空".to_string()),
        name if name.len() < 2 => errors.push("名字至少2个字符".to_string()),
        name if name.len() > 50 => errors.push("名字最多50个字符".to_string()),
        _ => {}
    }

    if !errors.is_empty() {
        return Err(ApiError::ValidationError(errors));
    }

    let mut users = state.users.lock().await;

    let new_user = User {
        id: users.len() as u32 + 1,
        name: req.name.trim().to_string(),
        // 使用 if let 或 unwrap_or 处理可选角色
        role: req.role.unwrap_or(UserRole::User),
    };

    users.push(new_user.clone());

    Ok(Json(new_user))
}

// 批量操作枚举
#[derive(Debug, Deserialize)]
#[serde(tag = "action", rename_all = "snake_case")]
enum BatchAction {
    Delete { ids: Vec<u32> },
    UpdateRole { ids: Vec<u32>, role: UserRole },
    Deactivate { ids: Vec<u32> },
}

// 批量操作用户（演示枚举的模式匹配）
async fn batch_users(
    State(state): State<Arc<AppState>>,
    Json(action): Json<BatchAction>,
) -> Result<Json<serde_json::Value>, ApiError> {
    println!("  [batch_users] 批量操作: {:?}", action);

    let mut users = state.users.lock().await;

    let result = match action {
        BatchAction::Delete { ids } => {
            let before = users.len();
            users.retain(|u| !ids.contains(&u.id));
            let deleted = before - users.len();
            serde_json::json!({
                "action": "delete",
                "deleted": deleted
            })
        }
        BatchAction::UpdateRole { ids, role } => {
            let mut updated = 0;
            for user in users.iter_mut() {
                if ids.contains(&user.id) {
                    user.role = role.clone();
                    updated += 1;
                }
            }
            serde_json::json!({
                "action": "update_role",
                "updated": updated,
                "new_role": role
            })
        }
        BatchAction::Deactivate { ids } => {
            // 模拟停用（实际应该有 active 字段）
            serde_json::json!({
                "action": "deactivate",
                "affected": ids.len(),
                "ids": ids
            })
        }
    };

    Ok(Json(result))
}

#[tokio::main]
async fn main() {
    // 运行基础示例
    pattern_basics();
    enum_matching();
    if_let_examples();

    println!("=== Rust Web 开发应用 (Axum) ===\n");

    // 创建共享状态
    let app_state = Arc::new(AppState {
        users: Mutex::new(vec![
            User {
                id: 1,
                name: "Alice".to_string(),
                role: UserRole::Admin,
            },
            User {
                id: 2,
                name: "Bob".to_string(),
                role: UserRole::User,
            },
            User {
                id: 3,
                name: "Charlie".to_string(),
                role: UserRole::Moderator,
            },
            User {
                id: 4,
                name: "Guest User".to_string(),
                role: UserRole::Guest,
            },
        ]),
    });

    // 构建路由
    let app = Router::new()
        .route("/users", get(list_users).post(create_user))
        .route("/users/batch", post(batch_users))
        .route("/users/:id", get(get_user))
        .route("/users/:id/permissions", get(get_user_permissions))
        .with_state(app_state);

    println!("  服务器监听: http://127.0.0.1:3000");
    println!("  测试 API:");
    println!("    GET  /users                  - 获取用户列表");
    println!("    GET  /users?role=admin       - 按角色过滤");
    println!("    GET  /users?name=alice       - 按名字过滤");
    println!("    GET  /users/1                - 获取用户详情");
    println!("    GET  /users/1/permissions    - 获取用户权限");
    println!("    POST /users                  - 创建用户");
    println!("    POST /users/batch            - 批量操作");
    println!();

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();

    axum::serve(listener, app).await.unwrap();
}
```

### 运行输出示例

```
=== 模式匹配基础 ===

数字 13 是: 质数
点 (3, -4)
相反数

=== 枚举模式匹配 ===

Start -> 服务启动中...
Restart { delay: 5 } -> 5秒后重启...
Config { key: "port", value: Some("8080") } -> 设置 port = 8080
Config { key: "host", value: None } -> 获取配置: host

=== if let 和 while let ===

最喜欢的语言: Rust
没有数字
栈元素（从顶部弹出）: 5 4 3 2 1
解析 '8080': Some(8080)
解析 'abc': None

=== Rust Web 开发应用 (Axum) ===

  服务器监听: http://127.0.0.1:3000
```

### HTTP 请求示例

```bash
# 获取所有用户
curl http://127.0.0.1:3000/users

# 按角色过滤
curl "http://127.0.0.1:3000/users?role=admin"

# 获取用户权限
curl http://127.0.0.1:3000/users/1/permissions
# 输出: {"role":"admin","permissions":["read","write","delete","admin"],"description":"完全访问权限"}

# 创建用户
curl -X POST http://127.0.0.1:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"David","role":"moderator"}'

# 批量更新角色
curl -X POST http://127.0.0.1:3000/users/batch \
  -H "Content-Type: application/json" \
  -d '{"action":"update_role","ids":[2,3],"role":"admin"}'

# 批量删除
curl -X POST http://127.0.0.1:3000/users/batch \
  -H "Content-Type: application/json" \
  -d '{"action":"delete","ids":[4]}'
```

---

## 8. 【面试必问】

### 问题1："Rust 的 match 和其他语言的 switch 有什么区别？"

**普通回答（❌ 不出彩）：**
"match 可以解构数据，而且是表达式，可以返回值。"

**出彩回答（✅ 推荐）：**

> **match 和 switch 有四个核心区别：**
>
> 1. **穷尽性检查**：
>    - switch：不强制覆盖所有情况，漏掉的情况静默跳过
>    - match：编译器强制覆盖所有可能，漏掉会编译失败
>
> 2. **解构能力**：
>    - switch：只能匹配简单值（数字、字符串）
>    - match：可以解构枚举、结构体、元组，同时提取数据
>
> 3. **表达式 vs 语句**：
>    - switch：是语句，需要通过变量传递结果
>    - match：是表达式，直接返回值，所有分支返回类型必须一致
>
> 4. **守卫条件**：
>    - switch：需要 if-else 配合实现复杂条件
>    - match：内置 `if` 守卫，可以在模式后添加条件
>
> **在 Web 开发中的实际应用**：
> ```rust
> // 处理 API 错误响应
> match api_result {
>     Ok(Response { status: 200, data }) => Ok(Json(data)),
>     Ok(Response { status: 401, .. }) => Err(StatusCode::UNAUTHORIZED),
>     Ok(Response { status, .. }) if status >= 500 => {
>         Err(StatusCode::BAD_GATEWAY)
>     }
>     Err(e) => {
>         log::error!("API 调用失败: {}", e);
>         Err(StatusCode::INTERNAL_SERVER_ERROR)
>     }
> }
> ```
> 这段代码在其他语言需要多层 if-else 嵌套才能实现。

**为什么这个回答出彩？**
1. ✅ 系统性对比四个维度
2. ✅ 每个点都有具体例子
3. ✅ 提供 Web 开发的实际代码
4. ✅ 展示了 match 的表达力

---

### 问题2："什么时候用 match，什么时候用 if let？"

**普通回答（❌ 不出彩）：**
"if let 更简洁，只处理一种情况时用 if let。"

**出彩回答（✅ 推荐）：**

> **选择 match 还是 if let 取决于三个因素：**
>
> 1. **是否需要穷尽检查**：
>    - 需要处理所有情况 → match
>    - 只关心一种情况 → if let
>
> 2. **分支数量**：
>    - 2 个以上分支 → match
>    - 1-2 个分支 → if let 更简洁
>
> 3. **安全性需求**：
>    - 添加新枚举变体时需要编译器提醒 → match
>    - 明确只处理特定情况，其他忽略 → if let
>
> **代码示例**：
> ```rust
> // 用 match：处理 Result，需要穷尽
> fn handle_result(result: Result<Data, Error>) -> Response {
>     match result {
>         Ok(data) => Response::success(data),
>         Err(Error::NotFound) => Response::not_found(),
>         Err(Error::Unauthorized) => Response::unauthorized(),
>         Err(e) => Response::internal_error(e),
>     }
> }
>
> // 用 if let：只在有值时执行操作
> if let Some(user) = current_user {
>     log::info!("用户 {} 登录", user.name);
> }
>
> // 用 let else：快速返回错误
> let Some(config) = load_config() else {
>     return Err("配置加载失败");
> };
> ```
>
> **实际建议**：
> - 处理 `Result` → 优先 match（保证错误都被处理）
> - 检查 `Option` 是否有值 → if let
> - 需要提前返回 → let else

**为什么这个回答出彩？**
1. ✅ 给出明确的选择标准
2. ✅ 三个维度分析
3. ✅ 对比代码示例
4. ✅ 实用的建议总结

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：直觉理解 - match 是什么？🎯

**一句话：** match 是"看一个值长什么样，然后做对应的事"。

**举例：**
```rust
let fruit = "apple";
let response = match fruit {
    "apple" => "这是苹果",
    "banana" => "这是香蕉",
    _ => "不认识",
};
```

想象一个自动分拣机：把不同水果放到不同的篮子里。match 就是这个分拣机——根据物品的"样子"决定去向。

**应用：** HTTP 状态码处理：200 → 成功响应，404 → 错误响应。

---

### 卡片2：穷尽性 - 不能漏掉任何情况 📐

**一句话：** match 必须处理所有可能，漏掉一个编译器就报错。

**举例：**
```rust
enum Color { Red, Green, Blue }

fn describe(c: Color) -> &'static str {
    match c {
        Color::Red => "红色",
        Color::Green => "绿色",
        // ❌ 编译错误：pattern `Blue` not covered
    }
}
```

**应用：** 当添加新的错误类型时，编译器会提醒你处理所有使用 match 的地方。

---

### 卡片3：通配符 _ - 匹配剩余所有 📦

**一句话：** `_` 匹配任何值但不绑定，用于"其他情况"。

**举例：**
```rust
fn is_special(n: i32) -> bool {
    match n {
        0 => true,
        1 => true,
        _ => false,  // 其他所有数字都返回 false
    }
}
```

**注意：** `_` 必须放在最后，否则后面的分支永远不会执行。

**应用：** `_ => StatusCode::INTERNAL_SERVER_ERROR` — 未知错误统一返回 500。

---

### 卡片4：解构 - 同时匹配和提取数据 🔓

**一句话：** match 可以在匹配的同时把数据"拿出来"使用。

**举例：**
```rust
enum Message {
    Text(String),
    Image { url: String, size: u32 },
}

match message {
    Message::Text(content) => println!("文字: {}", content),
    Message::Image { url, size } => println!("图片: {} ({}KB)", url, size),
}
```

**应用：** 解构 API 响应：`Ok(Response { data, .. }) => process(data)`

---

### 卡片5：守卫条件 if - 额外的匹配条件 🛡️

**一句话：** 在模式后加 `if` 条件，实现更精确的匹配。

**举例：**
```rust
fn describe_number(n: i32) -> &'static str {
    match n {
        x if x < 0 => "负数",
        0 => "零",
        x if x % 2 == 0 => "正偶数",
        _ => "正奇数",
    }
}
```

**应用：** `User { age, .. } if age >= 18 => "成年用户"` — 根据年龄判断权限。

---

### 卡片6：或模式 | - 多个模式合一 🔀

**一句话：** 用 `|` 让多个模式共享同一个处理逻辑。

**举例：**
```rust
fn is_weekend(day: &str) -> bool {
    match day {
        "Saturday" | "Sunday" => true,
        _ => false,
    }
}
```

**应用：** 多个 HTTP 方法共享处理逻辑：`"GET" | "HEAD" => ...`

---

### 卡片7：if let - 只关心一种情况 ✨

**一句话：** 当只想处理一种模式时，用 if let 比 match 更简洁。

**举例：**
```rust
// 繁琐的 match
match user {
    Some(u) => println!("Hello, {}", u.name),
    None => {},
}

// 简洁的 if let
if let Some(u) = user {
    println!("Hello, {}", u.name);
}
```

**应用：** `if let Some(token) = headers.get("Authorization") { ... }`

---

### 卡片8：let else - 快速返回 🚀

**一句话：** let else 在模式不匹配时执行 else 块（通常用于提前返回）。

**举例：**
```rust
fn process(input: Option<String>) -> Result<(), &'static str> {
    let Some(value) = input else {
        return Err("输入为空");
    };

    // 这里 value 已经是 String，不是 Option
    println!("处理: {}", value);
    Ok(())
}
```

**应用：** 验证请求参数：`let Some(user_id) = params.id else { return Err(BadRequest) };`

---

### 卡片9：match 是表达式 📝

**一句话：** match 返回值，所有分支的返回类型必须一致。

**举例：**
```rust
// match 作为表达式，直接赋值
let description = match status_code {
    200 => "OK",
    404 => "Not Found",
    _ => "Unknown",
};

// 在函数中直接返回
fn get_message(code: u16) -> &'static str {
    match code {
        200 => "成功",
        _ => "失败",
    }
}
```

**应用：** 直接返回 JSON 响应：`Json(match result { Ok(d) => d, Err(_) => default })`

---

### 卡片10：Web 开发总结 - 模式匹配实战 🚀

**一句话：** 模式匹配让 Web 应用的错误处理和状态管理既完整又清晰。

**模式总结：**
```rust
// 1. 处理 API 结果
match api_call().await {
    Ok(data) => Json(data),
    Err(e) => handle_error(e),
}

// 2. 错误类型分发
match error {
    AppError::NotFound(msg) => (404, msg),
    AppError::Unauthorized => (401, "请登录"),
    _ => (500, "服务器错误"),
}

// 3. 可选参数处理
if let Some(page) = query.page { ... }

// 4. 快速验证
let Some(user) = get_user(id) else {
    return Err(NotFound);
};

// 5. 枚举命令处理
match action {
    Action::Create { data } => create(data),
    Action::Update { id, data } => update(id, data),
    Action::Delete { id } => delete(id),
}
```

**应用：** 掌握模式匹配，让你的 Rust Web 代码既健壮又优雅。

---

## 10. 【一句话总结】

**模式匹配是 Rust 的核心控制流机制，通过 match 表达式对值进行"形状检查 + 数据解构"，编译器保证穷尽覆盖所有情况，配合 if let 和守卫条件实现灵活的分支逻辑，让 Rust Web 服务的状态处理既完整又优雅。**

---

## 附录

### 学习检查清单 ✅

完成以下任务，确保掌握模式匹配：

#### 基础理解
- [ ] 能写出基本的 match 表达式
- [ ] 理解穷尽性检查的意义
- [ ] 知道 `_` 通配符的作用和位置

#### 代码实践
- [ ] 能解构枚举、结构体、元组
- [ ] 会使用守卫条件 `if`
- [ ] 知道何时用 match 何时用 if let

#### Web 开发应用
- [ ] 能用 match 处理 Result 和 Option
- [ ] 能处理不同的 API 错误类型
- [ ] 会用 let else 进行快速验证

#### 进阶思考
- [ ] 理解 match 作为表达式的意义
- [ ] 能设计枚举来配合模式匹配
- [ ] 知道如何处理嵌套的模式

---

### 下一步学习建议 🎯

1. **学习枚举设计**：好的枚举设计让模式匹配更加优雅
2. **学习错误处理**：Result + match 是 Rust 错误处理的核心
3. **实战项目**：实现一个带多种错误类型的 API，充分使用模式匹配

---

### 快速参考卡 📋

```rust
// 基本 match
match value {
    pattern1 => expr1,
    pattern2 => expr2,
    _ => default,
}

// 解构
(x, y)                    // 元组
Point { x, y }            // 结构体
Some(v) / None            // Option
Ok(v) / Err(e)            // Result

// 特殊模式
_                         // 通配符（匹配任何，不绑定）
..                        // 忽略剩余字段
a | b | c                 // 或模式
1..=10                    // 范围

// 守卫
pattern if condition => expr

// if let
if let pattern = value { ... }
if let pattern = value { ... } else { ... }

// while let
while let pattern = iter.next() { ... }

// let else
let pattern = value else { return/break/continue };

// @ 绑定
name @ pattern            // 绑定整体的同时匹配内部
```

---

### 参考资源 📚

- [The Rust Book - Chapter 6: Enums and Pattern Matching](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [The Rust Book - Chapter 18: Patterns and Matching](https://doc.rust-lang.org/book/ch18-00-patterns.html)
- [Rust By Example - match](https://doc.rust-lang.org/rust-by-example/flow_control/match.html)
- [Rust Reference - Patterns](https://doc.rust-lang.org/reference/patterns.html)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 恭喜你完成了模式匹配的学习！继续加油！
