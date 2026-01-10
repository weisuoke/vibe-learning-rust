# 共享状态 State

## 1. 【30字核心】

**State 是 Axum 在多个 Handler 间共享数据的机制，通过 Arc 实现线程安全的状态共享，是管理数据库连接、配置等资源的核心工具。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### State 的第一性原理 🎯

#### 1. 最基础的定义

**State = 在请求处理函数间共享的数据**

```
请求1 ─┬→ Handler A ─┐
请求2 ─┼→ Handler B ─┼→ 共享状态（数据库连接、配置等）
请求3 ─┴→ Handler C ─┘
```

仅此而已！没有更基础的了。

#### 2. 为什么需要 State？

**核心问题：每个请求都需要访问相同的资源（数据库、缓存、配置），如何共享？**

如果没有状态共享：
```rust
// ❌ 每个请求都创建新连接 - 极其低效
async fn get_user() {
    let db = Database::connect().await;  // 每次都连接
    let user = db.query("SELECT * FROM users").await;
    // db 在函数结束时断开
}
```

**解决方案**：共享状态
```rust
// ✅ 所有请求共享同一个连接池
async fn get_user(State(db): State<Arc<DbPool>>) {
    let user = db.query("SELECT * FROM users").await;
    // 连接返回池中，可被其他请求复用
}
```

#### 3. State 的三层价值

##### 价值1：资源复用 ♻️

避免重复创建昂贵资源：

```rust
// 数据库连接池 - 创建一次，所有请求共享
let pool = PgPool::connect("postgres://...").await?;

// 配置 - 加载一次，所有请求读取
let config = Config::from_env()?;

// HTTP 客户端 - 复用连接
let client = reqwest::Client::new();
```

##### 价值2：线程安全 🔒

Axum 确保状态在并发请求中安全访问：

```rust
// Arc 提供共享所有权
// Mutex/RwLock 提供内部可变性
struct AppState {
    config: Config,                    // 不可变，直接共享
    cache: Arc<Mutex<HashMap<K, V>>>,  // 可变，需要锁
    db: PgPool,                        // 连接池内部已线程安全
}
```

##### 价值3：依赖注入 💉

Handler 声明需要什么，Axum 自动提供：

```rust
// Handler 声明依赖
async fn handler(
    State(db): State<Arc<DbPool>>,      // 需要数据库
    State(config): State<Arc<Config>>,  // 需要配置
) { }

// 注入状态
let app = Router::new()
    .route("/", get(handler))
    .with_state(AppState { db, config });
```

#### 4. 从第一性原理推导 State 设计

**推理链：**
```
1. Web 服务需要访问外部资源（数据库、缓存、配置）
   ↓
2. 这些资源创建成本高，不应每次请求都创建
   ↓
3. 需要在请求间共享这些资源
   ↓
4. 多个请求可能并发访问 → 需要线程安全
   ↓
5. Rust 解决方案：
   - Arc<T>：共享所有权
   - Mutex<T>/RwLock<T>：内部可变性
   ↓
6. Axum 设计：
   - State<T> 提取器：从路由状态中提取
   - with_state()：注入状态到路由
   ↓
7. 结果：类型安全、线程安全、符合 Rust 所有权规则的状态共享
```

#### 5. 一句话总结第一性原理

**State 是 Axum 的依赖注入机制，通过 Arc 实现零成本的线程安全共享，让 Handler 能够访问数据库、配置等应用级资源。**

---

## 3. 【3个核心概念】

### 核心概念1：Arc<T> - 原子引用计数 🔄

**一句话定义：Arc（Atomic Reference Counted）是线程安全的引用计数智能指针，允许多个所有者共享同一数据。**

#### 详细解释

在 Axum 中，每个请求可能在不同线程处理，需要 Arc 来安全共享状态：

- **引用计数**：跟踪有多少个 Arc 指向同一数据
- **原子操作**：计数增减是线程安全的
- **自动清理**：最后一个 Arc 被 drop 时，数据被释放

#### 代码示例

```rust
use std::sync::Arc;

// 应用状态
struct AppState {
    config: Config,
    db_pool: PgPool,
}

// 创建共享状态
let state = Arc::new(AppState {
    config: Config::from_env(),
    db_pool: PgPool::connect("...").await?,
});

// 多个 Handler 共享同一个 state
// Arc::clone 只增加引用计数，不复制数据
let state1 = Arc::clone(&state);
let state2 = Arc::clone(&state);

// 在 Axum 中使用
let app = Router::new()
    .route("/", get(handler))
    .with_state(state);  // 自动克隆 Arc 给每个请求
```

#### Arc vs Rc

```rust
use std::rc::Rc;      // 单线程引用计数
use std::sync::Arc;   // 多线程引用计数

// Rc - 单线程，性能略好，不能跨线程
let rc = Rc::new(data);
// rc.clone();  // ❌ 不能在 async 中使用（不是 Send）

// Arc - 多线程，Web 服务必须使用
let arc = Arc::new(data);
// arc.clone();  // ✅ 可以安全地跨线程传递
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::State, routing::get, Router};
use std::sync::Arc;

struct AppState {
    db: PgPool,
    redis: RedisPool,
    config: Config,
}

async fn handler(
    State(state): State<Arc<AppState>>,
) -> String {
    // state 是 Arc<AppState> 的克隆
    // 多个并发请求共享同一个 AppState
    format!("App: {}", state.config.app_name)
}

#[tokio::main]
async fn main() {
    let state = Arc::new(AppState {
        db: PgPool::connect("...").await.unwrap(),
        redis: RedisPool::connect("...").await.unwrap(),
        config: Config::from_env(),
    });

    let app = Router::new()
        .route("/", get(handler))
        .with_state(state);

    // 启动服务器...
}
```

---

### 核心概念2：State<T> 提取器 📥

**一句话定义：State<T> 是 Axum 的提取器，从路由中提取之前注入的共享状态。**

#### 详细解释

State<T> 的工作流程：

1. 通过 `with_state(state)` 注入状态到 Router
2. Handler 声明 `State(s): State<T>` 参数
3. Axum 自动从 Router 中提取状态并传给 Handler

#### 代码示例

```rust
use axum::{extract::State, routing::get, Router};
use std::sync::Arc;

// 定义状态类型
struct AppState {
    message: String,
}

// Handler 通过 State 提取器获取状态
async fn handler(State(state): State<Arc<AppState>>) -> String {
    state.message.clone()
}

// 注入状态
let state = Arc::new(AppState {
    message: "Hello from state!".into(),
});

let app = Router::new()
    .route("/", get(handler))
    .with_state(state);
```

#### State 类型必须匹配

```rust
// Router 的状态类型
let app = Router::new()
    .route("/", get(handler))
    .with_state(Arc::new(AppState { ... }));  // 状态类型：Arc<AppState>

// ✅ Handler 类型必须匹配
async fn handler(State(s): State<Arc<AppState>>) { }

// ❌ 类型不匹配会编译错误
async fn wrong(State(s): State<AppState>) { }  // 缺少 Arc
async fn wrong(State(s): State<Arc<OtherState>>) { }  // 类型不同
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::State, Json};
use std::sync::Arc;

// 复杂的应用状态
struct AppState {
    db: PgPool,
    cache: RedisPool,
    config: Config,
    http_client: reqwest::Client,
}

// 获取用户
async fn get_user(
    State(state): State<Arc<AppState>>,
    Path(id): Path<u32>,
) -> Result<Json<User>, AppError> {
    // 先查缓存
    if let Some(user) = state.cache.get(&format!("user:{}", id)).await? {
        return Ok(Json(user));
    }

    // 缓存未命中，查数据库
    let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
        .fetch_optional(&state.db)
        .await?
        .ok_or(AppError::NotFound)?;

    // 写入缓存
    state.cache.set(&format!("user:{}", id), &user).await?;

    Ok(Json(user))
}
```

---

### 核心概念3：内部可变性 - Mutex/RwLock 🔐

**一句话定义：Mutex 和 RwLock 提供内部可变性，允许在共享引用（Arc）中安全地修改数据。**

#### 详细解释

Arc 只提供不可变的共享访问。如果需要修改共享数据，需要内部可变性：

| 类型 | 访问模式 | 适用场景 |
|-----|---------|---------|
| `Mutex<T>` | 独占访问（读/写都锁） | 写多读少，简单场景 |
| `RwLock<T>` | 多读单写 | 读多写少 |
| `tokio::sync::Mutex` | 异步 Mutex | 锁内有 .await |
| `tokio::sync::RwLock` | 异步 RwLock | 锁内有 .await |

#### 代码示例

```rust
use std::sync::Arc;
use tokio::sync::{Mutex, RwLock};

// 需要可变的共享状态
struct AppState {
    // 不可变数据 - 直接放
    config: Config,

    // 可变数据 - 用 Mutex 或 RwLock
    counter: Mutex<u64>,
    cache: RwLock<HashMap<String, String>>,
}

// 修改计数器
async fn increment(State(state): State<Arc<AppState>>) -> String {
    let mut counter = state.counter.lock().await;  // 获取锁
    *counter += 1;
    format!("Counter: {}", *counter)
}  // 锁自动释放

// 读取缓存（多个请求可以同时读）
async fn get_cache(
    State(state): State<Arc<AppState>>,
    Path(key): Path<String>,
) -> Option<String> {
    let cache = state.cache.read().await;  // 读锁
    cache.get(&key).cloned()
}

// 写入缓存（独占）
async fn set_cache(
    State(state): State<Arc<AppState>>,
    Path(key): Path<String>,
    body: String,
) {
    let mut cache = state.cache.write().await;  // 写锁
    cache.insert(key, body);
}
```

#### Mutex vs RwLock 选择

```rust
// 场景1：计数器 - 每次都是写，用 Mutex
counter: Mutex<u64>

// 场景2：配置热更新 - 读多写少，用 RwLock
config: RwLock<Config>

// 场景3：缓存 - 读多写少，用 RwLock
cache: RwLock<HashMap<K, V>>

// 场景4：会话存储 - 读写差不多，用 Mutex（更简单）
sessions: Mutex<HashMap<SessionId, Session>>
```

#### 在 Rust Web 开发中的应用

```rust
use std::sync::Arc;
use tokio::sync::RwLock;
use std::collections::HashMap;

// 内存缓存示例
struct CacheState {
    cache: RwLock<HashMap<String, CacheEntry>>,
}

struct CacheEntry {
    value: String,
    expires_at: Instant,
}

impl CacheState {
    fn new() -> Self {
        Self {
            cache: RwLock::new(HashMap::new()),
        }
    }

    async fn get(&self, key: &str) -> Option<String> {
        let cache = self.cache.read().await;
        cache.get(key)
            .filter(|e| e.expires_at > Instant::now())
            .map(|e| e.value.clone())
    }

    async fn set(&self, key: String, value: String, ttl: Duration) {
        let mut cache = self.cache.write().await;
        cache.insert(key, CacheEntry {
            value,
            expires_at: Instant::now() + ttl,
        });
    }
}

// Handler 使用
async fn cached_handler(
    State(state): State<Arc<CacheState>>,
    Path(key): Path<String>,
) -> String {
    if let Some(value) = state.get(&key).await {
        return value;
    }

    let value = expensive_computation().await;
    state.set(key, value.clone(), Duration::from_secs(60)).await;
    value
}
```

---

## 4. 【最小可用】

掌握以下内容，就能在 Axum 中使用共享状态：

### 4.1 基本 State 使用 🎯

```rust
use axum::{extract::State, routing::get, Router};
use std::sync::Arc;

// 定义状态
struct AppState {
    message: String,
}

// Handler 提取状态
async fn handler(State(state): State<Arc<AppState>>) -> String {
    state.message.clone()
}

// 创建并注入状态
let state = Arc::new(AppState {
    message: "Hello!".into(),
});

let app = Router::new()
    .route("/", get(handler))
    .with_state(state);
```

### 4.2 数据库连接池 💾

```rust
use sqlx::PgPool;

struct AppState {
    db: PgPool,
}

async fn get_users(
    State(state): State<Arc<AppState>>,
) -> Json<Vec<User>> {
    let users = sqlx::query_as!(User, "SELECT * FROM users")
        .fetch_all(&state.db)
        .await
        .unwrap();
    Json(users)
}

#[tokio::main]
async fn main() {
    let pool = PgPool::connect("postgres://...").await.unwrap();

    let state = Arc::new(AppState { db: pool });

    let app = Router::new()
        .route("/users", get(get_users))
        .with_state(state);
}
```

### 4.3 可变状态（Mutex）🔐

```rust
use tokio::sync::Mutex;

struct AppState {
    counter: Mutex<u64>,
}

async fn increment(State(state): State<Arc<AppState>>) -> String {
    let mut counter = state.counter.lock().await;
    *counter += 1;
    format!("Count: {}", *counter)
}

let state = Arc::new(AppState {
    counter: Mutex::new(0),
});
```

### 4.4 多个状态字段 📦

```rust
struct AppState {
    db: PgPool,
    redis: RedisPool,
    config: Config,
    http_client: reqwest::Client,
}

async fn handler(State(state): State<Arc<AppState>>) {
    // 访问所有字段
    let _ = &state.db;
    let _ = &state.redis;
    let _ = &state.config;
    let _ = &state.http_client;
}
```

### 4.5 嵌套路由的状态 🔗

```rust
fn user_routes() -> Router<Arc<AppState>> {
    Router::new()
        .route("/", get(list_users))
        .route("/:id", get(get_user))
}

fn create_app(state: Arc<AppState>) -> Router {
    Router::new()
        .nest("/users", user_routes())
        .with_state(state)
}
```

### 这些知识足以：

- ✅ 在 Handler 间共享数据库连接
- ✅ 管理应用配置
- ✅ 实现简单的内存缓存
- ✅ 处理需要可变的共享状态

---

## 5. 【1个类比】

用前端开发的概念来理解 Axum State：

### 类比1：State = React Context 🎨

**相似性**：都是在组件/处理函数间共享数据的机制。

```jsx
// React Context
const AppContext = createContext(null);

function App() {
  const [state] = useState({
    user: null,
    theme: 'dark',
  });

  return (
    <AppContext.Provider value={state}>
      <Header />
      <Content />
    </AppContext.Provider>
  );
}

function Header() {
  const { theme } = useContext(AppContext);
  return <div className={theme}>Header</div>;
}
```

```rust
// Axum State
struct AppState {
    user: Option<User>,
    theme: String,
}

async fn header(State(state): State<Arc<AppState>>) -> String {
    format!("Theme: {}", state.theme)
}

let state = Arc::new(AppState {
    user: None,
    theme: "dark".into(),
});

let app = Router::new()
    .route("/header", get(header))
    .with_state(state);
```

**核心差异**：
- React：运行时上下文，可以嵌套覆盖
- Axum：编译时类型检查，Router 级别注入

---

### 类比2：Arc = 共享引用（多个组件引用同一数据）📍

**相似性**：多个消费者引用同一份数据。

```javascript
// JavaScript - 对象引用
const sharedState = { count: 0 };

// 多个地方引用同一对象
component1.state = sharedState;
component2.state = sharedState;

// 修改会影响所有引用
sharedState.count++;  // component1 和 component2 都看到变化
```

```rust
// Rust Arc
let shared_state = Arc::new(AppState { count: 0 });

// 多个 Handler 共享同一状态
let state1 = Arc::clone(&shared_state);
let state2 = Arc::clone(&shared_state);

// Arc 只提供不可变访问
// 需要 Mutex 才能修改
```

**核心差异**：
- JavaScript：随时可以修改共享对象
- Rust：需要 Mutex/RwLock 来安全修改

---

### 类比3：Mutex = Redux（单一写入点）🔄

**相似性**：都是通过受控的方式修改共享状态。

```javascript
// Redux - 通过 dispatch 修改状态
const store = createStore(reducer);

// 只能通过 dispatch 修改
store.dispatch({ type: 'INCREMENT' });

// 读取状态
const count = store.getState().count;
```

```rust
// Rust Mutex - 通过 lock 获取写权限
struct AppState {
    counter: Mutex<u64>,
}

// 获取锁才能修改
async fn increment(State(state): State<Arc<AppState>>) {
    let mut counter = state.counter.lock().await;
    *counter += 1;  // 独占修改
}

// 读取也需要锁
async fn get_count(State(state): State<Arc<AppState>>) -> String {
    let counter = state.counter.lock().await;
    format!("{}", *counter)
}
```

**核心差异**：
- Redux：运行时保证单向数据流
- Mutex：编译时 + 运行时保证独占访问

---

### 类比4：RwLock = 数据库读写分离 📖

**相似性**：允许多个读者，但写者独占。

```javascript
// 概念上的读写分离（JavaScript 没有原生支持）
// 多个读请求可以并行
Promise.all([
  readQuery1(),
  readQuery2(),
  readQuery3(),
]);

// 写请求需要独占（通常通过事务）
await writeTransaction();
```

```rust
// Rust RwLock
struct AppState {
    cache: RwLock<HashMap<String, String>>,
}

// 多个读请求可以并行
async fn read(State(state): State<Arc<AppState>>) {
    let cache = state.cache.read().await;  // 读锁
    // 其他读请求可以同时进行
}

// 写请求独占
async fn write(State(state): State<Arc<AppState>>) {
    let mut cache = state.cache.write().await;  // 写锁
    // 阻止其他读写
}
```

---

### 类比5：with_state() = 依赖注入 💉

**相似性**：组件/Handler 声明需要什么，框架负责提供。

```typescript
// NestJS 依赖注入
@Injectable()
class UserService {
  constructor(
    private db: DatabaseService,
    private cache: CacheService,
  ) {}
}

// 框架自动注入依赖
```

```rust
// Axum State 依赖注入
async fn handler(
    State(state): State<Arc<AppState>>,  // 声明依赖
) {
    // Axum 自动提供 state
}

let app = Router::new()
    .route("/", get(handler))
    .with_state(state);  // 注入依赖
```

**核心差异**：
- NestJS：运行时反射注入
- Axum：编译时类型检查

---

### 类比总结表

| Axum 概念 | 前端类比 | 核心相似点 | 关键差异 |
|----------|---------|----------|---------|
| State<T> | React Context | 跨组件共享数据 | 编译时类型安全 |
| Arc<T> | 对象引用 | 多处引用同一数据 | 引用计数，自动清理 |
| Mutex<T> | Redux store | 受控的状态修改 | 编译时独占保证 |
| RwLock<T> | 读写分离 | 多读单写 | 编译时检查 |
| with_state() | 依赖注入 | 声明式依赖 | 类型安全注入 |

---

## 6. 【反直觉点】

### 误区1："State 会在每个请求中复制数据" ❌

#### 为什么错？

- State<Arc<T>> 只复制 Arc 指针（8 字节）
- 实际数据只有一份，所有请求共享
- Arc::clone() 只增加引用计数

#### 为什么人们容易这样错？

- 看到 `State(state)` 以为是复制
- 不了解 Arc 的工作原理

#### 正确理解：

```rust
// 创建状态（假设 1MB 数据）
let state = Arc::new(LargeData { /* 1MB */ });

// 每个请求只复制 Arc 指针（8 字节）
// 不复制实际数据！
async fn handler(State(state): State<Arc<LargeData>>) {
    // state 是 Arc 的克隆，指向同一份 1MB 数据
    // 无论有多少并发请求，数据只有一份
}

// Arc::clone 的成本
let clone = Arc::clone(&state);  // 原子操作 +1，几乎零成本
```

---

### 误区2："用 std::sync::Mutex 就够了" ❌

#### 为什么错？

- `std::sync::Mutex` 在持有锁时不能 await
- 在 async 代码中会导致死锁或性能问题
- 应该使用 `tokio::sync::Mutex`

#### 为什么人们容易这样错？

- 从同步 Rust 代码迁移过来
- 不了解 async 上下文的特殊性

#### 正确理解：

```rust
use std::sync::Mutex as StdMutex;
use tokio::sync::Mutex as TokioMutex;

struct AppState {
    // ❌ 错误：std Mutex 在 async 中有问题
    data1: StdMutex<Data>,

    // ✅ 正确：tokio Mutex 支持 async
    data2: TokioMutex<Data>,
}

// ❌ 危险：锁内有 await
async fn bad(State(state): State<Arc<AppState>>) {
    let guard = state.data1.lock().unwrap();
    some_async_op().await;  // 💥 可能死锁！
    drop(guard);
}

// ✅ 安全：使用 tokio Mutex
async fn good(State(state): State<Arc<AppState>>) {
    let guard = state.data2.lock().await;
    some_async_op().await;  // ✅ 安全
    drop(guard);
}

// ✅ 或者：锁内不 await
async fn also_good(State(state): State<Arc<AppState>>) {
    let data = {
        let guard = state.data1.lock().unwrap();
        guard.clone()  // 快速复制，释放锁
    };
    some_async_op().await;  // 锁已释放
}
```

---

### 误区3："每个字段都需要 Mutex" ❌

#### 为什么错？

- 不可变数据不需要 Mutex
- 内部已线程安全的类型（如连接池）不需要额外包装
- 过度使用 Mutex 会损害性能

#### 为什么人们容易这样错？

- 为了"安全"而过度保护
- 不了解哪些类型已经是线程安全的

#### 正确理解：

```rust
struct AppState {
    // ❌ 不需要 Mutex
    config: Mutex<Config>,            // Config 不可变，不需要
    db: Mutex<PgPool>,                // PgPool 内部已线程安全
    client: Mutex<reqwest::Client>,   // Client 内部已线程安全

    // ✅ 正确
    config: Config,                    // 不可变，直接放
    db: PgPool,                        // 连接池内部管理线程安全
    client: reqwest::Client,           // HTTP 客户端内部线程安全

    // ✅ 需要 Mutex 的场景
    counter: Mutex<u64>,               // 需要可变
    cache: RwLock<HashMap<K, V>>,      // 需要可变
    sessions: Mutex<HashMap<Id, Session>>, // 需要可变
}
```

---

## 7. 【实战代码】

以下是完整可运行的 State 示例：

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    routing::{get, post},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::Arc;
use tokio::net::TcpListener;
use tokio::sync::{Mutex, RwLock};

// ===== 1. 数据结构 =====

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

// ===== 2. 应用状态 =====

struct AppState {
    // 不可变配置 - 直接存储
    app_name: String,
    version: String,

    // 可变数据 - 用户存储
    users: RwLock<HashMap<u32, User>>,
    next_id: Mutex<u32>,

    // 可变数据 - 访问计数器
    request_count: Mutex<u64>,

    // 可变数据 - 缓存
    cache: RwLock<HashMap<String, String>>,
}

impl AppState {
    fn new() -> Self {
        let mut users = HashMap::new();
        users.insert(1, User {
            id: 1,
            name: "Alice".into(),
            email: "alice@example.com".into(),
        });
        users.insert(2, User {
            id: 2,
            name: "Bob".into(),
            email: "bob@example.com".into(),
        });

        Self {
            app_name: "State Demo".into(),
            version: "1.0.0".into(),
            users: RwLock::new(users),
            next_id: Mutex::new(3),
            request_count: Mutex::new(0),
            cache: RwLock::new(HashMap::new()),
        }
    }
}

type SharedState = Arc<AppState>;

// ===== 3. Handler 函数 =====

// 3.1 读取不可变状态
async fn app_info(State(state): State<SharedState>) -> Json<serde_json::Value> {
    // 直接读取不可变字段
    Json(serde_json::json!({
        "app_name": state.app_name,
        "version": state.version,
    }))
}

// 3.2 读取可变状态（RwLock 读锁）
async fn list_users(State(state): State<SharedState>) -> Json<Vec<User>> {
    println!("  [Handler] GET /users");

    // 获取读锁 - 多个请求可以同时读
    let users = state.users.read().await;
    let user_list: Vec<User> = users.values().cloned().collect();

    Json(user_list)
}

// 3.3 读取单个用户
async fn get_user(
    State(state): State<SharedState>,
    Path(id): Path<u32>,
) -> Result<Json<User>, StatusCode> {
    println!("  [Handler] GET /users/{}", id);

    let users = state.users.read().await;
    users
        .get(&id)
        .cloned()
        .map(Json)
        .ok_or(StatusCode::NOT_FOUND)
}

// 3.4 创建用户（写锁）
async fn create_user(
    State(state): State<SharedState>,
    Json(payload): Json<CreateUser>,
) -> (StatusCode, Json<User>) {
    println!("  [Handler] POST /users - {:?}", payload);

    // 获取 next_id 并递增
    let id = {
        let mut next_id = state.next_id.lock().await;
        let id = *next_id;
        *next_id += 1;
        id
    };

    let user = User {
        id,
        name: payload.name,
        email: payload.email,
    };

    // 获取写锁并插入
    {
        let mut users = state.users.write().await;
        users.insert(id, user.clone());
    }

    (StatusCode::CREATED, Json(user))
}

// 3.5 删除用户
async fn delete_user(
    State(state): State<SharedState>,
    Path(id): Path<u32>,
) -> StatusCode {
    println!("  [Handler] DELETE /users/{}", id);

    let mut users = state.users.write().await;
    if users.remove(&id).is_some() {
        StatusCode::NO_CONTENT
    } else {
        StatusCode::NOT_FOUND
    }
}

// 3.6 请求计数器
async fn increment_counter(State(state): State<SharedState>) -> String {
    let mut count = state.request_count.lock().await;
    *count += 1;
    format!("Request count: {}", *count)
}

async fn get_counter(State(state): State<SharedState>) -> String {
    let count = state.request_count.lock().await;
    format!("Request count: {}", *count)
}

// 3.7 缓存操作
async fn get_cache(
    State(state): State<SharedState>,
    Path(key): Path<String>,
) -> Result<String, StatusCode> {
    println!("  [Handler] GET /cache/{}", key);

    let cache = state.cache.read().await;
    cache
        .get(&key)
        .cloned()
        .ok_or(StatusCode::NOT_FOUND)
}

async fn set_cache(
    State(state): State<SharedState>,
    Path(key): Path<String>,
    body: String,
) -> StatusCode {
    println!("  [Handler] POST /cache/{} = {}", key, body);

    let mut cache = state.cache.write().await;
    cache.insert(key, body);
    StatusCode::CREATED
}

// 3.8 统计信息（组合多个状态）
async fn stats(State(state): State<SharedState>) -> Json<serde_json::Value> {
    let user_count = state.users.read().await.len();
    let cache_count = state.cache.read().await.len();
    let request_count = *state.request_count.lock().await;

    Json(serde_json::json!({
        "app": state.app_name,
        "version": state.version,
        "users": user_count,
        "cache_entries": cache_count,
        "total_requests": request_count,
    }))
}

// ===== 4. 路由配置 =====

fn create_app(state: SharedState) -> Router {
    Router::new()
        // 应用信息
        .route("/info", get(app_info))
        .route("/stats", get(stats))

        // 用户 CRUD
        .route("/users", get(list_users).post(create_user))
        .route("/users/:id", get(get_user).delete(delete_user))

        // 计数器
        .route("/counter", get(get_counter).post(increment_counter))

        // 缓存
        .route("/cache/:key", get(get_cache).post(set_cache))

        .with_state(state)
}

// ===== 5. 主函数 =====

#[tokio::main]
async fn main() {
    println!("=== Axum State 共享状态示例 ===\n");

    // 创建共享状态
    let state = Arc::new(AppState::new());

    let app = create_app(state);

    println!("API 端点：");
    println!("  GET    /info           - 应用信息（不可变状态）");
    println!("  GET    /stats          - 统计信息（组合多个状态）");
    println!("  GET    /users          - 用户列表（RwLock 读）");
    println!("  POST   /users          - 创建用户（RwLock 写）");
    println!("  GET    /users/:id      - 获取用户");
    println!("  DELETE /users/:id      - 删除用户");
    println!("  GET    /counter        - 获取计数");
    println!("  POST   /counter        - 增加计数（Mutex）");
    println!("  GET    /cache/:key     - 获取缓存");
    println!("  POST   /cache/:key     - 设置缓存");
    println!();

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
    println!("服务器启动: http://127.0.0.1:3000\n");

    println!("测试命令：");
    println!("  curl http://127.0.0.1:3000/info");
    println!("  curl http://127.0.0.1:3000/stats");
    println!("  curl http://127.0.0.1:3000/users");
    println!("  curl http://127.0.0.1:3000/users/1");
    println!("  curl -X POST http://127.0.0.1:3000/users -H 'Content-Type: application/json' -d '{{\"name\":\"Charlie\",\"email\":\"charlie@example.com\"}}'");
    println!("  curl -X POST http://127.0.0.1:3000/counter");
    println!("  curl http://127.0.0.1:3000/counter");
    println!("  curl -X POST http://127.0.0.1:3000/cache/mykey -d 'myvalue'");
    println!("  curl http://127.0.0.1:3000/cache/mykey");

    axum::serve(listener, app).await.unwrap();
}
```

### Cargo.toml 依赖

```toml
[package]
name = "axum-state-demo"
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
# 应用信息
curl http://127.0.0.1:3000/info | jq
# {"app_name":"State Demo","version":"1.0.0"}

# 用户列表
curl http://127.0.0.1:3000/users | jq

# 创建用户
curl -X POST http://127.0.0.1:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Charlie","email":"charlie@example.com"}' | jq

# 计数器
curl -X POST http://127.0.0.1:3000/counter
curl http://127.0.0.1:3000/counter

# 缓存
curl -X POST http://127.0.0.1:3000/cache/greeting -d 'Hello World'
curl http://127.0.0.1:3000/cache/greeting

# 统计
curl http://127.0.0.1:3000/stats | jq
```

---

## 8. 【面试必问】

### 问题1："Axum 中如何在 Handler 之间共享状态？解释 Arc 的作用。"

**普通回答（❌ 不出彩）：**
"用 State 提取器，Arc 让数据可以在多个线程间共享。"

**出彩回答（✅ 推荐）：**

> **Axum 使用 State<T> 提取器配合 Arc<T> 实现状态共享：**
>
> **1. 为什么需要 Arc？**
> - Web 服务是多线程的，每个请求可能在不同线程处理
> - Rust 所有权规则不允许多个所有者
> - Arc（Atomic Reference Counted）提供：
>   - 共享所有权：多个 Arc 指向同一数据
>   - 线程安全：引用计数的增减是原子操作
>   - 自动清理：最后一个 Arc 被 drop 时释放数据
>
> **2. Arc 的成本**
> ```rust
> let state = Arc::new(AppState { /* 1MB 数据 */ });
> let clone = Arc::clone(&state);  // 只复制指针（8 字节）+ 原子操作
> // 实际数据不复制，所有 clone 共享同一份数据
> ```
>
> **3. 内部可变性**
> - Arc 只提供不可变访问
> - 需要修改数据时，配合 Mutex 或 RwLock：
> ```rust
> struct AppState {
>     config: Config,              // 不可变
>     cache: RwLock<HashMap<K,V>>, // 可变
> }
> ```
>
> **4. 完整流程**
> ```rust
> // 1. 创建状态
> let state = Arc::new(AppState::new());
>
> // 2. 注入到 Router
> Router::new().with_state(state);
>
> // 3. Handler 提取
> async fn handler(State(s): State<Arc<AppState>>) {
>     // s 是 Arc 的克隆，指向共享数据
> }
> ```

**为什么这个回答出彩？**
1. ✅ 解释了为什么需要 Arc
2. ✅ 说明了 Arc 的低成本
3. ✅ 提到了内部可变性
4. ✅ 给出了完整使用流程

---

### 问题2："std::sync::Mutex 和 tokio::sync::Mutex 有什么区别？什么时候用哪个？"

**普通回答（❌ 不出彩）：**
"tokio 的 Mutex 支持异步。"

**出彩回答（✅ 推荐）：**

> **两种 Mutex 的核心区别在于是否支持 await：**
>
> **std::sync::Mutex**
> - 同步阻塞：lock() 阻塞当前线程
> - 不能跨 await：持有锁时 await 会导致问题
> - 适用场景：锁内操作快速，不需要 await
>
> **tokio::sync::Mutex**
> - 异步等待：lock().await 不阻塞线程
> - 可以跨 await：安全地在锁内 await
> - 适用场景：锁内有异步操作
>
> **选择指南**：
> ```rust
> struct AppState {
>     // 场景1：锁内操作快速，无 await
>     counter: std::sync::Mutex<u64>,  // ✅ 用 std Mutex，性能略好
>
>     // 场景2：锁内需要 await
>     db_cache: tokio::sync::Mutex<Cache>,  // ✅ 用 tokio Mutex
> }
>
> // ⚠️ 危险模式
> async fn dangerous(state: State<Arc<AppState>>) {
>     let guard = state.std_mutex.lock().unwrap();
>     db.query().await;  // 💥 持有 std Mutex 时 await
> }
>
> // ✅ 安全模式
> async fn safe(state: State<Arc<AppState>>) {
>     let guard = state.tokio_mutex.lock().await;
>     db.query().await;  // ✅ tokio Mutex 支持
> }
> ```
>
> **最佳实践**：不确定时用 `tokio::sync::Mutex`，更安全。

**为什么这个回答出彩？**
1. ✅ 解释了核心区别（是否支持 await）
2. ✅ 给出了选择指南
3. ✅ 展示了危险和安全的代码对比
4. ✅ 给出了最佳实践建议

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：State 是什么？🎯

**一句话：** State 是 Axum 在 Handler 间共享数据的机制。

**举例：**
```rust
async fn handler(State(state): State<Arc<AppState>>) {
    // 访问共享的 state
}
```

**应用：** 共享数据库连接、配置、缓存等应用级资源。

---

### 卡片2：Arc 基础 🔄

**一句话：** Arc 是线程安全的引用计数指针，允许多个所有者。

**举例：**
```rust
let state = Arc::new(AppState { ... });
let clone = Arc::clone(&state);  // 引用计数 +1，不复制数据
```

**应用：** Web 服务是多线程的，必须用 Arc 共享状态。

---

### 卡片3：with_state() 注入 💉

**一句话：** with_state() 将状态注入到 Router，Handler 通过 State 提取。

**举例：**
```rust
let state = Arc::new(AppState::new());
let app = Router::new()
    .route("/", get(handler))
    .with_state(state);
```

**应用：** 应用启动时创建状态，注入到路由系统。

---

### 卡片4：不可变 vs 可变状态 📊

**一句话：** 不可变数据直接存，可变数据用 Mutex/RwLock 包装。

**举例：**
```rust
struct AppState {
    config: Config,           // 不可变
    cache: RwLock<HashMap>,   // 可变
}
```

**应用：** 配置直接读，缓存需要锁。

---

### 卡片5：Mutex - 独占锁 🔐

**一句话：** Mutex 提供独占访问，同时只有一个持有者。

**举例：**
```rust
let mut counter = state.counter.lock().await;
*counter += 1;
// 锁自动释放
```

**应用：** 计数器、会话存储等需要独占修改的场景。

---

### 卡片6：RwLock - 读写锁 📖

**一句话：** RwLock 允许多个读者或一个写者。

**举例：**
```rust
// 读 - 可并行
let cache = state.cache.read().await;

// 写 - 独占
let mut cache = state.cache.write().await;
```

**应用：** 缓存（读多写少）、配置热更新。

---

### 卡片7：tokio vs std Mutex 🔀

**一句话：** 锁内有 await 用 tokio::sync::Mutex，否则用 std。

**举例：**
```rust
// 锁内有 await - 用 tokio
let guard = tokio_mutex.lock().await;
db.query().await;

// 锁内无 await - 用 std
let guard = std_mutex.lock().unwrap();
*counter += 1;
```

**应用：** 根据是否需要异步操作选择正确的 Mutex。

---

### 卡片8：连接池不需要 Mutex 🔗

**一句话：** 数据库连接池内部已线程安全，不需要额外包装。

**举例：**
```rust
struct AppState {
    db: PgPool,      // ✅ 直接存
    // db: Mutex<PgPool>,  // ❌ 不需要
}
```

**应用：** PgPool、RedisPool、reqwest::Client 都是内部线程安全。

---

### 卡片9：状态类型必须匹配 🎯

**一句话：** Handler 的 State<T> 类型必须和 with_state() 注入的类型完全一致。

**举例：**
```rust
// 注入
.with_state(Arc::new(AppState { ... }))

// Handler - 类型必须匹配
State(s): State<Arc<AppState>>  // ✅
State(s): State<AppState>       // ❌ 缺少 Arc
```

**应用：** 编译器会检查类型，不匹配会报错。

---

### 卡片10：完整模式 🚀

**一句话：** 生产级应用 = Arc + 分层状态 + 正确的锁选择。

**举例：**
```rust
struct AppState {
    // 资源（内部线程安全）
    db: PgPool,
    redis: RedisPool,

    // 配置（不可变）
    config: Config,

    // 缓存（读多写少）
    cache: RwLock<HashMap<K, V>>,

    // 计数（写多）
    metrics: Mutex<Metrics>,
}
```

**应用：** 这是 Axum 应用状态管理的标准模式。

---

## 10. 【一句话总结】

**State<T> 是 Axum 在 Handler 间共享数据的核心机制，通过 Arc<T> 实现零成本的线程安全共享，配合 Mutex/RwLock 提供内部可变性，是管理数据库连接池、应用配置、缓存等资源的标准方式，体现了 Rust 所有权系统在 Web 开发中的优雅应用。**

---

## 附录

### 学习检查清单 ✅

#### 基础理解
- [ ] 理解 State 的作用
- [ ] 理解 Arc 的工作原理
- [ ] 知道 Mutex 和 RwLock 的区别
- [ ] 知道 std 和 tokio Mutex 的区别

#### 代码实践
- [ ] 能创建和注入 State
- [ ] 能在 Handler 中提取 State
- [ ] 能正确使用 Mutex/RwLock
- [ ] 能设计合理的状态结构

#### Web 开发应用
- [ ] 能管理数据库连接池
- [ ] 能实现内存缓存
- [ ] 能共享应用配置

---

### 下一步学习建议 🎯

1. **错误处理模式**：构建统一的错误响应系统
2. **中间件**：学习 Tower Layer 和中间件机制
3. **连接池配置**：深入学习 SQLx 和 Redis 连接池
4. **性能优化**：减少锁竞争、使用无锁数据结构

---

### 参考资源 📚

- [Axum 文档 - State](https://docs.rs/axum/latest/axum/extract/struct.State.html)
- [Rust 文档 - Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html)
- [Tokio 文档 - sync](https://docs.rs/tokio/latest/tokio/sync/index.html)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 掌握 State 共享状态，你已经能构建有状态的 Web 应用了！
