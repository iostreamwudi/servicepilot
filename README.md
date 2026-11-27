# ServicePilot

**面向企业客服团队的 AI 客服与工单协同原型。** ServicePilot 把消费者咨询、知识检索、只读业务查询和人工接管接入同一个客服工作台。客服可以沿会话查看引用的知识、处理记录和关联工单。

[快速开始](#快速开始) · [可体验功能](#可体验功能) · [核心业务流程](#核心业务流程) · [系统架构](#系统架构) · [项目文档](#项目文档)

> 当前版本用于本地体验、流程验证和技术评估。演示数据仅供测试，请勿用于处理真实客户数据或生产业务。

## 快速开始

需要 Node.js **22.13.0 或更高版本**和 npm。用锁文件安装依赖后构建应用。

```bash
git clone https://github.com/iostreamwudi/servicepilot.git
cd servicepilot
npm ci
npm run build
```

### 本地启动

当前仓库的 [0027](drizzle/0027_low_rictor.sql) 和 [0029](drizzle/0029_knowledge_owner_scope.sql) 重复添加同一列，全新 D1 直接迁移会报 `duplicate column name: owner_user_id`。启动命令会核对两份 SQL 完全一致，在 Git 忽略的 `.wrangler/` 中制作迁移副本，再将副本中的 0029 改为空操作。

```bash
mkdir -p .wrangler/local-migrations
cmp drizzle/0027_low_rictor.sql drizzle/0029_knowledge_owner_scope.sql &&
  cp drizzle/*.sql .wrangler/local-migrations/ &&
  printf 'SELECT 1;\n' > .wrangler/local-migrations/0029_knowledge_owner_scope.sql &&
  node -e '
    const fs = require("node:fs");
    const config = JSON.parse(fs.readFileSync("deploy/wrangler.vps.jsonc", "utf8"));
    config.d1_databases[0].migrations_dir = "./local-migrations";
    fs.writeFileSync(".wrangler/local-migrations.json", JSON.stringify(config));
  ' &&
  npx wrangler d1 migrations apply servicepilot-vps --local \
    --config .wrangler/local-migrations.json --persist-to .wrangler/servicepilot &&
  npx wrangler dev --config deploy/wrangler.vps.jsonc \
    --ip 127.0.0.1 --port 3000 --persist-to .wrangler/servicepilot
```

打开 [http://127.0.0.1:3000](http://127.0.0.1:3000)，保留默认邮箱，依次选择 **继续 → 青屿商城 → 客服工作台**。右上角的 **体验用户端** 可切换到消费者视角。普通本地访问会初始化一个空工作区，预置会话、工单和知识由测试租户载入。

真实模型回复需要 OpenAI 兼容网关的 `LLM_BASE_URL`、`LLM_MODEL` 和 `LLM_API_KEY`。如需启用，按 [`.env.example`](.env.example) 配置 Git 已忽略的 `.env.local`，并在 `wrangler dev` 命令末尾加上 `--env-file .env.local`。嵌入模型通过 `EMBEDDING_MODEL` 配置。未配置模型时仍可浏览工作台，依赖模型生成的请求可能返回 HTTP 503。

### 容器演示

示例 Nginx 会将请求送入测试租户，首次打开页面时由 `POST /api/bootstrap` 加载演示数据。示例按 Linux 自托管环境配置，需要 Docker 与 Docker Compose。安装和构建完成后，在仓库根目录构建镜像并启动服务。

```bash
mkdir -p deploy/secrets
touch deploy/secrets/.dev.vars
docker compose -f deploy/docker-compose.yml build app

# 首次使用空数据卷时执行，临时容器内用空操作代替重复的 0029。
docker compose -f deploy/docker-compose.yml run --rm --no-deps --entrypoint sh app -c '
  cmp drizzle/0027_low_rictor.sql drizzle/0029_knowledge_owner_scope.sql &&
  printf "SELECT 1;\n" > drizzle/0029_knowledge_owner_scope.sql &&
  wrangler d1 migrations apply servicepilot-vps --local \
    --config deploy/wrangler.vps.jsonc --persist-to /data
'

docker compose -f deploy/docker-compose.yml up -d
docker compose -f deploy/docker-compose.yml ps
```

容器就绪后打开 [http://localhost](http://localhost)。镜像使用构建产物 `dist/`，启动时应用数据库迁移，D1 数据保存在独立卷中。模型密钥可放入 Git 已忽略的 `deploy/secrets/.dev.vars`。Nginx 配置使用演示身份，供受控演示环境使用。部署配置见 [`deploy/`](deploy/)。

## 可体验功能

| 入口 | 当前能力 |
| --- | --- |
| **客服工作台** | 查看一线队列、待接管会话、工单和 SLA 概况。 |
| **会话中心** | 查看消息和知识引用，接管、回复、添加内部备注、创建工单、结案和重新打开。 |
| **工单管理** | 跟进优先级、负责人、状态和 SLA，使用保存视图及导出入口。部分操作受角色限制。 |
| **知识库** | 一线客服搜索和引用生效知识。治理接口及相应角色覆盖版本、审核发布、来源和反馈。 |
| **体验用户端** | 用演示身份发起咨询，观察 Agent 回复、追问或转人工，并跟踪工作台中的会话。 |

## 核心业务流程

![核心业务流程。消费者提问后，系统结合会话上下文识别意图、检索生效知识，再进行工具判断与回复审查。随后回复或追问，或转交客服处理会话与工单。](docs/images/servicepilot-flow.svg)

典型业务咨询会沿会话上下文识别意图，从生效知识中选出依据。查询某笔退款的实时状态时，Agent 先校验订单号，再调用只读工具读取订单和退款记录。缺少订单号时会追问，查询失败时转人工。涉及状态、时效和承诺的关键声明会经过回复审查。

需要人工处理时，已持久化的会话会进入待接管状态，没有开放工单时会创建工单。客服可以继续回复、推进工单并记录结案结果。日常问候可跳过业务知识检索。实现见 [Agent 回复路由](app/api/agent/respond/route.ts)和[只读工具决策](lib/tool-decision.ts)。

## 系统架构

![系统架构。客服工作台和体验用户端共用 React / Vinext，经 App Router API 进入客服业务或 Agent 编排。两者都访问 D1 / SQLite，Agent 还会调用模型网关。](docs/images/servicepilot-architecture.svg)

箭头表示请求或调用方向。两个入口共用 React 19 / Vinext 前端，经 App Router API 进入客服业务或 Agent 编排。两条路径均通过 Drizzle 访问 Workers 的 D1 绑定。Agent 将会话与证据上下文交给 OpenAI 兼容网关生成回复，并通过嵌入模型完成向量检索。只读退款工具查询 D1 中的订单与退款表。

D1 保存组织与成员、会话与消息、工单、知识版本、Agent 运行、向量索引、影子运行、复核及审计数据。Web 构建采用 Vite 8，本地 Worker 由 Wrangler 运行。源码入口见 [`app/api/`](app/api/)、[`lib/`](lib/)、[`db/schema.ts`](db/schema.ts) 和 [`worker/index.ts`](worker/index.ts)。

### 默认检索与评测

- **知识数据。** 仓库的 1,533 条种子资料包含 25 条 `active` 业务知识、1,008 条政府及监管来源切片和 500 条生成式候选。后两类默认待复核。业务知识覆盖退款售后、破损质量、物流改址和发票服务。
- **默认回答。** `/api/agent/respond` 默认使用 Step 9.9，以当前业务域的生效知识建立关键词检索基线。受约束混合检索的候选可参与选源，候选不可用时回退该基线。
- **隔离验证。** 检索 V2、查询改写、纠正检索和 `qwen3-rerank` 通过显式实验策略进入。异步影子观测与人工复核用于比较候选和记录差异，策略切换需要另行决定。
- **离线评测。** 仓库提供冻结评测集、真实模型回归脚本和 CSDS 覆盖分析。结果应结合数据集、评分口径、模型版本和运行时间解读。相关记录见 [评测基线](docs/EVALUATION_BASELINE.md)、[数据集说明](docs/DATASET_CARD.md)和[知识覆盖差距分析](docs/CSDS_KB_COVERAGE_GAP_ANALYSIS.md)。

### API 与开发命令

| 接口 | 用途 |
| --- | --- |
| `POST /api/bootstrap` | 初始化工作区，测试租户额外加载演示数据。 |
| `/api/workbench`、`/api/conversations` | 工作台、会话队列、详情与消息处理。 |
| `/api/tickets`、`/api/ticket-views` | 工单、导出及保存视图。 |
| `/api/knowledge` | 知识检索、版本与治理操作。 |
| `/api/agent/respond`、`/api/agent/runs`、`/api/health/agent` | Agent 回复、运行记录及网关健康检查。 |
| `/api/tools/order-refund` | 只读订单退款状态查询。 |
| `/api/evaluations`、`/api/retrieval/shadows`、`/api/audit` | 评测、影子检索与审计记录。 |

`npm run dev` 启动 Vinext 开发服务器，其本地 D1 需要单独应用迁移。上面的 Wrangler 步骤使用另一套显式指定的本地状态。常用命令还包括 `npm test`（构建后运行测试）、`npm run lint` 和 `npm run db:generate`。

## 项目文档

| 文档 | 内容 |
| --- | --- |
| [产品蓝图](docs/PRODUCT_BLUEPRINT.md) · [产品需求文档](docs/ServicePilot_PRD_v1.0.docx) | 产品定位、角色、业务闭环和需求基线。 |
| [系统架构设计](docs/SYSTEM_ARCHITECTURE.md) · [项目记忆](docs/PROJECT_MEMORY.md) | 架构设计、历史方案和最新技术决策。当前行为以源码为准。 |
| [知识库说明](docs/KNOWLEDGE_BASE.md) | 知识来源、状态、审核和更新要求。 |
| [交付路线图](docs/DELIVERY_ROADMAP.md) | 验证门槛、后续运行与生产化计划。 |

生产接入还需要按实际场景验证身份认证、服务端授权和租户隔离，并补齐数据治理、监控告警和备份恢复。退款工具仅查询状态，官方来源摘要仍需业务与合规审核。问题可提交到 [GitHub Issues](https://github.com/iostreamwudi/servicepilot/issues)，请使用脱敏且可复现的样例。

仓库当前未声明开源许可证。公开复用或再分发请先联系仓库所有者确认授权。
