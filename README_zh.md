# 桌面 AI 助手
桌面 AI 助手，为您提供常规信息并帮助安排日常事务。

中文 | [English](README.md)

这是一款适用于 Quectel Pi 的语音 AI 助手，使用 Gemini Live、开发板的麦克风和扬声器。本演示基于 [Quectel Pi 智能单板计算机](https://www.quectel.com.cn/quectel-pi/documentation-center)实现。

![](docs/assets/main.jpg)

## 功能

- 使用 Quectel Pi 的麦克风和扬声器进行语音交互
- 通过 Gemini Live 流式对话，实现自然、实时的交流
- 在本地保存提醒事项，并在到期时语音播报
- 使用 SQLite 管理本地待办事项和笔记
- 查询实时天气和近期新闻
- 查询一般即时问答
- 通过 systemd 服务在 Quectel Pi 上自动启动

## 项目结构

```text
demo-desktop-ai-assistant/
├── docs/
│   ├── assets/
│   │   └── main.jpg
├── src/
│   ├── app.py
│   ├── audio.py
│   ├── config.py
│   ├── duckduckgo_search.py
│   ├── live_data.py
│   ├── live_session.py
│   ├── main.py
│   ├── personal_data.py
│   ├── reminders.py
│   ├── requirements.txt
│   └── tests/
│       ├── __init__.py
│       ├── test_duckduckgo_search.py
│       ├── test_live_data.py
│       ├── test_personal_data.py
│       └── test_reminders.py
├── LICENSE
├── README.md
├── quectel-pi-ai-assistant.service
├── setup_service.sh
└── start.sh
```

- `src/app.py` — 应用程序入口
- `src/main.py` — 助手生命周期和信号处理
- `src/live_session.py` — Gemini Live 会话集成
- `src/audio.py` — 麦克风和扬声器处理
- `src/config.py` — 模型、工具和提示词配置
- `src/live_data.py` — 天气和新闻查询
- `src/personal_data.py` — 本地待办事项和笔记
- `src/reminders.py` — 提醒事项存储和调度
- `src/tests/` — 单元测试
- `setup_service.sh` — 创建 Python 虚拟环境并安装 systemd 服务
- `start.sh` — 使用项目虚拟环境启动助手
- `quectel-pi-ai-assistant.service` — systemd 服务模板

## 硬件要求

- Quectel Pi M2 单板计算机
- B 型腔体扬声器，8Ω 2W
- 5V 风扇，1.25mm 接口（1 × 2 针）

### 软件要求

- 操作系统：Debian 13（Quectel Pi M2 出厂镜像，无需重新刷机）
- Python 3.9 或更高版本；可选使用 `venv`，运行时无需第三方依赖

## 🚀 安装和运行

1. 在开发板上安装 Git 并克隆仓库：

```bash
sudo apt update
sudo apt install -y git
cd ~/projects
git clone https://github.com/Quectel-Pi/demo-desktop-ai-assistant.git
cd demo-desktop-ai-assistant
```

2. 在 [Google AI Studio](https://aistudio.google.com/api-keys) 创建 Gemini API 密钥，并准备在安装过程中输入。

3. 使用 root 权限运行安装脚本。脚本会创建 Python 虚拟环境、安装 `src/requirements.txt` 中的依赖、提示输入 Gemini API 密钥，并安装和启动 systemd 服务。出现提示时输入 API 密钥：

```bash
sudo bash setup_service.sh
```

安装完成后，重启服务以应用项目和配置：

```bash
sudo systemctl restart quectel-pi-ai-assistant
```

检查服务状态并查看运行日志：

```bash
sudo systemctl status quectel-pi-ai-assistant
journalctl -u quectel-pi-ai-assistant -f
```

如果要手动运行助手而不使用服务，请执行：

```bash
./start.sh
```

## 演示

1. **简介**

   https://github.com/user-attachments/assets/8035b899-cf08-4b90-a1f4-c99ecf6f74a1

2. **查询天气**

   https://github.com/user-attachments/assets/96cf3485-dc31-43bb-be13-242616097107

3. **创建待办事项列表**

   https://github.com/user-attachments/assets/db57eda1-3ccd-4772-8c15-91ae8d7c1d2d

4. **获取最新新闻**

   https://github.com/user-attachments/assets/0f24a2ba-01a7-4479-9b05-c23146db9465

## 📮 问题反馈

如果遇到问题，请在 [Quectel Pi 开发者论坛](https://forumschinese.quectel.com/c/quectel-pi/58)发布技术问题，我们的支持团队会提供帮助。欢迎提交改进本项目的 Issue 和 Pull Request。

## 测试

在项目根目录运行测试套件：

```bash
PYTHONPATH=src python -m unittest discover -s src/tests -v
```