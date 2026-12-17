# Drover

Drover is a desktop workspace for coding agents: terminals, agents, editor,
git and review in one window.

This repository only holds the installers and the update feed. Download the
latest version from **[Releases](../../releases/latest)**.

| System | File |
|---|---|
| macOS, Apple Silicon (M1 and later) | `Drover_x.y.z_aarch64.dmg` |
| macOS, Intel | `Drover_x.y.z_x64.dmg` |
| Windows 10 and 11 (64-bit) | `Drover_x.y.z_x64-setup.exe` |
| Linux (Debian, Ubuntu) | `drover_x.y.z_amd64.deb` |
| Linux (any distribution) | `Drover_x.y.z_amd64.AppImage` |

## The first time you open it

The installers are not yet signed with an Apple or Microsoft certificate, so
your system warns you the first time. This is expected. You only do these
steps once; updates inside Drover are signed and checked before they install.

### macOS

1. Open the `.dmg` and drag **Drover** to **Applications**.
2. Open Drover from Applications. macOS says it "can't be opened" (or that it
   is "damaged", if you downloaded it with Safari). Click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down to the message
   about Drover and click **Open Anyway**. Confirm with your password or
   Touch ID.
4. Drover opens. From now on it opens normally.

If you prefer the Terminal, this does the same as step 3:

```sh
xattr -dr com.apple.quarantine /Applications/Drover.app
```

### Windows

1. Your browser may say the file "isn't commonly downloaded". Choose
   **Keep** (in Edge: **...** > **Keep** > **Keep anyway**).
2. Run the installer. Windows shows **"Windows protected your PC"**. Click
   **More info**, then **Run anyway**.
3. Follow the installer. Drover is installed for your user only (no
   administrator rights needed) and adds the `drover` command to your PATH.
   Open a new terminal to use it.

### Linux

**Debian / Ubuntu:**

```sh
sudo apt install ./drover_x.y.z_amd64.deb
```

**AppImage** (any distribution):

```sh
chmod +x Drover_x.y.z_amd64.AppImage
./Drover_x.y.z_amd64.AppImage
```

If the AppImage does not start, install FUSE 2 (`sudo apt install libfuse2`
on Ubuntu 22.04 and later).

## Updates

Drover checks this repository for new versions. When one is out, a card in
the bottom right corner offers **Update**. Your running agents keep running
while Drover restarts.

## Privacy

Drover sends nothing about you anywhere: no analytics, no telemetry, no crash
reports. On its own it only checks this repository for updates. Everything
else it connects to is something you set up: the code hosts you sign in to
and the agents you run.

## Licence

Drover is licensed under Apache-2.0. See the `LICENSE` and `NOTICE` files
included with each release.
