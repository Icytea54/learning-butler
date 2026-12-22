# 学习管家（Learning Butler）

面向学生、教师与管理员的学习日程、课程作业与学习过程管理前端。

> 本仓库包含前端 UI 与本地演示模式；真实后端、数据库和文件存储服务不包含在内。

## 功能概览

- **学生端**：学习日程与成果、班级课程作业、我的课程（学习工作台）、学习任务、番茄钟。
- **教师端**：课程与作业管理、课程资料、教师动态。
- **管理员端**：平台总览、用户管理、课程管理、资源管理与课程审核。
- **本地演示**：选择学生、教师或管理员身份即可进入，无需账号或后端。

> 演示模式仅用于界面展示，不代表真实认证或真实数据；演示数据在刷新页面后恢复初始状态。

## 技术栈

React 19 · TypeScript · Vite 7 · React Router · Tailwind CSS · Radix UI · TipTap · ECharts / Recharts · Jest

## 本地运行

环境要求：Windows、Node.js 22 或更高版本、npm 10 或更高版本。

```powershell
npm ci
Copy-Item demo.env.example .env.local
npm run dev
```

打开 <http://localhost:5173>，选择身份后点击“进入演示”。

如果解压后的目录中已经存在 `.env.local`，可以跳过复制命令。

## 环境变量

| 变量                | 示例                    | 说明                              |
| ------------------- | ----------------------- | --------------------------------- |
| `VITE_DEMO_MODE`    | `true`                  | 是否启用无需后端的本地演示模式    |
| `VITE_API_BASE_URL` | `http://localhost:8081` | 关闭演示模式后使用的后端 API 地址 |

启用本地演示只需要 `.env.local` 中包含：

```dotenv
VITE_DEMO_MODE=true
```

连接真实后端时，需要先将 `VITE_DEMO_MODE` 改为 `false`，再配置 `VITE_API_BASE_URL`。本仓库不包含该后端服务，运行前需要另行准备对应接口。

请勿将 `.env.local`、`.env`、密码、访问令牌等私密配置提交到仓库。

## 常用命令

| 命令                 | 作用                               |
| -------------------- | ---------------------------------- |
| `npm run dev`        | 启动本地开发服务器，默认端口 5173  |
| `npm run build`      | 构建生产版本，输出到 `dist/client` |
| `npm test`           | 运行 Jest 单元测试                 |
| `npm run type:check` | TypeScript 类型检查                |
| `npm run lint`       | 运行代码检查                       |

当前仓库包含 1 个 Jest 测试文件、4 个演示适配器测试用例。脚本按 Windows 命令格式编写，其他系统需要调整环境变量写法。

## 项目结构

```text
.
├─ client/                 # 页面、组件、样式、API 封装与演示适配器
│  └─ src/
│     ├─ api/              # 接口请求与本地演示数据适配
│     ├─ components/       # 通用组件与业务组件
│     ├─ pages/            # 学生、教师、管理员页面
│     └─ lib/              # 会话等工具
├─ shared/                 # 前后端共享的 TypeScript 接口类型
├─ public/                 # 图片等静态资源
├─ scripts/                # lint 等辅助脚本
├─ test/unit/              # 单元测试
├─ demo.env.example        # 演示环境变量示例
├─ package.json
└─ vite.config.ts
```

## 说明

- 本项目为课程作业的前端实现，界面中的演示数据由前端适配层提供。
- 正式账号登录、后端接口、数据库、文件存储和部署配置需要真实后端支持。
- 使用到的开源库及素材遵循各自原有的许可协议。
