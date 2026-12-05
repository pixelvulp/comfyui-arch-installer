# ComfyUI Arch Installer

A streamlined installer script for ComfyUI on Arch Linux, specifically designed to handle the PyTorch AVX2 compatibility issue on older hardware.

# Features
One-Step Installation: Installs ComfyUI and all necessary dependencies via a single command.

AVX2 Patching: Automatically patches PyTorch to disable AVX2 requirements, allowing it to run on older CPUs that lack AVX2 support.

Arch-Optimized: Uses native Arch packages and yay/paru/aura for a clean, integrated experience.

# Prerequisites
OS: Arch Linux (or an Arch-based distro like EndeavourOS).

Hardware: Older CPUs (pre-AVX2) will benefit most, but it works on modern hardware too.

Git: Ensure git is installed.

Installation
Open your terminal and run the following commands:

```bash
 git clone https://github.com/pixelvulp/comfyui-arch-installer/.git
 cd comfyui-arch-installer
 chmod +x install.sh
 sudo ./install.sh
```

# Troubleshooting
PyTorch Import Errors: Ensure your system libraries are up-to-date (sudo pacman -Syu).
Permission Denied: Make sure you are using sudo for the installation step.
Missing Dependencies: The script attempts to install missing packages automatically, but you may need to manually install yay or paru if you 
haven't already.
