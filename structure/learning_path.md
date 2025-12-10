# Rust Web 开发学习路径

## 1. 前置知识清单（地基检查）

| 层级 | 知识领域 | 自检问题 |
|------|----------|----------|
| L0 | 基础编程 | 理解变量、循环、函数、基本数据结构吗？ |
| L1 | 命令行/终端 | 会使用 cargo、git 等命令行工具吗？ |
| L2 | HTTP 协议 | 知道 GET/POST/状态码/Header 吗？ |
| L3 | 数据库基础 | 理解 SQL 基本语法和关系型数据库概念吗？ |
| L4 | Rust 基础 | 掌握所有权、借用、生命周期吗？ |

---

## 2. 学习路径依赖图

```mermaid
flowchart TD
    subgraph L0["🏗️ 基础层"]
        A[编程基础概念]
        B[命令行/Git]
    end
  
    subgraph L1["🦀 Rust 语言"]
        C[Rust 基础语法]
        D[所有权系统]
        E[错误处理]
        F[Trait 与泛型]
        G[异步编程 async/await]
    end
  
    subgraph L2["🌐 Web 基础"]
        H[HTTP 协议]
        I[REST API 设计]
        J[JSON 序列化]
    end
  
    subgraph L3["🚀 Rust Web 框架"]
        K[Actix-web / Axum]
        L[路由与中间件]
        M[请求处理与响应]
    end
  
    subgraph L4["💾 数据层"]
        N[数据库基础 SQL]
        O[SQLx / Diesel ORM]
        P[连接池管理]
    end
  
    subgraph L5["🎯 目标"]
        Q[完整 Web 项目]
    end
  
    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
  
    H --> I
    I --> J
  
    G --> K
    J --> K
  
    K --> L
    L --> M
  
    N --> O
    O --> P
  
    M --> Q
    P --> Q
```

---

## 3. 每个大类的 20% 核心知识

### 📦 3A. Rust 基础（20%核心）

| 核心知识点 | 重要度 |
|-----------|--------|
| 所有权 & 借用规则 | ⭐⭐⭐⭐⭐ |
| `Result<T, E>` 错误处理 | ⭐⭐⭐⭐⭐ |
| 结构体 + impl | ⭐⭐⭐⭐ |
| Trait 基础用法 | ⭐⭐⭐⭐ |
| `Option<T>` 处理 | ⭐⭐⭐⭐ |
| 模式匹配 match | ⭐⭐⭐⭐ |

#### 3.1 原子化问题

```
□ 什么是所有权？一个值同时能有几个所有者？
□ &T 和 &mut T 的区别是什么？能同时存在吗？
□ Result 和 Option 的区别？各自什么场景用？
□ ? 操作符做了什么？等价于什么代码？
□ impl 块的作用是什么？
□ Trait 和接口(interface)有什么异同？
□ match 必须穷尽所有情况吗？_ 的作用？
□ String 和 &str 的区别？为什么 Web 开发中常见？
□ Clone 和 Copy 的区别？
□ 生命周期标注 'a 解决什么问题？
```

#### 3.2 可跳过的枝节（80%非核心）

- ❌ 宏编程（macro_rules!）- 会用现成的即可
- ❌ unsafe 代码 - Web 开发几乎不需要
- ❌ 智能指针深入（Rc, RefCell）- 后期按需学
- ❌ 高级生命周期（HRTB）
- ❌ 自定义迭代器实现

---

### 🌐 3B. HTTP/Web 概念（20%核心）

| 核心知识点 | 重要度 |
|-----------|--------|
| HTTP 方法语义 | ⭐⭐⭐⭐⭐ |
| 状态码分类 | ⭐⭐⭐⭐⭐ |
| JSON 格式 | ⭐⭐⭐⭐⭐ |
| RESTful 资源设计 | ⭐⭐⭐⭐ |
| 请求/响应结构 | ⭐⭐⭐⭐ |

#### 3.1 原子化问题

```
□ GET/POST/PUT/DELETE 分别用于什么操作？
□ 200/201/400/401/404/500 各代表什么？
□ URL 中的 path 参数和 query 参数区别？
□ Content-Type: application/json 的作用？
□ RESTful API 中资源用单数还是复数？
□ 幂等性是什么？哪些方法是幂等的？
□ 什么时候用 POST，什么时候用 PUT？
```

#### 3.2 可跳过的枝节

- ❌ HTTP/2、HTTP/3 细节
- ❌ WebSocket 协议（后期按需）
- ❌ GraphQL（先掌握 REST）
- ❌ 复杂的 CORS 配置细节
- ❌ Cookie/Session 深入原理

---

### 🚀 3C. Rust Web 框架（20%核心）

**推荐框架**: `Axum`（现代、async-first、生态好）

| 核心知识点 | 重要度 |
|-----------|--------|
| 路由定义 | ⭐⭐⭐⭐⭐ |
| Handler 函数签名 | ⭐⭐⭐⭐⭐ |
| JSON 提取与响应 | ⭐⭐⭐⭐⭐ |
| Path/Query 提取器 | ⭐⭐⭐⭐ |
| 共享状态 State | ⭐⭐⭐⭐ |
| 错误处理模式 | ⭐⭐⭐⭐ |

#### 3.1 原子化问题

```
□ 如何定义一个 GET /users 路由？
□ 如何从 URL 提取 /users/{id} 中的 id？
□ 如何接收 JSON 请求体并反序列化？
□ 如何返回 JSON 响应？
□ Handler 的返回值需要实现什么 trait？
□ 如何在多个 handler 间共享数据库连接？
□ 如何定义统一的错误响应格式？
□ 中间件(middleware)的作用是什么？
□ tower 层和 axum 的关系？
□ 如何启动服务并监听端口？
```

#### 3.2 可跳过的枝节

- ❌ 框架底层实现（hyper、tower 细节）
- ❌ 高级中间件开发
- ❌ WebSocket 集成
- ❌ SSE（Server-Sent Events）
- ❌ 模板引擎（专注 API 开发）
- ❌ 多框架对比深入（选一个精通）

---

### 💾 3D. 数据库集成（20%核心）

**推荐**: `SQLx`（编译时检查 SQL）

| 核心知识点 | 重要度 |
|-----------|--------|
| 连接池配置 | ⭐⭐⭐⭐⭐ |
| CRUD 基本操作 | ⭐⭐⭐⭐⭐ |
| 查询结果映射 | ⭐⭐⭐⭐ |
| 事务处理 | ⭐⭐⭐⭐ |
| Migration | ⭐⭐⭐ |

#### 3.1 原子化问题

```
□ 如何创建数据库连接池？
□ sqlx::query 和 sqlx::query_as 的区别？
□ 如何防止 SQL 注入？
□ 如何将查询结果映射到 struct？
□ 什么是连接池？为什么需要？
□ 如何执行数据库事务？
□ .env 中数据库 URL 格式是什么？
□ migration 的作用是什么？
```

#### 3.2 可跳过的枝节

- ❌ 多数据库适配
- ❌ 复杂 ORM 模式（Diesel 深入）
- ❌ 数据库性能调优
- ❌ 读写分离、分库分表

---

### 🔐 3E. 异步编程（20%核心）

| 核心知识点 | 重要度 |
|-----------|--------|
| async/await 语法 | ⭐⭐⭐⭐⭐ |
| tokio runtime | ⭐⭐⭐⭐⭐ |
| .await 点的理解 | ⭐⭐⭐⭐ |

#### 3.1 原子化问题

```
□ async fn 返回的是什么类型？
□ .await 做了什么？什么时候用？
□ tokio::main 宏的作用？
□ 为什么 Web 框架需要异步？
□ Future 是什么？
```

#### 3.2 可跳过的枝节

- ❌ 自定义 Future 实现
- ❌ Pin 和 Unpin 深入
- ❌ 异步 runtime 原理
- ❌ select!/join! 复杂用法

---

## 📋 快速启动清单

```
最小可行学习路径 (MVP)：

1. ✅ Rust 基础 (2周)
   - The Book 前10章
   - Rustlings 练习
 
2. ✅ 第一个 API (1周)
   - Axum hello world
   - 一个 CRUD 路由
 
3. ✅ 数据库集成 (1周)
   - SQLx + PostgreSQL
   - 完整 TODO API
 
4. ✅ 项目实战 (2周)
   - 带用户认证的博客 API
```

---

需要我展开其中任何一个部分吗？比如：
- 具体的代码示例
- 推荐学习资源
- 某个知识点的详细解释