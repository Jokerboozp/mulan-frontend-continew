# 木兰低空平台 V4 前端（ContiNew Admin UI v4.2.0 / Vue 3）

配套 [mulan-backend-continew](https://github.com/Jokerboozp/mulan-backend-continew)（ContiNew Admin v4.2.0 正式版）的前端工程，基于 **Vue 3 + TypeScript + Vite + Arco Design Vue**，内置登录认证、动态路由菜单、RBAC 权限、多租户与系统管理页面。

---

## 技术栈

- **框架与构建**：Vue 3 · TypeScript · Vite · pnpm
- **UI 与生态**：Arco Design Vue · Pinia · Vue Router · ECharts · Axios

---

## 快速开始

### 1. 安装依赖

```powershell
pnpm install
```

### 2. 配置后端代理

默认开发代理配置见 `.env.development`：

- `VITE_API_PREFIX='/dev-api'`
- `VITE_API_BASE_URL='http://localhost:8000'`（对应 `mulan-backend-continew` 默认端口 `8000`）
- `VITE_API_WS_URL='ws://localhost:8000'`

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

本项目基于开源项目 [ContiNew Admin UI v4.2.0](https://github.com/continew-org/continew-admin-ui/releases/tag/v4.2.0) 二次开发，遵循原项目开源协议（见 [LICENSE](LICENSE)）。
