# 学习日志

## 2026-07-13：环境检查与学习工作区初始化

### 已完成

- Python：3.10.11
- Git：2.50.1
- 建立路线图、课程笔记、练习和项目目录
- 初始化本地 Git 仓库
- 检测到已配置 `MODELSCOPE_API_KEY`（未读取密钥内容）
- 学习者亲手创建虚拟环境：`python -m venv .venv`
- 通过 `.venv\Scripts\python.exe --version` 验证环境，版本为 Python 3.10.11
- 学习者使用 `git ls-remote` 检查 GitHub 仓库连通性
- 学习者使用浅克隆将 Hello-Agents 教材下载到 `materials/hello-agents`
- 验证教材仓库位于 `main` 分支，已关联 `origin`，当前提交为 `6c61693`
- 将外部教材目录 `materials/hello-agents/` 加入学习工作区的 `.gitignore`，并通过 `git status --short` 验证忽略规则生效

### 本次知识点

- CMD 和 PowerShell 使用不同的内置命令；`Test-Path` 属于 PowerShell，不能直接在 CMD 中运行。
- 未激活环境时，也可以直接通过 `.venv\Scripts\python.exe` 使用虚拟环境内的 Python。
- 在 CMD 中使用 `.venv\Scripts\activate.bat` 激活；使用 `deactivate` 退出。
- `Test-NetConnection github.com -Port 443` 可检查到 GitHub HTTPS 端口的 TCP 连通性。
- `git ls-remote <仓库地址> HEAD` 可以在不下载仓库的情况下验证远程 Git 访问。
- `git clone --depth 1` 只获取最新一层提交历史，适合下载用于阅读的教材仓库。
- Git 命令中的相对路径以当前终端目录为基准；从 `materials` 执行 `git -C ..` 指向学习仓库，从仓库根目录执行时则应直接使用 `git status`。
- 外部克隆仓库不应被父级学习仓库重复跟踪，可将其目录写入父级 `.gitignore`。

### 当前任务

从本地教材定位第一章内容，阅读第一课并完成练习 A、B、C；随后使用 ModelScope 完成首次 LLM API 调用。

### 已解决问题：GitHub 仓库克隆首次失败

- 现象：`git ls-remote` 报错，约 21 秒后提示无法连接 `github.com` 的 443 端口。
- 排查：运行 `Test-NetConnection github.com -Port 443`，结果为 `TcpTestSucceeded : True`。
- 处理：网络恢复后再次运行 `git ls-remote`，成功取得远程 `HEAD`；随后完成浅克隆。
- 结论：本次更接近临时网络波动，并非仓库地址、目录或 Git 安装错误。遇到同类问题时，先分别检查 TCP 连通性和 Git 远程访问，不要连续盲目重试克隆。
