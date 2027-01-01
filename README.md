# Lighting Launcher ⚡

**Lighting Launcher** is a fast, lightweight, open-source Minecraft launcher built with Python. Designed for speed and simplicity, it lets you manage Minecraft versions, configure game directories, and launch straight into the game without the bloat of heavy third-party launchers.

## ✨ Features
* **Fast Version Launching:** Quickly select, download, and launch vanilla or modded Minecraft versions.
* **Lightweight & Clean UI:** Built with Python for minimal memory usage and a distraction-free interface.
* **Custom Profiles & RAM Allocation:** Easily adjust allocated memory (JVM arguments) and manage multiple game directories.
* **Offline & Account Support:** Supports standard login workflows so you can jump into singleplayer or multiplayer servers smoothly.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Core Libraries:** `minecraft-launcher-lib` (for version management & launching)

## 🚀 Installation & Usage
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd lighting-launcher
   ```
2. **Install the required packages:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Start the launcher:**
   ```bash
   python main.py
   ```

## 📂 Project Structure
```text
lighting-launcher/
├── main.py              # Main entry point and UI for the launcher
├── requirements.txt     # Python dependencies
├── .gitignore           # Excludes local game files, logs, and cache
└── README.md            # Project documentation
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.
