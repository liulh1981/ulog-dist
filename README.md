# Ulog 编译产物发布仓库

本仓库仅用于发布 **Ulog 的编译产物**（各平台二进制），**不包含源码**。

- 源码仓库（私有）：`github.com/liulh1981/Ulog`
- 产物发布：见本仓库 [Releases](../../releases)

---

## 下载与运行

在 [Releases](../../releases) 页面按系统/架构下载对应二进制：

| 文件 | 平台 |
|---|---|
| `ulog_linux_amd64` | Linux x86_64 |
| `ulog_linux_arm64` | Linux ARM64 |
| `ulog_darwin_amd64` | macOS x86_64 |
| `ulog_darwin_arm64` | macOS Apple Silicon |
| `ulog_windows_amd64.exe` | Windows x86_64 |

```bash
# 示例：Linux
chmod +x ulog_linux_amd64
./ulog_linux_amd64 --version
```

查看并转发日志（实时 Web 界面默认 :8080）：

```bash
./ulog_linux_amd64 follow app.log
./ulog_linux_amd64 stdin 'npm run dev' --fallthrough
```

完整命令参考见源码仓库的 `docs/command-reference.md`。

---

## Docker 运行

镜像同时发布在 **Docker Hub `liulh1981/ulog`**（或按版本从 Releases 构建）：

```bash
docker pull liulh1981/ulog:latest
docker run --rm -p 8080:8080 liulh1981/ulog --version
```

多节点汇聚示例（center + agent）参见源码仓库 `deploy/docker-compose.yaml`。

---

## 版本说明

- 版本号遵循语义化版本：`v0.1.0`、`v0.2.0` …
- 每个 tag 由发布流水线自动编译并生成 Release，发布流程不经过本仓库（由私有源码仓库的 GitHub Actions 驱动）。

## 源码获取

本仓库仅面向公众发布编译产物；需要源码接入（Go 库方式）的团队/客户请联系仓库维护者开通私有源码仓库的协作者权限。
