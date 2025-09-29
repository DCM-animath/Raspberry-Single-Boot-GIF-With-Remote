# Splash GIF Switcher (GPIO, libgpiod)
Play GIF full-screen saat boot di Raspberry Pi dan ganti GIF lewat 4 input GPIO (sentuh ke GND / lewat optocoupler / wireless receiver).
Folder GIF: /boot/firmware/splash • Backend: mpv + Python (libgpiod/pinctrl) • Service: systemd.

Fitur:
- 4 input BCM: GPIO17 → 1.gif, GPIO27 → 2.gif, GPIO22 → 3.gif, GPIO23 → 4.gif.
- Ganti GIF cukup hubungkan pin ke GND (pull-up internal aktif via pinctrl).
- Stabil: multi-pin polling (non-blocking), debounce & verifikasi LOW.
- Jalan di Xorg maupun Wayland (Pi OS Bookworm).
  
Kebutuhan:
- Raspberry Pi (Zero–5) dengan Pi OS (Bookworm/lebih baru).
- Optocoupler 4 Channel
- 317mhz wireless RF
- Paket: mpv, python3-libgpiod.
- GIF (≤ resolusi layar, idealnya 30–60 fps agar ringan).

Wiring:
- Gunakan penomoran BCM:
  - GPIO17 (pin fisik 11) → 1.gif
  - GPIO27 (pin fisik 13) → 2.gif
  - GPIO22 (pin fisik 15) → 3.gif 
  - GPIO23 (pin fisik 16) → 4.gif
- Semua pin memakai pull-up internal (pinctrl). Aktifkan dengan menyambung ke GND.
- Jika pakai opto 4-ch atau receiver RF 315 MHz: sisi output modul harus open-collector/aktif LOW ke GND → cocok dengan setup ini.
- Tips stabil: gunakan jumper yang pas, ground bersama yang baik, kabel sinyal pendek.

Install Paket:
```
sudo apt update
sudo apt install -y mpv python3-libgpiod
```
Install Script:
- buat service :
  ```
  sudo nano /boot/firmware/splash/splash.py
  ```
- paste sciprt dibawah ini :
  ```
  #!/usr/bin/env python3
  import gpiod, time, subprocess, os, signal, sys
  from datetime import datetime, timedelta
  from select import poll, POLLIN

  # ====== Mapping pin -> GIF ======
  GIFS = {
    17: "/boot/firmware/splash/1.gif",
    27: "/boot/firmware/splash/2.gif",
    22: "/boot/firmware/splash/3.gif",
    23: "/boot/firmware/splash/4.gif",
  }

  MPV_BASE       = ["mpv", "--no-terminal", "--fullscreen", "--loop=inf", "--really-quiet", "--ontop"]
  DEFAULT_GPIO   = 17           # GIF default saat start
  DEBOUNCE_MS    = 150          # 100–300 ms sesuai tombol/receiver
  SAMPLE_TIME_MS = 60           # durasi sampling mayoritas LOW
  SAMPLE_STEP_MS = 5            # interval antar sampel
  CHIP_NAME      = "gpiochip0"

  proc = None
  last_event = {k: datetime.min for k in GIFS.keys()}
  current_path = None

  def start_mpv(path):
    global proc, current_path
    if current_path == path:
        return
    current_path = path
    if proc is not None:
        try:
            proc.terminate(); proc.wait(timeout=1.5)
        except Exception:
            try: proc.kill()
            except Exception: pass
    proc = subprocess.Popen(MPV_BASE + [path])

  def play_for_gpio(g):
    path = GIFS.get(g)
    if path and os.path.exists(path):
        print(f"[INFO] GPIO{g} -> {os.path.basename(path)}")
        start_mpv(path)
    else:
        print(f"[WARN] GIF tidak ditemukan: {path}")

  def cleanup(*_):
    try:
        if proc is not None: proc.terminate()
    except Exception: pass
    sys.exit(0)

  signal.signal(signal.SIGTERM, cleanup)
  signal.signal(signal.SIGINT,  cleanup)

  # ====== Setup libgpiod ======
  chip = gpiod.Chip(CHIP_NAME)
  lines = {}
  poller = poll()

  # Event both-edges + bias pull-up (pinctrl)
  REQ_FLAGS = gpiod.LINE_REQ_FLAG_BIAS_PULL_UP
  REQ_TYPE  = gpiod.LINE_REQ_EV_BOTH_EDGES
  
  for bcm in GIFS.keys():
    line = chip.get_line(bcm)
    line.request(consumer="splash-gif", type=REQ_TYPE, flags=REQ_FLAGS)
    fd = line.event_get_fd()
    lines[fd] = (bcm, line)
    poller.register(fd, POLLIN)

  # Putar default jika ada
  if os.path.exists(GIFS[DEFAULT_GPIO]):
    start_mpv(GIFS[DEFAULT_GPIO])

  def choose_by_majority():
    """Sampling beberapa kali; pilih pin yang paling sering LOW.
       Jika tidak ada atau tie, kembalikan None."""
    counts = {bcm: 0 for bcm in GIFS.keys()}
    samples = max(1, int(SAMPLE_TIME_MS // SAMPLE_STEP_MS))
    for _ in range(samples):
        for _, (bcm, line) in lines.items():
            try:
                if line.get_value() == 0:
                    counts[bcm] += 1
            except Exception:
                pass
        time.sleep(SAMPLE_STEP_MS / 1000.0)
    best_bcm, best_cnt = None, 0
    for bcm, cnt in counts.items():
        if cnt > best_cnt:
            best_bcm, best_cnt = bcm, cnt
    if best_cnt == 0: return None
    if sum(1 for v in counts.values() if v == best_cnt) > 1: return None
    return best_bcm

  # ====== Event loop ======
  while True:
    for fd, _ in poller.poll(1000):         # timeout 1 s agar loop tetap hidup
        bcm, line = lines[fd]
        try:
            _ = line.event_read()           # clear event buffer
        except Exception as e:
            print(f"[ERR] event_read GPIO{bcm}: {e}")
            continue

        now = datetime.now()
        if now - last_event[bcm] < timedelta(milliseconds=DEBOUNCE_MS):
            continue
        last_event[bcm] = now

        chosen = choose_by_majority()
        if chosen is None:
            try:
                if line.get_value() == 0:
                    chosen = bcm
            except Exception:
                pass

        if chosen is not None:
            play_for_gpio(chosen)

  ```
  - Jadikan executable :
  ```
  sudo chmod +x /boot/firmware/splash/splash.py
  ```
Buat Service systemd : 
  - buat file service:
    ```
    sudo nano /etc/systemd/system/splash.service
    ```
  - pastekan script untuk service:
    ```
    [Unit]
    Description=Play splash GIF on boot (switchable via GPIO using libgpiod)
    After=graphical.target

    [Service]
    User=pi
    Group=pi

    # ==== Xorg (LightDM) ====
    Environment=DISPLAY=:0
    Environment=XAUTHORITY=/home/pi/.Xauthority

    # ==== Wayland (bila pakai Wayland, uncomment 2 baris ini dan hapus 2 baris Xorg di atas) ====
    # Environment=XDG_RUNTIME_DIR=/run/user/1000
    # Environment=WAYLAND_DISPLAY=wayland-0

    ExecStart=/usr/bin/python3 /boot/firmware/splash/splash.py
    Restart=on-failure
    RestartSec=1

    [Install]
    WantedBy=graphical.target
    ```
  Activate:
  ```
  sudo systemctl daemon-reload
  sudo systemctl enable splash.service
  sudo systemctl restart splash.service
  sudo reboot
  ```
  done ges
