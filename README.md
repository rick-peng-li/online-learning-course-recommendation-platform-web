<!-- 项目 Git 地址：https://github.com/Vayu-143/online-learning-course-recommendation-platform -->

# 在线学习课程推荐平台 Web 端

这是一个基于 MERN 思路实现的在线学习课程推荐平台，包含前端页面、后端接口以及 MongoDB 数据持久化能力。项目面向学习平台场景，支持用户注册登录、课程浏览、课程报名、学习进度追踪、个性化推荐、个人中心以及后台管理等核心能力。

## 项目简介

项目由 `client` 前端应用和 `server` 后端服务组成：

- 前端提供学习平台界面与交互流程
- 后端提供认证、课程、报名、进度、推荐、仪表盘等 REST API
- 数据层使用 MongoDB + Mongoose 管理用户、课程、报名和学习进度
- 系统同时覆盖普通学员和管理员两类使用场景

## 核心功能

### 学员端

- 用户注册与登录
- 课程列表浏览与详情查看
- 课程搜索与分类筛选
- 课程报名与已报名课程查看
- 学习进度追踪
- 课程完成度统计
- 个性化课程推荐
- 个人中心信息展示
- 深色 / 浅色模式切换
- 证书 PDF 生成

### 管理端

- 平台统计面板
- 课程新增与删除
- 学员数据查看
- 报名数据查看
- 平台运营数据展示

## 架构说明

整体采用前后端分离架构：

```text
React + Vite 前端
        │
        ▼
Express REST API
        │
        ▼
MongoDB + Mongoose
```

### 前端职责

- 使用 React 构建单页应用
- 使用 React Router 管理页面路由
- 使用 Axios 请求后端接口
- 使用 Recharts 展示学习数据统计
- 使用 jsPDF 生成学习证书

### 后端职责

- 使用 Express 提供 REST 风格接口
- 使用 JWT 进行身份认证
- 使用 bcryptjs 处理密码加密
- 使用 Mongoose 管理数据库模型与数据访问
- 按路由、控制器、模型拆分模块，便于维护

## 技术栈

### 前端

- React 19
- Vite 8
- React Router DOM 7
- Axios
- Recharts
- jsPDF
- ESLint

### 后端

- Node.js
- Express
- Mongoose
- JWT
- bcryptjs
- dotenv
- cors
- nodemon

### 数据库

- MongoDB Atlas / MongoDB

## 项目结构

```text
online-learning-course-recommendation-platform-web/
├─ client/                  前端项目
│  ├─ public/
│  ├─ src/
│  │  ├─ components/        公共组件
│  │  ├─ pages/             页面模块
│  │  ├─ services/          接口封装
│  │  ├─ App.jsx            路由入口
│  │  └─ main.jsx           应用入口
│  └─ package.json
├─ server/                  后端项目
│  ├─ config/               数据库配置
│  ├─ controllers/          控制器
│  ├─ middleware/           中间件
│  ├─ models/               数据模型
│  ├─ routes/               路由定义
│  ├─ server.js             服务入口
│  └─ package.json
├─ docs/screenshots/        项目截图
├─ .gitignore
└─ README.md
```

## 主要页面与模块

- 登录页：用户登录系统
- 注册页：新用户注册
- Dashboard：展示学习统计与推荐信息
- Courses：展示课程列表、分类和搜索能力
- Course Details：展示单课程详情与学习内容
- Enrolled Courses：展示已报名课程
- Progress：展示学习进度和图表信息
- Profile：展示个人信息与学习概览
- Admin：展示后台管理与平台统计

## 接口模块

后端当前主要接口模块包括：

- `/api/auth`：注册、登录
- `/api/courses`：课程列表、课程详情、课程管理
- `/api/enrollments`：报名、已报课程、进度更新
- `/api/recommendations`：推荐课程
- `/api/dashboard`：仪表盘统计
- `/api/profile`：个人资料
- `/api/admin`：后台管理统计

## 启动方式

### 1. 克隆项目

```bash
git clone https://github.com/Vayu-143/online-learning-course-recommendation-platform.git
```

克隆完成后，进入你本地实际生成的项目目录即可。

### 2. 启动后端

进入后端目录并安装依赖：

```bash
cd server
npm install
```

在 `server` 目录下创建 `.env` 文件：

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

启动开发环境：

```bash
npm run dev
```

生产启动：

```bash
npm start
```

### 3. 启动前端

打开新的终端，进入前端目录并安装依赖：

```bash
cd client
npm install
```

启动开发环境：

```bash
npm run dev
```

默认情况下，Vite 会输出本地访问地址，通常为：

```text
http://localhost:5173
```

### 4. 构建前端

```bash
cd client
npm run build
```

## 本地联调说明

当前前端接口地址定义在 `client/src/services/api.js`，默认指向已部署的线上后端：

```text
https://online-learning-course-recommendation-r7wl.onrender.com/api
```

如果你希望前端连接本地后端进行联调，需要将该地址改为本地服务地址，例如：

```text
http://localhost:5000/api
```

## 环境变量说明

后端运行至少需要以下变量：

| 变量名 | 说明 |
| --- | --- |
| `PORT` | 后端服务端口 |
| `MONGO_URI` | MongoDB 连接字符串 |
| `JWT_SECRET` | JWT 签名密钥 |

## 页面截图

### Dashboard

![Dashboard](docs/screenshots/dashboard.png)

### Courses

![Courses](docs/screenshots/courses.png)

### Progress

![Progress](docs/screenshots/progress.png)

### Admin

![Admin](docs/screenshots/admin.png)

## 适用场景

这个项目适合用于：

- MERN 全栈课程设计或毕业设计参考
- 在线教育平台原型开发
- React + Express 前后端分离练习
- MongoDB 数据建模与接口设计练习
- 学习推荐、进度追踪和后台管理功能演示

## 当前实现特点

- 功能模块划分清晰，便于二次开发
- 前后端目录独立，适合分模块维护
- 接口覆盖认证、课程、进度、推荐与后台管理
- 页面结构完整，具备典型学习平台业务闭环

## 后续可扩展方向

- 引入角色权限细分
- 增加视频播放与课时管理
- 增加题库、测验与作业系统
- 支持课程评价与评论
- 支持支付、订单与订阅能力
- 将接口地址改造成环境变量配置
- 增加自动化测试与 CI/CD 流程
