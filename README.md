# BasePi 🥧

**BasePi** is a minimal, bare-bones custom Linux distribution built specifically for the Raspberry Pi 3. Designed as a clean, lightweight foundation, it strips away unnecessary bloat so you can rapidly prototype, fork, and build your own specialized Raspberry Pi operating systems on top of it.

Built completely in the cloud using GitHub Actions and `pi-gen`.

---

## ✨ Features
* **Ultra-Minimal Footprint:** Includes only essential base system stages (`stage0`, `stage1`, `stage2`)—no desktop bloatware, no pre-installed games, and no unnecessary background services.
* **Headless Ready:** SSH is enabled out of the box for instant remote access.
* **Cloud-Compiled:** Automated CI/CD pipeline via GitHub Actions builds a ready-to-flash `.bin` image without needing a local Linux build environment.
* **Modular Architecture:** Easily extendable via custom `pi-gen` stages to add packages, dotfiles, and startup scripts.

---

## 🛠️ Default System Specs
* **Base OS:** Debian Bookworm (Raspberry Pi OS Lite foundation)
* **Target Hardware:** Raspberry Pi 3 (ARM64 / ARMhf)
* **Default Hostname:** `basepi`
* **Default Username:** `pi`
* **Default Password:** `raspberry` *(Change this immediately after first boot)*
* **SSH:** Enabled by default

---

## 🚀 Building BasePi

You don't need a Linux machine to compile this distro—GitHub Actions handles the entire build in the cloud.

1. Fork or clone this repository.
2. Navigate to the **Actions** tab in GitHub.
3. Select **Build Raspberry Pi Distro** from the left sidebar.
4. Click **Run workflow** -> **Run workflow**.
5. Once the build finishes (~15–20 minutes), scroll to the **Artifacts** section at the bottom of the run summary and download the compiled `.zip` archive.

---

## 💾 Flashing to an SD Card

### On ChromeOS (No Linux Required)
1. Extract the downloaded `.zip` archive to reveal the `.bin` disk image.
2. Open the **Chromebook Recovery Utility**.
3. Click the **Gear icon** (top-right) and select **Use local image**.
4. Select your `BasePi.bin` file, choose your microSD card, and click **Create now**.

### On Windows / macOS / Linux
1. Extract the `.bin` image (rename the extension from `.bin` to `.img` if required by your flashing tool).
2. Flash to your microSD card using **Raspberry Pi Imager**, **balenaEtcher**, or `dd`.

---

## 🧩 Extending BasePi (How to Build Off It)

To turn BasePi into your own specialized distro:
* **Add Packages:** Edit `custom-stage/00-install-apps/00-packages` and list any `apt` packages separated by spaces.
* **Run Custom Setup Scripts:** Add shell commands inside `custom-stage/00-install-apps/01-run.sh` using `on_chroot` to configure users, services, or system files before the image is packaged.
* **Modify System Settings:** Update variables like `TARGET_HOSTNAME`, `TIMEZONE_DEFAULT`, or `STAGE_LIST` inside the root `config` file.

---

## 📄 License
This project is open-source and free to fork, modify, and distribute. Built using the official Raspberry Pi [pi-gen](https://github.com "Raspberry Pi pi-gen repository") build tool.
