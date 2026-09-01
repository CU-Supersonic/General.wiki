# PX4 Overview and Setup

This guide breaks down the basics of what the PX4 code does, why we chose it, how the `PX4-Autopilot` repository is set up, as well as how to clone and begin modifying our custom fork of the PX4 code on your own machine (currently only on Windows).

---

## Background

Our flight controller (i.e. the "brain" our our avionics) is a **Pixhawk 6c** which supports both **PX4** and **ArduPilot** (the two dominant open-source autopilot flight stacks). We chose **PX4** because:
- Its architecture is built around small, swappable modules communicating over a message bus (uORB), which makes it the more approachable stack for writing our own custom navigation/PID/telemetry code without touching the safety-critical plumbing (sensor drivers, state estimation, failsafes, etc.).
- It pairs natively with **QGroundControl (QGC)**, a ground control software that our team has more experience using.
- We're already using a Pixhawk 6c, which is squarely in PX4's supported hardware ecosystem.

ArduPilot remains a legitimate alternative (older, larger community, strong fixed-wing heritage, and Mission Planner's deeper log-analysis tools are genuinely powerful), but PX4's modularity fits our specific goal of writing meaningful custom code as students.

### PX4 Flight Stack

PX4 is built as many small, independent modules that all communicate through a shared publish-subscribe message bus called **uORB**. Any module can publish data (e.g. "here's the current altitude") or subscribe to data it needs (e.g. "give me altitude whenever it updates"), without knowing or caring which other module produced it. This is why PX4 fits our goal: we can add our own modules that plug into this same bus, without touching or rewriting the modules already there.

The **flight stack** (i.e. the flow of data for our avionics package from "sensors in" to "control surfaces out") looks like this:

```
Sensors (IMU, GPS, airspeed, barometer, magnetometer)
        ▼
   EKF2 (state estimator)
        ▼
Position/guidance logic (includes TECS)
        ▼
  Attitude control
        ▼
    Rate control
        ▼
 Control allocation (actual servo deflections & throttle)
```

**Sensors:** This layer is where we get our *raw* IMU (accelerometer/gyro), GPS, airspeed, barometer (altitude), magnetometer (heading), and any other sensor data, and is therefore the foundation of the stack. 

**EKF2 (Extended Kalman Filter, v2):** This layer is PX4's state estimator which fuses all the noisy, imperfect sensor readings into a single best-guess answer to "where am I, which way am I pointed, and how fast am I actually going." Every other module downstream consumes *this* estimate, not raw sensor data. This is also the layer we generally don't want to rewrite since it's the most safety-critical and heavily validated part of the whole stack.

**Position/Guidance Logic:** This layer decides what the plane should be doing next (e.g. "hold this altitude", "fly to this waypoint", "hold this airspeed") and turns that into concrete pitch/roll/throttle *targets*. Within this layer is the **Total Energy Control System (TECS)**, which is arguably the single most relevant piece of code in the entire stack for our specific goal because it's the logic that decides how throttle and pitch work together to hit a target airspeed and altitude simultaneously (i.e. deciding how aggressively to trade altitude for speed, and how much throttle margin to hold in reserve).

**Attitude Control:** This layer takes input targets from the position/guidance layer (e.g. "hold this altitude") and converts them into actual roll/pitch/yaw commands (e.g. "deflect elevator down by 0.1 rad"). This is one of the modules we'd realistically write custom logic into or heavily retune.

**Rate Control:** Converts commands form the attitude control layer (e.g. "deflect elevator down by 0.1 rad") into raw angular-rate commands (e.g. "deflect elevator down at 0.5 rad/s").

**Control Allocation:** Maps those abstract commands from the attitude and rate control layers onto our actual physical hardware. Relevant if we want to optimize control-surface usage specifically to minimize drag at speed.

When it comes to our custom code, we don't need to touch sensors, EKF2, or (usually) control allocation layers because those are the validated, safety-critical plumbing. Our actual work (e.g. PID tuning, TECS tuning, custom nav behavior, custom logging/telemetry, etc.) lives in the position/guidance, attitude control, and rate control layers as PX4 modules that read and write to the same uORB bus as everything else.

---

## GitHub Setup

We use GitHub for version control because it's the industry standard (both PX4 and ArduPilot are both developed there), it's free, and it lets the whole team collaborate without stepping on each other's code. Our code lives under a **GitHub Organization** (not a personal account), so that access/ownership isn't tied to any one student and can be passed down to new leadership following graduations. 

### The PX4-Autopilot Repository

The `PX4-Autopilot` repository was **forked** from the real `PX4/PX4-Autopilot` repo into our org. A fork is just a *snapshot*, so it does not automatically receive updates from the real PX4 project. To pull in upstream fixes later, we sync manually. However, this should never be done without the permission of a software team lead. Because the code in this repo is flight-critical, the following restrictions have been put in place to protect it from unintended damage.
- Only members on the Flight Software team within the GitHub can create issues, pull requests, or test branches from `main`. This is to ensure that those abilities are only given to members who have been properly onboarded. 
- The `main` branch is our **protected, flight-ready** branch, so no one on the Flight Software team can push directly to it. Instead, we have implemented a branch protection rule such that all changes to `main` must go through a **Branch → Pull Request (PR) → Review → Merge** workflow. This means that in order to make any changes to `main`, you must first create a test branch, make your changes within that test branch, then submit a pull request that another Flight Software team member will manually review, test, and approve to merge with `main`. This allows for a second pair of eyes to review and potentially catch any small mistakes, and ensures that no single person can push untested code straight to the protected, flight-ready branch.

## Development Environment Setup (Windows)

PX4's build tools and simulators are built and tested primarily for **Ubuntu Linux**. On Windows, we develop inside **WSL2** (Windows Subsystem for Linux) which is a real Ubuntu environment running alongside Windows.

### Install Git (Windows)
Windows does not have Git installed by default, and even though we will work inside WSL which does have Git installed by default, it is good to have Git installed if you don't already.
- Download from **https://git-scm.com/downloads** and install with defaults.

### Install WSL2 (Ubuntu 24.04 specifically)
Open Windows Powershell as an Administrator and type the following.

**Powershell:**
```powershell
wsl --install -d Ubuntu-24.04
```

We install Ubuntu 24.04 specifically because PX4's toolchain and Gazebo (our fixed-wing simulator, §4.1) officially target Ubuntu 22.04/24.04. Plain `wsl --install` grabs whatever Ubuntu release is newest which can easily be ahead of what Gazebo's package repos support yet.

Restart your computer when prompted. On first launch, Ubuntu will prompt you to create a username and password. This becomes your normal (non-root) user automatically. 

> **Note:** Typing a password shows nothing on screen. This is normal Linux behavior to protect your password, not a bug. Keep typing and press Enter.

Once it's up, confirm you're on the right version by typing the following, which should print `noble` (Ubuntu 24.04's codename).

**Bash (WSL):**
```bash
lsb_release -cs
```

Installing with `-d Ubuntu-24.04` should prompt you through creating a normal user automatically, but occasionally (e.g. if the distro was installed a different way, or the prompt got skipped) you can end up dropped into the `root` account instead.

**Bash (WSL):**
```bash
whoami
```

If it says `root`, fix it with:

**Bash (WSL):**
```bash
adduser yourname
usermod -aG sudo yourname
nano /etc/wsl.conf
```

Add to the file:

```
[user]
default=yourname
```

Save (`Ctrl+O`, Enter, `Ctrl+X`), then fully restart WSL.

**Bash (WSL):**
```bash
exit
```

**Powershell:**
```powershell
wsl --shutdown
```

Reopen Ubuntu and confirm `whoami` shows your username. **Do all future work under this normal user, not root**; some build scripts specifically misbehave when run as root.

### Using WSL Inside of VS Code
- Install the WSL extension inside of VS Code. 
- Click the two arrows pointing at each other on the very bottom left corner of VS Code to "Open a Remote Window". This should make the top search bar open a drop-down menu, and you want to click on "Connect to WSL using Distro..." then "Ubuntu-24.04". 
- The bottom left corner should now say "WSL: Ubuntu-24.04".

### Cloning the Repository
To clone the `PX4-Autopilot` repo onto your local workspace, make sure you are in the folder you want the repo to live in, then type the following into the terminal (if you are using VS Code, make sure you are currently in WSL mode inside of VS Code first).

```bash
git clone https://github.com/CU-Supersonic/PX4-Autopilot.git
```

Once cloned locally, your repo has two remotes:
- **`origin`** — our org's fork. You push your work here.
- **`upstream`** — the real PX4 repo. You never push here (you don't have permission anyway). You only *fetch/merge* from it, to pull in PX4's upstream bug fixes.

**Bash (WSL):**
```bash
git remote add upstream https://github.com/PX4/PX4-Autopilot.git
git fetch upstream --tags
```

> **Note:** After adding the upstream remote, make sure you fetch tags (`--tags`), otherwise PX4's version reports as `v0.0.0`, which can cause QGroundControl to falsely prompt for a firmware update.

**Bash (WSL):**
```bash
cd PX4-Autopilot
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
bash ./Tools/setup/ubuntu.sh
```

The setup script installs the full build toolchain. It takes a while and will prompt you to confirm a few things; acknowledge as it goes. After it finishes, fully restart WSL (some changes need this to apply).

**Bash (WSL):**
```bash
exit
```

**Powershell:**
```powershell
wsl --shutdown
```

### Making Changes to the Repository
To make changes to the repo, you first need to create a test branch off of `main` so you can safely make changes and test them without breaking `main`. For example, if you wanted to create a test branch to tune the airspeed gains in TECS, you would type:

**Bash (WSL):**
```bash
git checkout -b test/insert-branch-name   # Builds and switches to new test branch called "insert-branch-name"
```

This both builds the new test branch (`-b`) and switches you into it, but if the test branch already exists and you just wanted to switch into it, you would just type:

**Bash (WSL):**
'''bash
git checkout test/insert-branch-name   # Switches to an existing test branch called "insert-branch-name"
''' 

> **Note:** The test branch does not necessarily need to begin with `test/`, but it is good practice to name test branches according to what they are fore. For example, if testing a new feature you could use `feature/`, or if fixing something broken that was pushed to main, you could use `fix/'.

**Bash (WSL):**
```bash
git commit -a -m "Describe what changed"
git push -u origin feature/short-description   # The "-u" is only needed on the first push on this branch
```

Then open a Pull Request on GitHub (`PX4-Autopilot` Repo → "Compare & pull request" banner), get at least one teammate's approval, and merge.

Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| `git: command not found` (Windows) | Git isn't installed/on PATH (unlike macOS, Windows doesn't ship it) | Install from git-scm.com, fully restart terminal |
| `Author identity unknown` on commit | Git needs your name/email once per machine/user | `git config --global user.name/email` |
| `fatal: no upstream branch` on push | New branch isn't linked to a remote branch yet | `git push -u origin branch-name` |
| Password typing shows nothing | Normal Linux security behavior | Just type blind, press Enter |
| `make px4_sitl` builds but never reaches `pxh>` | Default simulator (jMAVSim/Gazebo) missing dependencies (Java/Gazebo libs) | Use `make px4_sitl none_iris` (no sim) or `make px4_sitl_sih sihsim_quadx` (self-contained) |
| QGC prompts "update firmware" | Fork is missing version tags, reports as `v0.0.0` | `git fetch upstream --tags`, then rebuild. Don't click through — there's no real firmware to flash on SITL |
| QGC shows nothing / can't connect to WSL sim | WSL2 has its own network, doesn't auto-broadcast to Windows | Enable **mirrored networking mode** (WSL Settings → Networking → Mirrored) so `localhost` works both ways; or fall back to manually adding a UDP comm link using WSL's `eth0` IP, port 18570 |
| Logged in as `root` in WSL | Setup skipped normal user creation | Create a user with `adduser`, add to `sudo` group, set as default in `/etc/wsl.conf` |
| `apt-get install gz-harmonic` says "unable to locate package" | Your Ubuntu codename (`lsb_release -cs`) is too new for Gazebo's repo | Hardcode `noble` in the Gazebo apt source line instead of relying on auto-detection |
| Gazebo install fails: `python3-gz-math7 Depends python3 (< 3.13)` | Your Ubuntu release ships a Python version too new for Gazebo's bindings (happens on brand-new Ubuntu releases, e.g. a release grabbed by `wsl --install` right after it comes out) | Don't fight it — install a dedicated `Ubuntu-24.04` distro (`wsl --install -d Ubuntu-24.04`) and redo setup there |
| `make px4_sitl_sih` / `make px4_sitl gz_rc_cessna` builds but exits with no `pxh>` | Missing a vehicle-model argument (both build systems need to know *what* to simulate) | Always specify a target, e.g. `sihsim_quadx` or `gz_rc_cessna` — not just the bare build command |

# Running Flight Simulations

This guide explains how to run a simulated flight with our forked `PX4-Autopilot` flight stack (see [Software Onboarding](https://github.com/CU-Supersonic/PX4-Autopilot/wiki/Software-Onboarding-Guide) first). 

## Background
Software-In-The-Loop (SITL) is PX4's real flight code, running against a simulated aircraft instead of real hardware. This is how we test navigation/PID/control changes safely before anything goes near the real plane.

---

## Download Gazebo (Windows)
For real fixed-wing PID/navigation tuning we need to install **Gazebo**, which is PX4's full physics simulator. First, get into WSL mode inside of VS Code, then type:

**Bash (WSL):**
```bash
sudo apt-get update
sudo apt-get install curl lsb-release gnupg
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable noble main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt-get update
sudo apt-get install gz-harmonic
```

> **Note:** since we installed Ubuntu 24.04 (`noble`) specifically, this should install cleanly — the `noble` codename in the source line above matches.

**Bash (WSL):**
```bash
cd ~/PX4-Autopilot
rm -rf build/px4_sitl_default
make px4_sitl_default
```

## Connecting QGroundControl (Windows)
By default, WSL2 runs its own separate virtual network, so QGC on Windows won't auto-detect the simulation. Rather than manually looking up an IP every time, fix this once at the OS level with **mirrored networking mode**, which makes Windows and WSL2 share `localhost`. This will allow QGC to automatically connect to the simulation whenever it is launched from the terminal.

- Search **"WSL Settings"** in the Windows Start menu (this is a separate Windows app, not Ubuntu/Gazebo/QGC)
- Go to **Networking** and select **Mirrored**
- Restart WSL fully by shutting down PowerShell.

**Powershell:**
```powershell
wsl --shutdown
```

- Then reopen Ubuntu. Once this is set, launching the simulation and opening QGC should allow them to auto-connect with no manual comm link setup.

**The old manual fallback** (only needed if mirrored mode isn't available/working):
1. In a separate WSL terminal: `ip addr | grep eth0` → copy the IP shown
2. QGC: **Q icon → Application Settings → Comm Links → Add** → Type `UDP`, Port `18570`, Target host = that IP → Connect
3. This IP changes every WSL restart, so you'd redo this each time — mirrored mode avoids that entirely.

## Launching the Simulation
Now that Gazebo is installed and has a ground station software to connect to through QGroundControl (ideally automatically using the steps above), the simulation can be launched!

### Standard Fixed-Wing Simulation

**Bash (WSL):**
```bash
make px4_sitl gz_rc_cessna
```

This is the standard fixed-wing (Cessna-style) test airframe. Once built, you'll land in PX4's own shell:

```
pxh>
```

From here, you can give the simulation instructions like:

```
commander takeoff
commander land
listener vehicle_local_position
```

If it errors with `unknown target`, run `make distclean` first, then try again. You'll see some harmless SDF/XML warnings and driver messages at startup (e.g. `LED: open /dev/led0 failed` which is expected since there's no real LED in simulation). 

### Advanced Fixed-Wing Simulation

Once `gz_rc_cessna` is working, we want to approach the advanced plane model for more accurate PID tuning and control-surface validation. It uses Gazebo's **Advanced Lift Drag** plugin instead of the basic one, which allows it to model angle of attack, sideslip, per-control-surface deflection, and stall behavior, rather than a simplified linear lift/drag curve. That makes sim results far more representative of how our actual airframe will respond.
 
Before building anything from source, the official PX4 docs (as of v1.15) warn that the Advanced Lift Drag plugin isn't part of the Gazebo distribution and that `gz_advanced_plane` "will not yet fly" without a manual source-build workaround. This is out of date and the plugin has shipped as part of the standard package since early Gazebo Harmonic (version 8, a.k.a. `gz-sim8`) releases. Confirm it's present before doing any extra work with:

**Bash (WSL)**
```bash
find /usr /opt -iname "*advanced*lift*drag*" 2>/dev/null
```
 
If that returns any files (headers, `.so` files, cmake config under `gz-sim-8/plugins/`), the plugin is already installed and you can launch the advanced sim:
 
**Bash (WSL)**
```bash
make px4_sitl gz_advanced_plane
```
 
> **Note:** Same as for `gz_rc_cessna`, prefix with `HEADLESS=1` if the Gazebo GUI doesn't render cleanly over WSLg.
 
If `find` comes back empty (older Gazebo version, e.g. Garden/gz-sim7 without a recent point release), the plugin genuinely needs to be compiled from Gazebo source and the resulting `.so` copied into `~/.gz/sim/plugins/` (see the [PX4 Gazebo Simulation docs](https://docs.px4.io/main/en/sim_gazebo_gz/) for that path).

# Flashing Firmware to the Flight Controller

This guide covers how to build our forked `PX4-Autopilot` flight stack into firmware and flash it to the flight controller (see [Software Onboarding](https://github.com/CU-Supersonic/PX4-Autopilot/wiki/Software-Onboarding-Guide)).

## Background

WSL2 does not have direct access to USB/serial devices, so PX4's built-in `make ... upload` command will not work from inside WSL. Instead, we will build the firmware in WSL, then flash it using QGroundControl on Windows.

## Prerequisites

- WSL2 with Ubuntu 24.04 set up for PX4 development with the toolchain installed via `Tools/setup/ubuntu.sh` (see 
- Our PX4 fork cloned **inside the WSL filesystem** (e.g. `~/PX4-Autopilot`), not on a Windows-mounted drive (`/mnt/c/...`), or builds will be very slow and may hit permission errors
- QGroundControl installed on the **Windows** side (not just inside WSL)
- A Pixhawk 6c and USB cable

## Building the Firmware in WSL

- Open a WSL shell and go to the repo:

**Bash (WSL):**
```bash
cd ~/PX4-Autopilot
```

- Make sure submodules are up to date (easy to forget, causes odd build errors if skipped):

**Bash (WSL):**
```bash
git submodule update --init --recursive
```

- Build for the Pixhawk 6c target:

**Bash (WSL):**
```bash
rm -rf build/px4_fmu-v6c_default
```

```bash
make px4_fmu-v6c_default
```

- On success, the firmware file will be at:

```
~/PX4-Autopilot/build/px4_fmu-v6c_default/px4_fmu-v6c_default.px4
```

## Flashing via QGroundControl (Windows)

- If the Pixhawk is currently connected, unplug it.
- Open QGroundControl on Windows.
- Go to **Vehicle Setup → Firmware**.
- Plug in the Pixhawk 6c.
- Select **PX4 Flight Stack**, check **Advanced settings**, and choose **Custom firmware file...** from the dropdown.
- In the file picker, select the **Linux** location (penguin icon, usually near the bottom of the sidebar), then navigate to:

   ```
   Ubuntu\home\{your WSL username}\PX4-Autopilot\build\px4_fmu-v6c_default\px4_fmu-v6c_default.px4
   ```

Confirm and let QGC flash the board. Wait for "Upgrade complete."

## Verifying After Flash

- If QGC doesn't reconnect automatically after flashing, try unplugging the USB cable completely, waiting ~10 seconds, then reconnecting, or try using a different USB cable/port (some cables are charge-only)
- In QGC, check **Vehicle Setup → Firmware/Summary** to confirm the firmware version matches what you just built.
- Confirm vehicle type is set correctly (Plane).
