# Desktop ai assistant
Desktop ai assistant, to help you with general information orgnize your day

[中文](README_zh.md) | English

Voice AI assistant for the Quectel Pi. It uses Gemini Live, the Pi microphone,
and its speaker. This Demo Implemented on the [Quectel Pi Smart Single-Board Computer](https://www.quectel.com.cn/quectel-pi/documentation-center).

![](docs/assets/main.jpg)

## Features

- Voice interaction using the Quectel Pi microphone and speaker
- Gemini Live streaming for natural, real-time conversations
- Reminders stored locally and spoken when they become due
- Local to-do and note management using SQLite
- Current weather lookup and recent news headlines
- General Instant Answer queries
- Automatic startup on the Quectel Pi with a systemd service

## Project Structure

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

- `src/app.py` — application entry point
- `src/main.py` — assistant lifecycle and signal handling
- `src/live_session.py` — Gemini Live session integration
- `src/audio.py` — microphone and speaker handling
- `src/config.py` — model, tool, and prompt configuration
- `src/live_data.py` — weather and news lookup
- `src/personal_data.py` — local to-dos and notes
- `src/reminders.py` — reminder storage and scheduling
- `src/tests/` — unit tests
- `setup_service.sh` — creates the virtual environment and installs the systemd service
- `start.sh` — starts the assistant with the project virtual environment
- `quectel-pi-ai-assistant.service` — systemd service template

## Hardware Requirements

- Quectel Pi M2 single-board computer
- Cavity Speaker Type B, 8Ω 2W
- 5V Fan, 1.25mm interface (1 × 2 pins)

### Software

- OS: Debian 13 (the Quectel Pi M2 factory image; no reflash needed)
- Python 3.9 or newer; `venv` is optional and there are no third-party runtime dependencies

## 🚀 Installation and running

1. On the board, install Git and clone the repository:

```bash
sudo apt update
sudo apt install -y git
cd ~/projects
git clone https://github.com/Quectel-Pi/demo-desktop-ai-assistant.git
cd demo-desktop-ai-assistant
```

2. Create a Gemini API key at [Google AI Studio](https://aistudio.google.com/api-keys).
Keep it available for the setup prompt.

3. Run the setup script with root privileges. It creates the Python virtual
environment, installs `src/requirements.txt`, prompts for the Gemini API key,
and installs and starts the systemd service. Enter the key when prompted:

```bash
sudo bash setup_service.sh
```

After setup, restart the service to apply the project and configuration:

```bash
sudo systemctl restart quectel-pi-ai-assistant
```

Check that it is running and follow its logs:

```bash
sudo systemctl status quectel-pi-ai-assistant
journalctl -u quectel-pi-ai-assistant -f
```

To run the assistant manually instead of through the service, use:

```bash
./start.sh
```

## Demos

1. **Introduction**

   https://github.com/user-attachments/assets/8035b899-cf08-4b90-a1f4-c99ecf6f74a1

2. **Ask about the weather**

   https://github.com/user-attachments/assets/96cf3485-dc31-43bb-be13-242616097107

3. **Create a to-do list**

   https://github.com/user-attachments/assets/db57eda1-3ccd-4772-8c15-91ae8d7c1d2d

4. **Get the latest news**

   https://github.com/user-attachments/assets/0f24a2ba-01a7-4479-9b05-c23146db9465


## 📮 Reporting issues

If you run into a problem, post a technical question in the [Quectel Pi developer forum](https://forumschinese.quectel.com/c/quectel-pi/58); our support team will help. Issues and pull requests that improve this project are welcome.


## Tests

Run the test suite from the project root:

```bash
PYTHONPATH=src python -m unittest discover -s src/tests -v
```