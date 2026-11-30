# Claude Code 终端 · GHCR 交付报告

日期：2026-11-30
状态：最终包为 **r3**。r2 包（已提交平台）发现 compose 缺陷，已作废；r3 在 157 上完成重装回归。aarch64 真机验证仍待 ARM 机器。

## 0. 修订记录（重要）

| 版本 | x86_64 SHA-256 / 大小 | 结论 |
| --- | --- | --- |
| v1.0.0（初版） | 0e6529ea…9385 / 3140 B | 作废：lang 分号截断 |
| v1.0.0-r2 | d701c592…c9c8 / 3141 B | **作废**：compose 指向本地镜像，干净机装不上 |
| v1.0.0-r3 | 2cfa6de7…8b2a / 3142 B | 最终包，157 回归 PASS |

r2 的 compose 实际内容是：

```yaml
image: claude-code-terminal:1.0.0
pull_policy: never
```

在删除本地 tag 的干净环境执行 `docker compose up -d` 返回 rc=1：
`Error response from daemon: No such image: claude-code-terminal:1.0.0`。
这是打包目录里残留的旧 compose 被 `scripts/make-package.sh` 原样带入导致的；仓库 `packaging/docker-compose.yml` 本身是对的。r2 在 157 上曾经通过，是因为本机已经预热了 `claude-code-terminal:1.0.0` 镜像，compose 直接复用了本地 tag；删除本地 tag 后即复现上述失败。r3 已从仓库重新构建，compose 为 `image: ghcr.io/642671/claude-terminal:1.0.0`，无 `pull_policy`。

## 1. 仓库与 CI
- 仓库（public）：https://github.com/642671/claude-terminal
- 内容：app 源码、Dockerfile、packaging、scripts、tests、CI workflow
- CI：`.github/workflows/build-and-push.yml`
- 已加保护：只有 `v1.0.0` 标签或手动 dispatch 才重建镜像；`v1.0.0-r2/r3` 这类发包标签不再触发镜像重建，避免 `:1.0.0` 的 digest 被无意移动。
- 镜像可见性：public；157 上无 `~/.docker/config.json` 也能取 manifest。

## 2. 镜像

`ghcr.io/642671/claude-terminal:1.0.0`（多架构 manifest list）。

当前标签（2026-11-30T09:50Z 由 r2 标签触发的 CI 重建）：

| 架构 | digest |
| --- | --- |
| index | sha256:5d8322ce752241f57b88f7d5b5557a0a7e2e8b08d46beee6e9d3aa9df1457bf3 |
| linux/amd64 | sha256:97eb296e7bb2d1060029084ba53a8c39a6938d3dee8841d381ec8824f0f355ef |
| linux/arm64 | sha256:5d16c5e320402591223e232443c0cfef9bc2db3c442a21b3c59f9d667ca3fe04 |

此前完成运行时全量验证的是 08:39Z 的构建（amd64 `sha256:dd9e5550…bfc`，run 46383467201）。两次构建来自同一源码树，镜像 digest 因 COPY 层 mtime 不同而变化。逐文件核对结果：

- `app/` 共 681 个文件，SHA-256 全部一致；
- `/usr/local/bin/claude-real` = `a2df1f41…d026`，一致；
- `/usr/local/bin/ttyd` = `8a217c96…4f55`，一致；
- `/usr/local/bin/claude`（wrapper）= `1bc9ef2c…3226`，一致。

因此当前 `:1.0.0` 与已验证镜像在运行内容上等价，差异仅为 layer 元数据。

匿名验证：无凭据请求 token + manifest 返回 200，`Docker-Content-Digest` = 5d8322…。157 单流拉取受 GHCR CDN 限速（约 130 KB/s），本次未重新下完整个 187 MB 层；改用逐文件哈希确认内容等价。普通网络下 `docker pull` 不受影响。

## 3. 最终应用包（`dist/`）

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| claude-code-terminal_1.0.0_x86_64.tar.gz | 3142 B | 2cfa6de76a6f3a3b207f6298615cf6fb78715a6bb5758ab98679b11702768b2a |
| claude-code-terminal_1.0.0_aarch64.tar.gz | 3142 B | 9a5619089a39ff712e4455c1edd29531a978649a149dd760e2aa296aa686c053 |

- 每个包严格 4 个文件：config.ini / docker-compose.yml / claude-code-terminal.lang / claude-code-terminal.svg
- compose：`ghcr.io/642671/claude-terminal:1.0.0`，无 `pull_policy`
- config.ini：x86_64 包 platform=x86_64，aarch64 包 platform=aarch64
- lang：23 个语言段、42 行分号已改为逗号，包内 `;` 计数为 0

### lang 截断根因
TOS 的 INI 解析把 `;` 当注释起始。原 lang 的 `release_note` / `important` 在第一个 `;` 处被截断，平台 Parse Result 只显示半句。r3 把所有 42 处分号替换为逗号，并保留 23 个语言段。

## 4. 157 真机回归（r3 x86_64）

- 环境：`10.18.15.157`，x86_64，SSH 9222；删除 `claude-code-terminal:1.0.0` / `:1.0.0-x86_64` 本地 tag，模拟干净机
- 包：`2cfa6de7…8b2a`，3142 B；解压到 `/home/test/cc-build/v-r3`，复用已有 `data/`
- `docker compose config --images` → `ghcr.io/642671/claude-terminal:1.0.0`
- 匿名 manifest：200，digest 5d8322…
- `docker compose up -d`：容器启动，`healthy`（约 7 s）
- `/health`：`{"status":"ok","version":"1.3.0","configured":true}`
- 非 root：`uid=1000(node)`；`User=1000:1000`；`ReadonlyRootfs=true`；`CapDrop=[ALL]`；`no-new-privileges:true`
- 端口：`8080/tcp -> 0.0.0.0:19180`
- `claude -p`（mock 上游）：rc=0，返回 mock 回复
- `compose stop`：容器 `Exited (0)`，19180 端口关闭
- `compose start`：恢复 healthy，`/health` 200
- `compose down`：容器与网络移除；`data/config.json`（180 B）保留
- 再次 `compose up -d`：7 s healthy，`configured=true`，配置持久化

结论：r3 x86_64 包在 157 上通过安装、启动、端口、健康检查、非 root、停止/启动/卸载重装回归。

## 5. 发布与平台

- 旧 `v1.0.0`：SUPERSEDED（lang 分号）—— https://github.com/642671/claude-terminal/releases/tag/v1.0.0
- `v1.0.0-r2`：SUPERSEDED（compose 指向本地镜像，已提交平台但不可用）—— https://github.com/642671/claude-terminal/releases/tag/v1.0.0-r2
- `v1.0.0-r3`：最终资产，x86_64 + aarch64 包和 `.sha256` —— https://github.com/642671/claude-terminal/releases/tag/v1.0.0-r3

平台侧：已提交的 r2 版本需要撤回后用 r3 重新提交；未获授权前不执行平台操作。

## 6. aarch64
- arm64 镜像已发布（digest 见上），应用包 platform=aarch64，静态检查通过
- 真机运行验证待 ARM 机器空出，另行报告

## 7. 平台记录（2026-11-30）

- r2 撤回（纠错，非上架动作）：
  - x86_64 app `ab8d4f37-2096-4ecf-87dc-7d6e6ef8fe09` / version `517e5aa0-566e-4896-9374-15192e80d0a3`，撤回前 status=0；`POST .../withdraw` → HTTP 200 `{"message":"withdrawn"}`；回读 status=4
  - aarch64 app `c142404d-07a3-4ec2-b27b-f5ddf865d91c` / version `559571a3-6140-424e-a7eb-1fe81796695e`，撤回前 status=0；同上 HTTP 200 → status=4
- r3 提交（只提交，不点上架/通过）：
  - x86_64 version `99adc1c2-795b-4cad-9125-753262394f22`，task `e2958590-e31c-49ec-979c-a31966536496`；Parse Result 3142 B / 2cfa6de7… / x86_64 / 1.0.0；status=0
  - aarch64 version `510fa763-d99d-43f6-ae8f-00d147b97eb1`，task `cf6f73ad-5669-4bd2-8d77-5f00574943d8`；Parse Result 3142 B / 9a561908… / aarch64 / 1.0.0；status=0
- App 记录回读：current_version=1.0.0，versions_status=1，status=2
