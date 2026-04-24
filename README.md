# PhpStorm Lite Config 🚀

This repository contains optimized configuration files for PhpStorm to make it run lighter, smoother, and more RAM-efficient. These settings are compatible with **all versions** from **2022.3 to 2026.1+**.

## 📁 Included Configs

| File | Description |
| :--- | :--- |
| `phpstorm64.vmoptions` | Optimized memory settings (6GB Heap) and JVM tweaks. |
| `disabled_plugins.txt` | A list of 20+ heavy/unnecessary plugins to disable for faster startup. |
| `project-module-sample.iml` | Example of directory exclusions (`node_modules`, `storage`) to prevent indexing lag. |

## 🛠 How to Apply (Universal Method)

The easiest way to apply these settings regardless of your version or OS:

### 1. Memory Settings
1. Open PhpStorm.
2. Go to **Help > Edit Custom VM Options**.
3. Copy the content from `jetbrains-configs/phpstorm64.vmoptions` into that file.
4. Restart PhpStorm.

### 2. Disable Heavy Plugins
1. Open PhpStorm.
2. Go to **Settings (Ctrl+Alt+S) > Plugins**.
3. Manually disable the following categories if you don't use them:
   - **AI-Powered:** AI Assistant, ML Ranking.
   - **Microservices:** Docker, Kubernetes, Swagger.
   - **Legacy VCS:** Subversion, Mercurial, Perforce.
   - **Other Frameworks:** Drupal, WordPress, Joomla.
   - **Collaboration:** Space, Code With Me.

### 3. Project Exclusions (Crucial for Speed)
In your project, ensure heavy folders are marked as **Excluded**:
- Right-click `node_modules` > **Mark Directory as > Excluded**.
- Right-click `storage` (in Laravel) > **Mark Directory as > Excluded**.

## ⚡ Recommended Manual Tweaks
- **Disable Code Vision:** `Settings > Editor > Inlay Hints > Code Vision` (Uncheck all).
- **Disable Breadcrumbs:** `Settings > Editor > General > Breadcrumbs` (Set to None).
- **Disable Sync on Focus:** `Settings > Appearance & Behavior > System Settings` (Uncheck "Synchronize files on frame activation").

---

## 🤝 Contributing
If you guys wanted to add anything for reducing ram usage, you can commit here or make a PR. feel free. 
This config is aimed to support all modern JetBrains environments.
