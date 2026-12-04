# VPS 下行测速 · Unraid Docker 版

本目录可以单独复制到 Linux。镜像包含 Go 网页服务和 Debian 的 iperf3 客户端，测速方向是 VPS → Unraid 容器。目标 VPS 需运行 iperf3 服务端。浏览器只负责操作和展示，图表仍需联网加载 ECharts。

## 使用已发布的镜像

Linux amd64 可以直接使用 `chirophy/vps-speedtest:latest`。单条 `docker run` 命令见[Docker 一键部署](../README.md#docker-一键部署)。Unraid 用户可使用下方的 Add Container 配置。[Docker Hub](https://hub.docker.com/r/chirophy/vps-speedtest)

## 在 Linux 构建并推送到自己的 Docker Hub 仓库

以下以 x86-64 Unraid 和 x86-64 构建机为例。构建机需要 Docker Engine、Buildx 和访问 Docker Hub、Debian 软件源的网络。先在 Docker Hub 自己的账号下创建仓库 `vps-speedtest`。如果使用私有仓库，Unraid 拉取时也需要登录。

将压缩包传到 Linux 后执行以下命令。若直接复制了整个 docker 目录，包括隐藏文件，跳过解压。

```bash
tar -xzf vps-speedtest-unraid.tar.gz
cd docker
HUB_USER=your_dockerhub_username
IMAGE="$HUB_USER/vps-speedtest:2.2.0-unraid.1"
docker buildx build --platform linux/amd64 --load --progress=plain -t "$IMAGE" .
```

把 `your_dockerhub_username` 换成自己的 Docker Hub 用户名。首次构建会运行 go vet、Go 回归测试，以及真实 iperf3 回环测试 `TestImageLoopback`。测试在隔离网络中用临时文件运行，失败会阻止生成镜像。后续命中缓存时可加 `--no-cache` 重跑。

构建通过后，在同一个终端推送。登录时可在密码提示中粘贴具有仓库写权限的 Docker Hub 访问令牌。

```bash
docker login -u "$HUB_USER"
docker push "$IMAGE"
docker tag "$IMAGE" "$HUB_USER/vps-speedtest:latest"
docker push "$HUB_USER/vps-speedtest:latest"
```

构建上下文使用白名单，只取 Dockerfile、Go 源码和测试、节点示例。运行镜像只保留程序、运行依赖和示例。真实节点、历史和登录密码在 Unraid 上配置。

## 在 Unraid 添加容器

在 Unraid 终端为新容器创建专用目录。默认运行用户为 UID 99、GID 100。若已有数据目录，先备份并核对权限。

```bash
install -d -o 99 -g 100 -m 0770 /mnt/user/appdata/vps-speedtest
```

在 **Docker → Add Container** 中添加以下项目。示例地址为 `192.168.1.10`，请使用 Unraid 实际的局域网 IP。

| 设置 | 填写内容 |
|---|---|
| Name | `vps-speedtest` |
| Repository | `chirophy/vps-speedtest:latest` |
| Network Type | `bridge` |
| Port | 主机 `8123` → 容器 `8123`，TCP |
| Path | 主机 `/mnt/user/appdata/vps-speedtest` → 容器 `/data`，读写 |
| Variable `APP_ORIGIN` | 必填，例如 `http://192.168.1.10:8123` |
| Variable `APP_PASSWORD` | 必填，自设独立强密码，用户名固定为 `admin` |
| WebUI（高级视图） | `http://[IP]:[PORT:8123]/` |
| Extra Parameters（高级视图） | `--stop-timeout=30`，为取消测速和保存记录留出时间 |

应用后打开 APP_ORIGIN 对应的地址，在浏览器登录。容器只需发布网页端口，测速时主动连接目标端口。镜像默认时区为 `Asia/Shanghai`，可通过 `TZ` 覆盖。历史时间没有时区标记，建议与旧机器保持一致。

如果主机 8123 被占用，可映射为主机 18123 → 容器 8123，同时把 APP_ORIGIN 改成 `http://192.168.1.10:18123`。访问地址的协议、主机和端口须与 APP_ORIGIN 匹配。看到 403 时检查这三项及页面是否需要刷新。

HTTP Basic 登录在普通 HTTP 下没有传输加密。只在可信局域网开放。使用 HTTPS 反向代理时，将 APP_ORIGIN 设为浏览器实际访问的 HTTPS 根地址，让代理保留原始 Host 和 Authorization。密码存放于容器配置，能够管理 Docker 的用户可查看该值。

## 迁移节点与历史

只导入节点时容器可保持运行。按上方 Unraid 路径映射，将文件放到宿主机的 `/mnt/user/appdata/vps-speedtest/nodes.json`，确保 UID 99 可读，然后刷新测速首页。如果使用 Docker 命名卷，请按[导入节点配置](../README.md#导入节点配置)中的 `docker cp` 命令操作。覆盖已有节点配置前先备份。

如果还要迁移测速历史，先停止旧服务和新容器并备份两端的数据，再将下列文件按需复制到 `/mnt/user/appdata/vps-speedtest/`。如果两端都已有日志，先分别保留，避免直接覆盖。

- `nodes.json` 可选。缺少时仍可手动测速。新建配置可参考 `nodes.example.json` 并替换示例地址。
- `speedtest_log.csv` 可选。按原字节复制，保留 UTF-8 BOM 和七列表头。缺少时首测自动创建。
- `backups/deletions/` 可选。旧备份可供手动恢复，网页撤销仅适用于当前页面和本次服务运行期间的最后一次删除。

确保 UID 99 可读取 nodes.json、读写 CSV，并能在数据目录和备份目录中创建文件。挂载整个目录，才能在删除或撤销时替换 CSV。已有 Windows 历史与后续 Unraid 测速会按相同节点和并发流显示在同一曲线，CSV 未记录测速机器。想单独统计 Unraid 时，只复制节点配置。

## 检查、停止与更新

```bash
docker logs --tail 50 vps-speedtest
docker inspect --format '{{.State.Health.Status}}' vps-speedtest
docker exec vps-speedtest iperf3 --version
```

首次启动后等待健康状态变为 `healthy`。网页关闭后服务继续运行。网页“退出服务”会停止主进程，Unraid 的 Stop 操作会发送 SIGTERM。两种方式都会取消正在进行的测试并尝试保存记录。如果设置了自动重启策略，网页退出后容器可能被再次拉起。

更新时先备份 appdata，再推送新标签并修改 Unraid 的 Repository，沿用原挂载。回滚程序时切回旧镜像标签。该目录是 Windows 版 2.2.0 的独立源码副本，后续共用逻辑修复需同步。

[Unraid 容器配置](https://docs.unraid.net/unraid-os/using-unraid-to-run-docker-containers/managing-and-customizing-containers/) · [Docker 多阶段构建](https://docs.docker.com/build/building/multi-stage/) · [Debian iperf3 包](https://packages.debian.org/trixie/iperf3)
