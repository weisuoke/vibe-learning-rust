# Migration（数据库迁移）

## 1. 【30字核心】

**Migration 是数据库结构的版本控制机制，通过有序的脚本管理表结构变更，是团队协作和生产部署的必备工具。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### Migration 的第一性原理 🎯

#### 1. 最基础的定义

**Migration = 数据库结构变更的版本化脚本**

- **版本化**：每次变更有唯一编号，按顺序执行
- **脚本化**：用 SQL 文件描述变更内容
- **可追溯**：记录哪些迁移已执行，哪些未执行
- **可回滚**：提供 down 脚本撤销变更

仅此而已！没有更基础的了。

#### 2. 为什么需要 Migration？

**核心问题：如何在团队协作和生产环境中安全地修改数据库结构？**

**没有 Migration 的痛点**：

```
场景1：团队协作
- 开发者 A：在本地加了一个 users 表
- 开发者 B：拉取代码后，程序报错"表不存在"
- 问题：代码同步了，数据库结构没同步

场景2：生产部署
- 开发环境：有 email 字段
- 生产环境：没有 email 字段
- 问题：部署后程序崩溃

场景3：版本回滚
- 发现 bug，需要回滚代码
- 代码回滚了，但数据库结构怎么回滚？
- 问题：数据库变更不可逆
```

**有 Migration 的解决方案**：

```
1. 每次结构变更 → 创建一个迁移脚本
2. 脚本有版本号 → 按顺序执行
3. 记录执行状态 → 知道哪些已执行
4. 提供 down 脚本 → 可以回滚
5. 迁移脚本和代码一起提交 → 版本控制
```

#### 3. Migration 的三层价值

##### 价值1：团队协作同步 👥

**数据库结构与代码同步版本控制**

```bash
# 开发者 A：创建迁移
sqlx migrate add create_users_table

# 编辑 migrations/20231210_create_users_table.sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

# 提交到 Git
git add migrations/ && git commit -m "添加用户表"
git push

# 开发者 B：拉取代码并执行迁移
git pull
sqlx migrate run  # 自动执行新的迁移
# 数据库结构同步完成！
```

##### 价值2：生产部署可控 🚀

**部署时自动执行待处理的迁移**

```rust
// 应用启动时运行迁移
#[tokio::main]
async fn main() {
    let pool = PgPool::connect(&database_url).await?;

    // 自动执行所有待处理的迁移
    sqlx::migrate!("./migrations")
        .run(&pool)
        .await
        .expect("迁移失败");

    // 启动 Web 服务
    // ...
}
```

```bash
# 或者通过 CLI 执行
sqlx migrate run --database-url $DATABASE_URL
```

##### 价值3：变更可追溯可回滚 🔄

**每次变更都有记录，可以回滚到任意版本**

```bash
# 查看迁移状态
sqlx migrate info
# 输出：
# 20231210_create_users_table (applied)
# 20231211_add_email_column (applied)
# 20231212_create_orders_table (pending)

# 回滚最近一次迁移
sqlx migrate revert

# 回滚到指定版本
sqlx migrate revert --target-version 20231210
```

#### 4. 从第一性原理推导 Web 应用

**推理链：**
```
1. Web 应用的数据库结构会随业务演进而变化
   ↓
2. 变化需要在多个环境同步（开发、测试、生产）
   ↓
3. 团队成员需要知道数据库发生了什么变化
   ↓
4. 生产环境需要安全、可回滚的变更方式
   ↓
5. 解决方案：数据库迁移
   - 用 SQL 脚本描述变更
   - 按版本号顺序执行
   - 记录执行状态到 _sqlx_migrations 表
   - 提供 up（执行）和 down（回滚）脚本
   ↓
6. 结果：数据库结构与代码一样，纳入版本控制
   - git pull + sqlx migrate run = 同步完成
   - 部署自动化
   - 问题可追溯
```

#### 5. 一句话总结第一性原理

**Migration 通过版本化脚本管理数据库结构变更，让数据库演进像代码一样可追溯、可协作、可回滚，是 Web 应用工程化的基础。**

---

## 3. 【3个核心概念】

### 核心概念1：迁移脚本（Migration Script）📝

**一句话定义：迁移脚本是包含 SQL 语句的文件，描述一次数据库结构变更，有 up（执行）和 down（回滚）两个方向。**

#### 详细解释

SQLx 支持两种迁移脚本格式：

**格式1：单向迁移（只有 up）**
```
migrations/
├── 20231210120000_create_users.sql
├── 20231211130000_add_email.sql
└── 20231212140000_create_orders.sql
```

**格式2：可逆迁移（up + down）**
```
migrations/
├── 20231210120000_create_users.up.sql
├── 20231210120000_create_users.down.sql
├── 20231211130000_add_email.up.sql
├── 20231211130000_add_email.down.sql
└── ...
```

**文件名规范**：`{timestamp}_{description}.sql`
- 时间戳：确保顺序性
- 描述：简洁说明这次迁移做什么

#### 代码示例

```sql
-- migrations/20231210120000_create_users.up.sql
-- 创建用户表

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_users_email ON users(email);

-- 添加注释
COMMENT ON TABLE users IS '用户表';
COMMENT ON COLUMN users.email IS '用户邮箱，唯一';
```

```sql
-- migrations/20231210120000_create_users.down.sql
-- 回滚：删除用户表

DROP INDEX IF EXISTS idx_users_email;
DROP TABLE IF EXISTS users;
```

```sql
-- migrations/20231211130000_add_email_verified.up.sql
-- 添加邮箱验证字段

ALTER TABLE users
ADD COLUMN email_verified BOOLEAN DEFAULT FALSE;
```

```sql
-- migrations/20231211130000_add_email_verified.down.sql
-- 回滚：删除邮箱验证字段

ALTER TABLE users
DROP COLUMN email_verified;
```

#### 在 Rust Web 开发中的应用

**项目结构**：

```
my-axum-app/
├── Cargo.toml
├── src/
│   └── main.rs
├── migrations/
│   ├── 20231210120000_create_users.sql
│   ├── 20231211130000_add_email_verified.sql
│   └── 20231212140000_create_orders.sql
└── .env
```

**在代码中嵌入迁移**：

```rust
use sqlx::postgres::PgPool;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pool = PgPool::connect(&std::env::var("DATABASE_URL")?).await?;

    // 编译时嵌入 migrations 目录
    sqlx::migrate!("./migrations")
        .run(&pool)
        .await?;

    println!("迁移完成！");
    Ok(())
}
```

---

### 核心概念2：迁移状态表（_sqlx_migrations）📊

**一句话定义：`_sqlx_migrations` 是 SQLx 自动创建的表，记录哪些迁移已执行、执行时间和校验和。**

#### 详细解释

SQLx 在首次运行迁移时自动创建这个表：

```sql
-- SQLx 自动创建的迁移状态表
CREATE TABLE IF NOT EXISTS _sqlx_migrations (
    version BIGINT PRIMARY KEY,           -- 迁移版本号（时间戳）
    description TEXT NOT NULL,            -- 迁移描述
    installed_on TIMESTAMPTZ NOT NULL,    -- 执行时间
    success BOOLEAN NOT NULL,             -- 是否成功
    checksum BYTEA NOT NULL,              -- 脚本内容校验和
    execution_time BIGINT NOT NULL        -- 执行耗时（纳秒）
);
```

**作用**：
1. **追踪状态**：知道哪些迁移已执行
2. **防止重复**：已执行的迁移不会再执行
3. **校验完整性**：检测脚本是否被修改
4. **审计日志**：记录执行时间和耗时

#### 代码示例

```sql
-- 查看迁移状态
SELECT version, description, installed_on, success, execution_time
FROM _sqlx_migrations
ORDER BY version;

-- 示例输出：
-- version          | description            | installed_on            | success | execution_time
-- 20231210120000   | create_users           | 2023-12-10 12:00:00+08  | true    | 15000000
-- 20231211130000   | add_email_verified     | 2023-12-11 13:00:00+08  | true    | 5000000
-- 20231212140000   | create_orders          | 2023-12-12 14:00:00+08  | true    | 12000000
```

```bash
# 使用 SQLx CLI 查看状态
sqlx migrate info

# 输出：
# 20231210120000/installed create_users
# 20231211130000/installed add_email_verified
# 20231212140000/pending   create_orders
```

#### 在 Rust Web 开发中的应用

**健康检查端点**：

```rust
use axum::{extract::State, Json};
use sqlx::postgres::PgPool;
use serde::Serialize;

#[derive(Serialize)]
struct MigrationStatus {
    version: i64,
    description: String,
    installed_on: String,
    success: bool,
}

async fn get_migration_status(
    State(pool): State<PgPool>,
) -> Json<Vec<MigrationStatus>> {
    let migrations = sqlx::query_as!(
        MigrationStatus,
        r#"
        SELECT
            version,
            description,
            installed_on::TEXT,
            success
        FROM _sqlx_migrations
        ORDER BY version
        "#
    )
    .fetch_all(&pool)
    .await
    .unwrap_or_default();

    Json(migrations)
}
```

---

### 核心概念3：SQLx CLI 命令 🛠️

**一句话定义：SQLx CLI 提供 `migrate` 子命令，用于创建、执行、回滚和查看迁移状态。**

#### 详细解释

**安装 SQLx CLI**：

```bash
cargo install sqlx-cli --features postgres
```

**核心命令**：

| 命令 | 作用 |
|-----|------|
| `sqlx migrate add <name>` | 创建新的迁移脚本 |
| `sqlx migrate run` | 执行所有待处理的迁移 |
| `sqlx migrate revert` | 回滚最近一次迁移 |
| `sqlx migrate info` | 查看迁移状态 |
| `sqlx migrate build-script` | 生成构建脚本 |

#### 代码示例

```bash
# 1. 创建新迁移（单向）
sqlx migrate add create_users_table
# 生成：migrations/20231210120000_create_users_table.sql

# 2. 创建可逆迁移
sqlx migrate add -r create_users_table
# 生成：
# - migrations/20231210120000_create_users_table.up.sql
# - migrations/20231210120000_create_users_table.down.sql

# 3. 执行迁移
export DATABASE_URL=postgres://user:pass@localhost/mydb
sqlx migrate run
# 输出：Applied 20231210120000_create_users_table (15.234ms)

# 4. 查看状态
sqlx migrate info
# 输出：
# 20231210120000/installed create_users_table

# 5. 回滚迁移
sqlx migrate revert
# 输出：Reverted 20231210120000_create_users_table (5.123ms)

# 6. 指定数据库 URL
sqlx migrate run --database-url postgres://user:pass@localhost/mydb

# 7. 只检查不执行（dry-run）
sqlx migrate run --dry-run
```

#### 在 Rust Web 开发中的应用

**Makefile 或 justfile 自动化**：

```makefile
# Makefile

.PHONY: migrate-new migrate-run migrate-revert migrate-status

# 创建新迁移
migrate-new:
	@read -p "迁移名称: " name; \
	sqlx migrate add -r $$name

# 执行迁移
migrate-run:
	sqlx migrate run

# 回滚迁移
migrate-revert:
	sqlx migrate revert

# 查看状态
migrate-status:
	sqlx migrate info

# 重置数据库（危险！）
db-reset:
	sqlx database drop -y
	sqlx database create
	sqlx migrate run
```

**CI/CD 集成**：

```yaml
# .github/workflows/deploy.yml
name: Deploy

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Install SQLx CLI
        run: cargo install sqlx-cli --features postgres

      - name: Run Migrations
        run: sqlx migrate run
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Deploy Application
        run: ./deploy.sh
```

---

## 4. 【最小可用】

掌握以下内容，就能在 Rust Web 开发中正确使用数据库迁移：

### 4.1 安装 SQLx CLI 🛠️

```bash
# 安装 SQLx CLI（带 PostgreSQL 支持）
cargo install sqlx-cli --features postgres

# 验证安装
sqlx --version
# sqlx-cli 0.7.x

# 设置数据库 URL
export DATABASE_URL=postgres://user:password@localhost:5432/mydb

# 或者创建 .env 文件
echo 'DATABASE_URL=postgres://user:password@localhost:5432/mydb' > .env
```

### 4.2 创建迁移 📝

```bash
# 创建迁移目录（如果不存在）
mkdir -p migrations

# 创建新迁移（单向）
sqlx migrate add create_users_table
# 生成：migrations/20231210120000_create_users_table.sql

# 创建可逆迁移（推荐）
sqlx migrate add -r create_users_table
# 生成：
# - migrations/20231210120000_create_users_table.up.sql
# - migrations/20231210120000_create_users_table.down.sql
```

### 4.3 编写迁移脚本 ✍️

```sql
-- migrations/20231210120000_create_users_table.up.sql

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
```

```sql
-- migrations/20231210120000_create_users_table.down.sql

DROP INDEX IF EXISTS idx_users_email;
DROP TABLE IF EXISTS users;
```

### 4.4 执行迁移 🚀

```bash
# 方式1：使用 CLI
sqlx migrate run

# 方式2：在 Rust 代码中
# 见下方代码
```

```rust
// src/main.rs
use sqlx::postgres::PgPool;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 从环境变量获取数据库 URL
    dotenvy::dotenv().ok();
    let database_url = std::env::var("DATABASE_URL")?;

    // 创建连接池
    let pool = PgPool::connect(&database_url).await?;

    // 执行迁移（编译时嵌入）
    sqlx::migrate!("./migrations")
        .run(&pool)
        .await?;

    println!("数据库迁移完成！");

    // 启动 Axum 服务器...
    Ok(())
}
```

### 4.5 常用操作速查 📋

```bash
# 查看迁移状态
sqlx migrate info

# 回滚最近一次迁移
sqlx migrate revert

# 回滚所有迁移
sqlx migrate revert --target-version 0

# 创建数据库（如果不存在）
sqlx database create

# 删除数据库
sqlx database drop

# 重置数据库（删除 + 创建 + 迁移）
sqlx database reset
```

### 这些知识足以：

- ✅ 在项目中设置数据库迁移工作流
- ✅ 创建和执行迁移脚本
- ✅ 在团队中同步数据库结构
- ✅ 在部署时自动执行迁移
- ✅ 处理简单的回滚场景

---

## 5. 【1个类比】

用前端开发的概念来理解数据库迁移：

### 类比1：Migration = npm/Cargo 版本管理 📦

**相似性**：npm 用 `package.json` 和 `package-lock.json` 管理依赖版本，Migration 用脚本文件和 `_sqlx_migrations` 表管理数据库版本。

```bash
# npm：依赖版本管理
npm install        # 安装依赖（根据 package-lock.json）
npm update         # 更新依赖
npm list           # 查看已安装的依赖

# package.json 记录依赖
# package-lock.json 锁定版本
# node_modules/ 存放实际文件
```

```bash
# SQLx：数据库版本管理
sqlx migrate run   # 执行迁移（根据 _sqlx_migrations 表）
sqlx migrate revert # 回滚迁移
sqlx migrate info  # 查看迁移状态

# migrations/ 目录记录所有迁移脚本
# _sqlx_migrations 表记录执行状态
# 数据库表是实际结构
```

**核心差异**：
- npm：管理代码依赖
- Migration：管理数据库结构

---

### 类比2：Migration = Git 版本控制 📚

**相似性**：Git 记录代码变更历史，Migration 记录数据库结构变更历史。

```bash
# Git：代码版本控制
git init                    # 初始化仓库
git add file.js            # 暂存变更
git commit -m "添加功能"   # 提交变更
git log                    # 查看历史
git revert HEAD            # 撤销最近一次提交

# .git/ 目录记录所有历史
# 每次提交有唯一的 commit hash
```

```bash
# Migration：数据库版本控制
mkdir migrations           # 初始化迁移目录
sqlx migrate add xxx       # 创建迁移脚本
sqlx migrate run           # 执行迁移
sqlx migrate info          # 查看历史
sqlx migrate revert        # 撤销最近一次迁移

# migrations/ 目录记录所有脚本
# 每个迁移有唯一的时间戳版本
```

**核心差异**：
- Git：可以任意跳转到历史版本
- Migration：通常只能顺序执行/回滚

---

### 类比3：Up/Down = React 的 mount/unmount 🔄

**相似性**：React 组件有 mount 和 unmount 生命周期，迁移有 up 和 down 脚本。

```javascript
// React：组件生命周期
class MyComponent extends React.Component {
  componentDidMount() {
    // 组件挂载时执行（类似 up）
    this.subscription = api.subscribe();
  }

  componentWillUnmount() {
    // 组件卸载时执行（类似 down）
    this.subscription.unsubscribe();
  }
}

// React Hooks 版本
useEffect(() => {
  // up: 挂载时执行
  const subscription = api.subscribe();

  // down: 卸载时执行
  return () => subscription.unsubscribe();
}, []);
```

```sql
-- Migration：up/down 脚本

-- up.sql：迁移执行时运行
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

-- down.sql：迁移回滚时运行
DROP TABLE users;
```

**核心差异**：
- React：自动触发生命周期
- Migration：手动执行 run/revert

---

### 类比4：迁移状态表 = localStorage 持久化 💾

**相似性**：localStorage 记录应用状态，`_sqlx_migrations` 记录迁移状态。

```javascript
// 前端：localStorage 记录状态
// 记录哪些功能已启用
localStorage.setItem('features', JSON.stringify({
  darkMode: true,
  newDashboard: true,
  betaFeature: false
}));

// 检查状态
const features = JSON.parse(localStorage.getItem('features'));
if (!features.betaFeature) {
  enableBetaFeature();
  features.betaFeature = true;
  localStorage.setItem('features', JSON.stringify(features));
}
```

```sql
-- 数据库：_sqlx_migrations 记录状态
-- 记录哪些迁移已执行
SELECT version, description, success FROM _sqlx_migrations;
-- 20231210120000 | create_users | true
-- 20231211130000 | add_email    | true

-- 检查状态并执行
-- SQLx 自动：
-- 1. 读取 _sqlx_migrations 表
-- 2. 对比 migrations/ 目录
-- 3. 执行未执行的迁移
-- 4. 更新状态表
```

**核心差异**：
- localStorage：客户端存储
- _sqlx_migrations：服务端数据库表

---

### 类比总结表

| 前端概念 | Migration 概念 | 核心相似点 |
|---------|---------------|------------|
| npm/Cargo 版本管理 | 数据库版本管理 | 追踪依赖/结构版本 |
| Git 版本控制 | 迁移历史 | 记录变更历史，可回滚 |
| React mount/unmount | up/down 脚本 | 创建和清理资源 |
| localStorage | _sqlx_migrations 表 | 持久化状态记录 |
| package-lock.json | 迁移状态表 | 锁定当前版本 |

---

## 6. 【反直觉点】

### 误区1："迁移脚本可以随便修改" ❌

#### 为什么错？

- 已执行的迁移脚本有校验和（checksum）
- 修改已执行的脚本会导致校验和不匹配
- SQLx 会拒绝执行，报错"checksum mismatch"
- 其他开发者/环境无法正确执行迁移

#### 为什么人们容易这样错？

- 发现 SQL 写错了，直觉是"改一下就好"
- 没有意识到迁移脚本的不可变性
- 误以为迁移脚本像普通代码一样可以修改

#### 正确理解：

```bash
# ❌ 错误：修改已执行的迁移
# migrations/20231210120000_create_users.sql 已经执行
# 发现少了 email 字段，直接修改这个文件
# 结果：其他人执行时报错 "checksum mismatch"

# ✅ 正确：创建新的迁移
sqlx migrate add add_email_to_users
```

```sql
-- migrations/20231211130000_add_email_to_users.up.sql
ALTER TABLE users ADD COLUMN email VARCHAR(255);
```

**原则**：
- ✅ 已执行的迁移脚本**永不修改**
- ✅ 需要改动就**创建新迁移**
- ✅ 如果真的需要修改（开发阶段），先回滚再修改

```bash
# 开发阶段可以这样做（生产环境禁止！）
sqlx migrate revert              # 回滚到上一个版本
# 修改迁移脚本
sqlx migrate run                 # 重新执行
```

---

### 误区2："down 脚本不重要，可以不写" ❌

#### 为什么错？

- 没有 down 脚本就无法回滚
- 生产环境出问题时，无法快速恢复
- 违反了"可逆变更"的最佳实践

#### 为什么人们容易这样错？

- "从来没回滚过，用不上"
- 懒得写 down 脚本
- 觉得回滚可以手动执行 SQL

#### 正确理解：

```bash
# ❌ 错误：只创建单向迁移
sqlx migrate add create_users
# 只有 up 脚本，无法回滚
```

```bash
# ✅ 正确：创建可逆迁移
sqlx migrate add -r create_users
# 生成 up 和 down 两个文件
```

```sql
-- up.sql：创建表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

-- down.sql：删除表（必须写！）
DROP TABLE IF EXISTS users;
```

**更复杂的例子**：

```sql
-- up.sql：添加带默认值的列
ALTER TABLE users ADD COLUMN status VARCHAR(20) DEFAULT 'active';
UPDATE users SET status = 'active' WHERE status IS NULL;
ALTER TABLE users ALTER COLUMN status SET NOT NULL;

-- down.sql：删除列
ALTER TABLE users DROP COLUMN status;
```

**原则**：
- ✅ 始终使用 `-r` 创建可逆迁移
- ✅ down 脚本要能完全撤销 up 的效果
- ✅ 测试 down 脚本是否正确工作

---

### 误区3："生产环境可以直接执行 DDL" ❌

#### 为什么错？

- 直接执行 SQL 不会记录到迁移状态表
- 其他环境（开发、测试）无法同步
- 无法追溯变更历史
- 无法回滚

#### 为什么人们容易这样错？

- "紧急修复，没时间写迁移"
- "就加一个索引，很简单"
- 没有意识到绕过迁移的后果

#### 正确理解：

```bash
# ❌ 错误：直接在生产数据库执行 SQL
psql -h prod-db -U admin -c "ALTER TABLE users ADD COLUMN age INT;"
# 问题：
# - 开发环境没有这个字段
# - 无法追溯是谁、什么时候加的
# - 无法回滚

# ✅ 正确：通过迁移系统
# 1. 在开发环境创建迁移
sqlx migrate add -r add_age_to_users

# 2. 编写脚本
# up.sql: ALTER TABLE users ADD COLUMN age INT;
# down.sql: ALTER TABLE users DROP COLUMN age;

# 3. 测试
sqlx migrate run
sqlx migrate revert
sqlx migrate run

# 4. 提交代码，通过 CI/CD 部署到生产
git add migrations/
git commit -m "添加 age 字段"
git push
# CI/CD 自动执行：sqlx migrate run
```

**紧急修复流程**：

```bash
# 即使是紧急修复，也应该走迁移流程（可以简化）

# 1. 快速创建迁移
sqlx migrate add -r hotfix_add_index

# 2. 写脚本（可以很简单）
# up.sql: CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
# down.sql: DROP INDEX IF EXISTS idx_users_email;

# 3. 提交并部署
git add . && git commit -m "hotfix: add email index" && git push

# 4. 在生产环境执行（通过 CI/CD 或手动）
sqlx migrate run --database-url $PROD_DATABASE_URL
```

---

## 7. 【实战代码】

以下是完整可运行的数据库迁移工作流示例：

### 项目结构

```
my-axum-app/
├── Cargo.toml
├── .env
├── src/
│   └── main.rs
└── migrations/
    ├── 20231210120000_create_users.up.sql
    ├── 20231210120000_create_users.down.sql
    ├── 20231211130000_create_products.up.sql
    ├── 20231211130000_create_products.down.sql
    ├── 20231212140000_create_orders.up.sql
    └── 20231212140000_create_orders.down.sql
```

### Cargo.toml

```toml
[package]
name = "migration-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
sqlx = { version = "0.7", features = ["runtime-tokio", "postgres", "migrate"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
dotenvy = "0.15"
```

### .env

```env
DATABASE_URL=postgres://postgres:postgres@localhost:5432/migration_demo
```

### 迁移脚本

```sql
-- migrations/20231210120000_create_users.up.sql
-- 创建用户表

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);

-- 添加注释
COMMENT ON TABLE users IS '用户表';
COMMENT ON COLUMN users.email IS '用户邮箱，唯一';
COMMENT ON COLUMN users.password_hash IS '密码哈希（bcrypt）';
```

```sql
-- migrations/20231210120000_create_users.down.sql
-- 回滚：删除用户表

DROP INDEX IF EXISTS idx_users_created_at;
DROP INDEX IF EXISTS idx_users_email;
DROP TABLE IF EXISTS users;
```

```sql
-- migrations/20231211130000_create_products.up.sql
-- 创建商品表

CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_products_name ON products(name);
CREATE INDEX idx_products_price ON products(price);
```

```sql
-- migrations/20231211130000_create_products.down.sql
-- 回滚：删除商品表

DROP INDEX IF EXISTS idx_products_price;
DROP INDEX IF EXISTS idx_products_name;
DROP TABLE IF EXISTS products;
```

```sql
-- migrations/20231212140000_create_orders.up.sql
-- 创建订单表

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'paid', 'shipped', 'completed', 'cancelled')),
    total_amount DECIMAL(10, 2) NOT NULL CHECK (total_amount >= 0),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 订单明细表
CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id INTEGER NOT NULL REFERENCES products(id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL CHECK (unit_price >= 0)
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

```sql
-- migrations/20231212140000_create_orders.down.sql
-- 回滚：删除订单相关表

DROP INDEX IF EXISTS idx_order_items_order_id;
DROP INDEX IF EXISTS idx_orders_created_at;
DROP INDEX IF EXISTS idx_orders_status;
DROP INDEX IF EXISTS idx_orders_user_id;
DROP TABLE IF EXISTS order_items;
DROP TABLE IF EXISTS orders;
```

### Rust 代码

```rust
//! 数据库迁移完整示例
//!
//! 运行前准备：
//! 1. 安装 PostgreSQL
//! 2. 安装 SQLx CLI: cargo install sqlx-cli --features postgres
//! 3. 创建 .env 文件设置 DATABASE_URL
//! 4. 创建数据库: sqlx database create
//! 5. 运行迁移: sqlx migrate run
//!
//! 或者直接运行程序，会自动执行迁移

use axum::{
    extract::State,
    http::StatusCode,
    routing::get,
    Json, Router,
};
use serde::Serialize;
use sqlx::postgres::{PgPool, PgPoolOptions};
use std::time::Duration;

// ===== 1. 数据模型 =====

#[derive(Debug, Serialize, sqlx::FromRow)]
struct User {
    id: i32,
    name: String,
    email: String,
}

#[derive(Debug, Serialize, sqlx::FromRow)]
struct Product {
    id: i32,
    name: String,
    price: sqlx::types::BigDecimal,
    stock: i32,
}

#[derive(Debug, Serialize)]
struct MigrationInfo {
    version: i64,
    description: String,
    installed_on: String,
    success: bool,
    execution_time_ms: f64,
}

#[derive(Debug, Serialize)]
struct DbStatus {
    connected: bool,
    migrations_applied: i64,
    tables: Vec<String>,
}

// ===== 2. 数据库初始化 =====

async fn init_database() -> Result<PgPool, Box<dyn std::error::Error>> {
    // 加载环境变量
    dotenvy::dotenv().ok();

    let database_url = std::env::var("DATABASE_URL")
        .unwrap_or_else(|_| "postgres://postgres:postgres@localhost/migration_demo".to_string());

    println!("========================================");
    println!("   数据库迁移示例 - Axum + SQLx");
    println!("========================================\n");

    println!("=== 连接数据库 ===");
    println!("数据库 URL: {}", database_url);

    // 创建连接池
    let pool = PgPoolOptions::new()
        .max_connections(10)
        .acquire_timeout(Duration::from_secs(3))
        .connect(&database_url)
        .await?;

    println!("  连接成功！\n");

    // 执行迁移
    println!("=== 执行数据库迁移 ===");

    // 使用 sqlx::migrate! 宏（编译时嵌入迁移脚本）
    let migrations = sqlx::migrate!("./migrations");

    println!("  发现 {} 个迁移脚本", migrations.migrations.len());

    // 列出所有迁移
    for migration in &migrations.migrations {
        println!("    - {} {}", migration.version, migration.description);
    }

    // 执行迁移
    migrations.run(&pool).await?;

    println!("  迁移执行完成！\n");

    // 插入示例数据
    insert_sample_data(&pool).await?;

    Ok(pool)
}

async fn insert_sample_data(pool: &PgPool) -> Result<(), sqlx::Error> {
    println!("=== 插入示例数据 ===");

    // 检查是否已有数据
    let user_count: (i64,) = sqlx::query_as("SELECT COUNT(*) FROM users")
        .fetch_one(pool)
        .await?;

    if user_count.0 > 0 {
        println!("  数据已存在，跳过插入\n");
        return Ok(());
    }

    // 插入用户
    sqlx::query(
        r#"
        INSERT INTO users (name, email, password_hash) VALUES
        ('Alice', 'alice@example.com', '$2b$12$hash1'),
        ('Bob', 'bob@example.com', '$2b$12$hash2'),
        ('Charlie', 'charlie@example.com', '$2b$12$hash3')
        "#,
    )
    .execute(pool)
    .await?;
    println!("  插入 3 个用户");

    // 插入商品
    sqlx::query(
        r#"
        INSERT INTO products (name, description, price, stock) VALUES
        ('iPhone 15', '最新款 iPhone', 7999.00, 100),
        ('MacBook Pro', 'M3 芯片', 14999.00, 50),
        ('AirPods Pro', '主动降噪', 1899.00, 200)
        "#,
    )
    .execute(pool)
    .await?;
    println!("  插入 3 个商品");

    println!("  示例数据插入完成！\n");
    Ok(())
}

// ===== 3. API Handler =====

/// 获取数据库状态
async fn get_db_status(State(pool): State<PgPool>) -> Json<DbStatus> {
    println!("[GET /status] 查询数据库状态");

    // 检查连接
    let connected = sqlx::query("SELECT 1")
        .fetch_one(&pool)
        .await
        .is_ok();

    // 获取已执行的迁移数
    let migrations_applied: (i64,) = sqlx::query_as(
        "SELECT COUNT(*) FROM _sqlx_migrations WHERE success = true"
    )
    .fetch_one(&pool)
    .await
    .unwrap_or((0,));

    // 获取表列表
    let tables: Vec<(String,)> = sqlx::query_as(
        r#"
        SELECT table_name::TEXT
        FROM information_schema.tables
        WHERE table_schema = 'public'
        AND table_type = 'BASE TABLE'
        ORDER BY table_name
        "#
    )
    .fetch_all(&pool)
    .await
    .unwrap_or_default();

    Json(DbStatus {
        connected,
        migrations_applied: migrations_applied.0,
        tables: tables.into_iter().map(|t| t.0).collect(),
    })
}

/// 获取迁移历史
async fn get_migrations(
    State(pool): State<PgPool>,
) -> Result<Json<Vec<MigrationInfo>>, (StatusCode, String)> {
    println!("[GET /migrations] 查询迁移历史");

    let migrations: Vec<MigrationInfo> = sqlx::query_as!(
        MigrationInfo,
        r#"
        SELECT
            version,
            description,
            installed_on::TEXT as "installed_on!",
            success,
            execution_time::FLOAT8 / 1000000.0 as "execution_time_ms!"
        FROM _sqlx_migrations
        ORDER BY version
        "#
    )
    .fetch_all(&pool)
    .await
    .map_err(|e| (StatusCode::INTERNAL_SERVER_ERROR, e.to_string()))?;

    Ok(Json(migrations))
}

/// 获取所有用户
async fn get_users(State(pool): State<PgPool>) -> Json<Vec<User>> {
    println!("[GET /users] 查询所有用户");

    let users = sqlx::query_as!(
        User,
        "SELECT id, name, email FROM users ORDER BY id"
    )
    .fetch_all(&pool)
    .await
    .unwrap_or_default();

    Json(users)
}

/// 获取所有商品
async fn get_products(State(pool): State<PgPool>) -> Json<Vec<Product>> {
    println!("[GET /products] 查询所有商品");

    let products = sqlx::query_as!(
        Product,
        "SELECT id, name, price, stock FROM products ORDER BY id"
    )
    .fetch_all(&pool)
    .await
    .unwrap_or_default();

    Json(products)
}

/// 健康检查
async fn health_check(State(pool): State<PgPool>) -> Result<&'static str, StatusCode> {
    sqlx::query("SELECT 1")
        .fetch_one(&pool)
        .await
        .map_err(|_| StatusCode::SERVICE_UNAVAILABLE)?;

    Ok("OK")
}

// ===== 4. 主函数 =====

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 初始化数据库（包含迁移）
    let pool = init_database().await?;

    // 构建路由
    let app = Router::new()
        .route("/health", get(health_check))
        .route("/status", get(get_db_status))
        .route("/migrations", get(get_migrations))
        .route("/users", get(get_users))
        .route("/products", get(get_products))
        .with_state(pool);

    // 启动服务器
    println!("=== 启动服务器 ===");
    println!("监听地址: http://127.0.0.1:3000\n");
    println!("测试 API:");
    println!("  curl http://127.0.0.1:3000/health      # 健康检查");
    println!("  curl http://127.0.0.1:3000/status      # 数据库状态");
    println!("  curl http://127.0.0.1:3000/migrations  # 迁移历史");
    println!("  curl http://127.0.0.1:3000/users       # 用户列表");
    println!("  curl http://127.0.0.1:3000/products    # 商品列表");
    println!();

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;
    axum::serve(listener, app).await?;

    Ok(())
}
```

### 运行输出示例

```
========================================
   数据库迁移示例 - Axum + SQLx
========================================

=== 连接数据库 ===
数据库 URL: postgres://postgres:postgres@localhost/migration_demo
  连接成功！

=== 执行数据库迁移 ===
  发现 3 个迁移脚本
    - 20231210120000 create_users
    - 20231211130000 create_products
    - 20231212140000 create_orders
  迁移执行完成！

=== 插入示例数据 ===
  插入 3 个用户
  插入 3 个商品
  示例数据插入完成！

=== 启动服务器 ===
监听地址: http://127.0.0.1:3000
```

### HTTP 请求测试

```bash
# 健康检查
curl http://127.0.0.1:3000/health
# OK

# 数据库状态
curl http://127.0.0.1:3000/status | jq
# {
#   "connected": true,
#   "migrations_applied": 3,
#   "tables": ["_sqlx_migrations", "order_items", "orders", "products", "users"]
# }

# 迁移历史
curl http://127.0.0.1:3000/migrations | jq
# [
#   {
#     "version": 20231210120000,
#     "description": "create_users",
#     "installed_on": "2023-12-10 12:00:00+08",
#     "success": true,
#     "execution_time_ms": 15.234
#   },
#   ...
# ]

# 用户列表
curl http://127.0.0.1:3000/users | jq
# [
#   {"id": 1, "name": "Alice", "email": "alice@example.com"},
#   ...
# ]
```

---

## 8. 【面试必问】

### 问题1："什么是数据库迁移？为什么需要它？"

**普通回答（❌ 不出彩）：**
"数据库迁移是管理数据库结构变更的工具，可以同步开发和生产环境的数据库。"

**出彩回答（✅ 推荐）：**

> **数据库迁移是数据库结构的版本控制系统，解决三个核心问题：**
>
> 1. **团队协作问题**：
>    - 没有迁移：A 加了表，B 拉代码后数据库没有这个表，程序崩溃
>    - 有迁移：`git pull && sqlx migrate run`，结构自动同步
>
> 2. **环境一致性问题**：
>    - 没有迁移：开发、测试、生产三个环境的数据库结构可能不一致
>    - 有迁移：所有环境执行相同的迁移脚本，保证一致
>
> 3. **变更追溯问题**：
>    - 没有迁移：不知道谁、什么时候、为什么修改了数据库
>    - 有迁移：每次变更都是一个脚本文件，有 Git 提交记录
>
> **SQLx 的实现方式**：
> ```bash
> sqlx migrate add -r create_users  # 创建迁移（up + down）
> sqlx migrate run                  # 执行迁移
> sqlx migrate revert               # 回滚迁移
> sqlx migrate info                 # 查看状态
> ```
>
> **关键设计**：
> - 时间戳版本号确保执行顺序
> - `_sqlx_migrations` 表记录执行状态
> - 校验和防止已执行的脚本被修改

**为什么这个回答出彩？**
1. ✅ 从问题出发，说明解决了什么
2. ✅ 具体命令示例
3. ✅ 提到关键设计点

---

### 问题2："如何安全地在生产环境执行数据库迁移？"

**普通回答（❌ 不出彩）：**
"在部署时运行 `sqlx migrate run` 就可以了。"

**出彩回答（✅ 推荐）：**

> **生产环境迁移需要考虑安全性、可用性和可回滚性：**
>
> 1. **迁移前检查**：
>    ```bash
>    # 预览待执行的迁移
>    sqlx migrate info
>
>    # 干运行（不实际执行）
>    sqlx migrate run --dry-run
>
>    # 备份数据库（重要！）
>    pg_dump -h prod-db -U admin mydb > backup_$(date +%Y%m%d).sql
>    ```
>
> 2. **在线迁移最佳实践**：
>    ```sql
>    -- ❌ 危险：长时间锁表
>    CREATE INDEX idx_users_email ON users(email);
>
>    -- ✅ 安全：并发创建索引（不锁表）
>    CREATE INDEX CONCURRENTLY idx_users_email ON users(email);
>
>    -- ❌ 危险：添加 NOT NULL 列锁表
>    ALTER TABLE users ADD COLUMN age INT NOT NULL DEFAULT 0;
>
>    -- ✅ 安全：分步骤
>    -- 1. 添加可空列
>    ALTER TABLE users ADD COLUMN age INT;
>    -- 2. 填充默认值
>    UPDATE users SET age = 0 WHERE age IS NULL;
>    -- 3. 添加约束
>    ALTER TABLE users ALTER COLUMN age SET NOT NULL;
>    ```
>
> 3. **部署策略**：
>    - **蓝绿部署**：新环境执行迁移，验证后切换流量
>    - **滚动部署**：迁移脚本必须向后兼容
>    - **回滚计划**：每个 up.sql 必须有对应的 down.sql
>
> 4. **CI/CD 集成**：
>    ```yaml
>    # 部署流程
>    - step: 备份数据库
>    - step: 执行迁移（失败则中止）
>    - step: 部署新版本
>    - step: 健康检查（失败则回滚迁移 + 回滚代码）
>    ```

**为什么这个回答出彩？**
1. ✅ 考虑了备份和预检
2. ✅ 提到在线迁移的技巧（CONCURRENTLY）
3. ✅ 涉及部署策略
4. ✅ 有 CI/CD 集成示例

---

## 9. 【化骨绵掌】- 10个2分钟知识卡片

### 卡片1：什么是 Migration？🎯

**一句话：** Migration 是数据库结构的版本控制，用脚本文件记录每次表结构变更。

**举例：**
```
migrations/
├── 20231210_create_users.sql     # 创建用户表
├── 20231211_add_email.sql        # 添加邮箱字段
└── 20231212_create_orders.sql    # 创建订单表
```

**应用：** 团队成员 `git pull` 后执行 `sqlx migrate run`，数据库结构自动同步。

---

### 卡片2：安装 SQLx CLI 🛠️

**一句话：** SQLx CLI 是管理迁移的命令行工具，需要先安装。

**举例：**
```bash
# 安装
cargo install sqlx-cli --features postgres

# 验证
sqlx --version

# 设置数据库
export DATABASE_URL=postgres://user:pass@localhost/mydb
```

**应用：** 这是使用 SQLx 迁移的前提，只需安装一次。

---

### 卡片3：创建迁移脚本 📝

**一句话：** `sqlx migrate add -r <name>` 创建带 up 和 down 的可逆迁移。

**举例：**
```bash
sqlx migrate add -r create_users
# 生成：
# - 20231210120000_create_users.up.sql
# - 20231210120000_create_users.down.sql
```

**应用：** `-r` 参数很重要，确保可以回滚。

---

### 卡片4：编写 up.sql 和 down.sql ✍️

**一句话：** up.sql 定义变更，down.sql 撤销变更，两者要完全对应。

**举例：**
```sql
-- up.sql
CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT);

-- down.sql
DROP TABLE users;
```

**应用：** 测试时先 run 再 revert 再 run，确保脚本正确。

---

### 卡片5：执行迁移 🚀

**一句话：** `sqlx migrate run` 执行所有待处理的迁移。

**举例：**
```bash
sqlx migrate run
# Applied 20231210120000_create_users (12.5ms)
# Applied 20231211130000_add_email (5.2ms)
```

**应用：** 部署时在应用启动前执行，或在 Rust 代码中自动执行。

---

### 卡片6：在 Rust 代码中执行迁移 🦀

**一句话：** `sqlx::migrate!()` 宏在编译时嵌入迁移，运行时执行。

**举例：**
```rust
let pool = PgPool::connect(&database_url).await?;

sqlx::migrate!("./migrations")
    .run(&pool)
    .await?;
```

**应用：** 应用启动时自动执行迁移，无需手动运行 CLI。

---

### 卡片7：查看迁移状态 📊

**一句话：** `sqlx migrate info` 显示哪些迁移已执行，哪些待执行。

**举例：**
```bash
sqlx migrate info
# 20231210120000/installed create_users
# 20231211130000/installed add_email
# 20231212140000/pending   create_orders
```

**应用：** 排查问题时先看状态，确认迁移是否正确执行。

---

### 卡片8：回滚迁移 🔄

**一句话：** `sqlx migrate revert` 回滚最近一次迁移，需要有 down.sql。

**举例：**
```bash
sqlx migrate revert
# Reverted 20231212140000_create_orders (8.3ms)

# 回滚到指定版本
sqlx migrate revert --target-version 20231210120000
```

**应用：** 发现问题时快速回滚，这就是为什么 down.sql 很重要。

---

### 卡片9：迁移的黄金法则 ⚠️

**一句话：** 已执行的迁移永不修改，需要改动就创建新迁移。

**举例：**
```bash
# ❌ 错误：修改已执行的脚本
vim migrations/20231210_create_users.sql

# ✅ 正确：创建新迁移
sqlx migrate add -r add_column_to_users
```

**应用：** 这是最容易犯的错误，记住：**迁移脚本是不可变的**。

---

### 卡片10：生产环境迁移 🏭

**一句话：** 生产迁移前备份，使用 CONCURRENTLY 避免锁表，确保可回滚。

**举例：**
```bash
# 1. 备份
pg_dump mydb > backup.sql

# 2. 预检
sqlx migrate info
sqlx migrate run --dry-run

# 3. 执行
sqlx migrate run
```

**应用：** 生产环境出问题代价很大，一定要谨慎。

---

## 10. 【一句话总结】

**Migration 是数据库结构的版本控制机制，通过 SQLx CLI 的 `migrate add/run/revert` 命令管理时间戳命名的 SQL 脚本，在 `_sqlx_migrations` 表中记录执行状态，是 Rust Web 应用团队协作和生产部署的工程化基础。**

---

## 附录

### 学习检查清单 ✅

完成以下任务，确保掌握数据库迁移：

#### 基础理解
- [ ] 能解释什么是数据库迁移
- [ ] 知道迁移解决了什么问题
- [ ] 理解 up/down 脚本的作用

#### 工具使用
- [ ] 会安装和使用 SQLx CLI
- [ ] 能创建可逆迁移（`-r` 参数）
- [ ] 会执行、回滚和查看迁移状态

#### 代码实践
- [ ] 能在 Rust 代码中执行迁移
- [ ] 知道 `sqlx::migrate!()` 宏的用法
- [ ] 能编写正确的 DDL 脚本

#### 最佳实践
- [ ] 知道不要修改已执行的迁移
- [ ] 理解生产环境迁移的注意事项
- [ ] 会使用 CONCURRENTLY 创建索引

---

### 下一步学习建议 🎯

1. **高级 DDL**：学习复杂的表结构变更（分区表、物化视图）
2. **数据迁移**：学习如何在迁移中转换数据
3. **多环境管理**：学习如何管理开发/测试/生产多环境

---

### 快速参考卡 📋

```bash
# 安装 SQLx CLI
cargo install sqlx-cli --features postgres

# 设置数据库 URL
export DATABASE_URL=postgres://user:pass@localhost/mydb

# 创建可逆迁移
sqlx migrate add -r create_users

# 执行迁移
sqlx migrate run

# 查看状态
sqlx migrate info

# 回滚迁移
sqlx migrate revert

# 创建/删除数据库
sqlx database create
sqlx database drop

# 重置（删除 + 创建 + 迁移）
sqlx database reset
```

**迁移脚本模板**：

```sql
-- up.sql
CREATE TABLE table_name (
    id SERIAL PRIMARY KEY,
    column_name TYPE CONSTRAINT
);
CREATE INDEX idx_name ON table_name(column_name);

-- down.sql
DROP INDEX IF EXISTS idx_name;
DROP TABLE IF EXISTS table_name;
```

**Rust 代码**：

```rust
sqlx::migrate!("./migrations")
    .run(&pool)
    .await?;
```

---

### 参考资源 📚

- [SQLx Migrate 文档](https://docs.rs/sqlx/latest/sqlx/migrate/index.html)
- [SQLx CLI 文档](https://github.com/launchbadge/sqlx/blob/main/sqlx-cli/README.md)
- [PostgreSQL DDL 最佳实践](https://www.postgresql.org/docs/current/ddl.html)
- [在线迁移指南](https://www.braintreepayments.com/blog/safe-operations-for-high-volume-postgresql/)

---

**版本：** v1.0
**最后更新：** 2025-12-12
**作者：** Claude Code

🎉 恭喜你完成了数据库迁移的学习！继续加油！
