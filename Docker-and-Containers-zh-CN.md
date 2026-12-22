# Docker 与容器

[English](https://github.com/iron-water/Chrix/wiki/Docker-and-Containers) · [Wiki 首页](https://github.com/iron-water/Chrix/wiki/Home-zh-CN) · [仓库](https://github.com/iron-water/Chrix/blob/main/README.zh-CN.md) · [下一页 · 桌面与 Linux 应用](https://github.com/iron-water/Chrix/wiki/Desktop-and-Linux-Apps-zh-CN)

Chrix 提供**两个彼此独立的 Docker 兼容端点**（P3 与 P4），经 `CurrentUserOnly` Windows 命名管道承载 Docker Engine HTTP/1.1 API。两者不共享容器状态、不改写系统默认 `docker_engine` 管道，也不会相互回退。[`docker-v1` 契约](https://github.com/iron-water/Chrix/blob/main/api/docker-v1/contract.json) · [`DockerEndpoints.cs`](https://github.com/iron-water/Chrix/blob/main/product/Docker/DockerEndpoints.cs)

| 模式 | Docker context | 命名管道 | 状态所有者 | 后端机制 |
| --- | --- | --- | --- | --- |
| **引擎模式（P3）** | `chrix-engine` | `\\.\pipe\chrix-engine-<SID>` | 客体 `dockerd` | 引擎机内运行真 `dockerd`/`containerd`/`runc`（配持久化数据盘），经私有 vsock `2:4045` 转发。 |
| **隔离模式（P4）** | `chrix` | `\\.\pipe\chrix-docker-<SID>` | `chrixd` | 宿主资源库编排按项目/容器放置的客体 `containerd`、去重只读 EROFS 层、常驻 BuildKit、受限 Ryuk 与预热模板。 |

启动 `chrixd` 时显式开启所需端点：

```powershell
.\chrix.exe daemon --docker-engine ENGINE_NAME --docker-isolated .\isolated-config.json
```

若宿主已安装 Docker Desktop，Chrix 保留原有默认 context 不变；标准 Docker CLI、Compose 与 Buildx 无需修改，直接指定 context 或 `DOCKER_HOST=npipe:////./pipe/...` 即可使用。

## 引擎模式（`chrix-engine`，P3）

- 经私有 vsock `2:4045` 转发 HTTP/1.1（含 `Content-Length`、chunked、keep-alive 与 `Connection: Upgrade` 劫持），每次运行由 32 字节 bootstrap 密钥鉴权（仅驻留客体 root tmpfs）。
- 宿主目录挂载（`Binds` / `Mounts[type=bind]`）与端口发布（`PortBindings` / `PublishAllPorts`）统一经 P1 `share.*`（9P，校验卷与 128 位文件 ID）与 `port.*`（默认 `127.0.0.1` 回环，禁用通配地址）准入。
- 支持容器与数据卷跨 `dockerd` 重启持久化、双服务 Compose 与服务名 DNS、离线构建，以及**引擎机热分叉**（子机保留客体进程且磁盘写入隔离，不继承宿主监听端口）。

## 隔离模式（`chrix`，P4）

- 协商 API 版本 **1.44–1.48**（49 条已声明 P4 路由；未实现返回 `501`，目标不存在返回 `404`）。
- **放置策略**：按 `chrix.placement=container`、`org.testcontainers=true`、`com.docker.compose.project`（每个 Compose 项目独立一台虚拟机，内部 DNS 互通且默认跨项目隔离）或独立单容器虚拟机放置。
- **内容寻址镜像仓**：经校验的 OCI 描述符按只读 EROFS 层去重存储，传输复用 `RangeImageStore` 断点续传。
- **BuildKit 构建机**：常驻 BuildKit Worker 机，同时支持 tar 上下文与 `h2c` BuildKit session 升级。
- **Testcontainers 与受限 Ryuk**：运行真实 Ryuk 容器并经受限中继访问隔离端点，仅能枚举与清理自身会话标签下的资源。

## 容器预热模板秒开

隔离模式下，Chrix 基于不可变平台清单摘要、归一化 `Env`、`Entrypoint`、`Cmd` 与挂载描述符计算规范 SHA-256 模板键。当容器在**接收外部业务流量之前**通过健康检查或授权的 `docker.template.markReady` 确认就绪时，即捕获为热检查点模板；后续同键且挂载为空的新容器直接从模板秒开并轮换身份与随机熵。

- 已有数据卷、不同模板键或已发布端口接收过外部请求的容器**强制走冷启动**，防止跨次状态泄漏。
- **`rc14` 本机实测（PostgreSQL）**：冷创建至健康耗时 **`183.688 s`**；同键两次恢复耗时 **`26.444 s`** 与 **`25.523 s`**，恢复后 SQL 独立写入与冷启动回退对照均成立。

## 验收现状与开放项

`rc14`（及 ARM64 双端点注册）实测结果：

- 两个端点均通过原版 **Testcontainers PostgreSQL 与 Redis** 用例、真实 **Ryuk** 回收、Compose 项目 DNS 隔离、重启持久化、引擎机热分叉，以及 BuildKit session 与 legacy 的镜像 config/层/清单摘要一致性校验（导出包标签与归档字节有差异）。
- **开放项**：与运行中 **Docker Desktop** 的实机共存仍待验证（测试宿主无 Docker Desktop 进程、服务、管道或 `desktop-linux` context）。复验入口：[`tests/oci/amd64/integration.py`](https://github.com/iron-water/Chrix/blob/main/tests/oci/amd64/integration.py)（`--smoke --require-desktop`）。
