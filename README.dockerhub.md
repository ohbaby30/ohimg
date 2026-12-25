# Ohimg

邀请制个人图床，支持图片和 MP4 外链。镜像支持 `linux/amd64`、`linux/arm64`。

## 1．准备配置

安装 Docker；使用 Compose 方式还需安装 Docker Compose。在服务器新建项目目录，生成密钥：

```sh
mkdir ohimg
cd ohimg
openssl rand -hex 32
```

创建 `.env` 文件，将生成的密钥填入 `APP_SECRET`，`APP_URL` 替换为浏览器实际使用的完整地址：

```dotenv
APP_URL=https://img.example.com
APP_SECRET=
COMPOSE_PROJECT_NAME=ohimg
```

`https://img.example.com` 是示例，须换成自己的 HTTPS 域名。直接通过 IP 和端口访问时，填 `http://服务器IP:18080`，并将下方端口映射改为对应访问地址。`APP_URL` 用于外链和请求来源校验，不配置域名、证书或端口监听。

经反向代理访问时，另加一行 `TRUST_PROXY=`，填写容器看到的反代 IP 或网段；不设置时所有访客共用同一限流额度。不要填写任意来源。

```sh
chmod 600 .env
```

下方示例默认将容器的 `8080` 端口仅映射到本机 `127.0.0.1:18080`。反向代理在同一台服务器时使用默认值；反代在另一台服务器或直接通过 IP 访问时，改为内网/VPN IP（如 `10.0.0.2:18080:8080`）或 `0.0.0.0:18080:8080`，并用云防火墙限制来源。

## 2．选择一种部署方式

### Docker Compose（推荐）

在同一目录创建 `docker-compose.yaml`，填入以下内容：

```yaml
services:
  ohimg:
    image: ohbaby/ohimg:stable
    pull_policy: always
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "127.0.0.1:18080:8080"
    volumes:
      - ./data/db:/data/db
      - ./data/images:/data/images
    init: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - SETUID
      - SETGID
      - KILL
```

数据保存在当前安装目录的 `data/`。镜像自动准备目录，只启动一个图床容器；启动完成后状态为 `Up` 和 `healthy`。

启动并创建管理员（已有数据恢复时跳过初始化）：

```sh
docker compose up -d
docker compose exec ohimg node dist/server/cli.js init-admin
```

### Docker

在包含 `.env` 的安装目录执行：

```sh
docker pull ohbaby/ohimg:stable
docker run -d --name ohimg --restart unless-stopped --init \
  --security-opt no-new-privileges:true --cap-drop ALL \
  --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add SETUID --cap-add SETGID --cap-add KILL \
  --env-file .env \
  -p 127.0.0.1:18080:8080 \
  -v "$PWD/data/db:/data/db" \
  -v "$PWD/data/images:/data/images" \
  ohbaby/ohimg:stable
docker exec -it ohimg node dist/server/cli.js init-admin
```

两种方式选择一种即可，首次部署按提示设置管理员邮箱和密码；恢复已有数据时跳过初始化。

## 3．打开图床

浏览器打开 `APP_URL` 中配置的地址。

源码及其他配置、维护说明请查看 [GitHub 仓库](https://github.com/ohbaby30/ohimg)。
