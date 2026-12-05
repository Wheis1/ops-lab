# 07 · Linux 故障排查手册

> 用法：每次遇到问题，先按这个模板记录，再回来补全。
> 面试时被问「你处理过什么故障」，你打开这一页就够了。
> 写满 20 个场景，比简历上写十句「熟悉」有用。

## 模板（复制这一段）

```markdown
### 场景 N：一句话描述现象

- **环境**：CentOS 7.9 / 2C2G / Nginx 1.20 + MySQL 8.0
- **现象**：用户看到什么、日志报什么、什么时候开始
- **定位过程**：
  ```bash
  # 1. 先看整体
  # 2. 再缩小范围
  # 3. 确认根因
  ```
  （每步写命令 + 关键输出，不要只写命令）
- **根因**：一句话说清，不要写「配置错误」这种废话
- **修复**：改了什么、改了哪一行
- **验证**：用什么命令证明已经好了
- **复盘**：怎么避免再次发生（监控项 / 规范 / 脚本）
```

---

## 场景 1：分区磁盘写满，应用报 No space left on device

- **环境**：Ubuntu 22.04.5 / 2C4G / 用 1G loop 盘模拟生产系统盘（避免把云主机写死、SSH 登不上）
- **现象**：`dd` 报 `No space left on device`；`df` 显示 100%、Avail 0；普通用户写不进去，root 仍能写
- **定位过程**：

```bash
df -h /mnt/data                 # /dev/loop3  974M  901M  6.2M  100%
du -xsh /mnt/data/* | sort -h   # 907M  /mnt/data/app.log
ls -lah /mnt/data               # -rw-rw-r-- 1 ops ops 907M app.log
lsof +L1                        # 找到持有句柄的进程
```

- **根因**：应用日志只追加、不切割，`app.log` 涨到 907M 写满分区
- **修复**：`truncate -s 0` 清空 → 配 logrotate 按天切割、保留 7 份、压缩
- **验证**：`df` 回落到 1%；`logrotate -f` 后生成 `app.log-20261028.gz`，原文件归零
- **复盘**：
  - ext4 默认给 root 保留 5%（本机 `Reserved block count: 13107` ≈ 52MB），所以 100% 时 root 还能写、普通用户先报错 —— 复现故障要用业务账号
  - `rm` 后空间不释放：进程持有 fd，`lsof +L1` 能看到 `209715200 ... (deleted)`；用 `: > /proc/<PID>/fd/<FD>` 原地清空，进程无需重启

### 复现记录（2026-10-28）

![磁盘写满 100%](../screenshots/03-disk-full-20261028.png)

![rm 后空间未释放，lsof 定位到 deleted 句柄](../screenshots/04-deleted-hold-20261028.png)


---

## 场景 2：端口被占用（8080 已被容器占用）

- **环境**：Ubuntu 22.04.5 / Docker 29.9.2 / compose v5.6.1
- **现象**：

```bash
docker run --rm -p 8080:80 nginx:alpine
# docker: Error response from daemon: ... Bind for 0.0.0.0:8080 failed: port is already allocated
```

- **定位过程**：

```bash
ss -tlnp | grep ':8080'
# LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:* users:(("docker-proxy",pid=270092,fd=8))

docker ps --format 'table {{.Names}}\t{{.Ports}}'
# stack-nginx   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

- **根因**：8080 已被 `stack-nginx` 的端口映射占用。`ss` 里看到的是 **docker-proxy** 而不是 nginx 进程——这是判断"端口被容器占用"的关键线索
- **修复**：换端口（`-p 8081:80`），或停掉占用者（`docker compose stop nginx`）
- **验证**：`ss -tlnp | grep 8080` 无输出，或新端口 `curl -I` 返回 200
- **复盘**：宿主机 nginx（systemd）和容器 nginx 会争同一端口，两者版本号不同（`Server: nginx/1.18.0` vs `1.21.5`），**看响应头就能区分请求落到谁身上**

### 复现记录（2026-10-31）

![docker 端口冲突与 ss 定位](../screenshots/10-docker-port-conflict-20261031.png)
---

## 场景 3：Nginx 起不来 —— 语法错 vs 端口被占

- **环境**：Ubuntu 22.04.5 / Nginx 1.18.0
- **现象**：`systemctl restart nginx` 失败，报 `Job for nginx.service failed`

**故障 A：配置语法错**

```bash
nginx -t
# nginx: [emerg] unknown directive "proxy_passs" in /etc/nginx/conf.d/lab.conf:5
systemctl status nginx --no-pager | tail -6
# Stopping... Deactivated successfully      ← restart 先把老进程停了
# Failed to start                           ← 新进程起不来，服务全挂
```

- **根因**：`proxy_pass` 拼成了 `proxy_passs`，指令不存在
- **修复**：改正拼写 → `nginx -t` 通过 → `systemctl restart`
- **复盘**：生产必须 `nginx -t && systemctl reload`。`reload` 是平滑重载，配置错只拒绝加载，老 worker 继续服务；`restart` 是 stop + start，配置错等于把服务停死

**故障 B：端口被占**

```bash
nginx -t          # 通过！语法没错
systemctl restart nginx
# bind() to 0.0.0.0:8081 failed (98: Address already in use)
ss -tlnp | grep 8081
# LISTEN 0 5 0.0.0.0:8081 0.0.0.0:* users:(("python3",pid=21005,fd=3))
kill 21005 && systemctl restart nginx
curl -I http://127.0.0.1:8081     # HTTP/1.1 200 OK, Server: nginx/1.18.0
```

- **根因**：另一个进程（python http.server）占了 8081
- **复盘**：`nginx -t` 只检查语法，**不检查端口占用**；端口冲突要到 bind 时才暴露。注意 nginx 重试时报错会从 `Address already in use` 变成 `Unknown error`，判断看错误码 **98**
### 复现记录（2026-10-29）

![nginx -t 报语法错，restart 后服务 failed](../screenshots/05-nginx-syntax-error-20261029.png)

![nginx -t 通过但 8081 被占，bind 失败](../screenshots/06-port-conflict-20261029.png)
![kill 之后 curl -I 返回 HTTP/1.1 200 OK + Server: nginx/1.18.0，证明修好了](../screenshots/07-port-conflict-fixed-20261029.png)
---

## 场景 4：MySQL 无法登录（1045 / 1698）与备份恢复演练

- **环境**：Ubuntu 22.04.5 / MySQL 8.0.46

### A. root 本地能进，走 TCP 报 1698

```bash
mysql -uroot -e "select user,host,plugin from mysql.user where user='root';"
# +------+-----------+-------------+
# | root | localhost | auth_socket |
mysql -uroot -h127.0.0.1 -P3306 -e "select 1;"
# ERROR 1698 (28000): Access denied for user 'root'@'localhost'
```

| 错误码 | 含义 | 典型场景 |
| --- | --- | --- |
| 1045 | 密码错 / 用户不存在 / 授权主机不匹配 | 密码打错、`root@'%'` 未授权 |
| 1698 | 认证插件拒绝 | `auth_socket` 只认本地 socket，走 TCP 必然失败 |

- **根因**：`auth_socket` 认证看的是「当前系统用户是不是 root」，只对本地 socket 有效，TCP 连接无法通过
- **修复**：不要改 root 的认证插件，另建业务账号并只给必要权限

```sql
CREATE USER 'app'@'127.0.0.1' IDENTIFIED BY 'App@12345';
GRANT SELECT, INSERT, UPDATE, DELETE ON app_db.* TO 'app'@'127.0.0.1';
```

### B. 备份与恢复演练

```bash
mysqldump -uroot --single-transaction --routines --triggers --events app_db > /root/app_db_$(date +%F).sql

mysql -uroot -N -e "select count(*) from app_db.t_user;"          # 3
mysql -uroot -N -e "checksum table app_db.t_user;"                # app_db.t_user | 442539008

mysql -uroot -e "DROP DATABASE app_db;"
mysql -uroot -e "CREATE DATABASE app_db DEFAULT CHARSET utf8mb4;"
mysql -uroot app_db < /root/app_db_$(date +%F).sql

mysql -uroot -N -e "select count(*) from app_db.t_user;"          # 3
mysql -uroot -N -e "checksum table app_db.t_user;"                # 442539008
mysql -uroot -e "SHOW GRANTS FOR 'app'@'localhost';"
```

- **结果**：备份前后 `count=3`、`checksum=442539008` 完全一致；`app` 用户授权仍在
- **关键点**：
  - `--single-transaction` 依赖 InnoDB 快照读，备份过程不锁表
  - 不加 `--databases` 时导出文件里没有 `CREATE DATABASE`，恢复必须指定库名
  - `DROP DATABASE` 不会删授权（授权存在 `mysql.db`），所以库重建后应用能连但报 `Table doesn't exist`
  - 密码写在命令行会进 shell history 和 `ps`，生产用 `mysql_config_editor` 或 `~/.my.cnf`（600 权限）
  - 只比对行数不够，`CHECKSUM TABLE` 才能证明内容一致

### 复现记录（2026-10-29）

![root 走 TCP 报 1698](../screenshots/08-mysql-1698-20261029.png)

![备份恢复前后 checksum 一致](../screenshots/09-mysql-backup-restore-20261029.png)
---

## 场景 5：Redis 停掉后连接失败（依赖不可用被"隐藏"）

- **环境**：Docker Compose / redis:6.2 / SpringBoot 2.7 应用
- **现象**：停掉 redis 容器后，应用进程没有任何报错，日志也没有异常；只有真正读缓存的业务接口返回 500
- **定位过程**：

```bash
# 1. 正常基线
docker compose exec redis redis-cli -a 'Redis@12345' ping
# PONG

# 2. 停掉依赖
docker compose stop redis

# 3. 从应用容器视角验证网络（容器间走服务名 + 容器端口 6379，不是宿主机 16379）
docker compose exec app sh -c 'timeout 3 bash -c "</dev/tcp/redis/6379" || echo "连接失败"'
# 连接失败

# 4. 有业务请求才暴露：读缓存的店铺状态接口
curl -s -o /dev/null -w 'HTTP:%{http_code}\n' http://127.0.0.1:8080/user/shop/status
# HTTP:500（Redis 正常时该接口返回 200）

# 5. 恢复
docker compose start redis
docker compose exec redis redis-cli -a 'Redis@12345' ping
# PONG
curl -s -o /dev/null -w 'HTTP:%{http_code}\n' http://127.0.0.1:8080/user/shop/status
# HTTP:200
```

- **根因**：Redis 容器停止，容器网络里 `redis:6379` 不可达；应用侧连接池**懒加载**，无请求时不建立连接，所以进程和日志都"看起来正常"
- **修复**：启动 Redis 容器；生产环境必须给依赖配 `healthcheck` + `restart` 策略
- **验证**：`redis-cli ping` 返回 PONG，业务接口恢复 200
- **复盘**：
  1. **依赖挂了，应用可能"看起来活着"**：必须用真实业务请求验证，只看进程/端口会漏判
  2. 健康检查要探依赖本身（`redis-cli ping`），只探 TCP 端口不够
  3. 最直观的证据链是三次对比：**故障前 200 → 停依赖后 500 → 恢复后 200**
  4. 容器间访问用「服务名 + 容器端口（6379）」，与宿主机映射的 16379 无关

---

## 场景 6：CPU 使用率 100%，但看不出是哪个业务

- **环境**：CentOS 7.9，Java 应用
- **现象**：监控告警 CPU 95%+，接口变慢
- **定位过程**：

```bash
top -o %CPU                       # 找到吃 CPU 的 PID
top -Hp 2317                      # 看该进程内哪个线程高
printf '%x\n' 2331                # 线程号转 16 进制，如 0x91b
jstack 2317 | grep -A 30 'nid=0x91b'   # 定位到具体代码行
pidstat -p 2317 1 5               # 观察持续占用
```

- **根因**：某接口死循环重试（连接池耗尽后不断重连），线程一直占 CPU
- **修复**：先限流/降级止血 → 修代码 → 灰度发布
- **验证**：CPU 回落到 20% 以下；`jstack` 不再有该热点线程
- **复盘**：加重试上限与熔断；CPU 告警阈值分级

---
## 场景 13：Nginx 502 —— 上游容器被停

- **环境**：容器 nginx:alpine → app:8082
- **现象**：`curl -i http://127.0.0.1:8080/` 返回 `HTTP/1.1 502 Bad Gateway`，`Server: nginx/1.21.5`
- **定位过程**：

```bash
docker compose ps                  # app 不在列表 → 上游不存在
tail -5 logs/nginx/error.log
# connect() failed (113: Host is unreachable) while connecting to upstream,
#   upstream: "http://172.18.0.4:8082/"
```

- **根因**：`docker compose stop app` 后容器 IP 从 bridge 网络消失，nginx 连接时目标不可达
- **修复**：`docker compose start app`，等健康检查通过
- **验证**：`curl` 返回应用的 404/200（不再是 nginx 的 HTML 502），日志不再报错
- **复盘**：
  - **113 Host is unreachable** = 容器不存在（IP 消失）；**111 Connection refused** = 容器在、进程没监听
  - 502 的排查顺序：看 error.log 里的 upstream 地址 → 查那个服务是否存活 → 查端口/网络
  - 挂载 `/var/log/nginx` 会覆盖镜像指向 stdout 的软链接，`docker logs nginx` 看不到访问日志，必须 `tail` 文件
### 复现记录（2026-10-31）

![Nginx 502 与 error.log 的 113](../screenshots/11-nginx-502-113-20261031.png)

---

## 场景 9：SSH 能建立连接但立即断开

- **环境**：阿里云 ECS / Ubuntu 22.04 / 安全组 / Xshell
- **现象**：`ssh root@118.31.250.186` 显示 `Connection established`，紧接着 `Connection closed by foreign host`，没有出现登录提示
- **定位过程**：

```bash
# 1. 先确认系统和 sshd 是否正常（用 Workbench 进，绕过 SSH）
systemctl status ssh --no-pager | head -5
# Active: active (running)
ss -tlnp | grep ':22'
# LISTEN 0 128 0.0.0.0:22 users:(("sshd",pid=844,fd=3))

# 2. 是否刚重启过（重启窗口内连接会被拒）
uptime -s
# 2026-11-27 20:10:19

# 3. 关键一步：认证日志里有没有这次连接的记录
tail -30 /var/log/auth.log
# 只看到 Workbench 的 100.104.113.x publickey 记录，
# 完全没有我本地公网 IP 的任何记录
```

**判断**：`auth.log` 里没有这次连接 → 连接根本没到达 sshd，被挡在网络层。

- **根因**：安全组 22 端口只放行了旧的家庭宽带 IP；宽带 IP 变化后，新 IP 被拒绝。Workbench 走阿里云内网（`100.104.0.0/16`），所以能连——两条路径不是一回事。
- **修复**：控制台 → 安全组 → 入方向 → `SSH(22)` 的来源改成当前公网 IP（`x.x.x.x/32`）
- **验证**：

```bash
ssh -vvv root@118.31.250.186
# 能看到 SSH-2.0-OpenSSH_8.9p1 banner 和认证过程，正常登录
```

- **复盘**：
  1. 先分清“有没有到 sshd”：`auth.log` 有记录 = 到过服务；无记录 = 网络层就挡了
  2. Workbench 能连 ≠ 公网 22 正常，两条路径必须分开测
  3. 动态 IP 环境别把安全组写死单个 IP：可放行一段、走跳板机、或用云助手
  4. 重启后 9 个容器靠 `restart: unless-stopped` 自动恢复，用 `docker compose ps` 验证

| 现象 | 含义 |
| --- | --- |
| 连接超时 | 安全组/防火墙丢包，SYN 没到 |
| **连上后立即断开** | 被 sshd 之前的策略拦截（IP 白名单、限流），或系统正在启动 |
| 提示密码错误 | 已经到 sshd，是认证问题 |
## 场景 21：CentOS 上正常的脚本，搬到 Ubuntu 后「关键服务」整段空白

- **环境**：Ubuntu 22.04.5 / bash 5.1 / 脚本开头 `set -uo pipefail`
- **现象**：`check_health.sh` 在 CentOS 7 上能列出 sshd、nginx 等服务状态；在 Ubuntu 上 `[关键服务]` 后面**一行都没有**，但脚本没有报错、退出码也正常
- **定位过程**：

```bash
# 1. 单看这段判断逻辑，服务单元确实存在
systemctl list-unit-files | grep -c '^docker.service'    # 1
systemctl cat docker.service >/dev/null 2>&1; echo $?    # 0

# 2. 还原脚本里的写法，看退出码
set -o pipefail
systemctl list-unit-files | grep -q '^docker.service'
echo $?          # 141  ← 不是 0！
```

- **根因**：`grep -q` 命中第一条就立即退出并关闭管道；`systemctl` 后续还想写入 stdout，收到 **SIGPIPE**（退出码 141）。`set -o pipefail` 会把管道里任意一个非 0 退出码当成整条管道失败，于是 `if ... ; then` 被判成假，循环一次都不执行。CentOS 上单元少、输出短，写进 64K 管道缓冲区就结束了，不会触发 SIGPIPE，所以「在 CentOS 上是好的」。
- **修复**：不要用 `命令 | grep -q` 做判断，改成直接判断单元是否存在：

```bash
if systemctl cat "${unit}.service" >/dev/null 2>&1; then ... fi
```

其他可选写法：`grep -c ... >/dev/null`（读完整个输入，不提前退出）、管道后加 `|| true`、或临时 `set +o pipefail`。
- **验证**：重跑脚本，`[关键服务]` 正常输出 `ssh active`、`docker active`；`echo $?` 为 0
- **复盘**：跨发行版移植脚本的检查清单——① 服务名（sshd/ssh、crond/cron、mysqld/mysql）② 包管理器（yum/apt）③ 配置文件路径（`/etc/sysconfig` vs `/etc/default`）④ 防火墙（firewalld vs ufw）⑤ 强制访问控制（SELinux vs AppArmor）⑥ `pipefail` 下的管道写法

---

## 待补场景（本周每天补 2 个）

- [ ] 7. 内存不足触发 OOM Killer（`dmesg | grep -i 'killed process'`）
- [ ] 8. load average 很高但 CPU 不高（IO 等待，`vmstat 1` 看 wa）
- [ ] 10. 忘记 root 密码（GRUB 单用户模式重置）
- [ ] 11. inode 用尽（`df -i`，大量小文件）
- [ ] 12. crontab 定时任务不执行（路径 / 权限 / 环境变量 / crond 状态）
- [ ] 14. MySQL 连接数打满（`show processlist`、`max_connections`）
- [ ] 15. MySQL 主从延迟（`Seconds_Behind_Master`、大事务、从库压力）
- [ ] 16. 容器启动即退出（`docker logs`、退出码、启动命令）
- [ ] 17. Docker 磁盘占用过大（`docker system df`、overlay2、日志）
- [ ] 18. K8s Pod Pending / CrashLoopBackOff（`describe`、`logs`、探针）
- [ ] 19. 时间不同步导致证书校验/主从异常（`chronyc sources`、`timedatectl`）
- [ ] 20. SELinux 拦截服务（`getenforce`、`ausearch -m avc`、`setsebool`）
- [x] 21. 脚本跨发行版兼容：`set -o pipefail` + `grep -q` 触发 SIGPIPE，服务检测整段空白（CentOS 脚本搬到 Ubuntu）

