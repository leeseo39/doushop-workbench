---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: c69970546580a89ae98ec0e846430743_2bbea8b58cb011f19986525400287e28
    ReservedCode1: nx2so++d7Wn1eSwSgkC3YYcAVJ1xqXRAvhm1/34KZ85yYiSa65dF/07THzvPF6LHboJmVwZqCYL88Ik3E777h261i0IyEBPccArhS0oR8HVBhUU0AAvfQtF/UETbSZtmrg3hkj9sHyDDcM6JWUjk+SAzgeyaIKuOZromNgJYutIVJhKT7T6cthJsRoc=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: c69970546580a89ae98ec0e846430743_2bbea8b58cb011f19986525400287e28
    ReservedCode2: nx2so++d7Wn1eSwSgkC3YYcAVJ1xqXRAvhm1/34KZ85yYiSa65dF/07THzvPF6LHboJmVwZqCYL88Ik3E777h261i0IyEBPccArhS0oR8HVBhUU0AAvfQtF/UETbSZtmrg3hkj9sHyDDcM6JWUjk+SAzgeyaIKuOZromNgJYutIVJhKT7T6cthJsRoc=
---

# DouShop Workbench — 叁玖·抖店一体化运营工作台

> ⚠️ **当前状态：未完成全链路测试**。核心模块（OAuth 鉴权、数据同步、Dashboard 面板、商品/订单管理）已完成开发，但端到端全链路集成测试尚未执行。在真实店铺数据环境中的稳定性待验证。

将**抖音创作者后台**（内容数据）与**抖店商家后台**（电商数据）整合为一个 PC Web 工作台，实现多店铺、多账号、内容与电商数据的全链路归因分析。

## 技术栈

| 层 | 技术 | 说明 |
|---|------|------|
| **包管理** | pnpm 9 + Turborepo 2 | Monorepo 工作空间 + 任务编排 |
| **前端框架** | React 19 + Vite 6 | SPA 管理后台 |
| **UI 框架** | shadcn/ui + Tailwind CSS 3 | 可定制组件库 |
| **图表** | Recharts | 数据可视化 |
| **状态管理** | TanStack Query + Zustand | 服务端缓存 + 客户端状态 |
| **后端框架** | Fastify 5 | 高性能 API 服务器 |
| **ORM** | Drizzle ORM | 类型安全数据库访问 |
| **数据库** | PostgreSQL 16 + Redis 7 | 主数据存储 + 缓存 |
| **任务队列** | setInterval 定时器（BullMQ 计划中） | 定时数据同步 |
| **类型共享** | TypeScript + shared-types | 前后端类型同步 |
| **部署** | Docker Compose（计划 Caddy HTTPS） | 一键部署（反向代理计划中） |

## 快速开始

### 前置要求

- Node.js >= 20
- pnpm >= 9
- Docker Desktop
- PostgreSQL 16（或通过 Docker Compose 启动）

### 安装与启动

```bash
# 1. 安装依赖
pnpm install

# 2. 启动基础设施（PostgreSQL + Redis）
docker compose up -d

# 3. 数据库迁移
pnpm db:migrate

# 4. 启动开发环境（前端 :5173 + 后端 :3001）
pnpm dev
```

### 环境变量配置

```bash
cp .env.example .env
```

编辑 `.env`，填入抖店 AppKey/AppSecret 和抖音 ClientKey/ClientSecret。

## 项目结构

```
douyin-shop-workbench/
├── apps/
│   ├── web/                          # React 前端
│   │   └── src/
│   │       ├── app/                  # 路由 + 全局 Provider
│   │       ├── components/           # 通用组件（UI + Dashboard + 布局）
│   │       ├── features/             # 功能模块（auth / dashboard / content / commerce / analytics / settings）
│   │       ├── hooks/                # 通用 Hooks
│   │       ├── lib/                  # API 客户端 + 工具函数
│   │       └── styles/               # 全局样式
│   └── server/                       # Fastify 后端
│       └── src/
│           ├── adapters/             # Platform Adapter Layer（核心）
│           │   ├── base.ts           # 抽象基类（含超时+重试）
│           │   ├── douyin.ts         # 抖音适配器（OAuth/视频/直播/粉丝）
│           │   ├── doudian.ts        # 抖店适配器（签名/商品/订单/售后）
│           │   └── index.ts          # 统一导出
│           ├── modules/              # 业务模块（auth/shop/oauth/douyin/doudian/analytics/dashboard/settings）
│           ├── db/                   # Drizzle ORM Schema + Migrations
│           ├── jobs/                 # 定时同步任务（daily-sync，setInterval 调度）
│           ├── plugins/              # Fastify 插件（CORS / JWT鉴权 / RateLimit）
│           └── lib/                  # 工具库（token-crypto / verify-shop / adapter-factory / redis）
├── packages/
│   ├── shared-types/                 # 前后端共享类型（API 接口 / 数据模型 / 枚举）
│   ├── ui/                           # 共享 UI 组件（Button / Card）
│   └── config-eslint/                # ESLint 规则配置
├── docker-compose.yml                # PostgreSQL + Redis（应用容器计划中）
├── turbo.json                        # Turborepo 配置
├── pnpm-workspace.yaml
└── .env.example
```

## 架构决策记录（ADR）

### ADR-001：Platform Adapter 模式而非直接调用 API

**背景**：需要同时对接抖音开放平台（OAuth 2.0）和抖店开放平台（AppKey + HMAC-SHA256 签名），两套鉴权体系、数据格式、分页策略完全不同。

**决策**：引入 Platform Adapter 抽象层。定义 `BaseAdapter` 抽象类（`sign()` / `request()` / `refreshToken()`），由 `DouyinAdapter` 和 `DoudianAdapter` 分别实现。

**理由**：
- 隔离 API 变更：平台 API 升级只改对应 Adapter，不影响业务层
- 统一分页：Adapter 内部封装 cursor/page_no 差异，对上层暴露统一的 `{ data, hasMore, cursor }`
- 参考 qihang-erp 和 mcp-cn-commerce 的成熟实践

**替代方案被拒**：直接在 Service 层调用 API — 会导致鉴权逻辑散落、平台 API 变更时修改面大。

---

### ADR-002：JSONB 存储指标于实体表而非统一快照表

**背景**：抖店和抖音的数据指标维度频繁变化，需要灵活的数据模型。

**决策**：在各实体表（`videos` / `live_rooms` / `fan_profiles` 等）使用 PostgreSQL JSONB `metrics` 字段存储指标数据，配合 GIN 索引加速查询。

**理由**：
- 无需 DDL 变更：新指标写入 JSONB 无需 ALTER TABLE
- GIN 索引支持高效查询：已在 `videos.metrics`、`live_rooms.metrics`、`fan_profiles` JSONB 字段建立 GIN 索引
- 数据与实体紧耦合，查询无需 JOIN 快照表

**替代方案被拒**：`data_snapshots` 统一快照表 — 增加 JOIN 复杂度，当前数据规模不需要额外的快照抽象层。

---

### ADR-003：pnpm + Turborepo Monorepo 而非多仓库

**背景**：项目包含前端（React）、后端（Fastify）、共享类型三个独立包，需要统一的依赖管理和构建编排。

**决策**：采用 pnpm workspace + Turborepo 2 的 Monorepo 方案。

**理由**：
- `packages/shared-types` 前后端共享，改一处自动同步，避免版本不匹配
- `pnpm catalogs` 统一版本管理，杜绝依赖版本漂移
- Turborepo 并行构建 + 缓存，CI 时间短
- 一个人维护三个包，单仓库心智负担最低

**替代方案被拒**：多仓库 — 共享类型需要发包/安装，流程繁琐，不适合 1-3 人团队。

## License

MIT
*（内容由AI生成，仅供参考）*
