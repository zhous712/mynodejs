# Microblog 项目 Code Wiki

## 1. 项目概述

### 1.1 项目简介
Microblog 是一个基于 Node.js 和 Express 框架构建的微博客应用，支持用户注册、登录、发布帖子和查看用户动态等核心功能。这是一个典型的 MVC 架构 Web 应用，使用 MongoDB 作为数据存储。

### 1.2 核心功能
- 用户注册与身份验证
- 用户登录/登出
- 发布微博帖子
- 查看所有用户动态
- 查看特定用户的动态
- 会话管理（30天有效期）

---

## 2. 项目架构

### 2.1 技术架构
Microblog 采用经典的 **MVC (Model-View-Controller)** 架构模式：

```
┌─────────────────────────────────────────────────┐
│                   用户浏览器                       │
└──────────────────┬──────────────────────────────┘
                   │ HTTP 请求
                   ▼
┌─────────────────────────────────────────────────┐
│              Express Web 服务器                    │
│  ┌───────────────────────────────────────────┐  │
│  │         Router (路由层)                    │  │
│  └──────────────────┬────────────────────────┘  │
│                     ▼                             │
│  ┌───────────────────────────────────────────┐  │
│  │       Controllers (控制层 - routes/)      │  │
│  └──────────────────┬────────────────────────┘  │
│                     ▼                             │
│  ┌───────────────────────────────────────────┐  │
│  │       Models (数据模型层 - models/)        │  │
│  └──────────────────┬────────────────────────┘  │
│                     ▼                             │
│  ┌───────────────────────────────────────────┐  │
│  │       MongoDB 数据库                        │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

### 2.2 目录结构

```
microblog/
├── bin/                     # 启动脚本
│   └── www                  # Express 应用启动入口
├── models/                  # 数据模型层
│   ├── db.js               # MongoDB 数据库连接
│   ├── user.js             # 用户数据模型
│   └── post.js             # 帖子数据模型
├── public/                  # 静态资源
│   ├── img/                # 图片资源
│   ├── javascripts/        # JavaScript 脚本
│   └── stylesheets/        # CSS 样式文件
├── routes/                  # 路由层
│   ├── index.js            # 主路由文件（核心业务逻辑）
│   └── users.js            # 用户相关路由
├── views/                   # 视图模板
│   ├── error.ejs           # 错误页面
│   ├── index.ejs           # 首页
│   ├── layout.ejs          # 布局模板
│   ├── login.ejs           # 登录页面
│   ├── reg.ejs             # 注册页面
│   ├── say.ejs             # 发布页面
│   ├── user.ejs            # 用户页面
│   └── ...                 # 其他视图文件
├── app.js                   # Express 应用主文件
├── settings.js              # 应用配置文件
├── package.json             # 项目依赖配置
├── access.log               # 访问日志
└── error.log                # 错误日志
```

---

## 3. 核心模块说明

### 3.1 配置模块 - settings.js

**文件路径**: [settings.js](file:///workspace/microblog/settings.js)

**职责**: 存储应用的全局配置信息

**配置项**:
```javascript
{
  cookieSecret: 'microblogzhous',  // Cookie 加密密钥
  db: 'microblog',                  // 数据库名称
  host: 'localhost',                // 数据库主机
  port: 27017                       // 数据库端口
}
```

---

### 3.2 数据库连接模块 - db.js

**文件路径**: [db.js](file:///workspace/microblog/models/db.js)

**职责**: 建立并导出 MongoDB 数据库连接实例

**关键代码**:
```javascript
var settings = require('../settings');
var Db = require('mongodb').Db;
var Server = require('mongodb').Server;

module.exports = new Db(settings.db, new Server(settings.host, settings.port, {}));
```

---

### 3.3 用户模型 - user.js

**文件路径**: [user.js](file:///workspace/microblog/models/user.js)

**职责**: 处理用户相关的数据操作

**构造函数**:
```javascript
function User(user) {
  this.name = user.name;        // 用户名
  this.password = user.password; // 密码（MD5加密）
}
```

**主要方法**:

#### User.prototype.save(callback)
- **功能**: 将用户信息保存到数据库
- **参数**: 
  - `callback`: 回调函数 (err, user)
- **特点**: 
  - 自动为 `name` 字段创建唯一索引
  - 使用 MongoDB 的 `insert` 操作

#### User.get(username, callback)
- **功能**: 根据用户名查找用户
- **参数**:
  - `username`: 要查找的用户名
  - `callback`: 回调函数 (err, user)
- **返回值**: 返回 User 实例或 null

---

### 3.4 帖子模型 - post.js

**文件路径**: [post.js](file:///workspace/microblog/models/post.js)

**职责**: 处理微博帖子相关的数据操作

**构造函数**:
```javascript
function Post(username, post, time) {
  this.user = username;  // 发布者用户名
  this.post = post;      // 帖子内容
  this.time = time || new Date(); // 发布时间
}
```

**主要方法**:

#### Post.prototype.save(callback)
- **功能**: 将帖子保存到数据库
- **参数**:
  - `callback`: 回调函数 (err, post)

#### Post.get(username, callback)
- **功能**: 获取帖子列表
- **参数**:
  - `username`: 用户名（为 null 时获取所有帖子）
  - `callback`: 回调函数 (err, posts)
- **特点**:
  - 按时间倒序排列
  - 最多返回 9 条记录
  - 支持按用户筛选

---

### 3.5 主路由模块 - index.js

**文件路径**: [index.js](file:///workspace/microblog/routes/index.js)

**职责**: 处理所有 HTTP 请求路由和业务逻辑

**路由表**:

| 方法 | 路径 | 功能 | 认证要求 |
|------|------|------|----------|
| GET | / | 首页，显示所有帖子 | 否 |
| GET | /u/:user | 查看用户主页及帖子 | 否 |
| POST | /post | 发布新帖子 | 是 |
| GET | /reg | 显示注册页面 | 未登录 |
| POST | /reg | 处理用户注册 | 未登录 |
| GET | /login | 显示登录页面 | 未登录 |
| POST | /login | 处理用户登录 | 未登录 |
| GET | /logout | 用户登出 | 是 |
| GET | /hello | 测试路由 | 否 |
| GET | /list | 列表测试页面 | 否 |
| GET | /helper | Helper 测试页面 | 否 |

**中间件函数**:

#### checkLogin(req, res, next)
- **功能**: 检查用户是否已登录
- **用途**: 保护需要认证的路由

#### checkNotLogin(req, res, next)
- **功能**: 检查用户是否未登录
- **用途**: 防止已登录用户访问注册/登录页面

**安全特性**:
- 密码使用 MD5 加密存储
- 用户输入验证（非空检查）
- 两次密码一致性校验

---

### 3.6 应用主文件 - app.js

**文件路径**: [app.js](file:///workspace/microblog/app.js)

**职责**: Express 应用的主配置文件

**主要配置**:

1. **视图引擎**: EJS
2. **中间件**:
   - `morgan`: HTTP 请求日志
   - `body-parser`: 请求体解析
   - `cookie-parser`: Cookie 解析
   - `express-session`: 会话管理
   - `connect-mongo`: 会话存储（MongoDB）
   - `connect-flash`: 闪存消息
   - `express-partials`: 布局支持

3. **会话配置**:
   - Cookie 有效期: 30 天
   - 存储: MongoDB
   - 密钥: settings.cookieSecret

4. **日志**:
   - 访问日志: access.log
   - 错误日志: error.log

5. **监听端口**: 3000

---

## 4. 依赖关系

### 4.1 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Node.js | - | 运行环境 |
| Express | ~4.13.1 | Web 框架 |
| MongoDB | ^2.1.3 | 数据库 |
| EJS | - | 模板引擎 |
| Jade | ~1.11.0 | 备用模板引擎 |

### 4.2 核心依赖

**package.json 依赖**:
```json
{
  "body-parser": "~1.13.2",        // 请求体解析
  "connect-mongo": ">=0.1.7",       // MongoDB 会话存储
  "cookie-parser": "~1.3.5",        // Cookie 解析
  "debug": "~2.2.0",                 // 调试工具
  "express": "~4.13.1",             // Web 框架
  "jade": "~1.11.0",                // 模板引擎
  "mongodb": "^2.1.3",              // MongoDB 驱动
  "morgan": "~1.6.1",               // HTTP 日志
  "serve-favicon": "~2.3.0"         // Favicon 服务
}
```

### 4.3 模块依赖图

```
app.js
├── settings.js
├── routes/index.js
│   ├── models/user.js
│   │   └── models/db.js
│   └── models/post.js
│       └── models/db.js
└── routes/users.js
```

---

## 5. 数据库设计

### 5.1 数据库结构

**数据库名称**: microblog

**集合 (Collections)**:

#### 1. users 集合
存储用户信息

| 字段 | 类型 | 说明 | 索引 |
|------|------|------|------|
| _id | ObjectId | 自动生成的主键 | 主键 |
| name | String | 用户名 | 唯一索引 |
| password | String | MD5 加密后的密码 | - |

#### 2. posts 集合
存储微博帖子

| 字段 | 类型 | 说明 |
|------|------|------|
| _id | ObjectId | 自动生成的主键 |
| user | String | 发布者用户名 |
| post | String | 帖子内容 |
| time | Date | 发布时间 |

#### 3. sessions 集合
由 connect-mongo 自动创建，存储会话信息

---

## 6. 项目运行方式

### 6.1 环境要求

- Node.js
- MongoDB (运行在 localhost:27017)

### 6.2 安装步骤

1. **克隆/进入项目目录**:
```bash
cd /workspace/microblog
```

2. **安装依赖**:
```bash
npm install
```

3. **启动 MongoDB 服务** (如未运行):
```bash
mongod
```

4. **启动应用**:
```bash
npm start
# 或直接
node app.js
```

### 6.3 访问应用

应用启动后，在浏览器中访问:
```
http://localhost:3000
```

### 6.4 开发模式

应用默认运行在开发模式，错误页面会显示堆栈信息。

设置生产模式:
```bash
NODE_ENV=production node app.js
```

---

## 7. 工作流程示例

### 7.1 用户注册流程

1. 用户访问 `/reg`
2. 填写用户名和密码
3. 提交表单到 POST `/reg`
4. 服务器验证:
   - 非空检查
   - 密码一致性
   - 用户名唯一性
5. 密码 MD5 加密
6. 保存到数据库
7. 设置 session
8. 重定向到首页

### 7.2 发布帖子流程

1. 用户登录后访问首页
2. 填写帖子内容
3. 提交到 POST `/post`
4. 验证用户已登录
5. 创建 Post 对象
6. 保存到数据库
7. 重定向到用户主页

---

## 8. 安全考虑

### 8.1 现有安全措施

- **密码加密**: 使用 MD5 哈希存储密码
- **会话管理**: 30天有效期，MongoDB 存储
- **输入验证**: 非空检查
- **路由保护**: checkLogin/checkNotLogin 中间件

### 8.2 改进建议

- 使用更安全的哈希算法（bcrypt）替代 MD5
- 添加 CSRF 保护
- 实施 XSS 防护
- 添加请求频率限制
- 实施 HTTPS

---

## 9. 维护与扩展

### 9.1 日志文件

- **access.log**: HTTP 访问日志
- **error.log**: 错误日志

### 9.2 配置修改

修改 [settings.js](file:///workspace/microblog/settings.js) 来更改:
- 数据库连接信息
- Cookie 密钥

### 9.3 扩展建议

- 添加帖子删除功能
- 实现用户关注系统
- 添加评论功能
- 支持图片上传
- 实现搜索功能
- 添加分页功能

---

## 10. 关键文件速查

| 文件 | 说明 |
|------|------|
| [app.js](file:///workspace/microblog/app.js) | Express 应用主文件 |
| [settings.js](file:///workspace/microblog/settings.js) | 配置文件 |
| [routes/index.js](file:///workspace/microblog/routes/index.js) | 核心路由和业务逻辑 |
| [models/user.js](file:///workspace/microblog/models/user.js) | 用户数据模型 |
| [models/post.js](file:///workspace/microblog/models/post.js) | 帖子数据模型 |
| [models/db.js](file:///workspace/microblog/models/db.js) | 数据库连接 |
