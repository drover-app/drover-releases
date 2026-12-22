# Drover

Drover is a desktop app for running coding agents side by side. See which one
is working, which needs you and which has finished, in one window.

It is an early beta, and it is free for everyone, companies included.

## Download

| System | File |
|---|---|
| macOS, Apple Silicon (M1 and later) | [Drover-macOS-AppleSilicon.dmg](https://github.com/drover-app/drover-releases/releases/latest/download/Drover-macOS-AppleSilicon.dmg) |
| macOS, Intel | [Drover-macOS-Intel.dmg](https://github.com/drover-app/drover-releases/releases/latest/download/Drover-macOS-Intel.dmg) |
| Windows 10 and 11 (64-bit), preview | [Drover-Windows-x64-setup.exe](https://github.com/drover-app/drover-releases/releases/latest/download/Drover-Windows-x64-setup.exe) |
| Debian, Ubuntu (64-bit), preview | [Drover-Linux-x64.deb](https://github.com/drover-app/drover-releases/releases/latest/download/Drover-Linux-x64.deb) |
| Fedora, RHEL (64-bit), preview | [Drover-Linux-x64.rpm](https://github.com/drover-app/drover-releases/releases/latest/download/Drover-Linux-x64.rpm) |
| Other Linux (64-bit), preview | [Drover-Linux-x64.AppImage](https://github.com/drover-app/drover-releases/releases/latest/download/Drover-Linux-x64.AppImage) |

These links always give you the newest version. What changed is in the
[release notes](https://github.com/drover-app/drover-releases/releases), and
each release has a `SHA256SUMS` file to check your download.

Previews are tested much less than the macOS version. Drover's source code is
not public: this repository holds the installers and the update feed.

## Install

### macOS

macOS 13 or later. Drover is signed by Pedro Duque and checked by Apple.

1. Open the `.dmg` and drag **Drover** into your Applications folder.
2. Open Drover from Applications. The first time, macOS says it was downloaded
   from the internet. Choose **Open**.

### Windows

The installer is not signed yet, so Windows warns you the first time.

1. Run the installer. Windows says it protected your PC.
2. Choose **More info**, then **Run anyway**.

Drover installs for your user only and needs no administrator rights. To use
the `drover` command, open a new terminal.

### Linux

Run the line for your file, in the folder you downloaded it to:

```sh
sudo apt install ./Drover-Linux-x64.deb
sudo dnf install ./Drover-Linux-x64.rpm
chmod +x Drover-Linux-x64.AppImage && ./Drover-Linux-x64.AppImage
```

## Before you start

- You need at least one coding agent, such as Claude Code, Codex or
  Antigravity.
- **Open only projects you trust.** A `.git` folder that came in an archive can
  run programs.

## Updates

Drover looks for new versions here and tells you when one is ready. It never
installs one by itself, and your agents keep running while the app restarts.

## Privacy

Drover sends us nothing: no analytics, no telemetry, no crash reports. It
connects to this repository for updates, and to the services you set up, such
as GitHub or GitLab. Your agents connect to their own providers.

## Licence

Drover is free to use at home and at work. It is not open source. The full
licence, and those of the open source parts, are in the app under Settings,
About.
