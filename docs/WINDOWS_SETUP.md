# Developing on Windows - WSL2 + Docker Desktop

How to run this project on a Windows laptop with the least setup: Ubuntu in **WSL2**, Docker from
**Docker Desktop**, VS Code connected with the **WSL** extension. Written from a real migration off a
GitHub Codespace on an 8 GB laptop, so every problem met on the way is in its step.

---

## 1. The picture - who is responsible for what

```
Windows                          the PC's operating system
└── WSL2                         a Windows feature: a light VM with ONE Linux kernel, managed by Windows
     ├── Ubuntu-24.04            a distribution: the Linux files and tools you work in - the project lives here
     └── docker-desktop          Docker Desktop's own internal distribution: the Docker engine runs here
          ├── container api      Python 3.12 + uvicorn  (from the python:3.12-slim image - Debian)
          └── container db       PostgreSQL 16          (from the postgres:16-alpine image - Alpine)
```

**Kernel vs operating system.** An operating system is two things: the **kernel** (the core that
talks to the hardware, schedules processes, manages memory) and the **userland** on top of it (the
shell, `apt`, `python`, config files in `/etc`, users). WSL2 supplies the kernel. A **distribution**
such as Ubuntu supplies the userland. Ubuntu, Debian and Alpine are different userlands that can run
on the same kernel - the same way the containers here run Debian and Alpine userlands on WSL's kernel.

| Layer | What it is | What it is responsible for |
|-------|------------|----------------------------|
| WSL2 | Windows feature (a managed VM) | the Linux kernel, networking (localhost shared with Windows), the bridge to `C:` at `/mnt/c`, running Windows `.exe` files from Linux, starting and stopping distributions (`wsl ...`) |
| Ubuntu-24.04 | a distribution: a root file system plus its processes | your user, bash, apt, python, git, gh, node, Claude Code, and the disk the project is on. This is where you work |
| docker-desktop | Docker Desktop's internal distribution | the Docker engine (`dockerd`). Not for working in - the docker CLI refuses to run there |
| containers | isolated processes started by the engine | each sees only its image's files plus what compose mounts in |

**How Ubuntu reaches Docker.** The engine does not run in Ubuntu. Docker Desktop's **WSL Integration**
puts two things into Ubuntu: the `docker` command, and the socket `/var/run/docker.sock` - the
"intercom" to the engine in the other distribution. Using the socket requires membership of the
`docker` group.

**One kernel for all.** `uname -r` in Ubuntu and `docker run --rm alpine uname -r` print the same
version (`...-microsoft-standard-WSL2`). A container brings no kernel of its own - that is the whole
difference between a container and a VM, and why containers start in under a second.

---

## 2. Install Ubuntu in WSL2

Prerequisite: Docker Desktop installed, with **Settings -> General -> "Use the WSL 2 based engine"** ticked.

1. **Quit Docker Desktop first** (whale icon next to the clock -> Quit). On an 8 GB laptop, starting
   a new distribution while Docker Desktop runs is what made WSL hang.
2. PowerShell **as administrator**:
   ```powershell
   wsl --update
   wsl -l -v                       # docker-desktop (and docker-desktop-data) may already be listed - leave them
   wsl --install -d Ubuntu-24.04
   wsl --set-default Ubuntu-24.04
   ```
   Use 24.04 to match the Docker images and the rest of the docs. Ignore "New release 26.04 available"
   and never run `do-release-upgrade`.
3. Open **Ubuntu 24.04** from the Start menu and wait for the first-run setup to ask for a UNIX
   username and password (the password is not echoed).

**Problems seen here:**

| Symptom | Cause | Fix |
|---------|-------|-----|
| `wsl` opens `docker-desktop:...#` and `docker` says "not supported" | Ubuntu was not installed yet, so the default distribution was Docker's internal one | `exit`, install Ubuntu, `wsl --set-default Ubuntu-24.04` |
| `wsl`, and even `wsl --shutdown`, hang; the Ubuntu window stays blank | the WSL service got stuck (Docker Desktop holding it, low memory) | quit Docker Desktop, **restart Windows** (not Shut down), open Ubuntu from the Start menu before starting Docker Desktop |
| after setup the prompt is `#`, with `getpwuid(1000) failed` | the user was created but not made the default, so you are root | as root: `printf '\n[user]\ndefault=<user>\n' >> /etc/wsl.conf`, `exit`, then `wsl --terminate Ubuntu-24.04` and `wsl -d Ubuntu-24.04`. The prompt must end in `$` |

`#` at the end of the prompt means root, `$` a normal user. Do not work as root - files you create
would belong to root.

---

## 3. Connect Ubuntu to Docker Desktop

1. Start Docker Desktop and wait for "Engine running".
2. **Settings -> Resources -> WSL integration** -> turn on **Ubuntu-24.04** -> **Apply & restart**
   (click Refresh if it is not listed).
3. In Ubuntu:
   ```bash
   sudo groupadd -f docker          # create the group if missing (-f: no error if it exists)
   sudo usermod -aG docker $USER    # add yourself; -a = append, without it you lose your other groups
   exit
   ```
   ```powershell
   wsl --terminate Ubuntu-24.04     # groups are read at login, so log in again
   wsl -d Ubuntu-24.04
   ```
4. Docker Desktop then reports **"WSL integration with distro 'Ubuntu-24.04' unexpectedly stopped"** -
   expected, because the distribution was terminated under it. Click **Restart the WSL integration**.
5. Check: `groups` lists `docker`, and `docker run --rm hello-world` prints "Hello from Docker!".

| Error | Meaning |
|-------|---------|
| `The command 'docker' could not be found in this WSL 2 distro` | WSL integration is off for this distribution |
| `permission denied ... /var/run/docker.sock` | you are not in the `docker` group yet, or not logged in again since joining |
| `Cannot connect to the Docker daemon ... Is the docker daemon running?` | the integration proxy stopped - restart the WSL integration in Docker Desktop |

The socket shows why the group matters: `srw-rw---- root docker /var/run/docker.sock` - read and
write for the owner (root) and the group (`docker`), nothing for anyone else.

---

## 4. Tools inside Ubuntu

```bash
cd ~                                   # work in /home/<user>, never under /mnt/c

sudo apt update && sudo apt -y upgrade
sudo apt -y install git curl ca-certificates build-essential python3.12-venv python3-pip gh wslu

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
export NVM_DIR="$HOME/.nvm" && . "$NVM_DIR/nvm.sh"
nvm install 24
npm install -g @anthropic-ai/claude-code
node --version && claude --version
```

`wslu` provides `wslview`, which lets Linux tools open the Windows browser.

GitHub - one line at a time:

```bash
gh auth login        # GitHub.com -> HTTPS -> Yes -> Login with a web browser
gh auth setup-git
git config --global user.name  "<your name>"
git config --global user.email "<your GitHub email>"
git config --global core.autocrlf input
```

`gh auth login` cannot open a browser from WSL (without `wslu`): copy the one-time code, open
https://github.com/login/device in the Windows browser, paste it, authorise. If an answer is
rejected as `"ט"`, the keyboard was in Hebrew - switch with Alt+Shift.

---

## 5. The project - why inside Linux and not on C:

Ubuntu has its own disk (`/home/<user>`); it sees Windows' `C:` through a bridge at `/mnt/c`, where
every file access is translated between two file systems. git, pip, pytest and Docker builds touch
thousands of small files, so working under `/mnt/c` is many times slower; Linux permissions (the
executable bit of `scripts/demo.sh`) are not kept properly there; Windows tools can change line
endings and break shell scripts; and compose's bind mount of `scripts/init_test_db.sql` is slow and
unreliable from `/mnt/c`. The files are still visible from Windows: File Explorer -> **Linux** ->
**Ubuntu-24.04**.

```bash
mkdir -p ~/code && cd ~/code                       # a "code" folder in the Linux home (-p: no error if it exists)
gh repo clone dolevol/data_leak_prevention         # git clone, authenticated by gh
cd data_leak_prevention && git checkout reform     # the branch with the current work
pwd                                                # must print /home/<user>/code/data_leak_prevention
```

---

## 6. VS Code

From the project folder in Ubuntu: `code .` - the first run installs VS Code's server inside Linux.
Accept the prompt to install the **WSL** extension ("Install and Reload"; syncing it across devices
is optional). The bottom-left corner must show **WSL: Ubuntu-24.04**; every terminal in that window
is an Ubuntu terminal.

If `code .` fails with **`Exec format error`**, Ubuntu's systemd removed WSL's registration for
running Windows programs. Either open from Windows instead (VS Code -> `F1` -> **WSL: Connect to WSL
using Distro** -> Ubuntu-24.04 -> File -> Open Folder -> `/home/<user>/code/data_leak_prevention`),
or restore the registration permanently:

```bash
sudo sh -c 'echo ":WSLInterop:M::MZ::/init:PF" > /usr/lib/binfmt.d/WSLInterop.conf'
```
```powershell
wsl --terminate Ubuntu-24.04      # then "Restart the WSL integration" in Docker Desktop
```

---

## 7. Verify everything

```bash
cd ~/code/data_leak_prevention
docker compose up -d --build                                    # API on :8000, PostgreSQL on :5432
python3.12 -m venv .venv && . .venv/bin/activate                # a virtual environment for host-side tests
pip install -r requirements-dev.txt
pytest -m unit                                                  # 29 tests, no database
pytest -v                                                       # all 74
docker compose run --rm --build test                            # the same suite inside Docker, as CI runs it
./scripts/demo.sh                                               # the curl walkthrough
```

Open http://localhost:8000/docs in the Windows browser - WSL shares `localhost` with Windows, so no
port forwarding is needed. In every new terminal, activate the environment again with
`. .venv/bin/activate` before running `pytest`.

---

## 8. Every time the PC starts - the routine

**Two ways in, and what "a window connected to WSL" means.** A terminal into Ubuntu is
`wsl -d Ubuntu-24.04` in PowerShell (or just `wsl`, since Ubuntu is the default). A **VS Code window
connected to WSL** is a VS Code window whose files, terminals and extensions all run inside Ubuntu;
its bottom-left corner shows **WSL: Ubuntu-24.04**. A plain VS Code window shows nothing there and
works on Windows files. Ways to open a connected window:

| From | How |
|------|-----|
| VS Code | File -> **Open Recent** -> `data_leak_prevention [WSL: Ubuntu-24.04]` (the fastest, after the first time) |
| VS Code | `F1` -> **WSL: Connect to WSL using Distro** -> Ubuntu-24.04 -> File -> Open Folder -> `/home/<user>/code/data_leak_prevention` |
| Ubuntu terminal | `cd ~/code/data_leak_prevention && code .` |
| PowerShell | `code --remote wsl+Ubuntu-24.04 /home/<user>/code/data_leak_prevention` |

**One-word shortcuts (optional, once).** In PowerShell:

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
notepad $PROFILE
```

Add these two lines (replace `<user>`), save, and open a new PowerShell:

```powershell
function dlp     { wsl -d Ubuntu-24.04 --cd /home/<user>/code/data_leak_prevention }
function dlpcode { code --remote wsl+Ubuntu-24.04 /home/<user>/code/data_leak_prevention }
```

`dlp` opens an Ubuntu terminal in the project; `dlpcode` opens the connected VS Code window. If
PowerShell refuses to load the profile ("running scripts is disabled"), run once:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

And inside Ubuntu, one word to enter the project with the virtual environment active:

```bash
echo "alias dlp='cd ~/code/data_leak_prevention && . .venv/bin/activate'" >> ~/.bashrc && source ~/.bashrc
```

**The routine after a restart:**

1. **Free memory** - close what you do not need (Chrome tabs).
2. **Start Docker Desktop** and wait for **"Engine running"** (bottom-left of its window).
3. **Open the project** - `dlpcode` in PowerShell, or VS Code -> File -> Open Recent ->
   `data_leak_prevention [WSL: Ubuntu-24.04]`. Check the bottom-left shows **WSL: Ubuntu-24.04**.
   Ubuntu starts by itself; you do not need to run `wsl` first.
4. **In the VS Code terminal** (`` Ctrl+` ``):
   ```bash
   dlp                              # or: cd ~/code/data_leak_prevention && . .venv/bin/activate
   git pull                         # pick up anything pushed from elsewhere
   docker compose up -d --build     # rebuilds only what changed, then starts db and api
   docker compose ps                # both "healthy"
   ```
5. **Work** - `claude` in the terminal (or the Claude Code extension), `pytest -m unit`,
   http://localhost:8000/docs in the Windows browser.

**When you finish:**

```bash
docker compose stop                 # stop the containers, keep the data (or: down)
```

Then quit Docker Desktop (whale icon -> Quit) to give its memory back to Windows. Back up
`docs/private/` if you changed it.

**If something is off after a restart:**

| Symptom | Fix |
|---------|-----|
| `Cannot connect to the Docker daemon` | Docker Desktop is not running yet, or its integration stopped: start it / "Restart the WSL integration" |
| Integration tests fail with `Connect call failed ('127.0.0.1', 5432)` | the db container is not up: `docker compose up -d` |
| `pytest: command not found` or import errors | the virtual environment is not active: `. .venv/bin/activate` |
| VS Code opened without **WSL: Ubuntu-24.04** in the corner | you opened a Windows window: use Open Recent with the `[WSL: ...]` entry, or `dlpcode` |

## 9. Day to day

- **Order:** start Docker Desktop, then open VS Code (it starts Ubuntu on demand).
- **Memory:** WSL takes memory as needed and gives it back. To cap it on a small laptop, create
  `C:\Users\<you>\.wslconfig` with `[wsl2]` and `memory=3GB`, then `wsl --shutdown`.
- **`wsl --shutdown` / `wsl --terminate`** stop the integration proxy as well - restart the WSL
  integration in Docker Desktop afterwards.
- **Private notes** (`docs/private/`) are gitignored - back them up outside WSL.

## 10. Removing an old VirtualBox VM

Running VirtualBox next to Docker Desktop on the same machine slows VirtualBox down (both use
Windows' virtualisation layer), so remove the VM once WSL works:

1. Shut the VM down (inside it `sudo poweroff`, or Close -> "Send the shutdown signal").
2. VirtualBox -> right-click the VM -> **Remove** -> **Delete all files**. This deletes the virtual
   disk; check that its folder under `C:\Users\<you>\VirtualBox VMs\` is gone.
3. Clean up what pointed at it: delete the `Host` block from `C:\Users\<you>\.ssh\config` and run
   `ssh-keygen -R "[127.0.0.1]:2222"` in PowerShell. Delete the Ubuntu ISO from Downloads.
4. Optional: uninstall VirtualBox (Settings -> Apps) and the Remote - SSH extension if unused.
