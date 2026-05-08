# CopyQ Autostart Configuration

This project provides a simple configuration to automatically launch **CopyQ** (installed via Flatpak) when your Linux Graphical User Interface (GUI) starts.

## GitHub Description
A simple guide and configuration file to enable autostart for the CopyQ clipboard manager (Flatpak version) on Linux desktop environments.

## Overview
CopyQ is a powerful clipboard manager. When installed via Flatpak, it might not automatically add itself to your system's autostart entries. This repository contains the necessary `.desktop` file and instructions to fix this.

## Installation Instructions

1. **Create the Autostart Directory** (if it doesn't exist):
   ```bash
   mkdir -p ~/.config/autostart
   ```

2. **Copy the Desktop Entry**:
   Place the `copyq-autostart.desktop` file into the `~/.config/autostart/` directory.

   ```bash
   cp autostart/copyq-autostart.desktop ~/.config/autostart/
   ```

3. **Alternative Manual Setup**:
   Create a file named `~/.config/autostart/copyq-autostart.desktop` with the following content:

   ```ini
   [Desktop Entry]
   Type=Application
   Exec=/usr/bin/flatpak run --branch=stable --arch=x86_64 --command=copyq com.github.hluk.copyq --start-server show
   Hidden=false
   NoDisplay=false
   X-GNOME-Autostart-enabled=true
   Name=CopyQ Autostart
   Comment=Start CopyQ on login
   Icon=com.github.hluk.copyq
   Terminal=false
   Categories=Utility;
   ```

## Configuration Details
The command used to launch CopyQ is:
`/usr/bin/flatpak run --branch=stable --arch=x86_64 --command=copyq com.github.hluk.copyq --start-server show`

- `--start-server`: Ensures the CopyQ server is running.
- `show`: Opens the main window upon startup (optional, remove if you prefer it to start minimized in the tray).

## Compatibility
This method works on most Linux desktop environments that follow the XDG Autostart specification, including:
- GNOME
- KDE Plasma
- XFCE
- Cinnamon
- MATE
