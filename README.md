# 木兰低空平台 V4 前端（ContiNew Admin 5.0 / React）

配套 [mulan-backend-continew](https://github.com/Jokerboozp/mulan-backend-continew) 的前端工程，基于 **ContiNew Admin 5.0 官方前端（React 19 + Vite 8 + TypeScript + TanStack Router / Query / Table + Tailwind CSS 4 + shadcn/ui）**，已内置登录认证、动态路由菜单、RBAC 权限、多租户与系统管理页面。

---

## 技术栈

- **框架与构建**：React 19 · Vite 8 · TypeScript · pnpm
- **路由与状态**：TanStack Router · TanStack Query · Zustand
- **UI 组件**：Tailwind CSS 4 · shadcn/ui · Base UI · Lucide Icons · Recharts
- **代码质量**：Oxlint · Oxfmt · Vitest · Playwright

---

## 快速开始

### 1. 安装依赖

```powershell
pnpm install
```

### 2. 配置后端代理

默认开发代理配置见 `.env.development`：

- `VITE_APP_PORT=5173`
- `VITE_API_PREFIX=/api`
- `VITE_API_BASE_URL=http://localhost:8000`（对应 `mulan-backend-continew` 默认端口 `8000`）

### 3. 本地开发与构建

```powershell
# 启动开发服务
pnpm dev

# 类型检查与生产构建
pnpm typecheck
pnpm build
```

---

## 致谢

本项目基于开源项目 [ContiNew Admin](https://github.com/continew-org/continew-admin) 二次开发，遵循原项目开源协议（见 [LICENSE](LICENSE)）。
