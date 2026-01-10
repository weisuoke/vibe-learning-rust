# Tokio Runtime

## 1. 【30字核心】

**Tokio Runtime 是 Rust 异步代码的执行引擎，负责调度和执行 Future，是 Axum 等 Web 框架运行的基础设施。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Tokio Runtime 的第一性原理 🎯

#### 1. 最基础的定义

**Tokio Runtime = 异步任务的执行器**

- Future 本身不会自己执行
- Runtime 负责"推动" Future 运行
- 通过 poll 机制驱动状态机前进

仅此而已！没有更基础的了。

#### 2. 为什么需要 Tokio Runtime？

**核心问题：async/await 代码怎么运行？**

Rust 语言本身**不提供异步运行时**。async fn 返回的 Future 需要有人来"驱动"它执行：

```rust
async fn hello() -> String {
    "Hello".to_string()
}

fn main() {
    let future = hello();  // Future 创建了，但谁来执行它？
    // future.await;  // ❌ 错误：main 不是 async，不能 await
}
```

**Rust 的设计哲学**：
- 语言提供 async/await **语法**
- 运行时由**社区库**提供（Tokio、async-std、smol 等）
- 这让用户可以选择最适合场景的运行时

**Tokio 是最流行的选择**：
- Axum、Actix-web 等主流 Web 框架都基于 Tokio
- 生态丰富：tokio-postgres、redis、reqwest 等
- 性能优秀，经过大规模生产验证

#### 3. Tokio Runtime 的三层价值

##### 价值1：执行 Future 🔄

Runtime 的核心职责是执行 async 代码：

```rust
// 没有 runtime，这段代码无法运行
async fn main() {
    println!("Hello, async!");
}

// 有了 tokio runtime
#[tokio::main]
async fn main() {
    println!("Hello, async!");  // 现在可以运行了
}
```

##### 价值2：任务调度 📋

同时管理数千个并发任务：

```rust
#[tokio::main]
async fn main() {
    // 启动 1000 个并发任务
    let handles: Vec<_> = (0..1000)
        .map(|i| tokio::spawn(async move {
            tokio::time::sleep(Duration::from_secs(1)).await;
            i * 2
        }))
        .collect();

    // 等待所有任务完成
    for handle in handles {
        let result = handle.await.unwrap();
        println!("{}", result);
    }
}
```

##### 价值3：I/O 事件循环 🌐

高效处理网络和文件 I/O：

```rust
// Tokio 提供异步 I/O 原语
let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;

loop {
    let (socket, addr) = listener.accept().await?;  // 非阻塞等待连接
    tokio::spawn(async move {
        handle_connection(socket).await;
    });
}
```

#### 4. 从第一性原理推导 Web 应用

**推理链：**
```
1. Web 服务需要处理大量并发连接
   ↓
2. 每个连接涉及 I/O 操作（读请求、查数据库、写响应）
   ↓
3. I/O 操作是耗时的，需要异步处理才能高效
   ↓
4. async/await 只是语法，需要运行时来执行
   ↓
5. Tokio Runtime 提供：
   - 任务调度器：管理数千个并发任务
   - I/O 驱动器：高效处理网络事件
   - 定时器：支持超时、延迟等操作
   ↓
6. Axum 构建在 Tokio 之上：
   - 每个请求是一个 tokio::spawn 的任务
   - 数据库查询用 tokio 的异步 I/O
   - 超时控制用 tokio::time
   ↓
7. 结果：高性能、低资源消耗的 Web 服务
```

#### 5. 一句话总结第一性原理

**Tokio Runtime 是 Rust 异步代码的执行引擎，通过任务调度和 I/O 事件循环，让 async/await 代码能够高效运行。**

---

## 3. 【3个核心概念】

### 核心概念1：#[tokio::main] 宏 🚀

**一句话定义：`#[tokio::main]` 宏将 async main 函数转换为同步 main，并启动 Tokio Runtime 来执行它。**

#### 详细解释

Rust 的 main 函数必须是同步的，不能是 async。`#[tokio::main]` 宏做了两件事：
1. 创建 Tokio Runtime
2. 在 Runtime 上运行你的 async main

```rust
// 你写的代码
#[tokio::main]
async fn main() {
    println!("Hello, Tokio!");
}

// 宏展开后大致是
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        println!("Hello, Tokio!");
    });
}
```

#### 代码示例

```rust
// 基本用法
#[tokio::main]
async fn main() {
    let result = fetch_data().await;
    println!("{}", result);
}

// 配置多线程 runtime（默认）
#[tokio::main]
async fn main() {
    // 使用所有 CPU 核心
}

// 配置单线程 runtime
#[tokio::main(flavor = "current_thread")]
async fn main() {
    // 只用一个线程，适合简单应用或测试
}

// 配置工作线程数量
#[tokio::main(worker_threads = 4)]
async fn main() {
    // 使用 4 个工作线程
}
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{routing::get, Router};

#[tokio::main]
async fn main() {
    // 构建应用
    let app = Router::new()
        .route("/", get(|| async { "Hello, World!" }));

    // 启动服务器
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();

    println!("Server running on http://0.0.0.0:3000");

    // 运行服务器（这里会一直运行，处理请求）
    axum::serve(listener, app).await.unwrap();
}
```

---

### 核心概念2：tokio::spawn 🔀

**一句话定义：`tokio::spawn` 将一个 Future 提交给 Runtime 并发执行，返回 `JoinHandle` 用于获取结果。**

#### 详细解释

`tokio::spawn` 是创建并发任务的主要方式：
- 任务在后台并发执行
- 不阻塞当前任务
- 返回 `JoinHandle`，可以 await 获取结果

```rust
use tokio::task::JoinHandle;

async fn example() {
    // 启动后台任务
    let handle: JoinHandle<i32> = tokio::spawn(async {
        // 这个任务并发执行
        expensive_computation().await
    });

    // 当前任务继续执行其他工作
    do_other_work().await;

    // 需要结果时，await handle
    let result = handle.await.unwrap();
}
```

#### 代码示例

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    println!("开始");

    // 启动三个并发任务
    let task1 = tokio::spawn(async {
        sleep(Duration::from_secs(1)).await;
        println!("任务1完成");
        1
    });

    let task2 = tokio::spawn(async {
        sleep(Duration::from_secs(2)).await;
        println!("任务2完成");
        2
    });

    let task3 = tokio::spawn(async {
        sleep(Duration::from_secs(1)).await;
        println!("任务3完成");
        3
    });

    // 等待所有任务完成
    let (r1, r2, r3) = tokio::join!(task1, task2, task3);

    println!("结果: {:?}, {:?}, {:?}", r1, r2, r3);
    println!("总耗时约 2 秒（而不是 4 秒）");
}
```

**输出：**
```
开始
任务1完成
任务3完成
任务2完成
结果: Ok(1), Ok(2), Ok(3)
总耗时约 2 秒（而不是 4 秒）
```

#### spawn vs join! 的区别

```rust
// tokio::spawn：真正的并发，任务在不同的"虚拟线程"上执行
let handle1 = tokio::spawn(task1());
let handle2 = tokio::spawn(task2());
// 任务立即开始执行，不需要等待

// tokio::join!：在当前任务内并发执行
let (r1, r2) = tokio::join!(task1(), task2());
// 也是并发的，但在同一个任务内
```

#### 在 Rust Web 开发中的应用

```rust
use axum::{extract::State, Json};

// 后台任务：发送邮件
async fn send_email_handler(
    State(email_service): State<EmailService>,
    Json(request): Json<SendEmailRequest>,
) -> &'static str {
    // 启动后台任务发送邮件，不等待完成
    tokio::spawn(async move {
        if let Err(e) = email_service.send(request.to, request.subject, request.body).await {
            eprintln!("邮件发送失败: {}", e);
        }
    });

    // 立即返回响应
    "Email queued"
}

// 并发获取数据
async fn get_dashboard(
    State(db): State<Database>,
) -> Json<Dashboard> {
    // 并发获取多个数据源
    let (users, orders, stats) = tokio::join!(
        tokio::spawn(db.clone().get_users()),
        tokio::spawn(db.clone().get_orders()),
        tokio::spawn(db.clone().get_stats())
    );

    Json(Dashboard {
        users: users.unwrap().unwrap(),
        orders: orders.unwrap().unwrap(),
        stats: stats.unwrap().unwrap(),
    })
}
```

---

### 核心概念3：Runtime 配置 ⚙️

**一句话定义：Tokio Runtime 有多种配置模式，可以根据应用场景选择单线程或多线程执行器。**

#### 详细解释

**两种 Runtime 模式：**

1. **多线程 Runtime（默认）**：
   - 使用线程池执行任务
   - 任务可以在不同线程间迁移
   - 适合 CPU 密集或需要真正并行的场景

2. **单线程 Runtime**：
   - 所有任务在一个线程执行
   - 更低的开销
   - 适合 I/O 密集且不需要并行的场景

```rust
// 多线程 runtime（生产环境推荐）
#[tokio::main]
async fn main() {
    // 默认使用 CPU 核心数的线程
}

// 单线程 runtime（测试或简单应用）
#[tokio::main(flavor = "current_thread")]
async fn main() {
    // 只用一个线程
}

// 手动创建 runtime（更多控制）
fn main() {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();

    rt.block_on(async {
        // async 代码
    });
}
```

#### 代码示例

```rust
use tokio::runtime::Builder;

// 生产环境配置
fn create_production_runtime() -> tokio::runtime::Runtime {
    Builder::new_multi_thread()
        .worker_threads(num_cpus::get())  // 使用所有 CPU 核心
        .thread_name("my-app-worker")      // 线程名（便于调试）
        .enable_all()                      // 启用所有功能（IO、时间等）
        .build()
        .expect("Failed to create runtime")
}

// 测试环境配置
fn create_test_runtime() -> tokio::runtime::Runtime {
    Builder::new_current_thread()
        .enable_all()
        .build()
        .expect("Failed to create runtime")
}

// 使用示例
fn main() {
    let rt = create_production_runtime();

    rt.block_on(async {
        let app = create_app();
        let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
        axum::serve(listener, app).await.unwrap();
    });
}
```

#### 在 Rust Web 开发中的应用

```rust
// Cargo.toml
// [dependencies]
// tokio = { version = "1", features = ["full"] }
// axum = "0.7"

use axum::{routing::get, Router};
use std::net::SocketAddr;

// 推荐：使用 #[tokio::main] 宏
#[tokio::main]
async fn main() {
    // 初始化日志
    tracing_subscriber::init();

    // 构建应用
    let app = Router::new()
        .route("/", get(root))
        .route("/health", get(health));

    // 绑定地址
    let addr = SocketAddr::from(([0, 0, 0, 0], 3000));
    tracing::info!("listening on {}", addr);

    // 启动服务器
    let listener = tokio::net::TcpListener::bind(addr).await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

async fn root() -> &'static str {
    "Hello, World!"
}

async fn health() -> &'static str {
    "OK"
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始使用 Tokio 进行 Web 开发：

### 4.1 使用 #[tokio::main] 启动应用 🚀

```rust
use axum::{routing::get, Router};

#[tokio::main]
async fn main() {
    let app = Router::new().route("/", get(|| async { "Hello!" }));

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();

    axum::serve(listener, app).await.unwrap();
}
```

### 4.2 使用 tokio::spawn 并发执行任务 🔀

```rust
#[tokio::main]
async fn main() {
    // 启动后台任务
    let handle = tokio::spawn(async {
        // 异步工作
        tokio::time::sleep(std::time::Duration::from_secs(1)).await;
        "任务完成"
    });

    // 做其他事情...

    // 获取结果
    let result = handle.await.unwrap();
    println!("{}", result);
}
```

### 4.3 使用 tokio::time 进行延迟和超时 ⏱️

```rust
use tokio::time::{sleep, timeout, Duration};

#[tokio::main]
async fn main() {
    // 延迟执行
    sleep(Duration::from_secs(1)).await;

    // 设置超时
    let result = timeout(
        Duration::from_secs(5),
        some_async_operation()
    ).await;

    match result {
        Ok(value) => println!("成功: {:?}", value),
        Err(_) => println!("超时了！"),
    }
}
```

### 4.4 在 Axum Handler 中使用 🌐

```rust
use axum::{extract::State, Json};
use std::sync::Arc;

struct AppState {
    db: Database,
}

async fn get_data(
    State(state): State<Arc<AppState>>,
) -> Json<Vec<Item>> {
    // 在 handler 中使用异步数据库查询
    let items = state.db.get_items().await.unwrap();
    Json(items)
}

#[tokio::main]
async fn main() {
    let state = Arc::new(AppState {
        db: Database::connect().await.unwrap(),
    });

    let app = Router::new()
        .route("/data", get(get_data))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();

    axum::serve(listener, app).await.unwrap();
}
```

### 这些知识足以：

- ✅ 启动 Axum Web 服务器
- ✅ 创建并发后台任务
- ✅ 实现超时控制
- ✅ 处理异步数据库查询
- ✅ 为后续学习 tokio 高级特性打基础

---

## 5. 【1个类比】

用前端开发的概念来理解 Tokio Runtime：

### 类比1：Tokio Runtime = Node.js 事件循环 🔄

**相似性**：两者都是异步代码的执行引擎，负责调度任务和处理 I/O 事件。

```javascript
// Node.js 自带事件循环，直接运行 async 代码
async function main() {
    const data = await fetchData();
    console.log(data);
}
main();  // Node.js 事件循环执行这个函数
```

```rust
// Rust 需要显式使用 Tokio Runtime
#[tokio::main]  // 这个宏创建并运行 Tokio 事件循环
async fn main() {
    let data = fetch_data().await;
    println!("{:?}", data);
}
```

**核心差异**：
- Node.js：运行时内置事件循环，开箱即用
- Rust：需要显式引入 Tokio，但可以选择不同的运行时

---

### 类比2：#[tokio::main] = 自启动的事件循环 🚀

**相似性**：都是设置并启动异步执行环境。

```javascript
// Node.js: 运行时自动处理
// 不需要任何配置

async function main() {
    // 直接写 async 代码
}
main();
```

```rust
// Rust: 需要 #[tokio::main] 设置运行时
#[tokio::main]
async fn main() {
    // 现在可以写 async 代码了
}

// 等价于手动创建运行时：
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        // async 代码
    });
}
```

---

### 类比3：tokio::spawn = 开启新的 Promise 🔀

**相似性**：都是启动一个并发任务，不阻塞当前执行流。

```javascript
// JavaScript: 启动并发任务
async function main() {
    // 启动后台任务（不等待）
    const promise1 = fetchUser();  // 立即开始
    const promise2 = fetchOrders(); // 立即开始

    // 同时执行，等待结果
    const [user, orders] = await Promise.all([promise1, promise2]);
}
```

```rust
// Rust: 使用 tokio::spawn
#[tokio::main]
async fn main() {
    // 启动后台任务
    let handle1 = tokio::spawn(fetch_user());   // 立即开始
    let handle2 = tokio::spawn(fetch_orders()); // 立即开始

    // 等待结果
    let (user, orders) = tokio::join!(handle1, handle2);
}
```

**核心差异**：
- JavaScript Promise：创建即开始执行
- Rust Future：惰性的，但 spawn 会立即开始执行

---

### 类比4：多线程 Runtime = Web Workers 👷

**相似性**：都是利用多核 CPU 实现真正的并行。

```javascript
// JavaScript: Web Worker 实现并行
const worker = new Worker('worker.js');
worker.postMessage({ data: 'heavy computation' });
worker.onmessage = (e) => {
    console.log('结果:', e.data);
};
```

```rust
// Rust: Tokio 多线程 Runtime
#[tokio::main]  // 默认多线程
async fn main() {
    // CPU 密集任务在独立线程执行
    let result = tokio::task::spawn_blocking(|| {
        heavy_computation()
    }).await.unwrap();

    println!("结果: {:?}", result);
}
```

---

### 类比5：tokio::time = setTimeout/setInterval ⏱️

**相似性**：都是处理延迟和定时任务。

```javascript
// JavaScript: setTimeout
await new Promise(resolve => setTimeout(resolve, 1000));
console.log('1秒后');

// JavaScript: 超时控制
const controller = new AbortController();
setTimeout(() => controller.abort(), 5000);
try {
    const response = await fetch(url, { signal: controller.signal });
} catch (e) {
    console.log('超时了');
}
```

```rust
// Rust: tokio::time::sleep
tokio::time::sleep(Duration::from_secs(1)).await;
println!("1秒后");

// Rust: 超时控制
use tokio::time::timeout;

match timeout(Duration::from_secs(5), fetch(url)).await {
    Ok(response) => println!("成功"),
    Err(_) => println!("超时了"),
}
```

---

### 类比总结表

| Tokio 概念 | 前端类比 | 核心相似点 | 关键差异 |
|-----------|---------|----------|---------|
| Tokio Runtime | Node.js 事件循环 | 异步执行引擎 | Rust 需要显式引入 |
| `#[tokio::main]` | 自动启动的事件循环 | 设置异步环境 | Rust 需要宏标注 |
| `tokio::spawn` | 启动新 Promise | 并发执行任务 | spawn 返回 JoinHandle |
| 多线程 Runtime | Web Workers | 多核并行 | Tokio 更透明地管理 |
| `tokio::time::sleep` | `setTimeout` | 延迟执行 | API 类似 |
| `tokio::time::timeout` | AbortController | 超时控制 | Rust 更简洁 |
| `tokio::select!` | `Promise.race` | 竞争执行 | Rust 更灵活 |

---

## 6. 【反直觉点】

### 误区1："Tokio 就是多线程" ❌

#### 为什么错？

- Tokio 默认是多线程 Runtime，但也可以配置为**单线程**
- 即使是多线程 Runtime，**单个任务也在单线程执行**
- 异步的本质是**并发**（同时处理多件事），不一定需要**并行**（同时执行多件事）

#### 为什么人们容易这样错？

- 混淆"并发"和"并行"
- 认为高性能必须多线程
- 不了解事件循环的工作原理

#### 正确理解：

```rust
// 单线程 Tokio 也能处理大量并发连接
#[tokio::main(flavor = "current_thread")]
async fn main() {
    // 这个服务器在单线程上运行
    // 但能同时处理数千个连接！
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await.unwrap();

    loop {
        let (socket, _) = listener.accept().await.unwrap();
        // spawn 的任务也在同一个线程
        tokio::spawn(async move {
            handle_connection(socket).await;
        });
    }
}
```

**关键点**：
- I/O 等待时，CPU 可以处理其他任务
- 单线程足以处理 I/O 密集型工作负载
- 多线程主要用于 CPU 密集型任务或真正需要并行的场景

---

### 误区2："spawn 的任务会立即执行完成" ❌

#### 为什么错？

- `tokio::spawn` 只是**提交任务**，不等待完成
- 如果不 await JoinHandle，任务结果会被丢弃
- 如果 main 函数结束，未完成的任务会被取消

#### 为什么人们容易这样错？

- 认为 spawn 后任务一定会执行完
- 没有意识到程序退出时任务会被取消
- 混淆了"启动"和"完成"

#### 正确理解：

```rust
#[tokio::main]
async fn main() {
    // ❌ 错误：任务启动了，但 main 立即退出，任务被取消
    tokio::spawn(async {
        tokio::time::sleep(Duration::from_secs(5)).await;
        println!("这行不会打印！");
    });
    println!("main 退出");
    // 程序结束，spawn 的任务被取消
}

// ✅ 正确：等待任务完成
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async {
        tokio::time::sleep(Duration::from_secs(1)).await;
        println!("任务完成");
        42
    });

    let result = handle.await.unwrap();  // 等待完成
    println!("结果: {}", result);
}

// ✅ 正确：Web 服务器会一直运行
#[tokio::main]
async fn main() {
    // 服务器循环一直运行，spawn 的任务有足够时间完成
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await.unwrap();

    loop {
        let (socket, _) = listener.accept().await.unwrap();
        tokio::spawn(handle_connection(socket));  // 任务会在后台完成
    }
}
```

---

### 误区3："async 代码不会阻塞" ❌

#### 为什么错？

- async 代码**可以阻塞**，如果你在其中调用同步阻塞函数
- 阻塞会影响**整个 Runtime 线程**上的所有任务
- 这是 async 程序性能问题的常见原因

#### 为什么人们容易这样错？

- 认为 async 函数内的代码都是非阻塞的
- 不了解同步代码和异步代码的区别
- 直接在 async 函数中使用标准库的阻塞函数

#### 正确理解：

```rust
// ❌ 错误：在 async 中使用阻塞操作
async fn bad_handler() -> String {
    // std::thread::sleep 是阻塞的！
    // 这会阻塞整个 runtime 线程
    std::thread::sleep(Duration::from_secs(5));

    // std::fs::read 也是阻塞的！
    let content = std::fs::read_to_string("file.txt").unwrap();

    content
}

// ✅ 正确：使用异步版本
async fn good_handler() -> String {
    // tokio::time::sleep 是异步的
    tokio::time::sleep(Duration::from_secs(5)).await;

    // tokio::fs::read 是异步的
    let content = tokio::fs::read_to_string("file.txt").await.unwrap();

    content
}

// ✅ 正确：阻塞操作用 spawn_blocking
async fn compute_handler() -> String {
    // CPU 密集任务用 spawn_blocking
    let result = tokio::task::spawn_blocking(|| {
        // 这个闭包在独立线程执行，不阻塞 runtime
        expensive_computation()
    }).await.unwrap();

    result
}
```

**阻塞 vs 非阻塞常见函数：**

| 操作 | 阻塞（❌ 不要用）| 非阻塞（✅ 用这个）|
|-----|---------------|------------------|
| 延迟 | `std::thread::sleep` | `tokio::time::sleep` |
| 文件读取 | `std::fs::read` | `tokio::fs::read` |
| 网络请求 | `std::net::TcpStream` | `tokio::net::TcpStream` |
| CPU 密集 | 直接在 async 中 | `spawn_blocking` |

---

## 7. 【实战代码】

以下是完整可运行的 Rust 代码示例，展示 Tokio Runtime 的各种用法：

```rust
use axum::{
    extract::{Path, State},
    routing::{get, post},
    Json, Router,
};
use serde::{Deserialize, Serialize};
use std::sync::Arc;
use std::time::Instant;
use tokio::sync::RwLock;
use tokio::time::{sleep, timeout, Duration};

// ===== 1. 数据结构 =====

#[derive(Debug, Clone, Serialize, Deserialize)]
struct Task {
    id: u32,
    name: String,
    completed: bool,
}

struct AppState {
    tasks: RwLock<Vec<Task>>,
}

// ===== 2. 模拟异步操作 =====

async fn simulate_db_query(name: &str, delay_ms: u64) -> String {
    println!("  [{}] 开始查询...", name);
    sleep(Duration::from_millis(delay_ms)).await;
    println!("  [{}] 查询完成", name);
    format!("{} 的结果", name)
}

// ===== 3. 演示 tokio::spawn =====

async fn demo_spawn() {
    println!("\n=== 演示 tokio::spawn ===");
    let start = Instant::now();

    // 启动三个并发任务
    let handle1 = tokio::spawn(async {
        sleep(Duration::from_millis(100)).await;
        "任务1完成"
    });

    let handle2 = tokio::spawn(async {
        sleep(Duration::from_millis(200)).await;
        "任务2完成"
    });

    let handle3 = tokio::spawn(async {
        sleep(Duration::from_millis(100)).await;
        "任务3完成"
    });

    // 等待所有任务
    let results = tokio::join!(handle1, handle2, handle3);
    println!("  结果: {:?}", results);
    println!("  耗时: {:?} (并发执行，约200ms)", start.elapsed());
}

// ===== 4. 演示 tokio::join! vs 串行 =====

async fn demo_join_vs_serial() {
    println!("\n=== 演示 join! vs 串行 ===");

    // 串行执行
    let start = Instant::now();
    let _r1 = simulate_db_query("用户", 100).await;
    let _r2 = simulate_db_query("订单", 100).await;
    let _r3 = simulate_db_query("商品", 100).await;
    println!("  串行耗时: {:?}", start.elapsed());  // ~300ms

    // 并行执行
    let start = Instant::now();
    let (_r1, _r2, _r3) = tokio::join!(
        simulate_db_query("用户", 100),
        simulate_db_query("订单", 100),
        simulate_db_query("商品", 100)
    );
    println!("  并行耗时: {:?}", start.elapsed());  // ~100ms
}

// ===== 5. 演示超时控制 =====

async fn demo_timeout() {
    println!("\n=== 演示超时控制 ===");

    // 正常完成
    let result = timeout(
        Duration::from_millis(200),
        simulate_db_query("快速查询", 100)
    ).await;
    println!("  快速查询: {:?}", result.is_ok());

    // 超时
    let result = timeout(
        Duration::from_millis(50),
        simulate_db_query("慢速查询", 100)
    ).await;
    println!("  慢速查询: {:?}", result.is_err());
}

// ===== 6. 演示 spawn_blocking =====

async fn demo_spawn_blocking() {
    println!("\n=== 演示 spawn_blocking ===");

    // CPU 密集任务应该用 spawn_blocking
    let result = tokio::task::spawn_blocking(|| {
        println!("  CPU 密集计算开始（在独立线程）");
        // 模拟 CPU 密集计算
        let mut sum = 0u64;
        for i in 0..1_000_000 {
            sum += i;
        }
        println!("  CPU 密集计算完成");
        sum
    }).await.unwrap();

    println!("  计算结果: {}", result);
}

// ===== 7. Web Handler 示例 =====

// 获取所有任务
async fn get_tasks(State(state): State<Arc<AppState>>) -> Json<Vec<Task>> {
    let tasks = state.tasks.read().await;
    Json(tasks.clone())
}

// 创建任务（带超时）
#[derive(Deserialize)]
struct CreateTask {
    name: String,
}

async fn create_task(
    State(state): State<Arc<AppState>>,
    Json(input): Json<CreateTask>,
) -> Json<Task> {
    // 模拟数据库操作带超时
    let save_result = timeout(
        Duration::from_secs(5),
        async {
            sleep(Duration::from_millis(100)).await;  // 模拟 DB 延迟
            let mut tasks = state.tasks.write().await;
            let id = tasks.len() as u32 + 1;
            let task = Task {
                id,
                name: input.name,
                completed: false,
            };
            tasks.push(task.clone());
            task
        }
    ).await;

    match save_result {
        Ok(task) => Json(task),
        Err(_) => panic!("保存超时"),  // 实际应返回错误响应
    }
}

// 后台处理任务
async fn process_task(
    State(state): State<Arc<AppState>>,
    Path(task_id): Path<u32>,
) -> &'static str {
    // 启动后台处理，立即返回
    tokio::spawn(async move {
        println!("  后台处理任务 {} 开始", task_id);
        sleep(Duration::from_secs(2)).await;  // 模拟耗时处理
        println!("  后台处理任务 {} 完成", task_id);

        // 更新状态
        let mut tasks = state.tasks.write().await;
        if let Some(task) = tasks.iter_mut().find(|t| t.id == task_id) {
            task.completed = true;
        }
    });

    "Processing started"
}

// ===== 8. 主函数 =====

#[tokio::main]
async fn main() {
    println!("=== Tokio Runtime 演示 ===");

    // 运行演示
    demo_spawn().await;
    demo_join_vs_serial().await;
    demo_timeout().await;
    demo_spawn_blocking().await;

    println!("\n=== 启动 Web 服务器 ===");

    // 创建状态
    let state = Arc::new(AppState {
        tasks: RwLock::new(vec![
            Task { id: 1, name: "学习 Rust".to_string(), completed: false },
            Task { id: 2, name: "学习 Tokio".to_string(), completed: false },
        ]),
    });

    // 构建路由
    let app = Router::new()
        .route("/tasks", get(get_tasks).post(create_task))
        .route("/tasks/:id/process", post(process_task))
        .with_state(state);

    println!("服务器启动: http://127.0.0.1:3000");
    println!("\n测试 API:");
    println!("  curl http://127.0.0.1:3000/tasks");
    println!("  curl -X POST http://127.0.0.1:3000/tasks -H 'Content-Type: application/json' -d '{{\"name\":\"新任务\"}}'");
    println!("  curl -X POST http://127.0.0.1:3000/tasks/1/process");

    // 启动服务器
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();

    axum::serve(listener, app).await.unwrap();
}
```

### 运行输出示例

```
=== Tokio Runtime 演示 ===

=== 演示 tokio::spawn ===
  结果: (Ok("任务1完成"), Ok("任务2完成"), Ok("任务3完成"))
  耗时: 201.234ms (并发执行，约200ms)

=== 演示 join! vs 串行 ===
  [用户] 开始查询...
  [用户] 查询完成
  [订单] 开始查询...
  [订单] 查询完成
  [商品] 开始查询...
  [商品] 查询完成
  串行耗时: 302.456ms
  [用户] 开始查询...
  [订单] 开始查询...
  [商品] 开始查询...
  [用户] 查询完成
  [订单] 查询完成
  [商品] 查询完成
  并行耗时: 101.234ms

=== 演示超时控制 ===
  [快速查询] 开始查询...
  [快速查询] 查询完成
  快速查询: true
  [慢速查询] 开始查询...
  慢速查询: true

=== 演示 spawn_blocking ===
  CPU 密集计算开始（在独立线程）
  CPU 密集计算完成
  计算结果: 499999500000

=== 启动 Web 服务器 ===
服务器启动: http://127.0.0.1:3000
```

---

## 8. 【面试必问】

### 问题1："为什么 Rust 需要 Tokio，而 JavaScript 不需要显式的 Runtime？"

**普通回答（❌ 不出彩）：**
"因为 Rust 语言本身不提供异步运行时，需要第三方库。"

**出彩回答（✅ 推荐）：**

> **这反映了 Rust 和 JavaScript 不同的设计哲学：**
>
> 1. **JavaScript 的选择：内置运行时**
>    - Node.js 和浏览器自带事件循环
>    - 开箱即用，简单方便
>    - 但没有选择，受限于内置实现的特性和性能
>
> 2. **Rust 的选择：可插拔运行时**
>    - 语言只提供 async/await 语法和 Future trait
>    - 运行时由社区库提供（Tokio、async-std、smol 等）
>    - 可以根据场景选择最适合的运行时
>
> 3. **这种设计的好处**：
>    - **嵌入式场景**：可以用超轻量的 embassy 运行时
>    - **Web 场景**：可以用功能丰富的 Tokio
>    - **简单脚本**：可以用轻量的 smol
>    - **零成本抽象**：不需要运行时的代码不会有运行时开销
>
> 4. **实际影响**：
>    - Tokio 是 Rust Web 生态的事实标准
>    - Axum、SQLx、reqwest 等都基于 Tokio
>    - 一旦选择 Tokio，就能使用整个生态
>
> **类比**：就像 JavaScript 的打包工具（webpack/vite）可以选择，而 Rust 的异步运行时也可以选择，只是 Rust 在更底层提供了这种灵活性。

---

### 问题2："tokio::spawn 和直接 await 有什么区别？什么时候用哪个？"

**普通回答（❌ 不出彩）：**
"spawn 是并发执行，await 是等待。需要并发时用 spawn。"

**出彩回答（✅ 推荐）：**

> **spawn 和 await 有三个关键区别：**
>
> 1. **执行模型不同**：
>    - `await`：在当前任务内执行，阻塞当前任务直到完成
>    - `spawn`：创建新任务，立即返回 JoinHandle，不阻塞当前任务
>
> 2. **错误处理不同**：
>    - `await`：错误直接返回，可以用 `?`
>    - `spawn`：错误包装在 `Result<T, JoinError>`，需要两层处理
>
> 3. **生命周期要求不同**：
>    - `await`：可以借用当前作用域的数据
>    - `spawn`：必须是 `'static`，需要 move 或 Arc
>
> **何时用哪个**：
>
> ```rust
> // ✅ 用 await：顺序依赖的操作
> let user = get_user(id).await?;
> let orders = get_orders(user.id).await?;  // 依赖 user
>
> // ✅ 用 join!：独立但需要所有结果的操作
> let (user, config) = tokio::join!(get_user(id), get_config());
>
> // ✅ 用 spawn：后台任务，不需要等待结果
> tokio::spawn(send_email(user.email));  // 发送邮件，不等待
> return Ok(response);  // 立即返回
>
> // ✅ 用 spawn：需要真正并行（多线程 runtime）
> let handles: Vec<_> = items.into_iter()
>     .map(|item| tokio::spawn(process(item)))
>     .collect();
> ```
>
> **总结**：
> - 默认用 `await`
> - 独立任务用 `join!`
> - 后台任务或真正需要并行时用 `spawn`

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：Tokio 是什么？🎯

**一句话：** Tokio 是 Rust 最流行的异步运行时，负责执行 async 代码。

**举例：**
```rust
// 没有 Tokio，async 代码无法运行
async fn hello() { println!("Hello!"); }

// 有了 Tokio
#[tokio::main]
async fn main() {
    hello().await;  // 现在可以执行了
}
```

**应用：** Axum、SQLx、reqwest 等 Web 相关库都基于 Tokio。

---

### 卡片2：#[tokio::main] 宏 🚀

**一句话：** 这个宏创建 Tokio Runtime 并运行你的 async main 函数。

**举例：**
```rust
#[tokio::main]
async fn main() {
    // 你的 async 代码
}

// 等价于：
fn main() {
    tokio::runtime::Runtime::new().unwrap()
        .block_on(async { /* 你的代码 */ });
}
```

**应用：** 几乎所有 Rust async 程序的入口点都用这个宏。

---

### 卡片3：tokio::spawn 🔀

**一句话：** 启动一个并发任务，立即返回，不阻塞当前任务。

**举例：**
```rust
// 启动后台任务
let handle = tokio::spawn(async {
    do_work().await
});

// 继续做其他事...

// 需要结果时等待
let result = handle.await.unwrap();
```

**应用：** 发送邮件、写日志等后台任务，不需要等待完成。

---

### 卡片4：tokio::join! 🤝

**一句话：** 并发执行多个 Future，等待所有完成。

**举例：**
```rust
// 并发执行，总时间 = 最慢的那个
let (user, orders, stats) = tokio::join!(
    get_user(),    // 100ms
    get_orders(),  // 200ms
    get_stats()    // 150ms
);
// 总共约 200ms，而不是 450ms
```

**应用：** 获取多个独立数据源时，用 join! 提升响应速度。

---

### 卡片5：tokio::select! 🏁

**一句话：** 同时等待多个 Future，返回第一个完成的结果。

**举例：**
```rust
tokio::select! {
    result = fetch_from_primary() => {
        println!("主服务器响应");
    }
    result = fetch_from_backup() => {
        println!("备份服务器响应");
    }
    _ = tokio::time::sleep(Duration::from_secs(5)) => {
        println!("超时！");
    }
}
```

**应用：** 实现超时、多服务器竞争、取消等模式。

---

### 卡片6：超时控制 ⏱️

**一句话：** 用 `tokio::time::timeout` 为异步操作设置最大等待时间。

**举例：**
```rust
use tokio::time::{timeout, Duration};

match timeout(Duration::from_secs(5), fetch_data()).await {
    Ok(data) => println!("成功: {:?}", data),
    Err(_) => println!("超时了！"),
}
```

**应用：** 数据库查询、HTTP 请求等都应该设置超时，避免无限等待。

---

### 卡片7：spawn_blocking 🔧

**一句话：** 在独立线程执行阻塞代码，不阻塞 async runtime。

**举例：**
```rust
// CPU 密集或阻塞操作
let result = tokio::task::spawn_blocking(|| {
    // 这在独立线程执行
    expensive_computation()
}).await.unwrap();
```

**应用：** 加密、压缩、同步文件 I/O 等阻塞操作必须用这个。

---

### 卡片8：单线程 vs 多线程 🔄

**一句话：** Tokio 支持单线程和多线程两种运行模式。

**举例：**
```rust
// 多线程（默认，生产推荐）
#[tokio::main]
async fn main() {}

// 单线程（测试或简单应用）
#[tokio::main(flavor = "current_thread")]
async fn main() {}
```

**应用：** Web 服务用多线程，单元测试可用单线程。

---

### 卡片9：避免阻塞 ⚠️

**一句话：** 在 async 代码中使用异步版本的 API，不要用阻塞 API。

| 阻塞（❌） | 非阻塞（✅） |
|----------|------------|
| `std::thread::sleep` | `tokio::time::sleep` |
| `std::fs::read` | `tokio::fs::read` |

**应用：** 阻塞操作会卡住整个 runtime 线程，影响所有任务。

---

### 卡片10：Web 开发实践 🌐

**一句话：** Axum 构建在 Tokio 之上，handler 是 spawn 的任务。

**举例：**
```rust
#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/", get(handler));

    // Tokio 的 TcpListener
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000")
        .await.unwrap();

    // 每个请求是一个 tokio 任务
    axum::serve(listener, app).await.unwrap();
}
```

**应用：** 理解 Tokio 是理解 Axum 性能的关键。

---

## 10. 【一句话总结】

**Tokio Runtime 是 Rust 异步编程的执行引擎，通过任务调度器和 I/O 事件循环驱动 async/await 代码运行，是 Axum 等 Web 框架的基础设施，让 Rust 能够高效处理大量并发连接。**

---

## 附录

### 学习检查清单 ✅

完成以下任务，确保掌握 Tokio Runtime：

#### 基础理解
- [ ] 能解释为什么需要 Tokio Runtime
- [ ] 理解 #[tokio::main] 宏的作用
- [ ] 知道 spawn 和 await 的区别
- [ ] 理解单线程和多线程 runtime 的区别

#### 代码实践
- [ ] 能使用 #[tokio::main] 启动应用
- [ ] 能使用 tokio::spawn 创建并发任务
- [ ] 能使用 tokio::join! 并行执行
- [ ] 能使用 timeout 设置超时

#### Web 开发应用
- [ ] 理解 Axum 如何使用 Tokio
- [ ] 能避免在 async 中使用阻塞操作
- [ ] 知道何时使用 spawn_blocking

---

### 下一步学习建议 🎯

1. **深入 .await 点**：理解 await 对并发的影响
2. **学习 tokio::sync**：Mutex、RwLock、mpsc 等并发原语
3. **实战项目**：构建一个高并发的 Web API

---

### 参考资源 📚

- [Tokio 官方教程](https://tokio.rs/tokio/tutorial)
- [Tokio API 文档](https://docs.rs/tokio/latest/tokio/)
- [Axum 官方示例](https://github.com/tokio-rs/axum/tree/main/examples)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code
