# Ghost OS

A console-style gaming OS for a PC with an **RTX 3060 + GTX 1080**, built on Bazzite.
It plays retro games, Nintendo Switch games (Eden) and Windows `.exe` games, and streams all of them to the TV with Sunshine + Moonlight.

| Part | What does it |
|---|---|
| Base OS | Bazzite, NVIDIA 580 driver image (`bazzite-nvidia`), the image that supports **both** cards |
| Retro | RetroDECK (ES-DE menu + RetroArch, Dolphin, PCSX2, PPSSPP, RPCS3 and more) |
| Switch | Eden AppImage (you download it; `ghostos-setup` wires it up) |
| Windows games | Steam + Proton, Heroic (Epic/GOG), Lutris (any .exe) |
| TV | Sunshine on the PC → Moonlight app on the TV → Steam Big Picture |
| GTX 1080 | Optional frame generation (Lossless Scaling + lsfg-vk) |

Every day GitHub rebuilds Ghost OS on top of the latest Bazzite, and the PC picks up the update when it restarts.

---

## 1. Put it on GitHub (once)

1. Create a new **public** repo on GitHub called `ghost-os` and upload everything in this folder.
2. (Image signing is off for now, so no key is needed.)
3. Open the **Actions** tab and run **bluebuild**. After about 15–30 minutes the image appears under your profile's **Packages** as `ghost-os`. Set that package's visibility to **Public**.

## 2. Install it on the PC

> ⚠️ This wipes the drive it's installed on. Move anything on the PC (Ghost Server, Home Assistant, Frigate) somewhere else first.

1. Download Bazzite from bazzite.gg and choose **NVIDIA → GTX 9/10 series** (that's the `bazzite-nvidia` image). Install it as normal.
2. Open a terminal and switch over to Ghost OS:
   ```bash
   rpm-ostree rebase ostree-unverified-registry:ghcr.io/persian86/ghost-os:latest
   systemctl reboot
   ```
   (Swap in your GitHub username if it isn't `persian86`; it must be lowercase.)
3. Run:
   ```bash
   ghostos-setup
   ```
   It checks both GPUs, creates the game folders, sets up Eden, explains Sunshine and can turn on console mode.

## 3. TV (Sony Bravia, Google TV)

**On the PC**
1. Install **Sunshine** from Bazzite Portal, then open `https://localhost:47990` and set a username and password.
2. In Sunshine: **Configuration → NVIDIA NVENC**: preset **P1 (fastest)**, rate control **CBR**.

**On the Bravia**
1. Google Play Store → search **Moonlight Game Streaming** → Install.
2. Open Moonlight and choose the PC. It shows a 4-digit PIN; enter it in Sunshine's **PIN** page on the PC.
3. Moonlight **Settings**:
   - Resolution / FPS: **1080p 60** to start. Try 4K 60 later if the lag feels fine.
   - Video codec: **HEVC (H.265)**
   - Bitrate: about **20–30 Mbps** for 1080p
   - Turn on **Show performance stats** while you tune, then turn it off.
4. TV picture: Quick Settings (⚙) → Picture mode / Content type → **Game**. This is the biggest fix for input lag.
5. Controller: pair a Bluetooth controller to the **TV** (Settings → Remotes & Accessories) or plug a USB one into the TV. Moonlight sends it to the PC.
6. Launch **Steam Big Picture**. All your games are in there.

**Network:** plug **both** the PC and the TV into the router with a cable. Wi-Fi is the main cause of stutter and lag.

**If it still feels laggy:** the Bravia's own video decoder is fairly slow. A Google TV Streamer, Chromecast with Google TV or NVIDIA Shield plugged into the TV decodes the stream faster for not much money. The setup is identical, just install Moonlight on that box instead.

## Notes

- **Don't** change the base image to `bazzite-nvidia-open`. It drops GTX 10-series support, so the 1080 would stop working.
- Switch games need keys, firmware and games dumped from a Switch you own. Download Eden only from its official site.
- To rename the OS, change `name:` in `recipes/recipe.yml` and the image name in the rebase commands.
- Undo an update: `rpm-ostree rollback`.
