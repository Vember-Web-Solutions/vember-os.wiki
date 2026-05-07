# 🔱 Vember-OS: The Contributor Forge

Welcome to the internal blueprint for Vember-OS development. To maintain the **Donnie Django** standard of development, we utilize GitHub Codespaces to provide a unified, containerized "Forge" for every developer.

---

## 🚀 Rapid Onboarding
Getting into the mesh takes less than three minutes:
1. Navigate to the [Vember-OS Repository](https://github.com/your-username/your-repo).
2. Click the green **`<> Code`** button and switch to the **Codespaces** tab.
3. Click **"Create codespace on dev"**.

> [!TIP]
> [cite_start]The Forge automatically builds the environment using our `Dockerfile` (Debian Bookworm) and `uv` for lightning-fast dependency management[cite: 1, 2, 3].

---

## 🛠️ The Development Standard (Donnie Django)
To keep our code clean and our terminal-first UI (TUI) consistent, the following laws are enforced in the Forge:

### 1. Indentation Law
* **Type:** Hardware Tabs
* **Width:** 4
* **Enforcement:** The Forge is configured to **Format on Save** and **Format on Paste**.

### 2. The Face (Visuals)
* **Theme:** Cyber '77 (Neon/Dark)
* **Layout:** Compact menu bar with the Activity Bar moved to the top.
* **Terminal:** The **Vember CLI** (Magenta) is the primary engine interface.

---

## 💻 Terminal Commands
The Forge uses `uv` for dependency and environment isolation.

| Command | Action |
| :--- | :--- |
| `uv run python main.py` | Launches the Vember-OS Mesh |
| `uv sync` | [cite_start]Synchronizes all dependencies from `uv.lock` [cite: 3] |
| `uv add <package>` | Adds a new dependency to the project |

---

## ⚡ Power Management
To preserve our project's "Sovereignty" hours on the free tier:
* **Idle Timeout:** Please ensure your [Codespaces Settings](https://github.com/settings/codespaces) are set to **5 or 10 minutes**.
* **Environment:** We use `PYTHONUNBUFFERED=1` to ensure real-time terminal logging.

---

## 🌑 Secrets & Local Logic
If you need to use local API keys or specific node configurations:
1. Copy `.env.example` to a new file named `.env`.
2. Populate your keys. (The `.env` file is git-ignored and safe from leaks).
3. Restart your terminal sessions.

**The Forge is open. Let's build the Mesh.** 🔱💻🚀
