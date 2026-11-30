# Claude Code 终端 · GHCR 迁移交付报告

日期：2026-11-30
状态：镜像已发布到公开 GHCR 包，157 上匿名拉取 + 重装 + 全量复验通过；aarch64 真机验证待 190 审核机空出。

## 1. 仓库与 CI
- 仓库（public）：https://github.com/642671/claude-terminal
- 内容：app 源码、Dockerfile、packaging、scripts、tests、CI workflow
- CI：`.github/workflows/build-and-push.yml`（workflow_dispatch / v* tag），用 Actions `GITHUB_TOKEN` 构建推送，token 不落盘、不进仓库/日志
- 最近成功 run：46383467201
- 包可见性：`gh api /users/642671/packages/container/claude-terminal --jq .visibility` → `public`
- 旧仓库 `642671/claude-terminal-nas` 与旧包保持原样，未改动

## 2. 镜像
镜像：`ghcr.io/642671/claude-terminal:1.0.0`（多架构 manifest list）

| 架构 | digest |
| --- | --- |
| 多架构 index | sha256:dd9e5550d4080bb036dad95ed98c1bdc85caa5c88dd1d9edc2ca17f96c303bfc |
| linux/amd64 | sha256:79ea1acd0832746bf98d26fce90d5a4a1c71289bfb97222a2e61fd44105fdcca |
| linux/arm64 | sha256:9db02608f8ad47c218a90a5dae0722c0dedd58f0121df5351a65ce920a471124 |

匿名可拉验证：
- 无凭据 token 端点 200；manifest 请求 200，`Docker-Content-Digest` 与 index digest 一致
- 157 上已删除 `~/.docker/config.json`（无任何凭据），`docker pull ghcr.io/642671/claude-terminal:1.0.0` 成功，`RepoDigests` = `ghcr.io/642671/claude-terminal@sha256:dd9e5550…`

## 3. 应用包（`claude-code-terminal/dist/`）
| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| claude-code-terminal_1.0.0_x86_64.tar.gz | 3140 B | 0e6529ea556bd470d6cd0fe7aaad2756820add9beeefac00383d4e155a079385 |
| claude-code-terminal_1.0.0_aarch64.tar.gz | 3139 B | 52d14e471edc41dbb6e1bcb3760b120663a368b3579d60fa553836c623310ccf |

- 每个包严格 4 个文件：config.ini / docker-compose.yml / claude-code-terminal.lang / claude-code-terminal.svg
- compose：`image: ghcr.io/642671/claude-terminal:1.0.0`，已去掉 `pull_policy: never`
- config.ini：x86_64 包为 x86_64，aarch64 包为 aarch64
- 旧本地镜像 tar 保留在 `dist/legacy-local-image/`，旧包保留在 `dist/legacy-claude-terminal-nas/`

## 4. 157 安装与实测
- 安装方式：解压 x86_64 包到 `/home/test/cc-build/install-public-20261130-164317`，沿用原 `data/`
- 容器：`claude-code-terminal`，镜像 `ghcr.io/642671/claude-terminal:1.0.0`（image id = index digest dd9e5550…）
- 拉取：删旧容器与旧本地 tag 后，匿名 `docker pull` 成功（Digest 与发布一致）
- `/health`：`{"status":"ok","version":"1.3.0","configured":true}`
- 非 root：`uid=1000(node)`，容器 `User=1000:1000`；`ReadonlyRootfs=true`；`CapDrop=["ALL"]`；`no-new-privileges:true`
- `claude -p`（自定义模型 mock 上游）：rc=0，返回「你好，我是 mock 模型。你刚才说：…」
- 未配置模型（空 `/data` 全新容器）：rc=2，打印“只使用你自己的模型、不使用 Anthropic 官方登录”，未进入任何官方登录流程
- 网页终端：未登录 `/ttyd/` 401，登录后 200；WebSocket `tty` 子协议握手成功，渲染 Claude Code v2.1.332（模型 mock-claude），网页内提问收到 mock 回复
- Key 不泄漏：docker logs 0 次、容器 env 0 次、`/health` 0 次、`/api/state` 仅掩码（sk-****7890 / sk-****5678）；`/api/config` 仅 `key_masked`；镜像内 `/data` 无 config.json；`/data/home` 143 个文件 0 命中真实 key
- 配置持久化：重装前后 conversations 9、messages 20、workspaces 3、bots 1，model=mock-claude 不变；key sha256 前缀 1adef5174645、访问密码 sha256 前缀 dd89a0e73be5 不变；`docker restart` 后上述结果仍一致

## 5. 备注
- 157 直连 ghcr CDN 只有约 30–50 KB/s（271 MB 压缩层）；本次经局域网代理 `10.18.15.119:7897` 下载层并用 `docker load` 预热，随后仍执行了真实匿名 `docker pull`（无凭据、digest 与发布一致）。普通网络下用户直接 `docker pull` 不受影响。
- 已知小问题（不影响功能）：未登录访问 `/ttyd` 时 `server.js` 在 `requireAuth` 已发 401 后又调用 `sendText`，日志出现 `ERR_HTTP_HEADERS_SENT`，客户端仍收到 401。
- ttyd 未启用 `--credential`，`/ttyd/token` 返回空 token；终端访问控制由 Web 登录会话承担。

## 6. aarch64
- arm64 镜像已发布（digest 见上），应用包 platform=aarch64
- 真机运行验证待 190 审核机空出，另行报告