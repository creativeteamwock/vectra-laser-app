# VECTRA // Laser Mapper v2 (LightElf BLE Android App)

**VECTRA // Laser Mapper** is a mobile-first laser projection mapping studio built specifically for **LightElf-compatible BLE RGB laser projectors** (`Laser_Light_xxxx`). It converts logos (PNG/JPG/WebP), vector files (`.SVG`), and custom multi-line or scrolling text into optimized 7-color vector paths, applies 4-corner perspective homography to fit building facades, and streams frames directly over native Android Bluetooth Low Energy.

---

## Folder Structure

```text
vectra-laser-app/
├── package.json
├── capacitor.config.json
├── .gitignore
├── README.md
├── .github/
│   └── workflows/
│       └── build-apk.yml
└── www/
    └── index.html
```

---

## How to Build Your Installable Android APK (No Coding Tools Needed)

You do **not** need Android Studio or a PC build setup. GitHub Actions builds the `.apk` automatically in the cloud:

1. **Unzip this archive** on your phone or computer so you can see `package.json`, `capacitor.config.json`, `.github/`, and `www/`.
2. **Create a new GitHub repository** (for example, `vectra-laser-app`) with a `main` branch.
3. **Upload all extracted files and folders** (`package.json`, `capacitor.config.json`, `.gitignore`, `README.md`, `.github/workflows/build-apk.yml`, and `www/index.html`) to the root of your repository.
   * *Tip if uploading via browser:* Ensure the folder paths `.github/workflows/build-apk.yml` and `www/index.html` are preserved.
4. Open the **Actions** tab in your GitHub repository.
5. Click on the running **Build VECTRA Android APK** workflow and wait ~2–3 minutes until it turns green.
6. Scroll down to **Artifacts** at the bottom of the workflow summary page and download **`VECTRA-Laser-APK`**.
7. Unzip `VECTRA-Laser-APK.zip` on your Android phone and tap **`app-debug.apk`** to install it (enable *"Install from unknown sources"* if prompted).

---

## Connecting to Your Laser

1. Power on your laser projector and make sure the official **LightElf** app is completely closed (LightElf projectors only accept one BLE connection at a time).
2. Open **VECTRA Laser** on your Android phone and allow **Nearby Devices** (Bluetooth) and **Camera** permissions when prompted.
3. Open the **BLE & Exp** tab and tap **Connect LightElf Laser**.
4. Select your projector (`Laser_Light_xxxx`) from the native scanner list.
5. VECTRA automatically subscribes to notifications (`FF01` / `FFE1`), completes the `E0..E4` challenge-response unlock handshake, switches the laser into Draw Mode (`C0`), and streams your mapped frame!

---

## Key Features Included

* **800-Line / 7-Color RGB Engine:** Tuned for up to 800 vector points across all 7 LightElf RGB colors (`Red`, `Green`, `Blue`, `Yellow`, `Cyan`, `Purple`, `White`), preloaded with the multi-color **Wockhardt // LIFE WiNS** single-laser preset.
* **Logo, SVG & Text Compositing (`Source` Tab):**
  * Upload **PNG/JPG/WebP** logos for automatic background removal, 7-color quantization, and **Centerline (Single-Stroke)** or **Outline** vector tracing.
  * Import **`.SVG`** files with automatic curve flattening and color preservation.
  * Add multi-line **Single-Line Laser Stick** or **Outline** text standalone or composited with a logo, or trigger **Firmware Scrolling Marquee (`A0/C0`)** text.
* **Interactive Stroke Editor (`Edit` Tab & Canvas Pill):** Tap any stroke on the preview canvas in **Erase** mode to delete stray dots, or in **Paint** mode to recolor individual strokes.
* **4-Corner Building Alignment (`Map` Tab):** Drag corners `C1–C4` or use the precision **Corner Nudge D-Pad** over a wireframe, uploaded building photo, or **Live Rear Camera** feed, with a draggable **Safety Cutoff Line** and **Saved Wall Profiles**.
* **Firmware Motion FX, Calibration & Show Playlist (`FX & Show` Tab):** Trigger hardware-side **3D Spin (Rotate Z/Y)**, **Zoom Pulse**, **Barrel Warp**, **Gradual Draw-In**, **Music / Sound-Reactive Mode**, **Brightness / RGB / XY-Flip Calibration (`00`)**, and an auto-looping **Multi-Cue Show Playlist**.
* **Hardware File Exports (`BLE & Exp` Tab):** Export **`.ILD` (ILDA Format 5 True Color)**, **`.SVG`**, or copy raw **LightElf `F0` Hex Packets**.
