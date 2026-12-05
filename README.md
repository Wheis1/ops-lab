# ops-lab · Linux 运维实验与排障记录

> 2026 届计算机专业毕业生的运维动手记录：每做一次部署或排障，就留下命令、输出和结论。
> 目的不是收集教程，而是证明「我真的在服务器上跑过、错过、修好了」。

- **环境**：阿里云 ECS，Ubuntu 22.04.5，2 核 4G / 40G 盘，Docker 29.9 + Compose v5.6
- **架构**：9 个容器 —— Nginx 反向代理 + SpringBoot 应用 + MySQL 8 + Redis + Prometheus / Alertmanager / node-exporter / Grafana
- **内容**：容器化部署、监控告警、7 个真实故障的定位与修复记录
- **结构**：`docs/` 看过程，`scripts/` 直接跑，`conf/` 是配置模板，`screenshots/` 是截图证据

## 架构与端口

| 容器 | 镜像 | 端口映射 | 说明 |
| --- | --- | --- | --- |
| stack-nginx | nginx:alpine | 8080 → 80 | 唯一对外入口，反代到 app |
| stack-app | openjdk:17-jdk-slim | 容器内 8082 | SpringBoot 应用，不映射宿主机 |
| stack-mysql | mysql:8.0 | 127.0.0.1:13306 → 3306 | 只绑本机，不暴露公网 |
| stack-redis | redis:6.2 | 127.0.0.1:16379 → 6379 | 带密码与内存上限 |
| stack-prometheus | prom/prometheus | 9090 | 抓取与规则判定 |
| stack-alertmanager | prom/alertmanager | 127.0.0.1:9093 | 告警路由与去重 |
| stack-node-exporter | prom/node-exporter | 127.0.0.1:9100 | 主机指标 |
| stack-grafana | grafana/grafana | 3000 | 可视化面板 |

## 目录结构

| 目录 | 放什么 | 说明 |
| --- | --- | --- |
| `docs/` | 实验记录、部署手册、排障手册 | 面试官主要看这里 |
| `scripts/` | Shell 运维脚本 | 能直接执行，带注释 |
| `conf/` | Nginx、Prometheus、Alertmanager 配置 | 脱敏后的模板 |
| `app/` | 应用包（jar），不提交 | 已在 `.gitignore` 中忽略 |
| `sql/` | 初始化 SQL | 11 张表 |
| `docker-compose.yml` | 8 个服务编排 | `docker compose up -d` 一键拉起 |
| `screenshots/` | 关键步骤截图 | 命名：`序号-场景-日期.png` |

## 从零重建（约 30 分钟）

前置：一台 Ubuntu 22.04（2C4G 起）、已装 Docker 与 Compose。

```bash
# 1. 拉代码
git clone https://github.com/Wheis1/ops-lab.git
cd ops-lab

# 2. 准备环境变量（复制模板后改成自己的密码）
cp .env.example .env && chmod 600 .env

# 3. 放应用包（jar 不进仓库，需单独上传）
mkdir -p app && scp <本地>/sky.jar app/sky.jar

# 4. 先起依赖，等 healthy
docker compose up -d mysql redis
docker compose ps

# 5. 导入初始化数据（11 张表）
docker compose exec -T mysql mysql -uroot -p"$MYSQL_ROOT_PASSWORD" sky_take_out < sql/sky.sql

# 6. 起应用与入口/监控
docker compose up -d app nginx prometheus alertmanager node-exporter grafana

# 7. 验证
curl -i http://127.0.0.1:8080/                    # 应返回应用 JSON 404
curl -s -X POST http://127.0.0.1:8080/admin/employee/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"123456"}'   # 应返回 token
curl -s http://127.0.0.1:9090/-/healthy           # Prometheus is Healthy.
```

> 应用包（`app/*.jar`）不在仓库中，需从原项目构建或单独上传。
> 数据目录 `data/` 为 bind mount，`docker compose down` 不会丢数据。

## 常用脚本

```bash
bash scripts/check_health.sh          # 体检：磁盘/内存/负载/端口/服务
bash scripts/backup_mysql.sh          # MySQL 逻辑备份（先配好 ~/.my.cnf）
bash scripts/clean_logs.sh --dry-run  # 清理 7 天前日志（默认只预览，不删）
bash scripts/deploy.sh                # 一键部署模板（按项目改路径与端口）
```

## 写文档的约定

1. 每个故障都按 **现象 → 定位命令（带输出） → 根因 → 修复 → 验证** 五段写，缺一段都算没做完。
2. 命令要能复制粘贴复现，涉及路径的写真实路径。
3. 截图命名 `序号-场景-日期.png`，例如 `03-disk-full-20261024.png`。
4. **不提交**密码、密钥、真实公网 IP、公司内部信息；IP 用 `192.0.2.10` 这类文档地址占位。

## 进度与待办

| 场景 | 状态 |
| --- | --- |
| 1 磁盘写满（root 保留块 / deleted 句柄 / logrotate） | ✅ |
| 2 端口被占用（docker-proxy 定位） | ✅ |
| 3 Nginx 起不来（语法错 vs 端口占用） | ✅ |
| 4 MySQL 1045/1698 + 备份恢复 | ✅ |
| 9 SSH 连接被安全组拦截 | ✅ |
| 13 Nginx 502（113 vs 111） | ✅ |
| 21 脚本跨发行版（pipefail + SIGPIPE） | ✅ |
| 5 Redis 连接失败（懒加载，请求才报错） | ✅ |
| 6 CPU 飙高定位 | ⬜ 待补 |
| 2 分钟演示视频（部署 + 排障） | ⬜ 待办 |
