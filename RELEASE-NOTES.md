# Claude Code 终端 1.0.0-r3

TOS 7 Docker 应用包（x86_64 / aarch64）。

## 修复

- **打包 compose 修正**：r2 误带 `image: claude-code-terminal:1.0.0` + `pull_policy: never`，干净机安装会报 `No such image`；此前 157 能通过，是本机预热了同名本地镜像、compose 直接复用，掩盖了缺陷。r3 改为 `ghcr.io/642671/claude-terminal:1.0.0`，由平台匿名拉取公开镜像。
- **lang 分号截断修正**：23 个语言段、42 行 `;` 改为 `,`，避免 TOS INI 解析把 `release_note` / `important` 截断。
- **CI 保护**：只有 `v1.0.0` 标签或手动 dispatch 才重建镜像，`-rN` 发包标签不再移动镜像 digest。

## 资产

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| claude-code-terminal_1.0.0_x86_64.tar.gz | 3142 B | 2cfa6de76a6f3a3b207f6298615cf6fb78715a6bb5758ab98679b11702768b2a |
| claude-code-terminal_1.0.0_aarch64.tar.gz | 3142 B | 9a5619089a39ff712e4455c1edd29531a978649a149dd760e2aa296aa686c053 |

每个包包含 4 个文件：`config.ini`、`docker-compose.yml`、`claude-code-terminal.lang`、`claude-code-terminal.svg`。

## 验证

- 157（x86_64）：删除本地镜像 tag 后，compose 引用 GHCR；容器 healthy，`/health` 200，19180 监听，非 root（uid 1000），`claude -p` rc=0
- stop / start / down / up 均正常，`data/` 配置持久化
- 镜像 tag `1.0.0` 当前 index `sha256:5d8322ce…`；与已完成运行时验证的 `dd9e5550…` 逐文件哈希一致（app 681 文件、claude-real、ttyd、wrapper）

## 说明

- `v1.0.0`、`v1.0.0-r2` 均已作废，请使用本版本资产。
- aarch64 包已构建并通过静态检查；ARM 真机回归待设备空出后补充。