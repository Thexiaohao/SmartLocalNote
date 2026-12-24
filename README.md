# SmartLocalNote

本地优先（Local-First）的轻量知识工作台：所有笔记与附件均以真实磁盘明文文件保存在程序同级 `data/` 目录，支持 Markdown 编辑、PDF/Excel/Word 等文件预览、跨格式 `[[...]]` 坐标胶囊、知识树、待办聚合、全局搜索与可选 AI 助手。

- 后端：FastAPI + Uvicorn + 纯静态 ES6 前端（零 Node 构建）
- 桌面壳：可选 `pywebview`（Windows 使用 WebView2）
- 平台：Windows 为完整功能目标平台（含托盘守护进程/系统回收站），Linux/macOS 可运行 Web 模式

## 安装

要求 Python 3.11（CI 使用 3.11；代码需 Python 3.9+，建议 3.11/3.12）。

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\python.exe -m pip install -r requirements.txt
# Linux / macOS
.venv/bin/python -m pip install -r requirements.txt
```

依赖清单见 `requirements.txt`。Windows 专用的 `winotify` 仅在 `sys_platform == "win32"` 时安装。

## 用法

```bash
# Web 模式（推荐开发/跨平台）：仅启动本地 HTTP 服务
python main.py --web-only

# 桌面模式（需已安装 pywebview；Linux 无显示环境会自动回退到 Web 模式）
python main.py

# 指定端口 / 监听地址
python main.py --web-only --host 127.0.0.1 --port 8765
```

启动后访问终端输出的本地地址（默认 `http://127.0.0.1:8765`）。首次启动会在 `data/` 下创建默认 JSON 索引，并在存在 `assets/demo_seed/` 时释放演示笔记。

更多功能与快捷键见 [`使用教程.md`](使用教程.md)；开发背景见 [`DEV_HANDOFF.md`](DEV_HANDOFF.md)，详细规格见 [`SPEC.md`](SPEC.md)。

## 验证

当前仓库未内置自动化测试套件，可先做语法检查与核心 I/O 冒烟验证：

```bash
# 1. 语法检查（无需安装第三方依赖）
python -m py_compile main.py config.py core/*.py api/*.py scripts/*.py

# 2. 安装依赖后启动 Web 模式自检
python main.py --web-only
# 另开终端检查接口
curl http://127.0.0.1:8765/api/system/info
```

Windows 打包见 `build_exe.bat`、`SmartLocalNote.spec` 和 `.github/workflows/build-windows-exe.yml`。
