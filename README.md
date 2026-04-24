# PhpStorm Lite Config 🚀

This repository contains optimized configuration files for PhpStorm to make it run lighter, smoother, and more RAM-efficient, specifically tuned for Laravel development.

## 📁 Included Configs

| File | Description |
| :--- | :--- |
| `phpstorm64.exe.vmoptions` / `phpstorm64.vmoptions` | Optimized memory settings (6GB Heap) and JVM tweaks. |
| `disabled_plugins.txt` | A list of 20+ heavy/unnecessary plugins to disable for faster startup. |
| `project-module-sample.iml` | Example of directory exclusions (`node_modules`, `storage`) to prevent indexing lag. |

## 🛠 How to Apply

### 1. Memory Settings
Copy the appropriate VM options file to your JetBrains config directory:
- **Windows:** `%APPDATA%\JetBrains\PhpStorm2023.3\phpstorm64.exe.vmoptions`
- **Linux:** `~/.config/JetBrains/PhpStorm2023.3/phpstorm64.vmoptions`

### 2. Disable Heavy Plugins
Copy `jetbrains-configs/disabled_plugins.txt` to:
- **Windows:** `%APPDATA%\JetBrains\PhpStorm2023.3\disabled_plugins.txt`
- **Linux:** `~/.config/JetBrains/PhpStorm2023.3/disabled_plugins.txt`

### 3. Project Exclusions
In your project, ensure `node_modules` and `storage/framework` are marked as **Excluded** in `Settings > Project > Project Structure`.

## ⚡ Recommended Manual Tweaks
- **Disable Code Vision:** `Settings > Editor > Inlay Hints > Code Vision` (Uncheck all).
- **Disable Synchronize on Frame Activation:** `Settings > Appearance & Behavior > System Settings`.

---

## 🤝 Contributing
If you guys wanted to add anything for reducing ram usage, you can commit here or make a PR. feel free.
