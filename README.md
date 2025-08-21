## 🛠️ Utility Scripts Collection

This repository contains a set of handy Bash scripts designed to make development setup and workflow smoother.
📂 Scripts Overview
1. Install Go Web Frameworks (install_frameworks.sh)

Automates the installation of popular Go web frameworks.

### Features:

    Updates system packages.

    Installs Go if not already installed.

    Installs common frameworks like Gin, Echo, Fiber, Chi, Beego, and Buffalo.

    Cleans up dependencies with go mod tidy.

Usage:

./install_frameworks.sh

2. Logger Generator (generate_logger.sh)

Creates simple logging utility files for Go, Python, or JavaScript projects.

Features:

    Accepts a file extension (go, py, js).

    Creates an APP_LOGS directory with a corresponding log file.

    Provides ready-to-use logging functions for each language.

Usage:

./generate_logger.sh go   # Generates log.go
./generate_logger.sh py   # Generates log.py
./generate_logger.sh js   # Generates log.js

3. Go Version Updater & Runner (go_update_and_run.sh)

Keeps your Go project up-to-date and runs it automatically.

### Features:

    Checks current installed Go version.

    Fetches the latest Go release from golang.org.

    Updates go.mod to the latest Go version if outdated.

    Initializes go.mod if missing.

    Runs main.go with error handling.

Usage:

./go_update_and_run.sh

## ⚡ Requirements

    Linux / WSL / macOS (Bash environment).

    Internet connection for fetching packages and versions.

    Go installed (sudo apt install golang on Debian/Ubuntu).

## ✅ Best Practices

    Run chmod +x <script_name>.sh to make scripts executable.

    Use descriptive commit messages (e.g., chore: add Go version updater script).

    Place scripts in a /scripts directory for better project structure.

📌 Example Project Setup

project-root/
│── main.go
│── go.mod
│── APP_LOGS/
│── scripts/
│    ├── install_frameworks.sh
│    ├── generate_logger.sh
│    └── go_update_and_run.sh
│── README.md

## 💡 Contribution

Feel free to extend these scripts for:

    More frameworks/languages.

    Dockerized setup.

    CI/CD automation.