# Minecraft 1.20.1 Forge Server

Shared modded Minecraft **1.20.1** server repository (**Forge `47.4.10`**) containing the `mods/`, `config/`, `world/` save, and server configuration files so anyone in the group can pull and host.

---

## Prerequisites

* **Java 17 (64-bit):** Required for Minecraft 1.20.1 / Forge `47.4.10` (newer versions such as Java 21 or Java 25 will cause mixin/ASM crashes).
* **RAM:** At least **8–12 GB** free system memory (default allocation in `user_jvm_args.txt` is `-Xmx12G`) --> u can adjust this to like 4G (4gb) or 6G (6gb) if ur running out of ram.
* **Git** installed locally.

---

## First-Time Setup (New Host)

Because `libraries/` and the base server JARs are excluded via `.gitignore`, each new host must generate them once after cloning:

1. **Clone the repository:**
   ```bash
   git clone <YOUR_REPO_URL>
   cd <YOUR_REPO_FOLDER>
   ```
2. **Install Forge Server (`1.20.1-47.4.10`):**
   * Download the **Forge `1.20.1 - 47.4.10` Installer** from [files.minecraftforge.net](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html).
   * Run the installer, select **Install server**, and set the target directory to your cloned server folder. This generates the local `libraries/` folder.
3. **Verify Java 17 & RAM Settings:**
   * Open `user_jvm_args.txt` and adjust `-Xmx12G` if your machine has less RAM (e.g., `-Xmx8G`).
   * If you have multiple Java versions installed, point `run.bat` directly to your Java 17 executable (e.g., `"C:\Program Files\Eclipse Adoptium\jdk-17...\bin\java.exe"`).

---

## Hosting Workflow (Important — Read Before Starting)

> **Never run the server simultaneously on two PCs.** Binary world files (`world/region/*.mca` and `level.dat`) cannot be auto-merged by Git. Coordinate in chat so only one person hosts at a time.

### 1. Before Starting the Server
Always pull the latest world save, mods, and configs first:
```bash
git pull
```

### 2. Start the Server
Double-click **`run.bat`**. Wait until the console finishes loading spawn chunks and displays:
```text
Done (X.XXXs)! For help, type "help"
```
*(Note: On Windows, do not click inside the console window—QuickEdit Mode will pause the server until you press `Enter`.)*

### 3. Stop the Server & Push the Save
1. **Never close the console with the `X` button.** Type `stop` in the server console and press **Enter** so all chunks and player data flush cleanly to disk.
2. Once the console closes, push the updated `world/` save back to GitHub:
   ```bash
   git add .
   git commit -m "Update world save"
   git push
   ```

---

## Connecting to the Server

* **Host (Same PC):** `localhost`
* **Same Wi-Fi / LAN:** Host's local IPv4 address (`ipconfig` -> `192.168.x.x`)
* **Online Friends:** Use **e4mc**, **Playit.gg**, **Radmin VPN**, or **ZeroTier** (recommended if behind ISP CGNAT), or port-forward TCP/UDP **`25565`** to the host's local IPv4 address.
