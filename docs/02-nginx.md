# 02 · Nginx 配置与排障

> 本文档基于实际使用的配置整理：容器内 Nginx 反向代理到 SpringBoot 应用（`app:8082`）。

---

## 1. 常用命令

```bash
nginx -v                        # 版本
nginx -t                        # 校验配置语法（改完必跑）
nginx -T                        # 打印完整生效配置（含 include 的文件）
nginx -s reload                 # 平滑重载
systemctl reload nginx          # 同上的 systemd 写法
systemctl status nginx -l       # 看失败原因
journalctl -u nginx -n 50 --no-pager   # 看启动日志
tail -f /var/log/nginx/error.log       # 排障看这个
```

容器里没有 systemctl，用 `docker compose exec nginx nginx -t`。

## 2. 核心配置：反向代理 + 路径分流

单机承载两个项目时，用 `location` 按前缀分流：

```nginx
upstream lost_app {
    server 127.0.0.1:8082 max_fails=3 fail_timeout=10s;
    keepalive 16;
}

server {
    listen 80;
    server_name _;

    location /lost/ {
        proxy_pass http://lost_app/;          # 末尾 / 会去掉 /lost 前缀
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection        "";
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }

    location /catering/ {
        proxy_pass http://catering_app/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

| 配置 | 作用 |
| --- | --- |
| `proxy_pass .../` 带斜杠 | 转发时**去掉** location 匹配的前缀 |
| `proxy_pass ...` 不带斜杠 | 保留完整路径 |
| `X-Forwarded-For` | 让后端拿到真实客户端 IP，缺了日志里全是代理 IP |
| `Connection ""` + HTTP/1.1 | 启用长连接，减少握手 |
| `max_fails` / `fail_timeout` | 后端连续失败 3 次要冷却 10 秒，避免打到死节点 |

## 3. reload 与 restart 的区别（面试高频）

| | reload | restart |
| --- | --- | --- |
| 行为 | 新 worker 起、旧 worker 处理完存量连接再退出 | 先 stop 再 start |
| 用户感知 | 无 | 连接中断 |
| 配置有语法错 | **拒绝加载，老 worker 继续服务** | **服务停死** |
| 使用场景 | 生产改配置 | 升级二进制、改端口等必须重启的场景 |

生产改配置的标准动作：

```bash
nginx -t && systemctl reload nginx
```

## 4. 状态码排障

| 状态码 | 含义 | 先看什么 |
| --- | --- | --- |
| 502 Bad Gateway | 后端不可用 | `error.log` 的 upstream 地址 → 后端是否存活 |
| 504 Gateway Timeout | 后端超时 | `proxy_read_timeout`、后端处理耗时、慢 SQL |
| 413 Request Entity Too Large | 上传超限 | `client_max_body_size` |
| 499 | 客户端主动断开（Nginx 自定义） | 后端太慢，用户等不及 |
| 403 | 权限或目录索引 | 文件权限、`autoindex`、SELinux |

`error.log` 里的错误码要能区分：

| 错误 | 含义 |
| --- | --- |
| `111: Connection refused` | 后端 IP 在，但端口没进程监听 |
| `113: Host is unreachable` | 后端容器/IP 已不存在 |
| `upstream timed out` | 后端处理超时（504） |

## 5. 日志

```nginx
access_log /var/log/nginx/app.access.log main;
error_log  /var/log/nginx/app.error.log warn;
```

- `access.log` 用来看请求量、状态码分布、慢请求
- `error.log` 用来定位 5xx、超时、连接失败

**容器注意**：如果挂载了 `/var/log/nginx`，会覆盖镜像里指向 stdout/stderr 的软链接，`docker logs` 就看不到访问日志，必须 `tail` 挂载目录里的文件。

## 6. 安全与性能（小项）

```nginx
server_tokens off;                 # 不暴露版本号
client_max_body_size 20m;          # 限制上传大小
location ~ /\.(?!well-known) {     # 禁止访问隐藏文件
    deny all;
}
gzip on;                           # 压缩文本响应
```

限流（防刷）：

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

location /api/ {
    limit_req zone=api burst=20 nodelay;
    proxy_pass http://app:8082;
}
```

## 7. 实战排障记录

| 现象 | 根因 | 定位命令 |
| --- | --- | --- |
| 启动失败，`Job for nginx.service failed` | 配置语法错（`proxy_passs` 拼错） | `nginx -t` 报行号 |
| `nginx -t` 通过但启不来 | 端口被占（`bind() ... 98`） | `ss -tlnp \| grep 80` |
| 502 | 上游容器被停 | `error.log` 看 upstream + `docker compose ps` |
| 页面样式丢失 | 静态资源路径错 | `location /static/` 的 `root/alias` |
| 改了配置没生效 | 忘了 reload，或 worker 还没切换 | `nginx -T` 确认加载的是新配置 |
