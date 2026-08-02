# Ragent AI 本地开发环境搭建指南

> 最后更新：2026-07-27
> 适用对象：从 GitHub clone 下来、想在本地跑起来做二次开发的同学

---

## 一、环境现状（你的机器）

| 组件 | 状态 | 说明 |
|---|---|---|
| Java 17 | ❌ 未安装 | 需要装，后端必须 |
| Maven | ❌ 未安装 | 需要装，构建用 |
| MySQL 9.5.0 (3306) | ✅ 运行中 | ⚠️ **本项目不用 MySQL**，只用了 PostgreSQL |
| **Redis 5.0.14.1 (6379)** | ✅ 运行中 | ✅ **直接复用**，无密码 |
| Docker Desktop | ✅ 可用 (7.62GB) | 起 PG + Milvus + RocketMQ |
| Node.js v24 | ✅ 已装 | 前端用 |

---

## 二、已启动的基础设施

通过 `ragent-infra.compose.yaml` 一键拉起，**6 个容器全部健康**：

```
docker compose -f ragent-infra.compose.yaml up -d
```

| 容器名 | 镜像 | 端口 | 用途 | 内存限制 |
|---|---|---|---|---|
| ragent-postgres | ankane/pgvector:v0.5.1 (PG 15) | 5432 | 主数据库 + pgvector 向量扩展 | 512M |
| ragent-milvus | milvusdb/milvus:v2.6.6 | 19530, 9091 | 向量数据库（默认向量检索后端） | 2G |
| ragent-milvus-etcd | quay.io/coreos/etcd:v3.5.18 | 2379 | Milvus 元数据存储 | 256M |
| ragent-rustfs | rustfs/rustfs:1.0.0-alpha.72 | 9000, 9001 | 对象存储（MinIO 兼容，存文档/图片） | 256M |
| ragent-rmqnamesrv | apache/rocketmq:5.2.0 | 9876 | RocketMQ 名字服务 | 512M |
| ragent-rmqbroker | apache/rocketmq:5.2.0 | 10909, 10911, 10912 | RocketMQ Broker（消息队列） | 768M |

**复用的本地服务**：Redis 127.0.0.1:6379（无密码）

### 数据库初始化结果

- 22 张业务表已自动创建（通过 `/docker-entrypoint-initdb.d/` 挂载）
- pgvector 0.5.1 扩展已安装，向量维度 1536
- 默认管理员账号：`admin` / `admin`
- 数据库名：`ragent`，用户/密码：`postgres` / `postgres`

---

## 三、启动/停止命令

```bash
# 进入项目根目录
cd C:/Users/19795/Desktop/项目/personal projuct/ragent-main

# 启动全部基础设施
docker compose -f ragent-infra.compose.yaml up -d

# 查看状态
docker compose -f ragent-infra.compose.yaml ps

# 停止（保留数据）
docker compose -f ragent-infra.compose.yaml stop

# 停止并删除容器（保留数据卷）
docker compose -f ragent-infra.compose.yaml down

# 完全清理（删除数据卷，下次启动会重新初始化数据库）
docker compose -f ragent-infra.compose.yaml down -v

# 查看日志
docker compose -f ragent-infra.compose.yaml logs -f [服务名]
docker logs ragent-postgres    # 例如看 postgres 日志
```

---

## 四、下一步：启动后端

### 4.1 安装 JDK 17 + Maven

推荐方案（任选一个）：

**方案 A：SDKMAN（推荐）**
```bash
# 在 PowerShell 中用 winget
winget install Oracle.JDK.17
winget install Apache.Maven
```

**方案 B：手动安装**
- JDK 17：https://download.oracle.com/java/17/latest/jdk-17_windows-x64_bin.msi
- Maven：https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip
  - 解压到 `C:\apache-maven-3.9.9`，添加 `MAVEN_HOME` 和 `PATH`

验证：
```bash
java -version   # 应显示 17.x.x
mvn -v          # 应显示 3.9.x
```

### 4.2 配置后端

编辑 `bootstrap/src/main/resources/application.yaml`，需要改的关键配置：

```yaml
# 1. 数据库连接（已和 compose 对齐，默认就是这些，确认即可）
spring:
  datasource:
    username: postgres
    password: postgres
    url: jdbc:postgresql://127.0.0.1:5432/ragent
  data:
    redis:
      host: 127.0.0.1
      port: 6379
      password:              # 留空，本地 Redis 无密码

# 2. 向量库（默认 milvus，已和 compose 对齐）
rag:
  vector:
    type: milvus            # milvus 或 pg，默认 milvus
  storage:
    type: s3                # 对象存储指向 rustfs
    s3:
      endpoint: http://localhost:9000
      access-key: rustfsadmin
      secret-key: rustfsadmin

# 3. 模型供应商 API Key（必须填，否则无法问答）
ai:
  providers:
    bailian:
      api-key: ${BAILIAN_API_KEY:}    # ← 填你的百炼 Key
    siliconflow:
      api-key: ${SILICONFLOW_API_KEY:} # ← 填你的硅基流动 Key

# 4. MCP 服务（本地 mcp-server 端口）
rag:
  mcp:
    servers:
      - name: default
        url: http://localhost:9099
```

> **环境变量方式**（更安全，避免 key 写进文件）：
> 在 PowerShell 中 `$env:BAILIAN_API_KEY="sk-xxx"`，然后 application.yaml 里用 `${BAILIAN_API_KEY:}` 引用。

### 4.3 构建并启动

```bash
# 项目根目录
cd C:/Users/19795/Desktop/项目/personal projuct/ragent-main

# 构建（跳过测试加速）
mvn clean package -DskipTests

# 启动 bootstrap 模块（或直接用 IDE 运行 BootstrapApplication）
java -jar bootstrap/target/bootstrap-0.0.1-SNAPSHOT.jar
```

后端启动成功标志：
- 端口 9090 监听
- context-path `/api/ragent`
- 日志无 ERROR

---

## 五、启动前端

```bash
cd C:/Users/19795/Desktop/项目/personal projuct/ragent-main/frontend

# 首次安装依赖
npm install

# 启动开发服务器
npm run dev
```

前端启动后：
- 访问 http://localhost:5173
- Vite 已配好代理：`/api` → `http://localhost:9090`
- 登录用默认账号 `admin` / `admin`

---

## 六、服务端口速查

| 服务 | 端口 | 访问方式 |
|---|---|---|
| 后端 API | 9090 | http://localhost:9090/api/ragent |
| 前端 Dev Server | 5173 | http://localhost:5173 |
| PostgreSQL | 5432 | `psql -h 127.0.0.1 -U postgres -d ragent` |
| Redis | 6379 | 本地已有，无密码 |
| Milvus gRPC | 19530 | 后端连接 |
| Milvus HTTP/Health | 9091 | http://localhost:9091/healthz |
| RustFS S3 API | 9000 | 后端存储用 |
| RustFS Console | 9001 | http://localhost:9001 |
| RocketMQ NameServer | 9876 | 后端连接 |
| RocketMQ Broker | 10909 | 后端连接 |

---

## 七、常见问题

### Q: postgres 启动失败 `unrecognized configuration parameter "shared_pre_libraries"`
**A:** 已修复。配置参数名是 `shared_preload_libraries`（不是 `_pre_libraries`）。当前 compose 文件已去掉这个参数，ankane/pgvector 镜像自带 pgvector 扩展，无需手动 preload。

### Q: etcd 镜像拉取失败 `Get "https://quay.io/v2/": EOF`
**A:** quay.io 在国内不稳定。解决方案：
1. 多试几次（网络波动，有时能通）
2. 串行拉取（一次只拉一个，`docker pull quay.io/coreos/etcd:v3.5.18`）
3. 实在拉不下来，换 bitnami/etcd:3.5（Docker Hub）替代

### Q: 镜像拉取很慢 / 频繁 EOF
**A:** Docker Desktop 已配置国内加速器（1ms.run / xuanyuan.me / 163.com）。但 quay.io/gcr.io 加速器帮不上忙。建议：
- 避开网络高峰（晚上/凌晨拉镜像更快）
- 串行拉取，不要并行
- 给每个 pull 足够的超时（`timeout 300 docker pull ...`）

### Q: 后端启动报错连接不上 Milvus
**A:** 检查 Milvus 是否健康：
```bash
curl http://localhost:9091/healthz   # 应返回 OK
docker logs ragent-milvus            # 看启动日志
```
Milvus 启动需要等 etcd + rustfs 就绪，一般 1-2 分钟。

### Q: 想清空数据库重新初始化
**A:** 删除数据卷重启：
```bash
docker compose -f ragent-infra.compose.yaml down -v
docker compose -f ragent-infra.compose.yaml up -d
```
`/docker-entrypoint-initdb.d/` 里的 SQL 会在 PG 首次启动时自动执行。

### Q: 后端用 pgvector 替代 Milvus 做向量检索
**A:** 改 `application.yaml`：
```yaml
rag:
  vector:
    type: pg    # 从 milvus 改为 pg
```
前提是 PostgreSQL 已装 pgvector 扩展（当前已装）。

---

## 八、项目结构速览

```
ragent-main/
├── ragent-infra.compose.yaml  ← 本地基础设施编排（新建）
├── LOCAL_SETUP.md             ← 本文档
├── pom.xml                    ← 父 POM，4 个模块
├── framework/                 ← 通用基础设施层（异常/SSE/线程池/限流等）
├── infra-ai/                  ← AI 模型适配层（屏蔽供应商差异）
├── bootstrap/                 ← 业务启动层 + 核心业务逻辑
│   └── src/main/resources/
│       ├── application.yaml   ← 主配置
│       └── prompt/            ← 提示词模板
├── mcp-server/                ← MCP 协议工具服务
├── frontend/                  ← React 前端
├── resources/
│   ├── database/
│   │   ├── schema_pg.sql      ← 22 张表结构
│   │   └── init_data_pg.sql   ← 初始数据（管理员账号）
│   └── docker/                ← 原始 Docker 编排
└── docs/                      ← 文档
```

---

## 九、学习路径建议

1. **先跑通**：基础设施 → 后端 → 前端，能问答
2. **看链路**：从 `bootstrap` 的 Controller 入口，跟一次完整的 RAG 请求
3. **看配置**：`application.yaml` 里 `rag.*` 是核心，理解检索漏斗三段预算
4. **看模式**：README 里列了 8 种设计模式的应用场景，对着代码看
5. **改东西**：加一个检索通道 / 加一个 MCP 工具 / 改提示词

> 遇到具体模块看不懂，可以用 codegraph 工具搜符号、追调用链。
