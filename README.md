# TouchBridge64

**Project name:** TouchBridge64  
**Tagline:** Touchscreen input bridge for the Ultimate 64.

TouchBridge64 is an open-source touchscreen bridge for the Ultimate 64.

It lets a Raspberry Pi-hosted USB touchscreen control Commodore software, starting with GEOS via USB mouse to 1351 emulation. A Raspberry Pi 3 reads touch input and hosts profiles plus calibration. A Pico W stays simple and acts as the USB mouse seen by the Ultimate 64.

## Status

Early prototype / scaffolding.

## Goals

- One-finger touch movement
- Tap-to-click
- Named profiles such as `geos` and `u64_menu`
- Tiny local web UI for live tuning
- Pico kept intentionally simple

TouchBridge64 is an open-source bridge that lets a modern USB touchscreen act like a usable pointing device for the Commodore 64 Ultimate, starting with GEOS through 1351 mouse emulation. The system is split in two on purpose. A Raspberry Pi 3 reads the touchscreen, applies profiles and calibration, and decides what the user meant. A Pico W stays intentionally dumb: it receives simple movement and click commands and exposes itself over USB as a mouse to the Ultimate 64.

The product goal is not just “make touch sort of work.” The goal is to make it feel intentional, configurable, and expandable. Version 1 should let you move a GEOS pointer with one finger, tap to click, switch between named profiles like `geos` and `u64_menu`, and tune the behavior from a tiny web UI hosted on the Pi 3. The Pico should remain as simple and stable as possible.

The project is explicitly designed to be open source, hackable, and modular. The Pi side should be where the fun lives: profiles, calibration, smoothing, gesture mapping, debug screens, and future experiments. The Pico side should be the boring reliable adapter.

## Product vision

A Commodore 64 Ultimate connected to a modern touchscreen should feel like a coherent appliance, not a pile of adapters. A user should be able to tap the screen, move the pointer in GEOS, switch to a lower-speed profile for the Ultimate menu, and tweak sensitivity from a phone without touching code.

## Problem statement

Modern HDMI touchscreens expose video and touch separately. The Ultimate 64 can display to the screen, and newer firmware can translate a USB boot mouse into 1351 mouse behavior, but it does not natively understand a generic touchscreen digitizer. That leaves a gap between the screen’s USB touch data and the Ultimate 64’s supported input path.

TouchBridge64 fills that gap.

## Goals for version 1

Version 1 should do four things well. It should read a single finger from the touchscreen on a Pi 3. It should translate that into relative mouse motion plus left-click actions. It should send those actions to a Pico W over serial. The Pico W should expose itself over USB as a simple mouse for the Ultimate 64.

Version 1 should also support named profiles. At minimum, there should be a `geos` profile and a `u64_menu` profile. The difference can initially just be sensitivity, tap timing, and active touch area.

A tiny web UI on the Pi should let you switch profiles and tune a few live parameters.

## Non-goals for version 1

Version 1 does not attempt light-pen emulation. It does not attempt DB9 joystick-port output. It does not try to expose advanced multi-touch gestures to GEOS. It does not try to infer which program is running on the Ultimate 64 automatically.

Those can all come later.

## Users and usage

The primary user is a Commodore enthusiast with an Ultimate 64, a small HDMI touchscreen, and a desire to use GEOS or menus by touch. The secondary user is a retro tinkerer who wants to extend the bridge later into joystick mode, network tools, remote control, or application-aware profiles.

A successful first experience looks like this: power on the system, open GEOS, drag a finger to move the pointer, tap to click, open a local web page on a phone, switch to a slower menu profile, and keep going.

## Functional requirements

The Pi 3 must detect and open the touchscreen input device from Linux event devices. It must track one touch contact, convert motion into relative deltas, and recognize a short tap as a click. It must ignore touches outside a configurable active rectangle so the user can compensate for letterboxing or pillarboxing on the screen.

The Pi 3 must expose a small HTTP UI for selecting the active profile and adjusting values like X speed, Y speed, tap timeout, tap motion threshold, and active rectangle.

The Pi 3 must send a tiny text protocol over UART to the Pico W. The protocol should be human-readable and easy to debug over a terminal.

The Pico W must parse that serial protocol and generate USB mouse actions. For the first pass, `MOVE dx dy`, `CLICK`, `DOWN`, and `UP` are enough.

## Technical architecture

The architecture is intentionally asymmetric.

The Raspberry Pi 3 is the host for the touchscreen. It runs Linux, reads `/dev/input/event*`, applies filters and profiles, and hosts the local configuration UI.

The Pico W is the USB peripheral toward the Ultimate 64. It listens on UART, keeps no meaningful state beyond button state, and emits HID mouse reports.

The data path is simple: touch panel to Pi 3 over USB, Pi 3 to Pico W over UART, Pico W to Ultimate 64 over USB.

## Serial protocol

The serial protocol is line-based ASCII.

```text
MOVE <dx> <dy>
CLICK
DOWN
UP
PING
```

`MOVE` carries relative motion. `CLICK` is a press and release. `DOWN` and `UP` allow drag mode later. `PING` exists mostly for debugging.

## Open-source packaging

The repo should be called `touchbridge64`. The recommended license is MIT for the code and CC BY 4.0 for documentation, though you can use MIT everywhere if you want to keep it simple.

## Acceptance criteria

A successful v1 build meets these conditions. The Pi 3 starts the service automatically on boot. The service finds the touchscreen. The Pico W appears to the Ultimate 64 as a mouse. In GEOS, moving one finger moves the pointer. A quick tap produces a click. Switching from `geos` to `u64_menu` changes pointer feel immediately. The web UI is reachable on the local network and updates settings without restarting the process.

## Repository layout

```text
touchbridge64/
├── README.md
├── requirements.txt
├── touchbridge64.py
├── profiles/
│   ├── geos.json
│   └── u64_menu.json
├── systemd/
│   └── touchbridge64.service
└── pico/
    ├── code.py
    └── README.md
```

---

# Pi 3 scaffolding

This is a single-file Python scaffold to keep the first version easy to understand. It reads the touchscreen, serves a small web UI, and talks to the Pico over serial.

## `requirements.txt`

```txt
evdev==1.7.1
pyserial==3.5
Flask==3.0.3
```

## `touchbridge64.py`

```python
#!/usr/bin/env python3
import argparse
import json
import math
import threading
import time
from pathlib import Path

import serial
from evdev import InputDevice, list_devices, ecodes
from flask import Flask, jsonify, redirect, render_template_string, request, url_for

HTML = """
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>TouchBridge64</title>
  <style>
    body { font-family: sans-serif; margin: 2rem; max-width: 900px; }
    .card { border: 1px solid #ccc; border-radius: 8px; padding: 1rem; margin-bottom: 1rem; }
    .row { display: flex; gap: 1rem; flex-wrap: wrap; }
    label { display: block; margin-bottom: 0.5rem; }
    input { width: 120px; }
    button { padding: 0.5rem 0.8rem; }
    code { background: #f4f4f4; padding: 0.2rem 0.4rem; }
  </style>
</head>
<body>
  <h1>TouchBridge64</h1>

  <div class="card">
    <h2>Status</h2>
    <p><strong>Touch device:</strong> {{ status.touch_name }}</p>
    <p><strong>Serial:</strong> {{ status.serial_port }}</p>
    <p><strong>Active profile:</strong> {{ status.active_profile }}</p>
    <p><strong>Moves sent:</strong> {{ status.moves }} |
       <strong>Clicks sent:</strong> {{ status.clicks }}</p>
  </div>

  <div class="card">
    <h2>Profiles</h2>
    <div class="row">
      {% for name in profiles %}
      <form method="post" action="/profile/{{ name }}">
        <button type="submit">{{ name }}</button>
      </form>
      {% endfor %}
    </div>
  </div>

  <div class="card">
    <h2>Live tuning for current profile</h2>
    <form method="post" action="/tune">
      <div class="row">
        <label>speed_x
          <input name="speed_x" value="{{ profile.speed_x }}">
        </label>
        <label>speed_y
          <input name="speed_y" value="{{ profile.speed_y }}">
        </label>
        <label>max_step
          <input name="max_step" value="{{ profile.max_step }}">
        </label>
        <label>tap_ms
          <input name="tap_ms" value="{{ profile.tap_ms }}">
        </label>
        <label>tap_move
          <input name="tap_move" value="{{ profile.tap_move }}">
        </label>
      </div>
      <div class="row">
        <label>active_left
          <input name="active_left" value="{{ profile.active_left }}">
        </label>
        <label>active_top
          <input name="active_top" value="{{ profile.active_top }}">
        </label>
        <label>active_right
          <input name="active_right" value="{{ profile.active_right }}">
        </label>
        <label>active_bottom
          <input name="active_bottom" value="{{ profile.active_bottom }}">
        </label>
      </div>
      <div class="row">
        <label>invert_x
          <input name="invert_x" value="{{ 1 if profile.invert_x else 0 }}">
        </label>
        <label>invert_y
          <input name="invert_y" value="{{ 1 if profile.invert_y else 0 }}">
        </label>
      </div>
      <button type="submit">Apply</button>
    </form>
  </div>

  <div class="card">
    <h2>API</h2>
    <p><code>GET /api/status</code></p>
    <p><code>POST /profile/&lt;name&gt;</code></p>
  </div>
</body>
</html>
"""

DEFAULT_PROFILE = {
    "speed_x": 0.18,
    "speed_y": 0.18,
    "max_step": 20,
    "tap_ms": 220,
    "tap_move": 18,
    "active_left": 0.08,
    "active_top": 0.00,
    "active_right": 0.92,
    "active_bottom": 1.00,
    "invert_x": False,
    "invert_y": False,
}

class AppState:
    def __init__(self, serial_port, profiles_dir):
        self.lock = threading.RLock()
        self.serial_port = serial_port
        self.ser = serial.Serial(serial_port, 115200, timeout=0)
        self.profiles_dir = Path(profiles_dir)
        self.profiles = self.load_profiles()
        self.active_profile = next(iter(self.profiles))
        self.touch_name = "not connected"
        self.moves = 0
        self.clicks = 0
        self.running = True

    def load_profiles(self):
        profiles = {}
        for path in sorted(self.profiles_dir.glob("*.json")):
            with open(path, "r", encoding="utf-8") as f:
                data = json.load(f)
            merged = DEFAULT_PROFILE.copy()
            merged.update(data)
            profiles[path.stem] = merged
        if not profiles:
            profiles["geos"] = DEFAULT_PROFILE.copy()
        return profiles

    def save_profile(self, name):
        path = self.profiles_dir / f"{name}.json"
        with open(path, "w", encoding="utf-8") as f:
            json.dump(self.profiles[name], f, indent=2)

    def get_profile(self):
        with self.lock:
            return self.profiles[self.active_profile].copy()

    def set_profile(self, name):
        with self.lock:
            if name not in self.profiles:
                raise KeyError(name)
            self.active_profile = name

    def update_active_profile(self, updates):
        with self.lock:
            p = self.profiles[self.active_profile]
            p.update(updates)
            self.save_profile(self.active_profile)

    def send_line(self, line):
        with self.lock:
            self.ser.write((line + "\n").encode("ascii"))

    def move(self, dx, dy):
        self.send_line(f"MOVE {dx} {dy}")
        with self.lock:
            self.moves += 1

    def click(self):
        self.send_line("CLICK")
        with self.lock:
            self.clicks += 1

    def down(self):
        self.send_line("DOWN")

    def up(self):
        self.send_line("UP")

def clamp(value, lo, hi):
    return max(lo, min(hi, value))

def find_touchscreen(preferred_path=None):
    if preferred_path:
        dev = InputDevice(preferred_path)
        return dev

    for path in list_devices():
        dev = InputDevice(path)
        caps = dev.capabilities()
        keys = caps.get(ecodes.EV_KEY, [])
        abs_codes = caps.get(ecodes.EV_ABS, [])
        if ecodes.EV_ABS not in caps:
            continue
        if ecodes.BTN_TOUCH in keys or "touch" in dev.name.lower():
            return dev
        if ecodes.ABS_MT_POSITION_X in abs_codes and ecodes.ABS_MT_POSITION_Y in abs_codes:
            return dev
    raise RuntimeError("No touchscreen input device found")

def in_active_rect(x_norm, y_norm, profile):
    return (
        profile["active_left"] <= x_norm <= profile["active_right"]
        and profile["active_top"] <= y_norm <= profile["active_bottom"]
    )

def touch_worker(state, preferred_path=None):
    dev = find_touchscreen(preferred_path)
    state.touch_name = f"{dev.name} ({dev.path})"

    caps = dev.capabilities()
    abs_codes = caps.get(ecodes.EV_ABS, [])

    x_code = ecodes.ABS_MT_POSITION_X if ecodes.ABS_MT_POSITION_X in abs_codes else ecodes.ABS_X
    y_code = ecodes.ABS_MT_POSITION_Y if ecodes.ABS_MT_POSITION_Y in abs_codes else ecodes.ABS_Y

    x_info = dev.absinfo(x_code)
    y_info = dev.absinfo(y_code)

    x_min, x_max = x_info.min, x_info.max
    y_min, y_max = y_info.min, y_info.max

    x = y = None
    last_x = last_y = None
    start_x = start_y = None
    touching = False
    touch_valid = False
    moved = False
    touch_started = 0.0
    rem_x = 0.0
    rem_y = 0.0
    button_down = False

    for event in dev.read_loop():
        if not state.running:
            break

        profile = state.get_profile()

        if event.type == ecodes.EV_ABS:
            if event.code == x_code:
                x = event.value
            elif event.code == y_code:
                y = event.value
            elif event.code == ecodes.ABS_MT_TRACKING_ID:
                if event.value >= 0:
                    touching = True
                    moved = False
                    touch_started = time.monotonic()
                    last_x = last_y = None
                    start_x = start_y = None
                    touch_valid = False
                    rem_x = rem_y = 0.0
                else:
                    if touching and touch_valid and start_x is not None and start_y is not None and x is not None and y is not None:
                        dt_ms = (time.monotonic() - touch_started) * 1000.0
                        dist = math.hypot(x - start_x, y - start_y)
                        if not moved and dt_ms <= profile["tap_ms"] and dist <= profile["tap_move"]:
                            state.click()
                    touching = False
                    touch_valid = False
                    if button_down:
                        state.up()
                        button_down = False
                    last_x = last_y = None
                    start_x = start_y = None

        elif event.type == ecodes.EV_KEY and event.code == ecodes.BTN_TOUCH:
            if event.value == 1:
                touching = True
                moved = False
                touch_started = time.monotonic()
                last_x = last_y = None
                start_x = start_y = None
                touch_valid = False
                rem_x = rem_y = 0.0
            elif event.value == 0:
                if touching and touch_valid and start_x is not None and start_y is not None and x is not None and y is not None:
                    dt_ms = (time.monotonic() - touch_started) * 1000.0
                    dist = math.hypot(x - start_x, y - start_y)
                    if not moved and dt_ms <= profile["tap_ms"] and dist <= profile["tap_move"]:
                        state.click()
                touching = False
                touch_valid = False
                if button_down:
                    state.up()
                    button_down = False
                last_x = last_y = None
                start_x = start_y = None

        elif event.type == ecodes.EV_SYN and event.code == ecodes.SYN_REPORT:
            if touching and x is not None and y is not None:
                x_norm = 0.0 if x_max == x_min else (x - x_min) / (x_max - x_min)
                y_norm = 0.0 if y_max == y_min else (y - y_min) / (y_max - y_min)

                if start_x is None:
                    start_x, start_y = x, y
                    last_x, last_y = x, y
                    touch_valid = in_active_rect(x_norm, y_norm, profile)
                    continue

                if not touch_valid:
                    last_x, last_y = x, y
                    continue

                raw_dx = x - last_x
                raw_dy = y - last_y
                last_x, last_y = x, y

                if profile["invert_x"]:
                    raw_dx = -raw_dx
                if profile["invert_y"]:
                    raw_dy = -raw_dy

                rem_x += raw_dx * float(profile["speed_x"])
                rem_y += raw_dy * float(profile["speed_y"])

                dx = int(rem_x)
                dy = int(rem_y)

                rem_x -= dx
                rem_y -= dy

                dx = clamp(dx, -int(profile["max_step"]), int(profile["max_step"]))
                dy = clamp(dy, -int(profile["max_step"]), int(profile["max_step"]))

                if dx != 0 or dy != 0:
                    state.move(dx, dy)
                    moved = True

                # Placeholder for future drag logic:
                # if time.monotonic() - touch_started > 0.45 and not button_down:
                #     state.down()
                #     button_down = True

def create_app(state):
    app = Flask(__name__)

    @app.route("/")
    def index():
        status = {
            "touch_name": state.touch_name,
            "serial_port": state.serial_port,
            "active_profile": state.active_profile,
            "moves": state.moves,
            "clicks": state.clicks,
        }
        profile = state.get_profile()
        return render_template_string(
            HTML,
            status=status,
            profiles=sorted(state.profiles.keys()),
            profile=profile,
        )

    @app.route("/api/status")
    def api_status():
        return jsonify({
            "touch_name": state.touch_name,
            "serial_port": state.serial_port,
            "active_profile": state.active_profile,
            "profile": state.get_profile(),
            "moves": state.moves,
            "clicks": state.clicks,
        })

    @app.route("/profile/<name>", methods=["POST"])
    def set_profile(name):
        state.set_profile(name)
        return redirect(url_for("index"))

    @app.route("/tune", methods=["POST"])
    def tune():
        profile = state.get_profile()
        updates = {}

        def get_float(name):
            return float(request.form.get(name, profile[name]))

        def get_int(name):
            return int(request.form.get(name, profile[name]))

        updates["speed_x"] = get_float("speed_x")
        updates["speed_y"] = get_float("speed_y")
        updates["max_step"] = get_int("max_step")
        updates["tap_ms"] = get_int("tap_ms")
        updates["tap_move"] = get_int("tap_move")
        updates["active_left"] = get_float("active_left")
        updates["active_top"] = get_float("active_top")
        updates["active_right"] = get_float("active_right")
        updates["active_bottom"] = get_float("active_bottom")
        updates["invert_x"] = bool(int(request.form.get("invert_x", "0")))
        updates["invert_y"] = bool(int(request.form.get("invert_y", "0")))

        state.update_active_profile(updates)
        return redirect(url_for("index"))

    return app

def main():
    parser = argparse.ArgumentParser(description="TouchBridge64 Pi service")
    parser.add_argument("--serial", default="/dev/serial0", help="UART device to Pico")
    parser.add_argument("--profiles", default="./profiles", help="Profile directory")
    parser.add_argument("--touch-device", default=None, help="Optional explicit /dev/input/eventX")
    parser.add_argument("--host", default="0.0.0.0", help="Web UI bind host")
    parser.add_argument("--port", default=8080, type=int, help="Web UI port")
    args = parser.parse_args()

    state = AppState(args.serial, args.profiles)

    t = threading.Thread(target=touch_worker, args=(state, args.touch_device), daemon=True)
    t.start()

    app = create_app(state)
    app.run(host=args.host, port=args.port, debug=False, use_reloader=False)

if __name__ == "__main__":
    main()
```

## `profiles/geos.json`

```json
{
  "speed_x": 0.18,
  "speed_y": 0.18,
  "max_step": 18,
  "tap_ms": 220,
  "tap_move": 18,
  "active_left": 0.084,
  "active_top": 0.000,
  "active_right": 0.916,
  "active_bottom": 1.000,
  "invert_x": false,
  "invert_y": false
}
```

## `profiles/u64_menu.json`

```json
{
  "speed_x": 0.12,
  "speed_y": 0.12,
  "max_step": 10,
  "tap_ms": 240,
  "tap_move": 14,
  "active_left": 0.000,
  "active_top": 0.000,
  "active_right": 1.000,
  "active_bottom": 1.000,
  "invert_x": false,
  "invert_y": false
}
```

## `systemd/touchbridge64.service`

```ini
[Unit]
Description=TouchBridge64 touchscreen bridge
After=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/touchbridge64
ExecStart=/usr/bin/python3 /home/pi/touchbridge64/touchbridge64.py --serial /dev/serial0 --profiles /home/pi/touchbridge64/profiles --port 8080
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

## Pi 3 install notes

On the Pi 3:

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv
cd /home/pi
git clone https://github.com/yourname/touchbridge64.git
cd touchbridge64
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Enable the Pi UART and disable the serial login shell:

```bash
sudo raspi-config
```

Use Interface Options to enable the serial hardware and disable the login shell on serial.

Then install the service:

```bash
sudo cp systemd/touchbridge64.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now touchbridge64
```

---

# Pico W scaffolding

For the first pass, keep the Pico W simple and use CircuitPython. This gives you a fast prototype. If the Ultimate 64 turns out to require a stricter boot-mouse HID descriptor than CircuitPython exposes, the fallback is a second-phase TinyUSB C firmware. But this is the right place to start.

## What you need on the Pico W

Install CircuitPython for the Pico W. Then copy the `adafruit_hid` library from the CircuitPython bundle into `CIRCUITPY/lib/adafruit_hid`.

## Wiring

Use UART between Pi 3 and Pico W.

```text
Pi GPIO14 TXD  -> Pico GP1 RX
Pi GPIO15 RXD  -> Pico GP0 TX   (optional, kept for future debug)
Pi GND         -> Pico GND
```

The Pico W’s USB port goes to the Ultimate 64.

## `pico/code.py`

```python
import time
import board
import busio
import usb_hid
from adafruit_hid.mouse import Mouse

try:
    import digitalio
    led = digitalio.DigitalInOut(board.LED)
    led.direction = digitalio.Direction.OUTPUT
except Exception:
    led = None

uart = busio.UART(tx=board.GP0, rx=board.GP1, baudrate=115200, timeout=0.01)
mouse = Mouse(usb_hid.devices)

buffer = b""
button_down = False
last_blink = 0

def blink():
    global last_blink
    if led is None:
        return
    now = time.monotonic()
    if now - last_blink > 0.05:
        led.value = True
        time.sleep(0.01)
        led.value = False
        last_blink = now

def handle_command(line):
    global button_down

    parts = line.strip().split()
    if not parts:
        return

    cmd = parts[0].upper()

    if cmd == "MOVE" and len(parts) == 3:
        dx = int(parts[1])
        dy = int(parts[2])
        if dx < -127:
            dx = -127
        if dx > 127:
            dx = 127
        if dy < -127:
            dy = -127
        if dy > 127:
            dy = 127
        mouse.move(x=dx, y=dy)
        blink()

    elif cmd == "CLICK":
        mouse.click(Mouse.LEFT_BUTTON)
        blink()

    elif cmd == "DOWN":
        if not button_down:
            mouse.press(Mouse.LEFT_BUTTON)
            button_down = True
            blink()

    elif cmd == "UP":
        if button_down:
            mouse.release(Mouse.LEFT_BUTTON)
            button_down = False
            blink()

    elif cmd == "PING":
        blink()

while True:
    data = uart.read(64)
    if data:
        buffer += data
        while b"\n" in buffer:
            raw_line, buffer = buffer.split(b"\n", 1)
            try:
                handle_command(raw_line.decode("ascii"))
            except Exception:
                pass
```

## `pico/README.md`

```md
# TouchBridge64 Pico firmware

This is the simple prototype Pico W firmware for TouchBridge64.

It receives UART commands from the Raspberry Pi 3 and emits USB HID mouse events.

## Requirements

- Raspberry Pi Pico W
- CircuitPython installed
- adafruit_hid library copied into CIRCUITPY/lib

## Wiring

Pi GPIO14 TXD -> Pico GP1 RX  
Pi GPIO15 RXD -> Pico GP0 TX (optional)  
Pi GND -> Pico GND

## USB

Plug the Pico W into the Ultimate 64 via USB.

## Commands

MOVE dx dy  
CLICK  
DOWN  
UP  
PING
```

---

# Bring-up sequence

First, test the Pico on a normal PC rather than the Ultimate 64. Plug it into a laptop or desktop and confirm that sending UART commands causes the host pointer to move and click. That proves the Pico side is alive.

Second, test the Pi 3 input side by running the Python service and opening the web UI. Confirm that the touchscreen is detected and that profile switching works.

Third, connect the Pico to the Ultimate 64 and the touchscreen to the Pi 3. If the U64 sees the Pico as a working USB mouse, you are already very close. Then adjust the `geos` profile until the pointer feel is right.

If the Pico works on a PC but not on the U64, the likely next step is not to rewrite the Pi side. The likely next step is to replace the CircuitPython Pico firmware with a TinyUSB C firmware that advertises itself more explicitly as a boot mouse.

---

# Phase 2 roadmap

Once v1 is moving a pointer in GEOS reliably, the next features worth adding are obvious. Add long-press drag. Add a debug page that shows raw touch coordinates and generated deltas. Add more profiles and let the web UI create them. Add optional remote-trackpad mode on the Pi’s web UI. Add persistent profile export and import. If you want to get fancy later, add a second Pico firmware target for experiments beyond mouse mode.

