#!/usr/bin/env vixen
# ==============================================================================
# ComfyUI GUI Installer for Arch Linux (Vixen Edition)
# A rewrite of install_comfyui.sh in the Vixen scripting language.
# Run with: vixen install_comfyui.vix
# ==============================================================================

let log = "/tmp/comfyui_install.log"
write_file(log, "")

# 1. Dependency Check
let needs_kornia_fix = false
if run("grep -q avx /proc/cpuinfo").ok {
    print("AVX supported")
} else {
    print("No AVX detected - kornia workaround will be applied automatically after install")
    needs_kornia_fix = true
}

let missing = []
for pkg in ["zenity", "git", "python"] {
    if not run("command -v {pkg}").ok {
        missing.push(pkg)
    }
}

if len(missing) > 0 {
    let pkgs = join(missing, " ")
    print("Missing dependencies detected: {pkgs}")
    print("Requesting sudo privileges to install them via pacman...")
    if exec("sudo pacman -S --noconfirm {pkgs}") != 0 {
        print("Failed to install dependencies. Exiting.")
        exit(1)
    }
}

# 2. Welcome & Directory Selection
run("zenity --info --title='ComfyUI Installer' --text='Welcome to the ComfyUI Installer.\n\nClick OK to select your installation directory.' --width=400 2>/dev/null")

let install_dir = run("zenity --file-selection --directory --title='Choose Installation Directory' --filename=\"$HOME/\" 2>/dev/null").out.trim()
if install_dir == "" {
    exit(0)
}

# 3. GPU Configuration
let gpu = run("zenity --list --title='Select GPU Type' --text='Which GPU do you have?' --radiolist --column='Select' --column='GPU' TRUE 'NVIDIA' FALSE 'AMD' FALSE 'CPU Only' --width=400 --height=250 2>/dev/null").out.trim()
if gpu == "" {
    exit(0)
}

# 4. Installation Process (with a live progress dialog)
# The fifo feeds the progress dialog. The `exec 3<>` holder keeps the fifo open
# from both sides, so the dialog sees no EOF until it reaches 100%.
let fifo = "/tmp/comfyui_install_progress.fifo"
run("rm -f {fifo}; mkfifo {fifo}")
let zpid = run("sh -c 'exec 3<> {fifo}; exec zenity --progress --title=\"ComfyUI Installer\" --percentage=0 --auto-close < {fifo}' > /dev/null 2>&1 & echo $!").out.trim()

fn progress(pct, msg) {
    run("echo '{pct}' > {fifo}")
    run("echo '# {msg}' > {fifo}")
}

fn abort(msg) {
    run("kill {zpid} 2>/dev/null")
    run("rm -f {fifo}")
    run("zenity --error --title='ComfyUI Installer' --text='{msg}\n\nSee the log for details: {log}' --width=400 2>/dev/null")
    exit(1)
}

progress(10, "Cloning ComfyUI repository...")
if not run("git clone https://github.com/comfyanonymous/ComfyUI.git {install_dir}/ComfyUI >> {log} 2>&1").ok {
    abort("Failed to clone the ComfyUI repository.")
}

progress(30, "Creating Python virtual environment...")

# Use python3.12 if available (to fix Arch PyTorch 2.8.0 issues), otherwise default python
let py = "python"
if run("command -v python3.12").ok {
    py = "python3.12"
}
if not run("{py} -m venv {install_dir}/ComfyUI/venv >> {log} 2>&1").ok {
    abort("Failed to create the Python virtual environment.")
}

progress(40, "Activating virtual environment...")
setenv("PATH", "{install_dir}/ComfyUI/venv/bin:" + env("PATH"))

progress(50, "Installing PyTorch for {gpu} (This will take a while)...")
let torch_cmd = "pip install torch torchvision torchaudio"
if gpu == "AMD" {
    torch_cmd += " --index-url https://download.pytorch.org/whl/rocm6.1"
} else if gpu == "CPU Only" {
    torch_cmd += " --index-url https://download.pytorch.org/whl/cpu"
}
if not run("{torch_cmd} >> {log} 2>&1").ok {
    abort("Failed to install PyTorch.")
}

progress(80, "Installing ComfyUI dependencies...")
if not run("pip install -r {install_dir}/ComfyUI/requirements.txt >> {log} 2>&1").ok {
    abort("Failed to install the ComfyUI dependencies.")
}

if needs_kornia_fix {
    progress(90, "No AVX detected - removing kornia (workaround)...")
    run("pip uninstall -y kornia kornia_rs >> {log} 2>&1")
}

progress(95, "Creating Fish launch script...")
let launch = "{install_dir}/ComfyUI/run_comfyui.fish"
write_file(launch, join([
    "#!/usr/bin/env fish",
    "",
    "cd \"{install_dir}/ComfyUI\"",
    "source venv/bin/activate.fish",
    "python main.py",
], "\n") + "\n")
run("chmod +x {launch}")

progress(100, "Installation complete!")
sleep(0.5)
run("rm -f {fifo}")

run("zenity --info --title='ComfyUI Installer' --text='Installation complete!\n\nComfyUI is installed at: {install_dir}/ComfyUI\n\nLaunch it with:\n{launch}' --width=400 2>/dev/null")
print("ComfyUI installed at {install_dir}/ComfyUI")
print("Launch it with: {launch}")
