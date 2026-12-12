# Angelic Core System OS

A hobby operating system built from very small, tested parts. It boots from a USB stick or ISO on a normal PC (BIOS or UEFI),
shows a login splash with **Angel**, a built-in virtual assistant, and runs a small graphical desktop.

It is not a new kernel. It runs on the Linux kernel (Ubuntu 6.8.0, with a few drivers as modules) and replaces everything above
it: the single program `/init` (written in C, about 16,000 lines) **is** the whole desktop and all the apps. There is no
shell, no package manager, no systemd: one static program that starts as PID 1.

**Status: a working prototype.** It boots in QEMU and VirtualBox and on one real laptop (HP, UEFI), about 30 MB ISO, about
105 MB of RAM when idle. Many things are tested only in QEMU. See "Honest limits" below.

## How it works

| Layer | What it is |
|---|---|
| Boot | GRUB (BIOS + UEFI hybrid ISO) loads the Linux kernel and a small initrd that contains one file: `/init`. Secure Boot must be off. |
| `/init` | Our C program. Mounts the basics, loads drivers (video, input, sound, disk, network), then draws everything itself on the framebuffer. |
| Screen | Software drawing into a RAM buffer; only changed pixels are sent to the screen (no flicker). 8x8 built-in font, own window manager. |
| Input | Reads `/dev/input` directly: keyboard, mouse, laptop touchpad (moves like a mouse). |
| Storage | A blank whole disk (or one already holding our ext4) is mounted at `/data` for settings, notes, Angel's memory, downloads. The OS never touches the laptop's own disk. Without a data disk nothing is saved. |
| Network | Ethernet, USB tethering and USB network dongles: DHCP, DNS, HTTP and HTTPS (mbedTLS), clock from NTP. |
| Updates | One signed file, `angelic_update.bin`. Checked with an ECDSA signature, found on a USB stick or downloaded by the OS from this repo (`updates/`). It replaces the running program without a reboot, and can carry drivers and firmware too. |

Source layout: `src/` (all C), `scripts/` (build + tests), `UPDATING.md`, `USB_BOOT.md`, `PROGRESS.md` (the full build log).
Everything has a test that boots the OS in QEMU and drives it with simulated keys and mouse.

## What is done

**Desktop:** login splash, wallpaper, draggable/resizable/maximisable windows, taskbar with clock, battery and network icons, Start
menu, Alt+Tab, clipboard (Ctrl+C/X/V), time zone, login password, volume.

**Apps:** Settings, About, Notepad, Calculator, Terminal (about 30 commands), Files (file explorer), Paint, Music Player,
Task Manager, Device Manager (all hardware found, with missing drivers flagged), Volume, Battery (charge, estimated time left, health, temperature), Network, and **Empyrean**, a web browser
(HTML subset: headings, links, lists, pre, bold/italic; no JavaScript, no pictures; downloads files).

**Angel:** chat window, keyword skills (open apps, notes, time...), fuzzy matching, teachable skills, memories on disk with a size
limit, optional "halo" notices. Speaks (own text-to-speech) and listens (small speech recogniser). A tiny language-model engine
is written and tested, but no real model is bundled yet.

**System:** RAM tiers (Tiny / Standard / Comfortable / Smart) that switch features off on small machines, a RAM limit, screen
size choice, the OS formats a blank data disk itself, hardware variety tests (disks, sound cards, video).

**Updates and network:** signed updates, auto-updater (Network window), update on a USB stick, download from this repo, drivers and
firmware inside updates with a crash guard, version and build number shown on the splash and in `ver`.

- **Raziel** (basic antivirus): scans the data disk for the EICAR test file, destructive/hidden scripts and disguised programs, flags Windows .exe files, can quarantine or delete, and checks browser downloads. A small signature scanner; new signatures ship with updates.

## What still needs to be added

1. **WiFi** (the next big one): drivers, firmware for the laptop's chip, a WPA2 login, and a screen to choose a network.
2. **Installer:** put the OS on a hard disk, so the boot files can be updated too (today the kernel and GRUB change only with a new ISO).
3. **Custom small kernel:** the Ubuntu kernel is about 85 MB in RAM; the goal is 250 MB total and 100 MB idle.
4. **Browser:** JavaScript, pictures, forms, tabs, bookmarks. Today it is a reader for simple pages.
5. **Touchpad:** two-finger scroll (tap to click shipped in build 24, waiting for a real-laptop check).
10. **Raziel definitions** (requested): download a signed, daily-refreshed list of known-malware SHA-256 hashes (MalwareBazaar from abuse.ch, needs a free Auth-Key; check their terms before redistributing) through the Network window's update address, verify the signature, and have Raziel hash files and look them up. Maybe URLhaus (bad web addresses) for the browser, and ClamAV later if it fits in RAM. Catches only exact known samples, mostly Windows malware. Needs a scheduled task for the daily refresh.
9. **Sleep mode** (requested): a Start menu entry and lid-close that suspend to RAM (`/sys/power/state`), wake on key or lid, and a screen lock on wake. The kernel supports it; it needs real-laptop testing because QEMU cannot show whether wake works.
6. **Angel:** reminders and timers, a bundled real language model (optional, big), more skills.
7. **Real-hardware testing:** battery accuracy, touchpad speed, GitHub updates over the real internet, other laptops.
8. **Security:** updates are signed, but there are no user accounts or file permissions. The login password is a lock screen, not a
   security boundary.

## Honest limits

- Only one real laptop has been tried so far; most tests run in QEMU.
- The browser cannot use sites that need JavaScript.
- Secure Boot has to be switched off.
- No encryption, no multi-user, no installer yet.
- It is a learning and fun project, not something to put your only copy of important data on.

## Updating a machine running the OS

Open the bars icon in the taskbar (Network window), press **Check now**, then **Install now**. It looks in `updates/` of this repo.
Only files signed with the author's private key are accepted.
