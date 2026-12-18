Github is no longer primary. my primary will be on codeberg. I wiIl still update my Github repos, however, my priority is on codeberg.

# ComfyUI Installer

# A streamlined installer script for ComfyUI on Arch Linux, specifically designed to handle the PyTorch AVX2 compatibility issue on older hardware.

## Features

One-Step Installation: Installs ComfyUI and all necessary dependencies #via a single command.

AVX2 Patching: Automatically patches PyTorch to disable AVX2 requirements, allowing it to run on older CPUs that lack AVX2 support.

## Prerequisites

OS: most linux distros work fine but is tested on arch and void.

Hardware: Older CPUs (pre-AVX2) will benefit most, but it works on modern hardware too.

Git: Ensure git is installed.

## Installation

Open your terminal and run the following commands:

```
git clone https://github.com/pixelvulp/comfyui-arch-installer.git
cd comfyui-installer
chmod +x install_comfyui.sh
sudo ./install_comfyui.sh
```

## Troubleshooting

PyTorch Import Errors: Ensure your system libraries are up-to-date

Permission Denied: Make sure you are using sudo for the installation step.

Missing Dependencies: The script attempts to install missing packages automatically.

## Disclaimer
gfx803 users: ROCm 6.4 may need HSA_OVERRIDE_GFX_VERSION=10.3.0 — see ComfyUI docs
