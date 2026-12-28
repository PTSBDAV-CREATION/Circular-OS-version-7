# Circular-OS-version-7

Circular OS 7.0
​A lightweight, live-bootable 64-bit Linux desktop OS built on Ubuntu 24.04 LTS (Noble) with the HWE 7.0 kernel, an Openbox + GTK3 macOS-inspired Glass Shell, Google Chrome, and an out-of-the-box Wi-Fi & media stack.
​Highlights in Version 7.0
​Live Glass Engine (Frosted Glass & Liquid Glass)
​Switch live between Frosted Glass (matte vibrancy) and Liquid Glass (optical refraction with subtle drifting caustic sheen) from the Control Panel (Super+A) or Settings → Appearance.
​Real-time Blur Depth slider powered by Picom GLX dual_kawase with automatic xrender fallback on older or virtualized GPUs.
​Scoped .circular-window dark glass styling (0.90 opacity floor for WCAG AA readability over bright wallpapers) plus an automatic opaque dark fallback when no compositor is running.
​Universal Wi-Fi Stack & Unified Network UI
​Pre-built & in-kernel drivers: Ships patched broadcom-sta-dkms (>= 6.30.223.271-23ubuntu1.3) alongside in-kernel iwlwifi, ath9k, ath10k_pci, rtw88_8821ce, rtw88_8822ce, rtw88_8821au, rtw88_8812au, mt7921e, brcmsmac, and b43.
​Safe boot-time probe (circular-wifi-probe.service): Runs as a dedicated systemd oneshot service (Before=NetworkManager.service, TimeoutStartSec=20), filters PCI wireless class 0280, loads wl only for listed Broadcom PCI IDs without unloading ssb (preserving b44 wired Ethernet), and respects user airplane mode.
​Single-source-of-truth network status (netstate.py): The Dock, Control Panel, and Wi-Fi Manager share one async state classifier covering connected SSID, captive portal/no internet, connecting, hardware switch block, radio off, driver problem, wired Ethernet, ready, and no adapter.
​Secure credential handling: Passes Wi-Fi passwords over stdin via nmcli --ask (never on the command line) and stores saved profiles root-only (0600).
​Google Chrome & YouTube Live-USB Stability
​Managed Chrome policy (circular-chrome.json): Caps disk cache to 100 MB, media cache to 64 MB, enables Memory Saver (MemorySaverModeSavings: 1), and disables background mode so Live-USB RAM never fills up mid-stream.
​Audio & clock reliability: Ships WirePlumber 0.4 Lua rules (51-circular-nosuspend.lua) to disable ALSA idle suspend and add headroom, enables PipeWire via packaged systemd user units, and enables systemd-timesyncd for NTP clock sync.
​Memory & decode tuning: Caps zram (zstd) at min(ram, 8192), protects core desktop/audio services in earlyoom, keeps VA-API hardware decode opt-in (CIRCULAR_VAAPI=1), and bundles circular-yt-report for one-command playback diagnostics.
​Hardened ISO Build Pipeline
​Tar-based root ownership (build/copy-overlay.sh): Strips host/runner UIDs (--owner=0 --group=0 --numeric-owner) while preserving existing rootfs directory modes (keeping /etc/polkit-1/rules.d at root:polkitd 0750).
​Automated build gates:
​tests/verify_project.py — static invariants, Bash/Python/XML/JSON validation, and 9 netstate unit tests.
​build/gate-drivers.sh — verifies HWE 7.0 headers, broadcom-sta-dkms version, modinfo across all wireless modules, removes global Broadcom blacklists, strips chroot MOK signing keys, and rebuilds initramfs.
​build/gate-ownership.sh — scans the entire rootfs for leaked build UIDs, world-writable /etc or /usr files, and validates every /etc/sudoers.d/* file with visudo -cf.
​System Requirements & Known Limits
