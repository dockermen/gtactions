# gtactions

专门跑 GitHub Actions 工作流的仓库。**这里不放业务代码**，只放 workflow 定义和产物。

## 为什么单独开一个仓库

代码仓库 `dockermen/21shiji` 的 artifact 配额已经踩过坑：

- GitHub 私有仓库的 artifact 存储**按账号总量**计费，免费额度 500 MiB；
- 账号下 `winlestia` 750.8 MiB + `zhiyoubao-Android` 482.6 MiB 已经超过上限；
- 清空本仓库全部 artifact 之后**仍然报超限** —— 这是账单层面的硬限制，清理绕不过去；
- 而 Release 资产计的是「仓库总大小」，不占 artifact 配额。

所以：产物一律挂 Release，工作流拆到这个仓库，代码仓库保持干净。

## 工作流清单

| 文件 | 触发 | 产物 |
|---|---|---|
| `.github/workflows/build-rust-client.yml` | push / 每周一 / 手动 | `docdl`（CLI）+ `docdl-gui`（桌面窗口）四平台 zip，挂 `rust-latest` Release |

## Rust 客户端

源码在 `dockermen/21shiji` 的 `rust-client` 分支（`rust/` 目录）。

### 跨仓库拉取需要授权

`actions/checkout` 拉别的仓库必须有权限。默认 `GITHUB_TOKEN` 只对当前仓库有效。

**二选一：**

1. **配 PAT（推荐）**：Settings → Secrets and variables → Actions → New repository secret
   - 名字：`RUST_REPO_TOKEN`
   - 值：一个带 `repo` scope 的 classic PAT（或 fine-grained PAT 勾上 `21shiji` 的 `Contents: Read`）
2. **把 `21shiji` 设为 public**：匿名可拉，不需要 secret。

没配 PAT 且仓库是 private 时，`preflight` job 会直接报：

```
无法访问 dockermen/21shiji@rust-client（HTTP 404）
如果是私有仓库，请配置 RUST_REPO_TOKEN
```

### 手动触发

Actions → Build Rust Client → Run workflow，可以指定：

- `source_ref`：`21shiji` 的分支或 tag（默认 `rust-client`）
- `release_tag`：产物挂哪个 Release（默认 `rust-latest`）

### 产物

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows x64 | `docdl-windows-x64.zip` | MSVC 目标，静态链接 CRT |
| macOS arm64 | `docdl-macos-arm64.zip` | Apple Silicon |
| macOS x64 | `docdl-macos-x64.zip` | Intel |
| Linux x64 | `docdl-linux-x64.zip` | glibc 动态链接 |

每个 zip 里含两个可执行文件 + `README.txt`（用法与授权文件路径）：

- `docdl` / `docdl.exe`：命令行版；
- `docdl-gui` / `docdl-gui.exe`：桌面窗口版（egui/eframe，原生窗口，无需浏览器）；
  macOS 包里额外封成 `docdl-gui.app`（带图标，ad-hoc 签名，双击运行）。

### 为什么本地编不出来

开发机是 Windows，但：

- 没装 VS Build Tools → 没有 `link.exe`；
- Git Bash 的 `/usr/bin/link` 会抢占 `link.exe` 这个名字，报 `link: extra operand`；
- 没有 mingw gcc，`x86_64-pc-windows-gnu` 目标也编不了。

所以 Rust 代码只能在 CI 验证。本地只能跑 `cargo metadata` 和 `rustfmt` 做语法检查。

## 相关仓库

- 源码：[dockermen/21shiji](https://github.com/dockermen/21shiji)（分支 `rust-client`）
- Python 版产物：[21shiji releases](https://github.com/dockermen/21shiji/releases/tag/latest-build)
