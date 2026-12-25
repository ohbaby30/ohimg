<div align="center">

<img src="web/public/favicon.svg" width="88" alt="Ohimg">

# Ohimg

**图片有处安放，分享自然简单。**

轻量、自托管的邀请制图床。图库私有，外链公开，数据留在自己的服务器。

[![Release](https://img.shields.io/github/v/release/ohbaby30/ohimg?style=flat-square&color=171717)](https://github.com/ohbaby30/ohimg/releases) [![Docker Pulls](https://img.shields.io/docker/pulls/ohbaby/ohimg?style=flat-square&color=171717)](https://hub.docker.com/r/ohbaby/ohimg) ![Platform](https://img.shields.io/badge/platform-amd64%20%7C%20arm64-171717?style=flat-square) [![License](https://img.shields.io/github/license/ohbaby30/ohimg?style=flat-square&color=171717)](LICENSE)

[快速开始](#快速开始) · [配置](#配置) · [Telegram 上传](#telegram-上传) · [运维](#运维) · [从源码构建](#从源码构建)

<img src=".github/assets/preview.png" alt="Ohimg 图库的桌面与手机界面">

</div>

## 功能

- **上传**：拖拽、粘贴或批量选择图片，按原文件保存，不压缩、不加水印。
- **分享**：一键复制直链、Markdown、HTML 和 BBCode。
- **管理**：按文件名搜索和预览，支持单张或批量删除；普通用户只能看到自己的图片，管理员可管理全站。
- **用量**：用户可查看自己的已用空间；管理员可查看每个用户的用量、全站占用和服务器磁盘剩余。
- **邀请制**：不开放注册，管理员通过邮件邀请用户，可随时停用账号。
- **Telegram Bot**：把图片或 MP4 发给 Bot，直接收到外链。
- **轻量部署**：单容器加 SQLite，无需外部数据库；整个目录复制即可备份和迁移。

| 上传 | Telegram Bot |
| :---: | :---: |
| <img src=".github/assets/upload.png" alt="上传页面"> | <img src=".github/assets/telegram.png" alt="Telegram Bot 设置页面"> |

## 快速开始

需要一台装有 Docker 和 Docker Compose 的 Linux 服务器，以及一个已配置 HTTPS 反向代理的域名。以下命令只用于首次安装。

**1. 下载配置并生成密钥**

```sh
mkdir ohimg && cd ohimg && \
curl -fsSLO https://raw.githubusercontent.com/ohbaby30/ohimg/main/compose.hub.yml && \
curl -fsSL https://raw.githubusercontent.com/ohbaby30/ohimg/main/.env.hub.example -o .env && \
sed -i "s/^APP_SECRET=$/APP_SECRET=$(openssl rand -hex 32)/" .env && \
chmod 600 .env
```

**2. 编辑 `.env`**

将 `APP_URL` 改为自己的域名，并按[反向代理](#反向代理)设置 `BIND_IP` 和 `TRUST_PROXY`。

**3. 启动并创建管理员**

```sh
docker compose up -d
docker compose exec ohimg node dist/server/cli.js init-admin
```

`docker compose ps` 显示 `healthy` 后，打开 `APP_URL` 登录。使用 `docker run` 部署见 [Docker Hub 说明](https://hub.docker.com/r/ohbaby/ohimg)。

## 配置

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `APP_URL` | 必填 | 浏览器访问的完整地址，不带路径，建议使用 HTTPS |
| `APP_SECRET` | 必填 | 用于加密 SMTP 和 Telegram 配置，部署后不要更改 |
| `BIND_IP` | `127.0.0.1` | 宿主机监听地址 |
| `HOST_PORT` | `18080` | 宿主机端口 |
| `TRUST_PROXY` | 空 | 可信反代的 IP 或网段，多个用逗号分隔。留空时，经反代的访客共用同一限流额度 |
| `COMPOSE_PROJECT_NAME` | `ohimg` | Compose 项目名，部署后不要更改 |
| `OHIMG_IMAGE` | `ohbaby/ohimg:stable` | 镜像标签，仅用于镜像部署 |

修改后执行 `docker compose up -d` 生效。SMTP 和 Telegram 在网页后台设置。

### 反向代理

| 反代位置 | `BIND_IP` | `TRUST_PROXY` |
| --- | --- | --- |
| 与图床同一台服务器 | `127.0.0.1` | 图床所在 Docker 网络的网关 IP |
| 另一台服务器 | 图床的内网或 VPN IP；只有公网时填 `0.0.0.0` | 反代服务器访问图床时使用的 IP |

同机部署时，启动后用以下命令查看网关 IP（项目名不是 `ohimg` 时相应替换）：

```sh
docker network inspect ohimg_default --format '{{(index .IPAM.Config 0).Gateway}}'
```

监听 `0.0.0.0` 时，须在云防火墙中只允许反代服务器访问该端口。反代的请求体上限建议设为 25 MiB。

## Telegram 上传

1. 在 BotFather 创建 Bot，将 Token 填入后台的 Telegram Bot 页面，开启接收并保存。
2. 私聊 Bot 发送 `/id`，将返回的数字填入管理员 Telegram ID。
3. 发送图片或 MP4，Bot 保存后回复外链。需要保留原图时，以“文件”方式发送。

只接收指定管理员的文件。同一个 Token 不能同时用于两个实例。

## 使用限制

| 方式 | 格式 | 单文件上限 |
| --- | --- | --- |
| 网页 | JPEG、PNG、GIF、WebP | 20 MiB，每次最多 20 张 |
| Telegram | 以上图片格式和 MP4 | 20 MB（[Bot API 限制](https://core.telegram.org/bots/api#getfile)） |

外链无需登录即可访问，请勿上传敏感内容。删除后源站链接失效，他人已保存的副本无法撤回。

## 运维

```sh
docker compose up -d                 # 更新镜像并重启
docker compose logs --tail=100 ohimg # 查看日志
docker compose stop ohimg            # 停止
docker compose down                  # 移除容器，保留 data/
```

管理员登录后，可在页脚查看当前版本。

### 备份与恢复

1. 执行 `docker compose stop ohimg` 停止写入。
2. 复制整个安装目录，包括隐藏的 `.env` 和完整的 `data/`，然后执行 `docker compose start ohimg`。
3. 恢复时，将目录放到新服务器并启动。沿用原 `APP_SECRET`，不要重新初始化管理员。

备份包含账号数据和密钥，请妥善保管。迁移时先停止旧实例，避免两个 Bot 同时接收。

## 从源码构建

```sh
git clone https://github.com/ohbaby30/ohimg.git && cd ohimg && \
cp .env.example .env && \
sed -i "s/^APP_SECRET=$/APP_SECRET=$(openssl rand -hex 32)/" .env && \
chmod 600 .env
```

编辑 `.env` 后构建并启动：

```sh
docker compose up -d --build
docker compose exec ohimg node dist/server/cli.js init-admin
```

更新时先备份，再执行 `git pull` 和 `docker compose up -d --build`。

## 技术栈

Vue 3 · TypeScript · Fastify · SQLite · Node.js 24 · Docker

## 许可证

[MIT](LICENSE) © ohbaby30。内置字体 Ohimg Rounded 使用 [SIL Open Font License 1.1](web/public/fonts/OFL.txt)。
