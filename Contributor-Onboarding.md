# 🔱 Vember-OS: The Contributor Forge

Welcome to the internal blueprint for Vember-OS development. To maintain the **Donnie Django** standard, we utilize GitHub Codespaces to provide a unified, containerized "Forge" for every developer.

---

## 🚀 Rapid Onboarding

Getting into the mesh takes less than three minutes:

1. Navigate to the [Vember-OS Repository](https://github.com/Vember-Web-Solutions/vember-os).
2. Click the green **`<> Code`** button and switch to the **Codespaces** tab.
3. **CRITICAL:** Use the branch selector to choose **`dev`**.
4. Click **"Create codespace on dev"**.

---

## 🔐 Identity & Authentication

Once the terminal initializes, you must verify your identity to the mesh to enable Role-Based Access Control (RBAC):

1. Clear the default environment token:
   ```bash
   unset GITHUB_TOKEN
2. Authenticate with the GitHub CLI

   ```bash
   gh auth login
3. Follow the prompts (GitHub.com > HTTPS > Yes > Login with browser).

---

## 🛠️ The Development Standard (Donnie Django)

To keep our code clean and our terminal-first UI (TUI) consistent, we follow these protocols:

### 1. Indentation Law
- **Type:** Hardware Tabs
- **Width:** 4
- **Enforcement:** The Forge is pre-configured to Format on Save.

### 2. The Face (Visuals)
- **Theme:** Cyber '77 / Vember Magenta.
- **Layout:** Compact menu bar; Activity Bar at the top.

---

## 📦 Engine Commands (Docker Workflow)

Vember-OS runs in isolated nodes. Use these commands to build and test the current image:

| Command | Action |
| :--- | :--- |
| `docker build -t vember-os .` | Builds the current Forge logic into a Node image |
| `docker run -it vember-os` | Launches the Vember-OS Mesh inside a container |
| `uv sync` | Synchronizes local dev dependencies for IDE linting |

---

## ⚡ Power Management

To preserve our project's "Sovereignty" hours:

- **Idle Timeout:** Ensure your Codespaces Settings are set to 15 minutes.
- **Cleanup:** Always close your browser tab when finished to trigger auto-suspend.

---

## 🌑 Secrets & Local Logic

If you need to use local API keys or specific node configurations:

1. Copy `.env.example` to a new file named `.env`.
2. Populate your keys. (The `.env` file is git-ignored and safe).

> **Note:** You must rebuild the Docker image (`docker build`) to incorporate `.env` changes into the container.
