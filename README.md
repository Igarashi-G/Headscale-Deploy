# Headscale + ip_derper 部署说明

本项目使用 Docker Compose 部署以下服务：

- `headscale`：Headscale 控制面服务。
- `ip-derper`：基于 [`yangchuansheng/ip_derper`](https://github.com/yangchuansheng/ip_derper) 构建的自定义 DERP 中继服务，支持通过 IP 作为 DERP 节点地址。
- `nginx`：提供 `derp.json`，让 Headscale 客户端获取自定义 DERP Map。
- `headscale-admin`：Headscale Web 管理界面。

> 说明：`ip_derper` 原项目依赖其仓库中的 `tailscale` 子模块。当前项目没有提交完整的 `tailscale` 源码目录，所以原来的 `Dockerfile` 不能直接构建。本项目已将 `ip_derper/Dockerfile` 改为在构建阶段自动拉取上游 `ip_derper` 仓库及子模块，然后编译修改后的 `derper`。

## 目录结构

```text
.
+-- docker-compose.yaml
+-- headscale/
|   +-- config/
|       +-- acl.json
|       +-- config.yaml
+-- headscale-admin/
|   +-- Caddyfile
+-- ip_derper/
|   +-- Dockerfile
|   +-- build_cert.sh
+-- nginx/
    +-- nginx.conf
    +-- location/
        +-- derp.conf
```

## 前置要求

部署机器需要安装：

- Docker
- Docker Compose v2，也就是使用 `docker compose` 命令
- 能访问 GitHub，因为 `ip_derper` 镜像构建阶段会拉取上游仓库

需要开放端口：

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| `11003` | TCP | Headscale 服务端口 |
| `11004` | TCP | Headscale metrics/debug 端口，可按需限制访问 |
| `33446` | TCP | DERP HTTPS 端口 |
| `3478` | UDP | DERP STUN 端口 |
| `33480` | TCP | DERP HTTP 端口 |
| `8888` | TCP | Nginx 暴露的 HTTP 端口，用于访问 `derp.json` |
| `6666` | TCP | Headscale Admin Web 界面 |

以下示例假设服务器公网 IP 为：

```bash
203.0.113.10
```

实际部署时请替换为你的服务器公网 IP 或内网可达 IP。

## 1. 构建 ip_derper 镜像

在项目根目录执行：

```bash
docker build -t ip_derper:1.62.0 ./ip_derper
```

构建过程会执行以下动作：

1. 拉取 `https://github.com/yangchuansheng/ip_derper.git`。
2. 初始化上游仓库里的 `tailscale` 子模块。
3. 删除 `cmd/derper/cert.go` 中对 `ServerName` 的校验逻辑。
4. 编译 `tailscale/cmd/derper`，生成 `/app/derper`。
5. 打包运行镜像，并在容器启动时生成自签名证书。

构建完成后可以检查镜像：

```bash
docker image ls ip_derper:1.62.0
```

如果服务器无法访问 GitHub，构建会失败。此时可以在能访问 GitHub 的机器上构建镜像，再通过 `docker save` / `docker load` 迁移到部署机器：

```bash
docker save ip_derper:1.62.0 -o ip_derper_1.62.0.tar
docker load -i ip_derper_1.62.0.tar
```

## 2. 修改 Headscale 配置

编辑：

```text
headscale/config/config.yaml
```

### 2.1 修改 server_url

当前配置里是：

```yaml
server_url: http://0.0.0.0:11003
```

`0.0.0.0` 只能用于服务监听，不能作为客户端连接地址。需要改成客户端能访问到的地址，例如：

```yaml
server_url: http://203.0.113.10:11003
```

如果后续你使用域名和 HTTPS 反向代理，可以改成：

```yaml
server_url: https://headscale.example.com
```

### 2.2 确认监听地址

服务监听地址保持当前配置即可：

```yaml
listen_addr: 0.0.0.0:11003
metrics_listen_addr: 0.0.0.0:11004
```

### 2.3 确认 DERP Map 地址

当前配置：

```yaml
derp:
  urls:
    - http://nginx/derp.json
```

这里的 `nginx` 是 Docker Compose 网络内的服务名，Headscale 容器可以通过该地址访问 Nginx，所以通常不需要修改。

如果你不想依赖容器内服务名，也可以改成部署机可访问的地址，例如：

```yaml
derp:
  urls:
    - http://203.0.113.10:8888/derp.json
```

### 2.4 ACL 配置

ACL 文件路径当前配置为：

```yaml
policy:
  path: acl.json
```

对应文件：

```text
headscale/config/acl.json
```

当前 `acl.json` 为空，Headscale 启动或加载策略时可能会报错。最小可用示例：

```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["*"],
      "dst": ["*:*"]
    }
  ]
}
```

这个示例表示允许所有已加入 Headscale 的节点互相访问。生产环境建议按用户、标签、网段细化 ACL。

## 3. 修改 DERP 配置

编辑：

```text
nginx/location/derp.conf
```

当前配置中的节点地址是示例值：

```json
"HostName": "1.1.1.1",
"IPv4": "1.1.1.1"
```

必须改成你的 DERP 服务器公网 IP，例如：

```json
"HostName": "203.0.113.10",
"IPv4": "203.0.113.10"
```

完整示例：

```nginx
location /derp.json {
    add_header Content-Type "application/json; charset=utf-8";
    add_header Cache-Control "public, max-age=300";
    return 200 '{
                    "Regions": {
                        "901": {
                            "RegionID": 901,
                            "RegionCode": "IgarashiDerp",
                            "RegionName": "Igarashi Derper",
                            "Nodes": [
                                {
                                    "Name": "901a",
                                    "RegionID": 901,
                                    "DERPPort": 33446,
                                    "HostName": "203.0.113.10",
                                    "IPv4": "203.0.113.10",
                                    "InsecureForTests": true
                                }
                            ]
                        }
                    }
                }';
}
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `RegionID` | DERP 区域 ID，自建节点建议使用不冲突的数字，例如 `901` |
| `RegionCode` | 区域短名称，显示用 |
| `RegionName` | 区域完整名称，显示用 |
| `DERPPort` | DERP TCP 端口，需要与 `docker-compose.yaml` 中 `33446:33446` 对应 |
| `HostName` | DERP 节点地址；这里使用公网 IP |
| `IPv4` | DERP 节点 IPv4 地址 |
| `InsecureForTests` | 允许使用自签名证书；当前 IP DERP 场景需要保留为 `true` |

## 4. 修改 docker-compose.yaml

编辑：

```text
docker-compose.yaml
```

### 4.1 ip-derper 服务

当前配置：

```yaml
ip-derper:
  image: "ip_derper:1.62.0"
  container_name: ip-derper
  restart: unless-stopped
  environment:
    - TZ=Asia/Shanghai
    - DERP_ADDR=:33446
    - DERP_HTTP_PORT=33480
    - DERP_HOST=1.1.1.1
  ports:
    - "33446:33446"
    - "3478:3478/udp"
    - "33480:33480"
```

如果你的 DERP 公网 IP 是 `203.0.113.10`，需要把 `DERP_HOST` 改成：

```yaml
environment:
  - TZ=Asia/Shanghai
  - DERP_ADDR=:33446
  - DERP_HTTP_PORT=33480
  - DERP_HOST=203.0.113.10
```

`DERP_HOST` 会用于生成自签名证书，并作为 `derper --hostname` 参数传入。它应与 `nginx/location/derp.conf` 里的 `HostName` 保持一致。

### 4.2 Docker 网络

当前 compose 文件使用外部网络：

```yaml
networks:
  scale:
    external: true
```

首次部署前需要手动创建：

```bash
docker network create scale
```

如果你希望 Compose 自动创建网络，可以把末尾改成：

```yaml
networks:
  scale:
    driver: bridge
```

二选一即可，不要同时保留 `external: true` 和 `driver: bridge`。

### 4.3 Nginx 配置目录

`docker-compose.yaml` 里挂载了：

```yaml
- ./nginx/conf.d:/etc/nginx/conf.d:ro
```

如果本地没有 `nginx/conf.d` 目录，Docker 可能会自动创建空目录。也可以提前创建：

```bash
mkdir -p nginx/conf.d
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force nginx/conf.d
```

### 4.4 Headscale Admin API 代理

`headscale-admin` 是浏览器前端应用。浏览器直接访问 `headscale` 的 `11003` 端口时，可能会被跨域策略拦截。项目已提供：

```text
headscale-admin/Caddyfile
```

并在 `docker-compose.yaml` 中挂载到容器内：

```yaml
headscale-admin:
  volumes:
    - ./headscale-admin/Caddyfile:/etc/caddy/Caddyfile:ro
```

这个 Caddyfile 会把 `headscale-admin` 同源路径：

```text
/api/v1/*
```

反向代理到 Docker 网络内的 Headscale：

```text
http://headscale:11003
```

因此访问 Headscale Admin 时，页面里的 API URL 应填写 `headscale-admin` 自己的访问地址加 `/api/v1`，例如：

```text
http://203.0.113.10:6666/api/v1
```

也就是说，**Headscale Admin 页面通过哪个地址打开，那么 API URL 就填同一个地址再追加 `/api/v1`**。

如果你已经在服务器上运行了 `headscale-admin` 容器，但暂时不方便改 compose，也可以临时把 Caddyfile 复制进容器：

```bash
docker cp ./headscale-admin/Caddyfile headscale-admin:/etc/caddy/Caddyfile
docker restart headscale-admin
```

这种方式适合临时排障；长期部署仍建议使用 `docker-compose.yaml` 的 `volumes` 挂载，避免容器重建后配置丢失。

## 5. 启动部署

### 5.1 创建 Docker 网络

如果保留了 `external: true`：

```bash
docker network create scale
```

如果网络已经存在，该命令会提示已存在，可以忽略。

### 5.2 启动服务

在项目根目录执行：

```bash
docker compose up -d
```

查看容器状态：

```bash
docker compose ps
```

查看日志：

```bash
docker compose logs -f
```

只查看 Headscale 日志：

```bash
docker compose logs -f headscale
```

只查看 DERP 日志：

```bash
docker compose logs -f ip-derper
```

## 6. 验证服务

本节默认用于在部署机器本机验证，所以示例使用 `127.0.0.1`。如果你要从其他机器访问，把 `127.0.0.1` 替换成部署机器的公网 IP、内网 IP 或域名。

### 6.1 验证 Nginx DERP Map

在部署机器本机执行：

```bash
curl http://127.0.0.1:8888/derp.json
```

应该返回包含 `Regions` 的 JSON。

也可以在 Docker 网络内部验证 `nginx` 服务名是否能被解析和访问。不要在 `headscale` 容器里执行 `wget`，因为当前 Headscale 镜像里不一定包含 `wget`。建议临时启动一个 `curl` 容器加入同一个 Docker 网络：

```bash
docker run --rm --network scale curlimages/curl:8.10.1 -fsS http://nginx/derp.json
```

如果返回包含 `Regions` 的 JSON，说明 Docker 网络内的 `http://nginx/derp.json` 可访问，`headscale/config/config.yaml` 里的下面配置就是合理的：

```yaml
derp:
  urls:
    - http://nginx/derp.json
```

### 6.2 验证 Headscale

检查 Headscale 监听：

```bash
curl http://127.0.0.1:11003/health
```

如果接口路径在当前版本不可用，也可以直接检查容器日志：

```bash
docker compose logs --tail=100 headscale
```

### 6.3 验证 DERP 端口

检查 TCP 端口是否开放：

```bash
curl -k https://127.0.0.1:33446/
```

检查 UDP `3478` 需要从网络侧确认安全组、防火墙和云厂商规则是否放行。仅容器启动成功不代表公网 UDP 一定可达。

### 6.4 验证 Headscale Admin

在部署机器本机执行：

```bash
curl -I http://127.0.0.1:6666
```

如果你的实际端口是 `6001`：

```bash
curl -I http://127.0.0.1:6001
```

如果返回 `HTTP/1.1 200 OK`、`HTTP/1.1 308 Permanent Redirect` 或其他来自 Caddy/HTTP 服务的响应，说明 `headscale-admin` Web 服务已经启动。浏览器访问：

```text
http://127.0.0.1:6666
```

如果从其他机器访问，把地址替换成：

```text
http://服务器公网IP:6666
```

再验证 `headscale-admin` 的 Caddy 是否已把 `/api/v1/*` 代理到 Headscale：

```bash
API_KEY='你的完整APIKey'

curl -i \
  -H "Authorization: Bearer $API_KEY" \
  http://127.0.0.1:6666/api/v1/user
```

如果返回 `HTTP/1.1 200 OK`，说明 Headscale Admin 的同源 API 代理已经生效。

如果你的实际端口是 `6001`，验证命令改为：

```bash
API_KEY='你的完整APIKey'

curl -i \
  -H "Authorization: Bearer $API_KEY" \
  http://127.0.0.1:6001/api/v1/user
```

## 7. Headscale Admin 使用方式

`headscale-admin` 需要连接 Headscale API。使用前先在 Headscale 容器里创建 API Key：

```bash
docker compose exec headscale headscale apikeys create
```

如果你想显式指定有效期，例如 90 天：

```bash
docker compose exec headscale headscale apikeys create --expiration 90d
```

命令输出的 API Key 只会完整显示一次，请保存好。之后在 `headscale-admin` 页面里填写：

| 配置项 | 本机测试填写 | 外部访问填写 |
| --- | --- | --- |
| API URL | `http://127.0.0.1:6666/api/v1` | `http://服务器公网IP:6666/api/v1` 或 `https://你的域名/api/v1` |
| API Key | `headscale apikeys create` 输出的完整 Key | 同左 |

这里的 API URL 使用 `headscale-admin` 自己的地址，而不是直接使用 `headscale` 的 `11003` 端口。原因是 `headscale-admin/Caddyfile` 已经把同源的 `/api/v1/*` 代理到了 Docker 网络内的 `http://headscale:11003`，可以避免浏览器跨域问题。

如果你的实际端口是 `6001:80`，则 API URL 填：

```text
http://服务器公网IP:6001/api/v1
```

查看已创建的 API Key：

```bash
docker compose exec headscale headscale apikeys list
```

如果 API Key 泄露或不再使用，可以按前缀失效：

```bash
docker compose exec headscale headscale apikeys expire --prefix <API-Key-前缀>
```

Headscale 官方 API 文档说明 API Key 用于 REST API 和 gRPC 接口，并且完整 Key 丢失后不能找回，只能创建新的 Key。参考：https://headscale.net/stable/ref/api/

## 8. Headscale 常用命令

创建用户：

```bash
docker compose exec headscale headscale users create zheng
```

生成预授权 Key：

```bash
docker compose exec headscale headscale preauthkeys create --user zheng --reusable --expiration 24h
```

查看节点：

```bash
docker compose exec headscale headscale nodes list
```

客户端加入示例：

```bash
tailscale up --login-server=http://203.0.113.10:11003 --auth-key=<你的预授权Key>
```

如果你使用 HTTPS 域名：

```bash
tailscale up --login-server=https://headscale.example.com --auth-key=<你的预授权Key>
```

## 9. 停止、重启和更新

停止并保留数据：

```bash
docker compose down
```

重新启动：

```bash
docker compose up -d
```

重启单个服务：

```bash
docker compose restart headscale
docker compose restart ip-derper
docker compose restart nginx
```

查看日志：

```bash
docker compose logs -f
```

停止并删除容器、网络，但保留本地挂载目录数据：

```bash
docker compose down
```

删除本地数据需要手动删除目录，例如：

```bash
rm -rf headscale/data headscale/run nginx/logs
```

Windows PowerShell：

```powershell
Remove-Item -Recurse -Force headscale/data, headscale/run, nginx/logs
```

执行删除数据命令前请确认你确实不再需要 Headscale 数据库、密钥和日志。

## 10. 常见问题

### ip_derper 镜像构建失败

优先检查部署机是否能访问 GitHub：

```bash
git ls-remote https://github.com/yangchuansheng/ip_derper.git
```

如果访问失败，可以在网络可用的机器上构建镜像，再迁移到部署机。

### Headscale 客户端无法连接

检查 `headscale/config/config.yaml`：

```yaml
server_url: http://203.0.113.10:11003
```

不要把 `server_url` 配成 `0.0.0.0`、`localhost` 或容器名，除非客户端确实能通过该地址访问。

### DERP 节点没有生效

检查三处配置是否一致：

1. `nginx/location/derp.conf` 的 `HostName` 和 `IPv4` 是否是 DERP 服务器公网 IP。
2. `docker-compose.yaml` 的 `DERP_HOST` 是否与 `HostName` 一致。
3. `headscale/config/config.yaml` 的 `derp.urls` 是否能被 Headscale 容器访问。

然后重启相关服务：

```bash
docker compose restart nginx headscale ip-derper
```

### STUN 不通

确认 `docker-compose.yaml` 中端口是 UDP：

```yaml
ports:
  - "3478:3478/udp"
```

同时检查系统防火墙、云安全组、防火墙面板是否放行 UDP `3478`。

### docker compose up 提示 network scale not found

因为当前配置使用外部网络：

```yaml
networks:
  scale:
    external: true
```

先执行：

```bash
docker network create scale
```

再启动：

```bash
docker compose up -d
```
