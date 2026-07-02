# Njord 2026 — Setup & Startup Guide

This guide explains how to run the boat's software (**Asket**) on the Raspberry Pi.
It is written so **anyone on the team** can follow it, even without deep ROS knowledge.

There are two things you will ever need to do:

1. **Start the boat** — you do this every session. (Part 1)
2. **Rebuild the Pi from a blank SD card** — you only do this if the card is lost or wiped. (Part 4)

Start with Part 1. Only go to Part 4 if the Pi is completely empty.

---

## A few words before you start (read once)

The whole software stack runs **inside a container** (with a tool called **Podman**).
Think of the container as a sealed box that already contains ROS 2, Nav2, MAVROS, etc.
You don't install those on the Pi directly — you just run the box.

Two words you'll see:

- **Image** = the frozen box, downloaded from GitHub (GHCR). The code inside it is a snapshot.
- **Container** = a running copy of that box.

The image lives at: `ghcr.io/node-engineering-club/node-ros-2026:latest`
The source code on the Pi lives at: `/home/ec/node-ros-2026`

There are **two ways** to run the stack:

| | **Production mode** | **Development mode** |
|---|---|---|
| Runs the code from | the frozen image | your editable files on disk (`src/`) |
| Starts automatically at boot? | Yes (systemd service) | No, you start it by hand |
| Use it when | you just want the boat to work | you are editing the code |
| To change the code | rebuild + push + pull the image | edit a file and relaunch |

> ⚠️ **Never run both at the same time.** They both start the full stack and will fight
> over the same ROS topics. Always stop one before starting the other.

---

## Part 1 — Daily startup

### 1A. Just run the boat (production mode)

In production mode the boat **starts by itself when the Pi powers on.** Usually you do nothing.
These commands are just to check on it or control it manually.

**Check that everything is running:**
```bash
systemctl status blueos njord      # both should say "active (running)"
sudo podman ps                     # you should see blueos AND njord containers
```

**Watch the live logs** (very useful to see what the boat is doing):
```bash
sudo podman logs -f njord          # -f = follow, live. Press Ctrl+C to stop watching
```
*(Watching the logs does NOT stop the boat — Ctrl+C only stops the log view.)*

**Start / stop / restart the boat manually:**
```bash
sudo systemctl start njord
sudo systemctl stop njord
sudo systemctl restart njord
```

That's it for normal operation. To see the data, open Foxglove (see **Part 2**).

---

### 1B. Work on the code (development mode)

Use this when you want to **edit the ROS code and test it** without rebuilding the image every time.

**Step 1 — Stop the production service first** (so the two don't collide):
```bash
sudo systemctl stop njord
```

**Step 2 — Start a development container.**
This uses the same image, but mounts your real `src/` and `models/` folders inside it,
and drops you into a shell instead of launching the stack:
```bash
sudo podman run --rm -it \
  --privileged --network host --ipc host --pid host \
  -v /home/ec/node-ros-2026/src:/ros2_ws/src \
  -v /home/ec/node-ros-2026/models:/workspace/models:ro \
  ghcr.io/node-engineering-club/node-ros-2026:latest \
  bash
```
Your prompt changes to something like `root@raspberrypi:/#` — you are now **inside** the container.

**Step 3 — Prepare the workspace** (run this once per session, inside the container):
```bash
pip install --break-system-packages simple-pid
cd /ros2_ws
colcon build --symlink-install
source install/setup.bash
```
- `simple-pid` is a library missing from the image; without it `pid_controller` crashes.
- `colcon build` compiles your mounted `src/`.
- `source install/setup.bash` makes ROS use your freshly-built code.

> 💡 **Shortcut:** these 3 commands are saved in `src/dev-setup.sh`.
> Instead of typing them, just run (inside the container):
> ```bash
> source /ros2_ws/src/dev-setup.sh
> ```
> (Use `source`, not `bash` — the last line must affect your current shell.)

**Step 4 — Launch the stack** (inside the container):
```bash
ros2 launch bringup njord.launch.py
```
All 26 nodes start, this time running **your** editable code.

**Your edit cycle after that:**

- **Edit files** on the Pi *outside* the container (nano or VSCode), in `/home/ec/node-ros-2026/src/`.
  The container sees your changes instantly (it's the same folder).
- **Small Python change:** press `Ctrl+C` on the launch, then run `ros2 launch bringup njord.launch.py` again. No rebuild needed.
- **New file, changed config/launch, or C++ change:** run `colcon build --symlink-install` first, then relaunch.

**When you're done developing**, leave the container and (if you want) put the boat back in production mode:
```bash
exit                               # leaves the container
sudo systemctl start njord         # boat runs from the image again
```

> ⚠️ **Note about MAVROS in dev mode:** if **BlueOS is running at the same time** as a dev
> container started with `--pid host`, MAVROS will crash (error mentioning
> `incompatible type ... CompanionProcessStatus` / `invalid allocator`).
> This is fine if you're working on vision/perception/navigation. But if you need MAVROS,
> stop BlueOS first (`sudo systemctl stop blueos`) or remove `--pid host` from the run command.

---

## Part 2 — Connecting Foxglove

The boat runs a **Foxglove bridge** automatically on port **8765** (in both modes).

1. Open **Foxglove Studio** on your laptop (same network as the Pi).
2. Choose **Open connection → Foxglove WebSocket**.
3. Enter: `ws://raspberrypi.local:8765`
   *(or `ws://<Pi IP address>:8765` if `.local` doesn't resolve on your network)*
4. Load the team's saved layout.

If it won't connect: check the Pi and laptop are on the same Wi-Fi, and that either `njord`
(production) or your dev launch is actually running.

---

## Part 3 — Troubleshooting (the errors we've actually seen)

### "These messages repeat forever" — and it's NORMAL
When no hardware (Pixhawk / LiDAR / camera) is plugged in, you will see, on loop:
```
Timed out waiting for transform from base_link to odom ...
RPLIDAR not available on /dev/ttyUSB0, retrying in 3s
Cannot open /dev/video0 — running in degraded mode
Failed to bring up all requested nodes. Aborting bringup.
```
This is **expected without hardware.** The `odom → base_link` transform only appears once the
Pixhawk gives IMU/GPS data, and Nav2 refuses to fully activate until then. Plug in and power the
hardware and these clear up. **Nothing to fix in software.**

### `njord.service` fails instantly (exit code 125)
Cause: the run command has both `--init` and `--pid host`, which are incompatible.
Error: `cannot add init binary as PID 1 (PID namespace isn't private)`.
Fix: **remove the `--init \` line** from `/etc/systemd/system/njord.service`, then:
```bash
sudo systemctl daemon-reload
sudo systemctl restart njord
```

### `vision_node`: "Model not found at /workspace/models/..."
Cause: the YOLO weights aren't visible inside the container. The `models/` folder is **not**
included in the image (it's gitignored), so it must exist on disk **and** be mounted.
Fix: make sure the file exists at `/home/ec/node-ros-2026/models/yolo26n-seg-navier.onnx`, and that
`njord.service` (and the dev command) includes:
```
-v /home/ec/node-ros-2026/models:/workspace/models:ro
```

### `podman pull` fails: `unauthorized` / `403 Forbidden`
Cause: not logged in to GHCR, or the token is dead / lacks access.
Fix — log in **as root** (the services run as root) with a valid token that has the
`read:packages` scope, from an account that is a member of the NODE-Engineering-Club org:
```bash
echo "YOUR_TOKEN" | sudo podman login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
sudo podman pull ghcr.io/node-engineering-club/node-ros-2026:latest
```
If login works but the pull says `denied`, your account doesn't have access to the org package.

### `pid_controller` crashes on `import simple_pid`
Cause: you're in dev mode and skipped the `pip install`.
Fix (inside the container): `pip install --break-system-packages simple-pid`

### MAVROS dies in dev mode (`invalid allocator` / `incompatible type`)
Cause: BlueOS and a `--pid host` dev container both provide MAVLink and collide.
Fix: `sudo systemctl stop blueos` before the dev session, or drop `--pid host` from the run command.

### `njord-update.service` shows `inactive (dead)`
This is **normal** — it's a one-shot job that runs once at boot then exits. To confirm it succeeded:
```bash
sudo journalctl -u njord-update --no-pager
```
Look for `Login Succeeded` / a successful pull.

---

## Part 4 — Rebuild from a blank SD card

Only do this if the SD card was lost or wiped. It sets up everything from zero.

### Step 1 — Flash the OS
Use **Raspberry Pi Imager** to flash **Raspberry Pi OS (64-bit)**. In the Imager settings, set:
- Hostname: `boat` (recommended — some tooling expects `boat.local`)
- Enable **SSH**
- Username: `ec`, and a password you'll remember
- Your **Wi-Fi** name and password

Insert the card, power on, and connect (SSH from your laptop, or work directly on the Pi).

### Step 2 — Get the code
```bash
cd ~
sudo apt update && sudo apt install -y git
git clone https://github.com/NODE-Engineering-Club/node-ros-2026.git
cd node-ros-2026
```

### Step 3 — Make sure the GHCR token works
`scripts/init.sh` contains a hardcoded token to log in to GHCR and pull the image.
That token may be **expired or revoked**. Before running the script, either:
- edit the `GHCR_TOKEN="..."` line in `scripts/init.sh` to a **valid** token (scope `read:packages`), **or**
- log in manually first so the pull succeeds:
  ```bash
  echo "YOUR_TOKEN" | sudo podman login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
  ```
> 🔒 Please don't commit real tokens to the repo — they become public. Keep them out of git.

### Step 4 — Run the bootstrap script
```bash
sudo bash scripts/init.sh
```
This installs Podman, sets up **BlueOS** and **Njord** as auto-start services, writes the USB device
rules, fixes the boot settings, pulls the image, and **reboots on its own**.

### Step 5 — Restore the YOLO model
The model isn't in the repo or the image. Put it back on disk:
```
/home/ec/node-ros-2026/models/yolo26n-seg-navier.onnx
```
(Copy it from a backup, another machine, or wherever the team keeps it.)

### Step 6 — After reboot, verify
```bash
systemctl status blueos njord
sudo podman ps
sudo podman images
```
You should see both services running and both images present.

---

### If `init.sh` stopped early (services missing)

If after Step 4 you find that **`njord.service` doesn't exist** (only BlueOS was set up), the script
stopped partway (usually at the GHCR login with a bad token). Fix the token (Step 3), make sure the
image is pulled, then create the two service files manually.

**`/etc/systemd/system/njord-update.service`** (auto-pull latest image at boot — optional):
```ini
[Unit]
Description=Pull latest Njord image
Before=njord.service
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'echo "YOUR_TOKEN" | /usr/bin/podman login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin && /usr/bin/podman pull ghcr.io/node-engineering-club/node-ros-2026:latest'

[Install]
WantedBy=multi-user.target
```

**`/etc/systemd/system/njord.service`** (runs the stack).
Note: **no `--init`**, and the `models` folder **is mounted** so vision works:
```ini
[Unit]
Description=Njord ROS2 Stack
After=network.target blueos.service njord-update.service
Requires=blueos.service

[Service]
Restart=on-failure
SuccessExitStatus=143
ExecStartPre=-/usr/bin/podman rm -f njord
ExecStart=/usr/bin/podman run --rm \
  --name njord \
  --privileged \
  --network host \
  --ipc host \
  --pid host \
  -v /home/ec/node-ros-2026/models:/workspace/models:ro \
  ghcr.io/node-engineering-club/node-ros-2026:latest
ExecStop=/usr/bin/podman stop njord

[Install]
WantedBy=multi-user.target
```

Then enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable njord-update.service njord.service
sudo systemctl start njord.service
systemctl status njord
```

### (Optional) Set the hostname to `boat`
If you didn't set it in the Imager:
```bash
sudo hostnamectl set-hostname boat
```

---

## Quick reference card

```bash
# ---- Production (normal use) ----
systemctl status blueos njord        # check
sudo podman logs -f njord            # watch live logs
sudo systemctl restart njord         # restart

# ---- Development (editing code) ----
sudo systemctl stop njord            # 1. stop production
sudo podman run --rm -it \           # 2. dev container
  --privileged --network host --ipc host --pid host \
  -v /home/ec/node-ros-2026/src:/ros2_ws/src \
  -v /home/ec/node-ros-2026/models:/workspace/models:ro \
  ghcr.io/node-engineering-club/node-ros-2026:latest bash
# inside the container:
source /ros2_ws/src/dev-setup.sh     # 3. prepare (pip + build + source)
ros2 launch bringup njord.launch.py  # 4. launch
# when done:
exit
sudo systemctl start njord           # back to production

# ---- Foxglove ----
# ws://raspberrypi.local:8765   (or ws://<Pi-IP>:8765)
```
